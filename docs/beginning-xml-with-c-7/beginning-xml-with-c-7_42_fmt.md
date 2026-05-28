# WCF 测试客户端与 REST 服务

WCF 测试客户端允许你调用服务方法。在左侧，双击`SelectAll()`方法。然后点击面板右侧的“调用”按钮。这将调用该方法，并返回所有`EmployeeDataContract`对象。切换到 XML 选项卡，你将看到 SOAP 请求和 SOAP 响应消息。

对于 WCF RESTful 服务（你将在后续章节中学习），数据会被序列化为纯 XML，而不是 SOAP 消息。

## 使用 `XmlSerializer` 替代 `DataContractSerializer`

WCF 框架在序列化 XML 数据时可以采用两种方法：

- 默认情况下，WCF 使用`DataContractSerializer`类（`XmlObjectSerializer`的一个实现）来序列化 XML 数据。你已经在第 8 章中学习了`DataContractSerializer`类。
- 你也可以指示 WCF 使用`XmlSerializer`进行 XML 序列化。这样做可以让你更灵活地控制数据的序列化方式。你可以通过使用各种属性（例如`[XmlAttribute]`和`[XmlElement]`）来自定义序列化过程。你已经在第 8 章中学习了`XmlSerializer`类。

要指示 WCF 框架应使用`XmlSerializer`而不是`DataContractSerializer`，你只需使用`[XmlSerializerFormat]`属性装饰服务协定接口即可。应用了`[XmlSerializerFormat]`属性后的`IEmployeeManager`接口如代码清单 10-11 所示。

```
[ServiceContract]
[XmlSerializerFormat]
public interface IEmployeeManager
{
....
....
}
代码清单 10-11.
应用 [XmlSerializerFormat] 属性
```

## 理解 REST 服务

我们到目前为止讨论的 WCF 服务都是基于操作的，即你总是显式地调用服务的特定方法或操作。现代 Web 应用程序通常会创建和使用 RESTful 服务。从我们之前的讨论中，你知道 REST 服务是基于资源的服务。尽管本章并不试图教你 REST 服务的基础知识，但简要讨论一下 REST 还是值得的。

REST 代表表述性状态转移。REST 不是一种标准，而是一种构建服务架构的方式。与使用简单对象访问协议 (SOAP) 和 Web 服务描述语言 (WSDL) 等协议和标准的 ASMX Web 服务或基于操作的 WCF 服务不同，RESTful 服务利用了 HTTP 的简洁性和强大功能。

以下是 RESTful 服务的一些基本特征：

- REST 服务使用 HTTP 协议。
- REST 服务发出 HTTP 请求（使用有意义的 HTTP 动词，例如`GET`、`POST`、`PUT`和`DELETE`）来获取和提交数据。
- REST 服务本质上是无状态的。
- REST 将服务公开为可通过 URL 访问和发现的资源。
- REST 服务通常以 JSON 或 XML 格式传输数据。

就 .NET Framework 而言，有两种创建 RESTful 服务的方式——WCF REST 服务和 Web API。如今，Web 应用程序更普遍地使用 JSON（JavaScript 对象表示法）作为服务与其客户端之间数据传输的格式，但你也可以使用 XML。我们当然感兴趣的是如何将 XML 与这些框架结合使用。

诸如`GET`、`POST`、`PUT`和`DELETE`之类的 HTTP 动词指示要对资源执行的所需操作。如果服务对数据库执行创建、读取、更新和删除 (CRUD) 操作，你可以使用`POST`表示`INSERT`操作，使用`GET`表示`SELECT`操作，使用`PUT`表示`UPDATE`操作，使用`DELETE`表示`DELETE`操作。然而，仅仅使用特定的动词并不能强制执行特定类型的操作。你需要根据应用程序的需求在服务中实现这些动词。

现在你已经对 REST 服务有了概念，接下来你将看到如何创建它们，首先使用 WCF，然后使用 Web API。

