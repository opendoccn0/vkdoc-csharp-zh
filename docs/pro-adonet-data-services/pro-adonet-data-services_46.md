# 支持通过 HTTP 使用服务

支持通过 HTTP 使用服务，无论是 SOAP、RESTful 还是纯 XML（POX）服务。

无论您使用何种类型的服务，Silverlight 发出的所有服务请求都必须异步执行。这样做的目的是确保浏览器中的线程不会在非必要时间内被锁定；这与 AJAX 页面上的服务请求始终异步执行的原因相同。异步模式涉及使用一个回调方法来处理服务请求返回浏览器后的响应。

根据您所使用的服务类型，您需要使用 Silverlight 框架中遵循 .NET Framework API 的不同部分来处理服务调用。您可以调用的三类服务包括：

- SOAP 服务
- ADO.NET 数据服务
- 所有其他 REST 和 POX 服务

## 使用 SOAP 服务

Silverlight 支持在 WCF 中使用基本配置文件 SOAP 服务。这些是配置为使用 `wsHttpBinding` 的终结点。通过使用 Visual Studio 在 Silverlight 应用程序中生成 WCF 客户端代理服务引用来使用 SOAP 服务，其方式与使用 .NET 客户端使用 SOAP 服务完全相同。

在 Silverlight 应用程序中创建 WCF 客户端代理时，客户端配置存储在一个名为 `ServiceReferences.ClientConfig` 的配置文件中。此 XML 文件包含 WCF 客户端终结点配置，该配置与您在相同服务终结点的任何 .NET WCF 客户端配置文件中看到的配置相同。

使用生成的代理使用 SOAP 服务与从任何 .NET WCF 客户端进行服务调用相同，不同之处在于服务操作只能异步调用。因此，您需要为服务响应异步请求时连接一个异步事件处理程序。

最后提醒一点：Silverlight 不支持 SOAP 错误。这是由于浏览器中的安全限制阻止了 Silverlight 插件查看任何 SOAP 错误。

## 使用 ADO.NET 数据服务

Silverlight 3 SDK（作为 Visual Studio 2008 的 Silverlight 工具的一部分下载）包含几个额外的 Silverlight 程序集，您可以在需要时将其添加到 Silverlight 应用程序中。其中一个额外的程序集是 `System.Data.Services.Client` 程序集，它是针对 Silverlight CLR 编译的 ADO.NET 数据服务客户端库的一个版本。

Silverlight 版本的 ADO.NET 数据服务客户端库的工作方式与 .NET 版本完全相同，但不同之处在于不支持对 ADO.NET 数据服务的同步调用。这意味着使用 `DataSvcUtil.exe` 生成的客户端代理类可以直接添加到 Silverlight 应用程序中。由于 Silverlight 提供对 LINQ 的支持，用于调用数据服务的完整 LINQ to URI 语法保持不变。

如果您尝试使用生成的代理同步调用数据服务，您将从客户端程序集收到一个 `NotSupportedException`。这是因为 Silverlight 不支持同步调用。为了异步执行对数据服务的调用，您必须：

- 像往常一样使用 LINQ 查询调用数据服务。
- 将此查询的结果变量转换为类型为 `DataServiceQuery<T>` 的新变量，其中 `T` 是 LINQ 结果集中每个项的实体类型。
- 对 `DataServiceQuery<T>` 变量调用 `BeginExecute` 方法，并向该方法传递一个新的 `AsyncCallback` 委托。
- 实现一个以类型 `IAsyncResult` 作为参数的回调方法，然后您可以使用该参数检查响应。
- 在回调方法中，将结果参数转换为类型 `DataServiceQuery<T>`，并调用 `EndExecute` 方法以从服务调用返回结果。

异步回调的结果类型为 `IEnumerable<T>`，因此可以轻松绑定到支持数据绑定的 Silverlight 控件，例如 `DataGrid` 控件。

清单 7-2 显示了调用数据服务然后将响应绑定到异步回调中的查询的示例代码。

