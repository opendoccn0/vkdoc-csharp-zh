# 九、使用 WCF 数据服务消费数据

在过去的十年中，技术专家投入了大量时间，试图将数据公开为服务。在这样做的过程中，焦点被无意中从“数据”转移到了应用逻辑。这有许多原因。虽然企业需要将数据分发给他们的合作伙伴和消费者，但对安全性和交易的关注导致了焦点向远程过程调用(RPC)式操作的转移。RPC 风格为访问和操作数据提供了急需的抽象，但是对消费者来说不够直观。因此，必须向消费者提供元数据，以帮助他们理解他们可以执行的操作。

简单对象访问协议(SOAP) 处于这一努力的最前沿，每个人都承认它在 web 服务领域的统治地位(RPC 风格的操作在 Web 上公开)。然而“web 服务”听起来有点混乱，因为 SOAP 缺乏使用 Web `URIs(统一资源标识符)`访问资源的真正特征，而 HTTP 拥有这些特征。然而，它以 WS-*规范的形式提供了对事务、安全性和构建企业级服务所需的一切的全面支持。

能够摆脱暴露数据的基本能力的实现来得更快。随着 web 服务变得越来越复杂，技术人员感到需要更简单的东西来支持异构的应用到应用的通信。HTTP 似乎最有希望完成这项工作。这就好像 HTTP 获得了重生。像 `GET`、`POST`、`PUT` 和 `DELETE` 这样的内置 HTTP 命令似乎最适合对数据进行创建、读取、更新和删除(CRUD)操作。这种访问数据的方式被称为 REST(表述性状态转移)，除了 XML 之外，还支持多种格式，如 JSON (JavaScript 对象表示法)。与传统的 web 服务相比，这是一个巨大的优势，因为消费者现在可以选择消费数据的方式。当前的十年将是 RESTful 服务脱颖而出的十年，因为它的性能和可用性优势得到了实现，其简单性得到了认可。

微软在 REST 风格的数据访问和操作方面进行了大量投资。 `WCF 数据服务`提供了必要的运行时特性，允许您将实体数据模型(EDM)公开为开放数据(OData)提要。此外，它还提供了必要的客户端库，以支持在使用 `.NET 框架`。运行时将是未来构建数据驱动的 web 应用的核心。

在本章中，我们将讲述以下内容:

*   什么是 RESTful 服务？

*   什么是 OData，它如何让您从异构平台访问数据？

*   如何使用 WCF 数据服务将数据公开为 OData 提要？

*   如何使用 WCF 数据服务客户端库在客户端应用中使用 OData 提要？

您将在本章中学到的概念将有助于构建现代的响应式 web 应用，这些应用使用来自多个来源的数据，构建互连的应用共享数据，并发展一个打破当前数据存储孤岛的生态系统。

## REST 语义概述

REST 架构最初被提出是为了结合 HTTP 协议的语义来简化万维网上的分布式操作。它允许客户机和服务器之间以松散耦合的方式进行交互，还允许系统作为可独立访问的资源进行部署。REST 指定可以使用可寻址的 URI 访问所有资源。RESTful HTTP 被设计得比 SOAP 更简单，并且提供了更好的性能。REST 架构非常适合 HTTP 协议，这一事实鼓励程序员构建跨防火墙边界可互操作的服务，并利用协议的缓存优势来提高性能。

![image](img/sq.jpg) **注意** 虽然 REST 非常适合 HTTP，但是架构概念并不仅限于 HTTP。

该体系结构有几个建议的约束，使用它的应用应该在这些约束内运行。一个主要的限制是利用 Web 的架构风格作为应用状态的核心引擎。该架构还提出，所有资源都应该使用一组通用的接口，以提供统一的访问方式。这对于 HTTP 协议来说工作得很好，像 `GET`、`PUT`、`POST` 和 `DELETE` 这样的动词被用来对资源执行动作。你可以在罗伊·菲尔丁的论文 `www.ics.uci.edu/∼fielding/pubs/dissertation/rest_arch_style.htm` 第五章中进一步阅读关于架构的内容。