## 使用 WCF 创建 REST 服务

使用 WCF 创建 RESTful 服务所需的步骤与你熟悉的步骤相同。但是，有两个主要变化：

- 由于 REST 服务使用 HTTP 动词来调用方法，因此你使用`webHttpBinding`。通常也会将此类服务托管在 IIS 或 Web 服务器中（如前所述）。
- HTTP 动词与服务方法之间的映射在服务协定中指定。

除了这些变化之外，服务的其余部分与之前大致相同。

首先，基于空项目模板创建一个新的 ASP.NET Web 应用程序。就像你在`EmployeeWCFService`项目中所做的那样，添加一个`Models`文件夹，并生成 Entity Framework 上下文和实体类 (`Employee`)。同时像之前一样添加`EmployeeDataContract`类。

接下来，向项目添加一个接口——`IEmployeeManager`。完成的`IEmployeeManager`接口如代码清单 10-12 所示。

```
[ServiceContract]
public interface IEmployeeManager
{
    [OperationContract]
    [WebGet(UriTemplate = "/employees",
            ResponseFormat = WebMessageFormat.Xml)]
    List SelectAll();

    [OperationContract]
    [WebGet(UriTemplate = "/employees/{id}",
            ResponseFormat = WebMessageFormat.Xml)]
    EmployeeDataContract SelectByID(string id);

    [OperationContract]
    [WebInvoke(Method = "POST",
               UriTemplate = "/employees",
               RequestFormat = WebMessageFormat.Xml,
               ResponseFormat = WebMessageFormat.Xml)]
    string Insert(EmployeeDataContract emp);

    [OperationContract]
    [WebInvoke(Method = "PUT",
               UriTemplate = "/employees/{id}",
               RequestFormat = WebMessageFormat.Xml,
               ResponseFormat = WebMessageFormat.Xml)]
    string Update(string id, EmployeeDataContract emp);

    [OperationContract]
    [WebInvoke(Method = "DELETE",
               UriTemplate = "/employees/{id}",
               ResponseFormat = WebMessageFormat.Xml)]
    string Delete(string id);
}
代码清单 10-12.
IEmployeeManager 接口
```

仔细观察`IEmployeeManager`接口。它看起来与之前的示例非常相似，但多了几个操作。现在它总共有五个操作——`SelectAll()`、`SelectByID()`、`Insert()`、`Update()`和`Delete()`。

这些操作都使用`[OperationContract]`属性进行装饰。此外，它们还带有`[WebGet]`或`[WebInvoke]`属性。这些属性来自`System.ServiceModel.Web`命名空间，并指示该 WCF 服务遵循 REST 编程模型。

`[WebGet]`属性指示`SelectAll()`和`SelectByID()`是检索操作。`[WebInvoke]`属性指示`Insert()`、`Update()`和`Delete()`是调用操作。

`[WebGet]`和`[WebInvoke]`的属性用于配置 REST 服务。接下来讨论这些属性：

- `Method`：`Method`属性指示调用操作的 HTTP 动词。常见的动词有`GET`、`POST`、`PUT`和`DELETE`。
- `UriTemplate`：指示用于调用方法的端点 URL 模板。例如，`http://localhost/employees`或`http://localhost/employees/1`。注意 EmployeeID 是如何使用`{id}`语法参数化的。这个`id`值被视为字符串，因此所有底层操作都将`id`参数指定为字符串类型。

`RequestFormat`：指示伴随请求的数据格式。可能的值是 `Xml` 和 `Json`（`WebMessageFormat` 枚举）。

`ResponseFormat`：指示伴随响应的数据格式。可能的值是 `Xml` 和 `Json`（`WebMessageFormat` 枚举）。

好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。

现在 `IEmployeeManager` 接口已经就绪，接下来将一个名为 `EmployeeManager.svc` 的 WCF 服务添加到项目中。`.svc` 文件的代码隐藏文件将包含 `EmployeeManager` 类。该类与之前一样，实现了 `IEmployeeManager` 接口。`EmployeeManager` 类的完整代码如清单 10-13 所示。