**清单 7-2.** *从 Silverlight 代码异步使用数据服务*

```csharp
private void ExecuteSearch(string searchText)
{
    // 创建客户端代理
    CustomEntities entities = new CustomEntities(
        new Uri("CustomDataService.svc", UriKind.Relative));

    // 使用 LINQ 查询数据服务
    var customers = from entities.Customers.Expand("Orders")
                    .Expand("Gender")
                    where _.LastName.Contains(searchText)
                    select _;

    DataServiceQuery<Customer> customerQuery =
        (DataServiceQuery<Customer>)customers;

    // 异步执行查询
    customerQuery.BeginExecute(new AsyncCallback(OnSearchComplete),
        customerQuery);
}

void OnSearchComplete(IAsyncResult result)
{
    // 获取对查询的引用
    DataServiceQuery<Customer> customerQuery =
        (DataServiceQuery<Customer>)result.AsyncState;

    // 将结果分配给客户集合
    customers = customerQuery.EndExecute(result).ToList();

    public List<Customer> Customers
    {
        get
        {
            return List<Customer>CustomersDataGrid.DataContext;
        }
        set
        {
            CustomersDataGrid.DataContext = value;
        }
    }
}
```

## 使用其他 REST 和 POX 服务

由于没有描述其他 REST 和 POX 服务的标准方式（如 WSDL 或 ADO.NET 数据服务的 `$metadata` URI），使用其他 REST 和 POX 服务稍微困难一些，因为您无法生成服务代理来使用。

要与其他 REST 和 POX 服务通信，您需要使用 `System.Net` 命名空间下的 `WebClient` 和 `HttpWebRequest` 类。`WebClient` 类用于发出 HTTP GET 请求，而 `HttpWebRequest` 类用于对所有其他 HTTP 动词发出 HTTP 请求。

与所有其他 Silverlight 服务请求一样，必须在异步回调中处理响应。由于没有客户端代理来处理反序列化，因此必须解析响应。

对于以 XML 格式返回数据的服务，有两种处理响应的选项。您可以使用 `System.Xml.Serialization.XmlSerializer` 类将响应反序列化为您在解决方案中定义的类型（您可以使用 `XSD.exe` 根据响应 XML 为您生成类型）。或者，您可以使用 LINQ to XML 来解析响应 XML。

对于以 JSON 格式返回数据的服务，您可以使用 `WCF DataContractJsonSerializer` 类将响应反序列化为您在解决方案中定义的类型。

#### 处理跨域请求

与 AJAX 解决方案一样，出于安全原因，从 Silverlight 解决方案发出的服务请求要求服务终结点与客户端网页位于同一域名上。

Silverlight 确实提供了一种机制，允许对服务进行跨域请求。此机制基于服务声明其可以被跨域公开调用。此功能并非新事物；Flash 长期以来一直使用这种机制。

要允许 Silverlight 客户端跨不同域访问服务，服务必须公开一个 `crossdomain.xml` 文件或一个 `clientaccesspolicy.xml` 文件。这两个文件都必须存在于服务宿主网站的根目录中。`crossdomain.xml` 文件对 Flash 开发人员来说很熟悉，因为它是用于声明服务供 Flash 公开使用的同一文件。因此，将此文件添加到您的服务将使 Silverlight 客户端和 Flash 客户端都能够跨域调用您的服务。清单 7-3 显示了一个 `crossdomain.xml` 文件的示例。

**清单 7-3.** *一个 crossdomain.xml 文件示例*

```xml
<?xml version="1.0"?>
<!DOCTYPE cross-domain-policy
  SYSTEM "http://www.macromedia.com/xml/dtds/cross-domain-policy.dtd">
<cross-domain-policy>
  <allow-access-from domain="www.yoursite.com" />
  <allow-access-from domain="yoursite.com" />
  <allow-access-from domain="*.anothersite.org" />
</cross-domain-policy>
```