在下一节中，我们将看看微软是如何投资这个架构的，以及他们是如何构建 OData 协议的，目的是创建一个数据访问和操作的全球范例。

## WCF 数据服务简介

微软对创建简单易用的数据访问平台的热情和承诺并不新鲜。这些年来，它在 ADO 和随后的 ADO.NET 上进行了大量投资，并不断发展该框架，使开发人员能够轻松构建数据驱动的应用，释放孤岛中数据的潜力。微软很快意识到 REST 架构在构建简单且可伸缩的数据服务方面的有效性，并为此创建了 OData 协议。微软与 SAP AG、IBM 和 Citrix 等公司一起，向开放标准联盟 OASIS 提出了 OData 协议。OData 协议如何帮助您构建 RESTful 数据服务？你很快就会发现这一点。继续读。

## 开放数据协议

`OData` 允许您使用开放的 web 技术对数据执行 CRUD 操作，比如 `HTTP`、`JSON` 和 ATOM (Atom Publishing)。该协议与 REST 风格相呼应，允许使用 URIs 来标识资源，并使用一组公共接口来执行操作。[图 9-1](#Fig1) 表示由生产者、消费者和应用组成的 OData 生态系统。

![9781430243809_Fig09-01.jpg](img/9781430243809_Fig09-01.jpg)

[图 9-1。](#_Fig1)开放数据协议生态系统

请注意，现在有几个 OData 制作人可以在网上找到，比如网飞电影目录。Microsoft 堆栈中的服务器，如 SharePoint 2010 和 Dynamics CRM 2011，也能够将存储在其对象模型中的数据作为 OData feeds 公开。

### 使用 OData 进行数据访问和操作

`OData` 使用 `EDM` 来描述作为服务公开的数据。使用 EDM 的数据抽象是您已经熟悉的东西，因为我们在第 6 章中详细讨论了它。OData 允许使用可寻址 URI 访问实体、实体集、关系、属性和操作等资源。资源 URI 由三部分组成:

*   **根 URL:** 代表 OData 服务根端点。

*   **资源路径:**标识资源。

*   **查询选项:**进行参数化操作。

网飞。广受欢迎的电影租赁服务已经将其目录作为 OData feed 公开。要了解协议如何运行，请在浏览器地址栏中输入以下 URI:

`http://odata.netflix.com/Catalog/Genres('20th%20Century%20Period%20Pieces')/Titles`

部分 `http://odata.netflix.com/Catalog` 表示根 URL。`Genres('20th Century Period Pieces')/Titles` 代表资源路径。为了过滤显示的标题列表，您可以提供一个系统查询选项 `$top`。以下查询返回前五个标题。

`http://odata.netflix.com/Catalog/Genres('20th%20Century%20Period%20Pieces')/Titles?$top=5`

![image](img/sq.jpg) **注意** 所有系统查询选项都以 `$` 符号开头。

您还可以创建一个筛选条件，如下所示，从中可以获得未分级的标题列表:

`http://odata.netflix.com/Catalog/Genres('20th%20Century%20Period%20Pieces')/Titles?$filter=Rating eq 'NR'`

有许多 OData 约定可以用来构建访问和操作数据提要的 URI。可以在这里了解更多: `www.odata.org/media/30002/OData%20URL%20Conventions.html`。

为了让……Microsoft 还引入了 WCF 数据服务运行时，让您可以将数据作为 OData 提要公开，并且它还开发了客户端库，以便在基于 `.NET 框架`。

## WCF 数据服务架构

`WCF 数据服务`运行时可用于各种数据提供程序，包括但不限于实体框架和 LINQ 到 SQL，以 OData 格式公开数据。它还提供了一个客户端库，可用于在 `.NET 应用`中使用 OData 服务，允许开发人员使用一些框架功能，如 LINQ 来查询 OData 源。图 9-2 说明了 WCF 数据服务的架构。

![9781430243809_Fig09-02.jpg](img/9781430243809_Fig09-02.jpg)

[图 9-2。](#_Fig2) WCF 数据服务架构

接下来，您将学习如何使用 WCF 数据服务将数据公开为服务并使用 OData 提要。

### 将数据公开为服务

使用 WCF 数据服务，运行时允许您使用各种提供程序创建 OData 服务。among 实体框架是所有受支持的提供者的普遍选择，因为它允许您轻松地在 `.NET 框架应用`中构建数据层。除了在[图 9-2](#Fig2) 中列出的受支持的提供者之外，你也可以利用你自己的提供者，只要它支持 `IQueryable`。在下面的练习中，您将学习在使用实体框架创建的实体容器上创建 WCF 数据服务提要所需的步骤。

**尝试一下:** 将 ADO.NET 实体框架实体作为 ODATA 提要公开

# 使用WCF数据服务公开实体数据模型练习

## 先决条件

- Visual Studio 2012 (Express 及更高版本)。

- 该示例将使用在第 5 章中创建的商店数据库。您还需要在商店数据库上使用 ADO.NET 实体框架创建的实体模型。

![image](img/sq.jpg) **注意** WCF 数据服务可以与 Visual Studio 版本集成，也可以是独立的。撰写本文时，WCF Data Services 5.0 是作为 Visual Studio 2010 和的附加版本发布的。NET 框架 4.0。如果你还在使用 Visual Studio 2010，那么你可以从`www.microsoft.com/en-in/download/details.aspx?id=29306`下载用于 OData V3 的 WCF 数据服务 5.0。

## 步骤

按照以下步骤完成练习:

1. 创建一个 Visual Studio 2012 C# Web 应用项目，并将其命名为`DataAsService`，如图 9-3 所示。

   ![9781430243809_Fig09-03.jpg](img/9781430243809_Fig09-03.jpg)

   图 9-3. Visual Studio 2012 C# Web 应用项目

2. 使用商店数据库和第 7 章中说明的步骤创建一个 ADO.NET 实体数据模型。

3. 右键单击项目，然后单击`添加新项....`。在`添加新项`对话框中，选择`Web`选项卡下的`WCF 数据服务`，并将其命名为`StoreService.svc`，如图 9-4 所示。

   ![9781430243809_Fig09-04.jpg](img/9781430243809_Fig09-04.jpg)

   图 9-4. 添加 WCF 数据服务

4. 在生成模板中，指定`StoreService`类继承`StoreEntities`类型的`DataService`。`StoreEntities`是生成的实体模型容器，包含来自`Store`数据库表的实体`Orders`和`Contacts`。

   ```cs
   public class StoreService : DataService< StoreEntities >
   ```

5. 在`InitializeService`方法中，指定对`Orders`和`Contacts`实体的读取权限。T3】

6. 生成解决方案。在浏览服务之前，通过取消选中`工具 > Internet 选项 > 内容 > 源设置`下的`源阅读视图`复选框来关闭 Internet Explorer 中的源阅读视图，如图 9-5 所示。

   ![9781430243809_Fig09-05.jpg](img/9781430243809_Fig09-05.jpg)

   图 9-5. 关闭进纸阅读视图

7. 右键单击`StoreService.svc`文件，然后单击`在浏览器中查看（Internet Explorer）`。您将看到结果显示为 XML。现在，您可以在 URI 中运行 OData 命令来进一步过滤结果。要显示`Contacts`列表，请运行`http://localhost:<generated port>/StoreService.svc/Contacts`。您将看到所有联系人被显示，如图 9-6 所示。

   ![9781430243809_Fig09-06.jpg](img/9781430243809_Fig09-06.jpg)

   图 9-6. 商店数据库联系人表中的联系人列表

现在，您可以在浏览器地址栏中运行各种 OData 命令。例如，要按`State`对`Contacts`排序，可以运行`http://localhost:<generated port>/StoreService.svc/Contacts?$orderby=State`。再比如显示第一个联系人的名字:`http://localhost:<generated port>/StoreService.svc/Contacts(1)/Name`。图 9-7 显示了该动作的结果。

![9781430243809_Fig09-07.jpg](img/9781430243809_Fig09-07.jpg)

图 9-7. 第一个联系实体的名称

在后台，WCF 数据服务运行时解析在浏览器中执行的 OData 命令，并在 EDM 上执行必要的操作。此外，使用步骤 5 中提到的实体访问规则来控制对数据的访问。实体访问规则允许您对通过服务访问的实体设置读/写权限。

![image](img/sq.jpg) **注意**`DataServiceConfiguration`类提供了许多配置选项，您可以指定这些选项来约束对实体的访问。除了实体访问规则，您还可以设置行为，例如支持的协议版本。

## WCF 数据服务提供商

如果您没有使用实体框架，那么也可以通过运行时支持的不同提供者将您的数据公开为服务。我们接下来讨论这个。

在上一节中，您了解了实体框架生成的 EDM 可以非常容易地作为数据馈送公开。当然，如果您没有使用实体框架的选项，还有不同的支持提供者。你可以使用`LINQ 到 SQL`或者`反射提供者`。反射提供程序允许您将现有的类作为提要公开。如果您已经有一组应用堆栈正在使用的`dto(数据传输对象)`，这将非常有用。现在，您可以将它们作为提要提供给您的消费者。您需要创建一个实体容器(数据库上下文)类，将您的定制实体公开为可查询的类型。下面的代码以`StoreService`为例说明了这一点:

```cs
public partial class StoreEntities
    {
        static IList<Order> _orders;
        static IList<Contact> _contacts;
        static StoreEntities()
        {
            //TODO: Fetch and populate orders and contacts
        }

        public IQueryable<Order> Orders
        {
            get { return _orders.AsQueryable<Order>(); }
        }
        public IQueryable<Contact> Contacts
        {
            get { return _contacts.AsQueryable<Item>(); }
        }
    }
```

`StoreEntities`现在可以和继承`DataService`泛型类型的`StoreService`类一起使用。

# 将 ASP.NET MVC WebAPI 服务公开为 OData 提要

```cs
public class StoreService : DataService< StoreEntities >
{
    public static void InitializeService(IDataServiceConfiguration
                                         config)
    {
        config.SetEntitySetAccessRule("Orders", EntitySetRights.All);
        config.SetEntitySetAccessRule("Contacts", EntitySetRights.All);
    }
}
```

此外，实体类应该指定一个`DataServiceKeyAttribute`来唯一地标识实体的一个实例。

```cs
[DataServiceKeyAttribute("ID")]
public class Order
{
           //Order Properties
}
```

![image](img/sq.jpg)

## **注意**

不能使用反射提供程序公开关系数据。你必须使用像 EF 这样的供应商。

为了允许更新，`StoreEntities`类还必须实现`IUpdatable`，它公开了插入和更新操作的必要方法。反射提供程序使用反射来推断数据模型。它可以派生实体容器、集合、类型和键。除了反射提供程序之外，您还可以使用数据服务运行时协定编写自己的自定义提供程序。

尽管将实体模型公开为提要很容易，但您不必总是走这条路来将服务公开为 OData 提要。如果你已经投资于围绕你的数据创建一个抽象(比如存储库风格的数据访问),并且你已经使用了像`ASP.NET MVC web API`这样的服务来公开控制器风格的 web 操作，那么你可以很容易地将它们转换成 OData feeds 来访问。在下一节中，您将了解到更多的相关步骤。

# 将 ASP.NET MVC WebAPI 服务公开为 OData 提要

如果您正在开发一个`ASP.NET MVC 4`web 应用，并利用 WebAPI 服务，您可以很容易地转换您的 WebAPI 控制器方法，以便使用 OData 命令进行查询。

![image](img/sq.jpg)

## **注**

如果你不熟悉 ASP.NET web API，可以在`www.asp.net/web-api`了解更多。

# 尝试一下:将 WEBAPI 服务公开为 ODATA 提要

遵循以下步骤:

1.  Create a C# ASP.NET MVC 4 Web Application Project in Visual Studio and name it `ApiAsDataFeeds`, as shown in [Figure 9-8](#Fig8).

    ![9781430243809_Fig09-08.jpg](img/9781430243809_Fig09-08.jpg)

    [图 9-8。](#_Fig8)创建 ASP.NET MVC 4 web 应用

2.  In the `New ASP.NET MVC 4 Project` dialog, select `Web API` as the template. [Figure 9-9](#Fig9) illustrates how to do this.

    ![9781430243809_Fig09-09.jpg](img/9781430243809_Fig09-09.jpg)

    [图 9-9。](#_Fig9)选择 Web API 模板

3.  Create the `Store` database EDM. You have done this several times by now, so the steps to do this need no further elaboration. [Figure 9-10](#Fig10) illustrates a quick action in the context menu to do this.

    ![9781430243809_Fig09-10.jpg](img/9781430243809_Fig09-10.jpg)

    [图 9-10。](#_Fig10)创建 EDM

4.  Right-click the `Controller` and click `Add Controller`. In the `Add Controller` dialog, specify the name as `ContactController`. Select the template `API controller with read/write actions, using Entity Framework` under the `Scaffolding Options`, as shown in [Figure 9-11](#Fig11). Select the `Contact` model and `StoreEntities` as the `Data Context`.

    ![9781430243809_Fig09-11.jpg](img/9781430243809_Fig09-11.jpg)

    [图 9-11。](#_Fig11)使用 EDM 创建控制器类

    ![image](img/sq.jpg)

    ### **注意**

    添加控制器时，确保构建解决方案以获取 EDMs。

5.  脚手架模板使用`StoreEntities`实体容器实例为 CRUD 操作生成必要的方法。修改`Get`方法返回类型为`IQueryable`，指定`QueryableAttribute`如下:

    ```cs
    private StoreEntities db = new StoreEntities();

    // GET api/Contact
    [Queryable]
    public IQueryable<Contact> GetContacts()
    {
        return db.Contacts;
    }
    ```

6.  构建解决方案。运行应用。在浏览器地址栏中，输入 URI `http://localhost:<generated port>/api/contact`。您将看到类似于上一节显示的结果(默认情况下，Internet Explorer 发送`application/json`，因此它会提示下载结果。这在 Chrome 中也能很好地工作，你可以在浏览器窗口中看到结果)。你现在可以像`http://localhost:<generated port>/api/contact?$orderby=state`一样运行 OData 查询。

`QueryableAttribute`允许以 OData 提要的形式访问控制器动作，并且支持所有命令。

![image](img/sq.jpg)

### **注**

`QueryableAttribute`同样适用于`IEnumerable`和`IQueryable`类型。

WebAPI 中的 OData 支持与 WCF 数据服务建立在相同的基础上。该示例仅演示了一个`GET`操作。此外，您可以为`POST`、`PUT`和`DELETE`操作创建实现。

既然有几种方法可以将数据作为提要公开，那么哪种方法是首选的呢？如果您需要对公开数据和为请求 OData 提要的其他客户机重用现有基础设施的方式进行一点抽象，那么 WebAPI 风格是首选的机制。您可以创建其他 HTTP 谓词映射的操作，以允许对数据的受限访问。

# 在客户端应用中消费数据服务

现在让我们讨论在不同的客户端应用中使用 OData 提要的方法。在第 5 章中，您了解了 LINQPad 客户端如何查询 WCF 数据服务并对结果执行 LINQ 操作。这在 WCF 数据服务客户端库的帮助下成为可能，它将 LINQ 查询转换成资源 URI 上的等价 OData 命令。我们很快将讨论 WCF 数据服务客户端库是如何工作的，但是首先让我们了解一下在基于 JavaScript 的富互联网应用中使用 OData 提要的步骤。

## 使用 jQuery Ajax 消费 OData 提要

今天，随着 HTML 5 的出现，您有能力构建丰富的数据驱动的 web 应用，这些应用响应迅速，并提供以前只能在基于桌面的应用中想象的那种体验。OData 提要可以使用 jQuery Ajax 异步使用，并绑定到 ASP.NET MVC 4 应用中 Razor 或 ASPX 视图中的 HTML 控件。下面的代码片段演示了如何使用之前在 ASP.NET MVC 4 视图中使用 jQuery 创建的`StoreService.svc` WCF 数据服务:

```markdown
```cs
function DisplayContacts() {
    var storeServiceUrl = "/StoreService.svc/Contacts?$orderby=State";

    $.ajax({
        type: "GET",
        url: storeServiceUrl,
        contentType: "application/json; charset=utf-8",
        dataType: "json",
        success: function (result) {
            loadContacts(result.d);
        }
    });
}
```

`storeServiceUrl`变量指定了 OData URL，您可以根据想要执行的操作将命令传递给这个 URI。在这种情况下，它将返回联系人列表。

![image](img/sq.jpg) **注意**注意，对于 WCF 数据服务查询，翻译成 JSON 的结果实际上存储在“`d`”属性下。

`loadContacts`方法异步接收响应，您可以使用它来解析结果，如下所示:

```cs
function loadContacts(results) {
    var contactsTable = '<table><thead><tr><th>Name</th><th>Email</th><th>State</th>
</thead><tbody>';

    for (var contact in results) {
        var row = '<tr>';

        row += '<td>' + results[contact].Name + '</td>';
        row += '<td>' + results[contact].Email + '</td>';
        row += '<td>' + results[contact].State + '</td>';
        row += '</tr>';

        contactsTable += row;
    }

    contactsTable += '</tbody></table>';

    $('#contactsTable).html(contactsTable);
}
```

这里的`#contactsTable`是 HTML DIV 控件，它充当显示结果的容器。注意，显示的结果是按`State`排序的。

![image](img/sq.jpg) **提示**如果您只需要将结果作为 JSON 处理，也可以使用 jQuery 中的`$.getJSON()`方法异步查询 OData 提要。使用 Ajax 方法，您可以指定想要的结果格式。

**使用 WCF 数据服务客户端库使用 OData 源**

WCF 数据服务运行时还提供了一个客户端库，它支持在。基于. NET 框架的应用。在上一节中，您了解了如果您的应用可以向提要发送 HTTP 请求并处理响应，那么使用 OData 提要是相当简单的。然而，客户端库提供了更好的编程体验，并且它们承担了将操作转换为适当的资源 URI 的大部分繁重工作。例如，使用客户端库，您可以对 OData 源运行 LINQ 查询，客户端库运行时会将您的查询翻译成适当的 OData URI。

**DataServiceContext 和 DataServiceQuery 类**

`DataServiceContext`和`DataServiceQuery`是 WCF 数据服务客户端库的核心类，允许您执行以下操作:

1.  使用提要引用创建一个实体容器。
2.  对实体执行查询。

要使用我们之前构建的类似于`StoreService.svc`的 WCF 数据服务，您需要右键单击您的客户端项目(ASP.NET MVC 4 应用)并单击*添加服务引用...*。该框架能够识别出你试图添加一个对 WCF 数据服务的引用，并且它将基于`DataServiceContext`类创建一个实体容器。[图 9-12](#Fig12) 说明了如何添加一个服务参考。

![9781430243809_Fig09-12.jpg](img/9781430243809_Fig09-12.jpg)

[图 9-12。](#_Fig12)添加 WCF 数据服务参考

以下代码演示了如何查询数据馈送并将结果传递给 MVC 4 视图:

```cs
public ActionResult Index()
    {
        var serviceUri = new Uri(" http://localhost:1103/StoreService.svc ");
        DataServices.StoreEntities dbContext = new DataServices.StoreEntities(serviceUri);
        var results = from order in dbContext.Orders
                      where order.Quantity > 5
                      select order;
        return View(results.ToList());
    }
```

前面的代码示例展示了在从 WCF 数据服务提要创建的实体容器上运行 LINQ 查询的能力。这是可能的，因为`System.Data.Services.Client`名称空间下的`DataServiceQuery`类继承了`IQueryable`。此外，您还可以使用`DataServiceQuery`类运行直接的 OData 命令，如下面的代码示例所示:

```cs
DataServices.StoreEntities dbContext = new DataServices.StoreEntities(serviceUri);
DataServiceQuery<Contact> contacts = dbContext.Contacts;
contacts.AddQueryOption("$orderby", "State");
```

有几种方法可以执行查询。一种是在`foreach`循环中遍历结果。第二种方法是使用`QueryOperationResponse`类。使用`QueryOperationResponse`的好处是可以获得关于查询结果的额外信息，比如`Error`、`StatusCode`和`TotalCount`。

```cs
DataServices.StoreEntities dbContext = new DataServices.StoreEntities(serviceUri);
DataServiceQuery<Contact> contacts = dbContext.Contacts;
QueryOperationResponse<Contact> response = contacts.Execute() as QueryOperationResponse<Contact>;
```

![image](img/sq.jpg) **注意**在 WCF 数据服务上执行查询时，客户端库只支持强类型表达式。

`QueryOperationResponse`类还允许您访问分页的结果，这将在下面讨论。

**页码**

在 WCF 数据服务中，您可以提供配置指令来限制使用`DataServiceConfiguration`类的`SetEntitySetPageSize`方法返回的记录数量。您可以在服务的`InitializeService`方法中设置它。一旦设置了页面大小，就可以使用客户端库来检索分页的结果。这是一种很好的技术，它可以提高性能，尤其是在处理大量记录时。`QueryOperationResponse`类有一个`GetContinuation`方法，您可以在一个`while`循环中使用该方法从数据提要中获取分页结果。

**插入、更新和删除**

除了读取之外，客户端库还支持对实体的插入、更新和删除。下面的代码显示了如何创建新的联系人。

```cs
DataServices.StoreEntities dbContext = new DataServices.StoreEntities(serviceUri);
Contact newContact = Contact.CreateContact(3, "Henry Doe", "MA");
dbContext.AddToContacts(newContact);
```

可以使用实体容器`dbContext`公开的`DeleteObject`和`UpdateObject`方法来执行删除和更新。

**急切加载实体**

默认情况下，WCF 数据服务不加载与被查询的实体相关的实体。然而，`$expand`命令可用于 OData，WCF 数据服务客户端库可以利用它。
```

```cs
DataServices.StoreEntities dbContext = new DataServices.StoreEntities(serviceUri);
DataServiceQuery<Order> result =
    dbContext.Orders.Expand("Contact");
```

![image](img/sq.jpg) **提示**你可以指定多个相关的实体，用逗号分隔它们。

## 摘要

在本章中，您了解了如何使用 REST 架构来构建数据服务，可以使用 OData 协议在万维网上访问和操作这些数据服务。您还了解了 WCF 数据服务运行时和客户端库如何使利用 OData 协议构建可伸缩的数据服务变得非常容易。

在下一章，我们将关注 ASP.NET 4.5 的一些核心功能，并考虑如何使用该框架构建数据驱动的网站。