```
public class EmployeeManager:IEmployeeManager
{
public List SelectAll()
{
using (Northwind db = new Northwind())
{
var query = from e in db.Employees
orderby e.EmployeeID ascending
select new EmployeeDataContract()
{
EmployeeID = e.EmployeeID,
FirstName = e.FirstName,
LastName = e.LastName,
HomePhone = e.HomePhone,
Notes = e.Notes
};
return query.ToList();
}
}
public EmployeeDataContract SelectByID(string id)
{
using (Northwind db = new Northwind())
{
int empId = int.Parse(id);
var query = from e in db.Employees
where e.EmployeeID == empId
select new EmployeeDataContract()
{
EmployeeID = e.EmployeeID,
FirstName = e.FirstName,
LastName = e.LastName,
HomePhone = e.HomePhone,
Notes = e.Notes
};
return query.SingleOrDefault();
}
}
public string Insert(EmployeeDataContract obj)
{
using (Northwind db = new Northwind())
{
Employee emp = new Employee();
Emp.EmployeeID = obj.EmployeeID;
emp.FirstName = emp.FirstName;
emp.LastName = emp.LastName;
emp.HomePhone = emp.HomePhone;
emp.Notes = emp.Notes;
db.Employees.Add(emp);
db.SaveChanges();
return "Employee added successfully!";
}
}
public string Update(string id,EmployeeDataContract obj)
{
using (Northwind db = new Northwind())
{
Employee emp = db.Employees.Find(int.Parse(id));
emp.FirstName = obj.FirstName;
emp.LastName = obj.LastName;
emp.HomePhone = obj.HomePhone;
emp.Notes = obj.Notes;
db.SaveChanges();
return "Employee modified successfully!";
}
}
public string Delete(string id)
{
using (Northwind db = new Northwind())
{
Employee emp = db.Employees.Find(int.Parse(id));
db.Employees.Remove(emp);
db.SaveChanges();
return "Employee deleted successfully!";
}
}
}
Listing 10-13.
EmployeeManager Class Implements IEmployeeManager
```

你应该对这个实现很熟悉，因为 `SelectAll()`、`SelectByID()` 和 `Update()` 与之前的示例非常相似。

`Insert()` 方法接受一个新的 `EmployeeDataContract` 对象，并从中构造一个新的员工。然后，它将新创建的员工添加到 `Employees DbSet` 中。`SaveChanges()` 方法将数据保存到数据库。

`Delete()` 方法接受一个要删除的 `EmployeeID`。在方法内部，它找到该员工，并使用 `Remove()` 方法将其从 `Employees DbSet` 中移除。`SaveChanges()` 方法将更改保存到数据库。

现在，打开 `web.config` 文件，并添加清单 10-14 所示的配置。

```
Listing 10-14.
Configuring of the EmployeeManager Service
```

此配置与你之前在宿主应用程序中使用的配置非常相似。主要区别在于它使用了 `webHttpBinding` 绑定，而不是 `basicHttpBinding`。

至此，EmployeeManager REST 服务就完成了。现在是时候从客户端应用程序中使用它了。

## 创建使用 EmployeeManager REST 服务的客户端

使用 EmployeeManager REST 服务的客户端应用程序将是一个 Windows 窗体应用程序。此应用程序如图 10-16 所示。

![A160895_2_En_10_Fig16_HTML.jpg](img/A160895_2_En_10_Fig16_HTML.jpg)

图 10-16. 使用 REST 服务的客户端应用程序

这个客户端应用程序看起来与你在前面示例中开发的非常相似。但现在它多了两个按钮——Insert 和 Delete——用于调用相应的操作。输入除 `EmployeeID` 之外的新员工详细信息，然后单击 Insert 按钮即可添加该员工。由于 `EmployeeID` 是一个标识列，因此无需从用户界面指定。从组合框中选择一个 `EmployeeID`，然后单击 Delete 按钮即可删除该员工。插入、更新和删除操作返回的成功消息会显示在按钮下方的 Label 控件中。

尽管客户端应用程序的用户界面与前面的示例相似，但其内部工作原理完全不同。之前，你在客户端应用程序中创建了一个代理，然后在代理上调用所需的方法。由于服务是基于操作的，所以这样做没问题。现在，这个客户端应用程序想要使用 REST 服务。在这里，HTTP 动词决定了要调用服务的哪些方法。因此，无需生成代理。相反，此应用程序将使用 `System.Net.Http` 命名空间中的 `HttpClient` 组件。让我们看看具体如何操作。

窗体的 `Load` 事件处理程序如清单 10-15 所示。

## 清单 10-15. 窗体加载时获取员工数据

```csharp
private HttpClient client;
private void Form1_Load(object sender, EventArgs e)
{
    client = new HttpClient();
    client.BaseAddress = new Uri("http://localhost:49833");
    client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/xml"));
    HttpResponseMessage response = client.GetAsync("/EmployeeManager.svc/employees").Result;
    string xmlData = response.Content.ReadAsStringAsync().Result;
    XmlDocument doc = new XmlDocument();
    doc.LoadXml(xmlData);
    XmlNodeList list = doc.GetElementsByTagName("EmployeeID");
    foreach(XmlNode item in list)
    {
        comboBox1.Items.Add(item.InnerText);
    }
}
```

该代码声明了一个 `HttpClient` 变量——`client`——用于调用 REST 服务。由于我们需要从多个地方调用服务，因此此对象是在窗体级别创建的，而不是事件处理程序的局部变量。

`Load` 事件处理程序实例化 `HttpClient`，并将其 `BaseAddress` 属性设置为 REST 服务所在的基本 URL。在我们的例子中，这是添加了 `EmployeeManager.svc` 文件的 Web 应用程序的 URL。请确保根据你的设置更改端口号。你可以通过在浏览器中查看 `.svc` 文件来轻松获取此 URL。

下一行将 `Accept` 标头添加到 `DefaultRequestHeaders` 集合中。`Accept` 标头值为 `application/xml`，表示服务应以 XML 格式返回数据。

然后，代码调用服务的 `SelectAll()` 方法。请注意，任何地方都没有提及操作名称。代码使用 `HttpClient` 对象的 `GetAsync()` 方法，并指定了服务的端点 URL。回想一下，`IEmployeeManager` 指定了这个 `UriTemplate`。`GetAsync()` 方法使用 `GET` 动词发出请求。`HttpClient` 的所有方法本质上都是异步的。访问 `Result` 属性会阻塞当前线程，直到方法完成。

`GetAsync()` 方法返回 `HttpResponseMessage`——一个包装了实际返回值的对象。要获取实际值，请使用 `ReadAsStringAsync()` 方法。`ReadAsStringAsync()` 方法返回 REST 服务返回数据的 XML 表示形式。然后将此 XML 片段加载到 `XmlDocument` 中。由于我们想用 `EmployeeID` 值填充组合框，因此使用 `GetElementsByTagName()` 方法检索所有 `<EmployeeID>` 元素。一个 `foreach` 循环遍历检索到的元素，并按需填充组合框。

如果你在 Visual Studio 的快速监视窗口中观察 `xmlData` 字符串变量，你将看到如清单 10-16 所示的 XML 标记。

## 清单 10-16. REST 服务以 XML 格式返回数据

```xml
南希  

(206) 555-9857  

达沃利奥  

教育背景包括 1970 年于科罗拉多州立大学获得的心理学学士学位。她还完成了《冷电话的艺术》课程。南希是国际演讲会的成员。

....
```

> **注意**
> 此处我们使用的是 WCF REST 服务返回的原始 XML。如果需要，你可以将这些 XML 数据加载到客户端应用程序中的 `Employee`/`EmployeeDataContract` 对象中（你需要在客户端应用程序中创建这些类）。这样，客户端应用程序就可以根据需要处理这些对象。我们在此不进行此操作，因为我们的主要目的是了解这些框架如何使用 XML 数据格式。

好的，现在让我们看看如何在组合框的 `SelectedIndexChanged` 事件处理程序中调用 `SelectByID()`（参见清单 10-17）。

## 清单 10-17. 调用 `SelectByID()` 方法

```csharp
private void comboBox1_SelectedIndexChanged(object sender, EventArgs e)
{
    HttpResponseMessage response = client.GetAsync("/EmployeeManager.svc/employees/" + comboBox1.SelectedItem).Result;
    string xmlData = response.Content.ReadAsStringAsync().Result;
    XmlDocument doc = new XmlDocument();
    doc.LoadXml(xmlData);
    textBox1.Text = doc.GetElementsByTagName("FirstName")[0].InnerText;
    textBox2.Text = doc.GetElementsByTagName("LastName")[0].InnerText;
    textBox3.Text = doc.GetElementsByTagName("HomePhone")[0].InnerText;
    textBox4.Text = doc.GetElementsByTagName("Notes")[0].InnerText;
    label6.Text = "";
}
```

这段代码与之前的清单类似。然而，`GetAsync()` 方法也在 URL 中传递了一个 `EmployeeID`。这样，REST 服务的 `SelectByID()` 方法就被调用了。其余代码只是读取返回的 XML 数据，并用 `FirstName`、`LastName`、`HomePhone` 和 `Notes` 的值填充各个文本框。

Insert 按钮的 `Click` 事件处理程序负责调用 REST 服务的 `Insert()` 方法。该事件处理程序如清单 10-18 所示。

## 清单 10-18. 调用 REST 服务的 `Insert()` 方法

```csharp
private void button1_Click(object sender, EventArgs e)
{
    string xmlEmp = $"<EmployeeDataContract><FirstName>{textBox1.Text}</FirstName><HomePhone>{textBox3.Text}</HomePhone><LastName>{textBox2.Text}</LastName><Notes>{textBox4.Text}</Notes></EmployeeDataContract>";
    HttpContent content = new StringContent(xmlEmp, Encoding.UTF8, "application/xml");
    HttpResponseMessage response = client.PostAsync("/EmployeeManager.svc/employees", content).Result;
    string xmlMsg = response.Content.ReadAsStringAsync().Result;
    XmlDocument doc = new XmlDocument();
    doc.LoadXml(xmlMsg);
    label6.Text = doc.DocumentElement.InnerText;
}
```

我们已将 REST 服务配置为请求和响应都使用 XML 格式。在添加员工时，我们首先需要形成一个表示 `EmployeeDataContract` 对象的 XML 片段。这是通过创建一个如上所示的 XML 片段来完成的。该 XML 片段基本上创建了一个 `<EmployeeDataContract>` 元素，其中包含四个子元素——`<FirstName>`、`<LastName>`、`<HomePhone>` 和 `<Notes>`。这些子元素的值从相应的文本框中设置。如你所见，根元素的名称与数据协定类的名称匹配，子元素的名称与数据成员的名称对应。

然后，该 XML 片段被包装在一个 `StringContent` 对象中。接着调用 `HttpClient` 的 `PostAsync()` 方法。`PostAsync()` 方法向指定的服务发出一个 `POST` 请求。包含员工详细信息的 `StringContent` 对象也随请求一起发送。

服务的 `Insert()` 方法返回一条成功消息。使用 `ReadAsStringAsync()` 方法从 `HttpResponseMessage` 中解包此消息。然后，该消息显示在一个 Label 控件中。

Update 按钮的事件处理程序类似，如清单 10-19 所示。

```
private void button2_Click(object sender, EventArgs e)
{
    string xmlEmp = $"{comboBox1.SelectedItem}{textBox1.Text}{textBox3.Text}{textBox2.Text}{textBox4.Text}";
    HttpContent content = new StringContent(xmlEmp, Encoding.UTF8, "application/xml");
    HttpResponseMessage response = client.PutAsync("/EmployeeManager.svc/employees/" + comboBox1.SelectedItem, content).Result;
    string xmlMsg = response.Content.ReadAsStringAsync().Result;
    XmlDocument doc = new XmlDocument();
    doc.LoadXml(xmlMsg);
    label6.Text = doc.DocumentElement.InnerText;
}
```
清单 10-19.
调用 REST 服务的 `Update()` 方法

这里的主要区别是调用了 `HttpClient` 的 `PutAsync()` 方法。这样做会向服务发出一个 `PUT` 请求。请求 URL 还包含要修改的 `EmployeeID`。

最后，Delete 按钮的 `Click` 事件处理程序负责调用服务的 `Delete()` 方法，如清单 10-20 所示。

```
private void button3_Click(object sender, EventArgs e)
{
    HttpResponseMessage response = client.DeleteAsync("/EmployeeManager.svc/employees/" + comboBox1.SelectedItem).Result;
    string xmlMsg = response.Content.ReadAsStringAsync().Result;
    XmlDocument doc = new XmlDocument();
    doc.LoadXml(xmlMsg);
    label6.Text = doc.DocumentElement.InnerText;
}
```
清单 10-20.
调用 REST 服务的 `Delete()` 方法

这里，代码调用了 `HttpClient` 的 `DeleteAsync()` 方法。要删除的 `EmployeeID` 作为 URL 的一部分传递。

至此，客户端应用程序完成。运行客户端，查看组合框是否填充了现有的 `EmployeeID` 值。同时尝试添加、修改和删除员工，以确认 `EmployeeManager` REST 服务的运行情况。

## 使用 Web API 创建 REST 服务

既然你已经了解了使用 WCF 创建 REST 服务需要做些什么，那么让我们看看如何为此目的使用 Web API。在本节中，你将创建一个 Web API 服务，该服务公开与上一节中创建的 WCF 服务相同的 CRUD 功能。然后，一个基于 Windows 窗体的客户端应用程序将使用该服务。

首先，基于 Web API 项目模板创建一个新的 ASP.NET Web 应用程序（参见图 10-17）。

![A160895_2_En_10_Fig17_HTML.jpg](img/A160895_2_En_10_Fig17_HTML.jpg)

图 10-17.
基于 Web API 模板创建项目

新创建的项目包含一个 Web API 服务。将该服务（文件以及类）重命名为 `EmployeeManagerController`。接下来，像你在前面的示例中所做的那样，为 Northwind 数据库的 `Employees` 表生成 Entity Framework 模型。

在 Visual Studio 编辑器中打开 `EmployeeManagerController`。你会注意到 `EmployeeManagerController` 类继承自 `ApiController`。然后在 `EmployeeManagerController` 中编写执行 CRUD 操作的动作。这些动作的骨架如清单 10-21 所示。

```
public class EmployeeManagerController : ApiController
{
    [HttpGet]
    public List SelectAll()
    {
    }

    [HttpGet]
    public Employee SelectByID(int id)
    {
    }

    [HttpPost]
    public string Insert(Employee obj)
    {
    }

    [HttpPut]
    public string Update(int id, Employee obj)
    {
    }

    [HttpDelete]
    public string Delete(int id)
    {
    }
}
```
清单 10-21.
Web API 服务的骨架

总共有五个方法——`SelectAll()`、`SelectByID()`、`Insert()`、`Update()` 和 `Delete()`。这些方法对你来说应该很熟悉，因为 WCF REST 服务也有它们。但有一些区别：

* Web API 服务使用 `Employee` 对象。我们这里没有创建正式的数据协定。如果需要，你可以这样做，但在 Web API 中，你不需要诸如 `[DataContract]` 和 `[DataMember]` 之类的属性。

Web API 操作使用特定属性进行装饰，这些属性将它们映射到 HTTP 动词。例如，添加到 `Insert()` 操作顶部的 `[HttpPost]` 表示 `POST` 请求将被映射到 `Insert()` 操作。如果遵循默认命名约定（操作名称以其处理的 HTTP 动词开头），则可以避免使用这些属性装饰操作。例如，`Get()` 自动映射到 `GET` 动词，`Post()` 自动映射到 `POST` 动词，依此类推。

这些操作的内部代码与 `EmployeeManager` WCF 服务非常相似。因此，我们不会在此处讨论所有操作。为清晰起见，清单 10-22 仅展示了 `SelectAll()` 和 `Post()`。

```
[HttpGet]
public List SelectAll()
{
    using (Northwind db = new Northwind())
    {
        var query = from e in db.Employees
                    orderby e.EmployeeID ascending
                    select e;
        return query.ToList();
    }
}

[HttpPost]
public string Insert(Employee obj)
{
    using (Northwind db = new Northwind())
    {
        Employee emp = db.Employees.Find(obj.EmployeeID);
        emp.FirstName = emp.FirstName;
        emp.LastName = emp.LastName;
        emp.HomePhone = emp.HomePhone;
        emp.Notes = emp.Notes;
        db.Employees.Add(emp);
        db.SaveChanges();
        return "Employee added successfully!";
    }
}
```
清单 10-22. `SelectAll()` 和 `Post()` Web API 操作

与 WCF 不同，Web API 不需要向 `web.config` 添加任何主机配置。这是 Web API 提供的简单编程模型的好处。

## 创建使用 EmployeeManager Web API 服务的客户端

使用 Web API 的客户端应用程序与之前创建的 WCF 客户端应用程序非常相似，如图 10-18 所示。

![A160895_2_En_10_Fig18_HTML.jpg](img/A160895_2_En_10_Fig18_HTML.jpg)

图 10-18.
调用 Web API 的客户端应用程序

尽管客户端应用程序与之前开发的非常相似，但有两个不同之处：

*   指向 REST 服务的端点 URL 现在将发生变化，并将遵循 Web API 约定。
*   由于 Web API 现在返回并接受 `Employee` 对象，因此从客户端接收和发送的 XML 数据将被包装在 `<Employee>` 元素内。

为了理解这些更改如何在代码中体现，清单 10-23 展示了窗体的 `Load` 事件处理程序。

## 使用 Web API 接收和发送 XML 数据

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    client = new HttpClient();
    client.BaseAddress = new Uri("http://localhost:49443");
    client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/xml"));
    HttpResponseMessage response = client.GetAsync("/api/EmployeeManager").Result;
    string xmlData = response.Content.ReadAsStringAsync().Result;
    XmlDocument doc = new XmlDocument();
    doc.LoadXml(xmlData);
    XmlNodeList list = doc.GetElementsByTagName("EmployeeID");
    foreach(XmlNode item in list)
    {
        comboBox1.Items.Add(item.InnerText);
    }
}
```
清单 10-23. 以 XML 格式接收 `Employee` 对象的 `Load` 事件处理程序

注意以粗体标记的行。`BaseAddress` 属性现在指向 Web API 应用程序的地址。您应根据自己的设置更改端口号。

第二个粗体行指定了 Web API 的 URL。请注意，URL 采用 `/api/<api_controller>` 的形式。此模式来自 Web API 的默认路由，您可以在 Web API 项目的 `WebApiConfig.cs` 文件中更改它。

如果您观察从 Web API 返回的 `xmlData`，您应该会看到类似以下内容：

```xml
<Employee>
    <EmployeeID>1</EmployeeID>
    <FirstName>Nancy</FirstName>
    <Title>SR. VICE PRESIDENT, SALES</Title>
    <LastName>Davolio</LastName>
    <Notes>Education includes a BA in psychology from Colorado State University in 1970\. She also completed "The Art of the Cold Call." Nancy is a member of Toastmasters International.</Notes>
</Employee>
```

如您所见，员工详细信息现在被包装在 `<Employee>` 元素内。

这也意味着在 `POST` 和 `PUT` 操作期间，您应该发送包装在 `<Employee>` 元素内的数据。例如，考虑清单 10-24 中显示的代码，它展示了“更新”按钮的 `Click` 事件处理程序。

```csharp
private void button2_Click(object sender, EventArgs e)
{
    string xmlEmp = $"<Employee><EmployeeID>{comboBox1.SelectedItem}</EmployeeID><FirstName>{textBox1.Text}</FirstName><Title>{textBox3.Text}</Title><LastName>{textBox2.Text}</LastName><Notes>{textBox4.Text}</Notes></Employee>";
    HttpContent content = new StringContent(xmlEmp, Encoding.UTF8, "application/xml");
    HttpResponseMessage response = client.PutAsync("/api/EmployeeManager/" + comboBox1.SelectedItem, content).Result;
    string xmlMsg = response.Content.ReadAsStringAsync().Result;
    XmlDocument doc = new XmlDocument();
    doc.LoadXml(xmlMsg);
    label6.Text = doc.DocumentElement.InnerText;
}
```
清单 10-24. 调用 `PutAsync()` 修改员工信息

修改后的员工详细信息现在与命名空间详细信息一起被包装在 `<Employee>` 元素内。

其他事件处理程序在此不再讨论，因为它们与之前的示例非常相似。只需注意这两个差异，并自行完成它们（或从本书的源代码中获取）。

一旦客户端应用程序准备就绪，运行该应用程序并测试 CRUD 操作是否按预期工作。

### 使用 XmlSerializer 代替 DataContractSerializer

与 WCF 服务一样，Web API 也使用 `DataContractSerializer` 来执行 XML 序列化。如果您想改用 `XmlSerializer`，则需要相应地配置 Web API。

要将 Web API 配置为使用 `XmlSerializer` 而不是 `DataContractSerializer`，请从 `App_Start` 文件夹打开 `WebApiConfig.cs` 文件。然后添加清单 10-25 中显示的代码。

```csharp
public static void Register(HttpConfiguration config)
{
    config.MapHttpAttributeRoutes();
    config.Formatters.XmlFormatter.UseXmlSerializer = true;
    config.Routes.MapHttpRoute(
        name: "DefaultApi",
        routeTemplate: "api/{controller}/{id}",
        defaults: new { id = RouteParameter.Optional }
    );
}
```
清单 10-25. 配置 Web API 以使用 `XmlSerializer`

注意以粗体显示的代码。`XmlFormatter`（`XmlFormatter` 是 `XmlMediaTypeFormatter` 的一个对象）的 `UseXmlSerializer` 属性被设置为 `true`。由于 Web API 现在配置为使用 `XmlSerializer`，因此在向 Web API 发送数据时，不再需要指定那些数据协定 XML 命名空间。

### 总结

本章向您介绍了两种服务开发框架——Windows Communication Foundation (WCF) 和 Web API。WCF 允许您开发基于操作以及基于资源的 REST 服务。另一方面，Web API 允许您构建基于资源的 REST 服务。WCF 和 Web API 可以处理多种数据格式，尽管 JSON 和 XML 目前非常流行。我们的兴趣在于了解如何使用这些框架以 XML 格式发送和接收数据。

创建基于操作的 WCF 服务涉及三个部分：服务、主机和客户端应用程序。客户端应用程序为服务生成代理以调用其操作。WCF 使用 XML 配置来配置服务。此外，WCF 使用 SOAP 消息通过 HTTP 传递数据。

使用 WCF 和 Web API 创建 REST 服务涉及两个部分：服务和客户端应用程序。这两个框架都可以使用 XML 格式通过网络传输数据。客户端应用程序不创建任何代理，而是直接使用 `HttpClient` 调用服务。访问 REST 服务返回的 XML 数据的一种简单方法是将其加载到 `XmlDocument` 中。