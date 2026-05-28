# 七、把这一切放在一起

是时候开始为 RESTful 任务管理服务编写基于 Web API 的控制器了。到目前为止，你已经用了本书的大部分篇幅来奠定重要的基础。我坚信`真的`理解一个应用的不同部分是如何工作的，并且知道为什么你在这个过程中做出了某些架构决策。本质上，您应该能够为您为框架级组件、您使用的工具、您的应用的类结构以及您编写所有代码的方式所做的选择辩护。因此，花必要的时间来合理规划这些基本原则是很重要的。至少，您应该能够捍卫自己的 MVC 4 和 Web API REST 服务。

## 快速回顾一下

让我们回顾一下到目前为止我们所讲的要点。第 1 章介绍了 ASP.NET MVC 作为构建 RESTful 服务的伟大框架。本文还简要讨论了 Web API 给 MVC 4 带来的价值，这使得构建更加灵活和健壮的 REST 服务变得更加容易和快速。

第 2 章带你了解 REST 架构的基础——具体来说，它解释了如何构建使用 SOAP 的 RPC 风格的服务。它还涵盖了 REST 成熟度模型，帮助您从那些 RPC 服务映射到更能反映 REST 架构的东西。例如，它会带您了解几个重要的主题:

*   资源类型的重要性

*   对所有资源使用唯一的 URIs

*   利用 HTTP 动词和响应代码

*   利用超媒体作为应用的状态引擎(即，使用链接让 API 消费者导航资源域)

在[第 3 章](3.html)中，您使用了您开发的 REST 知识来建模任务管理服务的 API。本质上，您最终得到的可能是 web 服务设计会议的典型成果:公共 API 规范、支持服务的数据模型，以及框架级组件和工具的选择。重要的是要记住，API 规范及其 URL、HTTP 动词和资源类型的表，与以 SOAP 消息和方法为中心的 RPC 设计明显不同。域中(即数据库中)的每个资源都有一个唯一的 URL。此外，API 的消费者可以通过向这些 URL 提交 HTTP 请求(即，上传、发布和删除)来改变数据的状态。同样，这是一种与使用基于 SOAP 的 API 截然不同的方法，在基于 SOAP 的 API 中，所有操作都是将 XML 消息的请求发送到一个 URL。

在第四章中，你启动了 Visual Studio 2012，创建了你的应用解决方案和六个左右的项目。您配置了一堆项目引用，还使用 NuGet 安装并引用了您在第 3 章中选择的库。接下来，您通过在`web.config`文件中编写域模型、API 的资源类型、数据库和 log4net 配置部分的一些基本类和配置来完成这一章。底线:在第 4 章的最后，你还没有在服务中做任何工作，但是你已经建模了所有的类型和结构来保存和传递数据——在应用中以及与 API 的调用者之间。

第 5 章是关于将你决定使用的各种架构组件缝合在一起。你在[第四章](4.html)中所做的建模纯粹是关于数据的。然而，在《T4》第五章中，应用终于开始活跃起来。例如，您配置了 Ninject 依赖注入容器，管理了工作和事务的数据库单元，并且每当调用者向其中一个 REST URLs(即控制器方法)提交请求时，您都执行了 ASP.NET MVC 4 和 Web API 所采取的步骤。因此，虽然您还没有构建任何控制器，但此时可能已经很清楚所有这些部分在运行时是如何组合在一起的。当然，那时服务还不安全，你仍然无法知道谁在调用服务。从第 5 章的[中学到的一个关键是要记住`总是把你所有的依赖关系推送到类构造器`](5.html)`。`

安全 在[第 6 章](6.html)中被解决，强调保持简单。例如，您利用 HTTP 和 ASP.NET 成员资格提供程序来提供身份验证，还利用 ASP.NET 角色提供程序进行授权。您真正需要做的就是确保这些东西以消息处理器的方式插入到 Web API 请求管道中。一旦连接起来，服务就不会被未知的调用者访问，控制器方法能够被限制到具有特定权限的用户，并且您可以很容易地从代码中的任何地方获得关于当前调用者的信息。

在这一章中，你将把所有这些信息结合起来构建一些 Web API 控制器。这将是最终使您能够从浏览器、从 Fiddler 这样的 web 调试工具或者从任何其他可以发送 HTTP 请求的应用调用任务管理服务的最后一步。

所以让我们开始吧！

## 参考数据控制器

在本节中，您将创建完成 API 部分所需的控制器(来自[第 3 章](3.html))，这些控制器允许调用者获取(有时更新)任务的优先级、状态和类别。

记住`WebApiConfig`类包含默认路由:

```cs
config.Routes.MapHttpRoute(
    name: "DefaultApi",
    routeTemplate: "api/{controller}/{id}",
    defaults: new {id = RouteParameter.Optional});
```

这个路径将覆盖处理引用数据操作的 URL。

### 优先级控制器

让我们先看看`PrioritiesController` ，因为它可能是所有选项中最简单的一个:

```cs
[LoggingNHibernateSessions]
public class PrioritiesController : ApiController
{
    private readonly ISession _session;
    private readonly IPriorityMapper _priorityMapper;
    private readonly IHttpPriorityFetcher _priorityFetcher;

    public PrioritiesController(
        ISession session,
        IPriorityMapper priorityMapper,
        IHttpPriorityFetcher priorityFetcher)
    {
        _session = session;
        _priorityMapper = priorityMapper;
        _priorityFetcher = priorityFetcher;
    }

    public IEnumerable<Priority>Get()
    {
        return _session
            .QueryOver<Data.Model.Priority>()
            .List()
            .Select(_priorityMapper.CreatePriority);
    }

    public Priority Get(long id)
    {
        var priority = _priorityFetcher.GetPriority(id);
        return _priorityMapper.CreatePriority(priority);
    }
}
```

在`PrioritiesController`中首先要注意的是三个依赖关系 : `ISession`、`IPriorityMapper`和`IHttpPriorityFetcher`。您已经从 NHibernate 了解了`ISession`——它将用于从数据库中获取所有优先级。另外两个依赖项是新的。

创建`IPriorityMapper` 是为了在`Priority`域模型类型(即 NHibernate 从数据库获取数据时使用的类)和用于将数据发送回调用者的`Priority`资源类型之间进行映射。本书中的例子将这一功能转移到一个单独的类中，以便在`PrioritiesController`中维护 SRP，并允许该功能在其他地方重用(很快就会实现)。下面是`IPriorityMapper`界面的代码:

```cs
public interface IPriorityMapper
{
    Priority CreatePriority(Data.Model.Priority priority);
}
```

相当简单！下面是实现它的代码:

```cs
public class PriorityMapper : IPriorityMapper
{
public Priority CreatePriority(Data.Model.Priority priority)
    {
            return new Priority
                        {
PriorityId = priority.PriorityId,
                       Ordinal = priority.Ordinal,
                       Name = priority.Name,
                       Links = new List<Link>
                                {
                                    new Link
                                        {
```

```cs
Title = "self",
                                            Rel = "self",
                                            Href = "/api/priorities/" + priority.PriorityId
                                        }
                                }
                        };
    }
}
```

这个类也相当简单。同样，它唯一的作用是从模型类型映射到 API 资源类型。

现在我们来看看`IHttpPriorityFetcher`界面:

```cs
public interface IHttpPriorityFetcher
{
    Priority GetPriority(long priorityId);
}
```

这是相应的实现:

```cs
public class HttpPriorityFetcher : IHttpPriorityFetcher
{
    private readonly ISession _session;

    public HttpPriorityFetcher(ISession session)
    {
        _session = session;
    }

    public Priority GetPriority(long priorityId)
    {
```

```cs
var priority = _session.Get<Priority>(priorityId);
        if (priority == null)
        {
            throw new HttpResponseException(
                new HttpResponseMessage
            {
StatusCode = HttpStatusCode.NotFound,
                    ReasonPhrase = string.Format("Priority {0} not found", priorityId)
            });
        }
        return priority;
    }
}
```

您使用这个类从数据库中获取给定的优先级(通过`priorityId`)；然后，如果没有找到，这个类抛出一个特定于 HTTP 的异常。当处理 RESTful 服务时，您希望对不存在的资源的 web 请求返回 404"not found"错误。记住，对 API 使用 REST 意味着您对待未知资源(例如，`Task`或`Priority`)就像对待网站上的未知网页一样:带有 404 错误。

还要注意，这个实现包含了一个更具描述性的`ReasonPhrase`属性的 not found 消息。通常，当返回 404 错误时，原因短语只是"未找到"；然而，对于任务管理服务，您希望提供更多的细节，特别是因为像`/api/tasks/123/categories/456`这样的 URL 在技术上可以为未知的任务或未知的类别返回 404。

在`PrioritiesController`上，这两个方法被简单地命名为`Get`。您可能还记得第 1 章中向您介绍了 Web API，您正在利用基于约定的机制来调用控制器动作。基本上，如果调用者执行 HTTP GET，那么就会调用`Get`方法。由于控制器有两个`Get()`方法，如果调用者使用的 URL 包含`id`段，MVC 将调用带有`id`参数的方法——根据在`WebApiConfig.cs`文件中配置的路由。换句话说，当 URL 为`/api/tasks/123/categories,`时，调用 `Get()`方法。但是当 URL 为`/api/tasks/123/categories/456`时，调用`Get(long id)`方法。POST、PUT 和 DELETE 也是如此。

`StatusesController`、`CategoriesController`和`UsersController`与`PrioritiesController`几乎相同。

## 分类控制器

最大的不同是`CategoriesController`支持 API 的设计，允许调用者修改类别列表。下面是`Post()`方法的样子:

```cs
[Authorize(Roles = "Administrators")]
public HttpResponseMessage Post(HttpRequestMessage request, Category category)
{
    var modelCategory = new Data.Model.Category
                        {
Description = category.Description,
                            Name = category.Name
                        };

    _session.Save(modelCategory);

var newCategory = _categoryMapper.CreateCategory(modelCategory);

var href = newCategory.Links.First(x = > x.Rel == "self").Href;

var response = request.CreateResponse(HttpStatusCode.Created, newCategory);
```

```cs
response.Headers.Add("Location", href);

    return response;
}
```

注意，这个方法是用`Authorize`属性修饰的。根据您在第 3 章中所做的 API 设计，您希望将对类别的修改仅限于那些属于管理员角色的调用者。

在`Post()`方法中，您要做的第一件事是创建一个新的`Category`模型对象，并将其属性设置为传入类别的属性值。接下来，使用注入的`ISession`对象保存新的类别。当使用 NHibernate 时，保存对象的行为将自动从数据库中生成的值设置其标识值(例如，`CategoryId`)。

一旦新类别被保存到数据库中，您就可以使用注入的`ICategoryMapper` 对象来创建适当资源类型的实例，然后获取新类别的自引用 URL。

最后，使用传入的`HttpRequestMessage` 对象生成新类别对象的响应——将返回的 HTTP 状态代码设置为 201:"Created"接下来，将 Location 头值设置为新类别的 URL，并将响应返回给调用者。你可能还记得《T2》第三章，HTTP 协议的一部分是返回任何创建的资源的确切 URL 以及 201 响应代码。

对于类别，您还希望方便从调用者那里进行删除，这也仅限于管理员。下面是删除操作的代码:

```cs
[Authorize(Roles = "Administrators")]
public HttpResponseMessage Delete(long id)
{
```

```cs
var category = _session.Get <Data.Model.Category> (id);
     if (category!= null)
     {
        _session.Delete(category);
     }

```

```cs
return new HttpResponseMessage(HttpStatusCode.OK);
}
```

# 根据 HTTP 规则，如果被删除的资源不存在，您不希望生成错误。相反，你只需给打电话的人回 200 个“好的”。当然，如果它仍然存在，那么你需要删除它，然后返回 200。

您可以检查本书附带的任务管理服务代码，以查看所有的控制器代码。

## 探索控制器

此时，如果您的解决方案能够编译并运行（如果不能，请参考本书附带的示例代码），您应该能够打开浏览器并在 REST API 中导航。确保您已经构建并发布了数据库项目，该项目包括类别、优先级和状态的一些测试数据。该示例项目还将`MVC4ServicesBook.Web.Api`项目的 web 属性设置为使用 IIS Express 和以下 URL：`http://localhost:11000/`。如果您以不同的方式配置了您的解决方案，请确保适当地调整 URL。

要查看任务管理服务的默认类别列表，请使用浏览器导航至`http://localhost:11000/api/categories`。当提示输入用户名和密码时，使用`jbob`作为用户名，使用`jbob12345`作为密码（假设您使用了随附示例代码中包含的数据库项目）。这将显示一个 XML 文档，表示用脚本`ReferenceData.sql`在数据库项目中插入的三个默认类别。尝试导航到状态和优先级列表。

接下来，尝试导航到特定类别。您应该能够从其中一个`Links`中获取`Href`值，并将其粘贴到浏览器的地址栏中。例如，如果用`http://localhost:11000/api/categories`返回的第二个类别有一个`2`的`categoryId`，那么你应该能够导航到`http://localhost:11000/api/categories/2`来查看那个特定的类别。记住，REST 的宗旨是为每个资源提供唯一的地址。

## 使用提琴手

如果您的工作站上还没有安装 Fiddler，请从`www.fiddler2.com/fiddler2/`下载并安装它。安装完成后，从 Windows 开始菜单启动它。一旦启动，它将开始捕捉所有的浏览器流量。您希望使用该工具向任务管理服务发出 web 请求，类似于浏览器正在做的事情。不同之处在于，您可以创建和检查请求和响应消息的原始头和正文内容。

打开 Fiddler 后，回到浏览器，再次导航到类别 URL。然后，回到 Fiddler，双击左侧面板中的 200 响应条目。[图 7-1](#Fig1) 显示了你应该看到并双击的内容。

![9781430249771_Fig07-01.jpg](img/9781430249771_Fig07-01.jpg)

[图 7-1](#_Fig1) 。类别响应条目

在右边的面板中，您应该在顶部看到请求数据，在底部看到服务的响应。单击原始按钮查看请求和响应。原始请求数据应类似于图 7-2 中的[。](#Fig2)

![9781430249771_Fig07-02.jpg](img/9781430249771_Fig07-02.jpg)

[图 7-2](#_Fig2) 。类别原始 HTTP 请求

您应该注意请求中的两件事：顶部的 URL 表示 GET 请求 URI，授权头值为“Basic amJvYjpqYm9iMTIzNDU=”这是浏览器提示您输入用户名和密码时输入的 base64 编码的凭据字符串。

现在看看 HTTP 响应的原始数据（右下方的面板）。请注意，它在标头中包含一个 HTTP 状态代码“200 OK”。此外，主体包含表示数据库中当前所有类别的 XML。您还可以单击请求和响应面板中的其他按钮来查看呈现为 XML 的数据，或者只查看标题视图。[图 7-3](#Fig3) 显示了刚刚描述的响应面板。

![9781430249771_Fig07-03.jpg](img/9781430249771_Fig07-03.jpg)

[图 7-3](#_Fig3) 。分类原始回应

要查看 Web API 的功能之一，请单击右上角请求面板中的 Composer 选项卡。确保在下拉列表中选择了 GET，然后在地址栏（`http://localhost:11000/api/categories`）中输入类别列表的 URL。接下来，在“请求标题”框中输入以下内容：

```cs
Authorization: Basic amJvYjpqYm9iMTIzNDU=
Content-Length: 41
Host: localhost:11000
```

此时，作曲选项卡应该与图 7-4 中的[相似。](#Fig4)

![9781430249771_Fig07-04.jpg](img/9781430249771_Fig07-04.jpg)

[图 7-4](#_Fig4) 。类别查询的“编写器”选项卡

继续并点击执行按钮。如果一切顺利，您应该会在左侧面板中看到一个新条目。双击新条目。在右边，您可以检查手动编写的 HTTP 请求的请求和响应内容。响应面板看起来应该与图 7-3 中的[非常相似。](#Fig3)

## Web API 中的内容协商

要查看 Web API 的内容协商，请再次单击 Composer 选项卡，将以下内容添加到 Request Headers 框中，然后单击 Execute：

```cs
Content-Type: text/xml
```

双击左侧面板中的新条目，然后注意响应数据现在是如何格式化为 XML 的。

让我们将 Accept 标题改为（然后单击 Execute）：

```cs
Content-Type: application/json
```

请注意，响应数据并不是 JSON 格式的文本。使用 Web API，您可以获得自动内容协商！换句话说，调用者可以指定在调用您的服务时是希望与 XML 通信还是与 JSON 通信。您所要做的就是使用 Web API——其他什么都不需要！

## 添加新资源

现在让我们试着添加一个新的类别，这将是一篇文章到你一直在使用的类别 URL。您需要在请求体中包含新类别的 JSON（或 XML）。首先，确保选择了“编写器”选项卡。接下来，确保在下拉列表中选择了 POST（而不是 GET）。现在，在请求标题框中输入以下内容：

```cs
Authorization: Basic amJvYjpqYm9iMTIzNDU=
Content-Length: 41
Host: localhost:11000
Content-Type: application/json
```

在标记为“请求正文”的框中，输入以下 JSON 文本：

```cs
{"Name":"Project Dirt","Description":"Tasks that belong to project Dirt"}
```

现在单击 Execute 按钮，将新类别添加到数据库中。这一次，当双击左侧面板中的新条目时，您应该会看到类似于[图 7-5](#Fig5) （当 Raw 选项卡被选中时）的不同类型的响应。

![9781430249771_Fig07-05.jpg](img/9781430249771_Fig07-05.jpg)

[图 7-5](#_Fig5) 。添加新类别时的原始响应

首先要注意的是，响应代码是“201 Created”回想一下，在本章的前面，您有意地从`CategoriesController`类的`Post()`方法中返回了这个特定的 HTTP 响应代码。您还在响应中添加了一个位置头——来表示新类别的 URL。如果仔细观察原始响应，应该会看到一个 Location 头值，以及新类别的相应 URL。

## Web API 中的 OData 支持

您想探索的 Web API 的另一个特性是它对 OData 的支持。这实际上为调用者提供了在调用服务时将类似查询的参数指定为 URL 的一部分的选项。假设你已经安装了`Microsoft.AspNet.WebApi.OData` NuGet 包（就像你在[第 4 章](4.html)中所做的那样），你需要做的就是从一个用`Queryable`属性修饰的控制器方法中返回一个`IQueryable <T` >对象。就这样！

下面是`Get()`方法在`UsersController`上的样子：

```cs
[Queryable]
public IQueryable<Data.Model.User>Get()
{
    return _session.Query<Data.Model.User>();
}
```

通过将用户数据公开为`IQueryable`，调用者可以为 URL 指定类似下面的查询（在您的浏览器或 Fiddler 中尝试一下）：

```cs
/api/users?$filter = Lastname eq 'bob2'
```

OData 协议支持各种好的查询选项，包括：

*   `$orderby`

*   `$top`

*   `$skip`

*   `$filter`

*   逻辑运算符

*   分组

*   字符串函数

在撰写本文时，NHibernate 并不支持 OData 规范中的所有选项。但是如果你想了解更多关于 OData 的内容，可以随意浏览官方网站`www.odata.org`。

# 使用 Web API 的可查询特性的缺点是，您必须通过网络公开您的域模型类型。到目前为止，在将数据返回给调用者之前，您已经将域模型类型映射到资源类型。但是如果你想支持一个 OData 查询接口，就不能这么做。这是因为控制器方法的返回类型必须是 `IQueryable<T>`，任何将对象映射到不同类型的尝试都将强制返回的对象是类型 `IEnumerable<T>`。

## 任务控制器

在本章的这一节中，您将看到服务中与任务相关的控制器。

### 子控制器的分离

子控制器稍微复杂一些，因为它们必须提供你在第 3 章设计服务 API 时指定的资源寻址能力。每项任务都有与之相关的其他资源；也就是说，它将有一个优先级、一个状态、一个零个或多个类别的列表以及一个零个或多个用户的列表。挂在任务上的每一个资源和每一个资源列表都必须可以通过唯一的 URL 访问。

挑战在于支持获取和更新与任务相关的数据，因为 `TasksController` 类本质上只能定义一个 `Get()` 方法、一个 `Post()` 方法等等。此外，由于 URL 被指定为如图 7-6[(摘自](#Fig6)[第 3 章](3.html))所示，您需要弄清楚如何配置 Web API 路由，以便资源类型名称包含在任务 URL 中。

![9781430249771_Fig07-06.jpg](img/9781430249771_Fig07-06.jpg)

[图 7-6](#_Fig6) 。与任务相关的请求列表

例如，URL `/api/tasks/123` 将路由到 `TasksController.Get(long id)` 方法。但是 URL `/api/tasks/123/status` 将路由到什么控制器方法呢？请记住，MVC/Web API 调用的方法是基于 HTTP 请求自动计算出来的(即，路由不包括 GET、POST、PUT 或 DELETE)。

### 任务优先级和状态控制器

本书项目中使用的方法通过为与任务相关的每个资源创建一个单独的控制器来解决这一挑战。这允许您在与给定任务相关的每个子资源上实现所有四个 HTTP 动词(如果需要的话)。为了从 URL 正确地工作，您需要为每个控制器添加特定的路由。

让我们先来看看路线(包含在 `WebApiConfig` 类中):

```cs
config.Routes.MapHttpRoute(
    name: "TaskStatusApiRoute",
    routeTemplate: "api/tasks/{taskId}/status/{statusId}",
    defaults: new {controller = "TaskStatus", statusId = RouteParameter.Optional});

config.Routes.MapHttpRoute(
    name: "TaskPriorityApiRoute",
routeTemplate: "api/tasks/{taskId}/priority/{priorityId}",
    defaults: new {controller = "TaskPriority", priorityId = RouteParameter.Optional});

config.Routes.MapHttpRoute(
    name: "TaskUsersApiRoute",
    routeTemplate: "api/tasks/{taskId}/users/{userId}",
    defaults: new {controller = "TaskUsers", userId = RouteParameter.Optional});

config.Routes.MapHttpRoute(
    name: "TaskCategoriesApiRoute",
routeTemplate: "api/tasks/{taskId}/categories/{categoryId}",
    defaults: new {controller = "TaskCategories", categoryId = RouteParameter.Optional});
```

与您之前看到的默认路由不同，这四个新路由在其 URL 模板中包含以下段(由 `routeTemplate` 属性指定):

*   到 `/api/tasks` 的硬编码路径

*   一个 `taskID` 参数

*   到适当子资源(例如，类别)的硬编码路径

*   特定资源的可选标识符

还要注意，每个路由都被映射到一个特定的控制器，因此允许代码响应该特定子资源的所有四个 HTTP 动词。看看这些控制器中的一个例子会有所帮助。下面是 `TaskStatusController` 的样子:

```cs
[LoggingNHibernateSessions]
public class TaskStatusController : ApiController
{
    private readonly ISession _session;
    private readonly IStatusMapper _statusMapper;
    private readonly IHttpStatusFetcher _statusFetcher;
    private readonly IHttpTaskFetcher _taskFetcher;

    public TaskStatusController(
        IHttpTaskFetcher taskFetcher,
        ISession session,
        IStatusMapper statusMapper,
        IHttpStatusFetcher statusFetcher)
    {
        _taskFetcher = taskFetcher;
        _session = session;
        _statusMapper = statusMapper;
        _statusFetcher = statusFetcher;
    }

    public Status Get(long taskId)
    {
        var task = _taskFetcher.GetTask(taskId);
        return _statusMapper.CreateStatus(task.Status);
    }

    public void Put(long taskId, long statusId)
    {
        var task = _taskFetcher.GetTask(taskId);

        var status = _statusFetcher.GetStatus(statusId);

        task.Status = status;

        _session.Save(task);
    }
}
```

两个控制器方法都接受一个 `taskId` 参数——在属于这个控制器的路线上指定。同样，根据 API 设计，您将调用方限制为只有两个动作:获取任务状态(即 `Get()` 方法)和更新任务状态(即 `Put()` 方法)。任务的优先级也是如此，所以 `TaskPriorityController` 看起来几乎和 `TaskStatusController` 一样。

### 任务类别和用户控制器

管理任务类别和用户的控制器有点复杂，因为您现在处理的是资源列表。如[图 7-5](#Fig5) 所示，您必须能够针对任务类别执行以下操作:

*   获取与任务相关的所有类别。

*   替换任务的整个类别列表。

*   删除任务的所有类别。

*   向任务添加类别。

*   从任务中删除类别。

这意味着在 `TaskCategoriesController` 类上应该有五种不同的方法。让我们看看其中的几个，从添加单个类别的 PUT 方法开始:

```cs
public void Put(long taskId, long categoryId)
{
    var task = _taskFetcher.GetTask(taskId);

var category = task.Categories.FirstOrDefault(x = > x.CategoryId == categoryId);
    if(category!= null)
    {
        return;
    }

    category = _categoryFetcher.GetCategory(categoryId);

    task.Categories.Add(category);

    _session.Save(task);
}
```

在这个方法中，首先获取给定的任务。因为您使用的是 `IHttpTaskFetcher` 的实例，如果该特定任务不存在，将抛出 404 异常并返回给调用者。一旦有了任务，就可以检查给定的类别是否已经属于该任务；如果是的话，你只要把它退回去。如果没有，您需要从数据库中获取类别。同样，如果该类别不存在，`IHttpCategoryFetcher` 将抛出 404 异常。您可能还记得[第 2 章](2.html)对 REST 的讨论，您需要利用标准的 HTTP 响应代码来获得 RESTful 服务。这意味着您为不存在的资源返回“404 未找到”状态代码。这是 REST 服务与 RPC 风格的 SOAP 服务的许多不同之处之一(例如，如果调用者请求一个不存在的类别，用于查找类别的 SOAP 服务将永远不会返回 404)。

在获取请求的任务和类别之后，您将两者关联起来，然后保存任务对象。

### 删除方法

现在我们来看两个删除方法。请注意，第一个没有使用 `categoryId`，因此它将删除任务中的所有类别:

```cs
public void Delete(long taskId)
{
    var task = _taskFetcher.GetTask(taskId);

    task.Categories
        .ToList()
        .ForEach(x => task.Categories.Remove(x));

    _session.Save(task);
}

public void Delete(long taskId, long categoryId)
{
    var task = _taskFetcher.GetTask(taskId);
    var category = task.Categories.FirstOrDefault(x => x.CategoryId == categoryId);
    if (category == null)
    {
        return;
    }

    task.Categories.Remove(category);

    _session.Save(task);
}
```

`TaskUsersController` 类与 `TaskCategoriesController` 类相似，都需要实现同样的五个 HTTP 动词。

## 任务控制器

最后你已经准备好去看 `TasksController` 本身了。正如前面提到的，这个控制器只处理获取和更新整个任务。其他控制器将处理获取和更新单个任务上存在的特定状态、优先级、用户和类别数据。

让我们看看 `TasksController` 的构造函数，因为它显示了正在使用的各种映射器:

```cs
public TasksController(
    IHttpTaskFetcher taskFetcher,
    IUserSession userSession,
    ISession session,
    ICategoryMapper categoryMapper,
    IStatusMapper statusMapper,
    IPriorityMapper priorityMapper,
    IUserMapper userMapper)
{
    _taskFetcher = taskFetcher;
    _userSession = userSession;
    _session = session;
    _categoryMapper = categoryMapper;
    _statusMapper = statusMapper;
    _priorityMapper = priorityMapper;
    _userMapper = userMapper;
}
```

映射器(例如 `ICategoryMapper`、`IStatusMapper`、`IPriorityMapper` 和 `IUserMapper`)用于封装将数据模型对象转换为服务资源对象所需的映射逻辑。例如，`Task.Priority` 属性将包含一个 `MVC4ServicesBook.Data.Model.Priority` 的实例。但是，您需要向调用者返回一个 `MVC4ServicesBook.Web.Api.Models.Priority` 的实例。由于这个逻辑被用在很多地方(理想情况下是单独进行单元测试)，它是注入依赖的一个很好的候选。

下面是存在于 `TasksController` 上的两个 `Get()` 方法:

```cs
public Task Get(long id)
{
    var modelTask = _taskFetcher.GetTask(id);
    var task = CreateTaskFromModel(modelTask);

    return task;
}

public IEnumerable<Task> Get()
{
    var tasks = _session
        .Query<Data.Model.Task>()
        .Where(
            x =>
            x.CreatedBy.UserId == _userSession.UserId || x.Users.Any(user => user.UserId == _userSession.UserId))
        .Select(CreateTaskFromModel)
        .ToList();

    return tasks;
}

private Task CreateTaskFromModel(Data.Model.Task modelTask)
{
    var task = new Task
                   {
                       TaskId = modelTask.TaskId,
                       Subject = modelTask.Subject,
                       StartDate = modelTask.StartDate,
                       DateCompleted = modelTask.DateCompleted,
                       DueDate = modelTask.DueDate,
                       CreatedDate = modelTask.CreatedDate,
                       Status = _statusMapper.CreateStatus(modelTask.Status),
                       Priority = _priorityMapper.CreatePriority(modelTask.Priority),
                       Categories = modelTask
                           .Categories
                           .Select(_categoryMapper.CreateCategory)
                           .ToList(),
                       Assignees = modelTask
                           .Users
                           .Select(_userMapper.CreateUser)
                           .ToList()
                   };

    return task;
}
```

## 示例客户端代码

在本节中，您将看到几个调用新的任务管理服务的示例。这段代码作为 NUnit 测试在一个名为 `MVC4ServicesBook.SmokeTests` 的独立项目中实现。每个测试方法都简单地使用 `System.Net.WebClient` 类对服务进行原始 HTTP 调用。

在查看每个测试之前，您需要检查创建 `WebClient` 实例的私有方法:

```cs
private WebClient CreateWebClient()
{
    var webClient = new WebClient();

    const string creds = "jbob" + ":" + "jbob12345";
    var bcreds = Encoding.ASCII.GetBytes(creds);
    var base64Creds = Convert.ToBase64String(bcreds);
    webClient.Headers.Add("Authorization", "Basic " + base64Creds);
    return webClient;
}
```

# 使用 WebClient 消费 REST API

在这种方法中，首先为一个虚构的用户(已经通过 SQL 脚本添加到系统中)设置基本身份验证凭据。请注意，授权头使用 `base64` 编码的用户名和密码，用冒号分隔。

让我们首先看一个获取系统中所有类别集合的 `GET` 请求:

```cs
public const string ApiUrlRoot = "
http://localhost:11000/api
";

[Test]
public void GetAllCategories()
{
    var client = CreateWebClient();
    var response = client.DownloadString(ApiUrlRoot + "/categories");

    Console.Write(response);
}
```

获得客户机后，您需要做的就是用适当的 URL 发出一个 web 请求。默认情况下，`WebClient` 的 `DownloadString()` 方法将执行一个 `GET` HTTP 请求。在这个测试代码中，您所做的就是将响应数据写入控制台。通过将 URL 改为使用 `/users` 而不是 `/categories`，可以使用类似的代码来获取系统中的所有用户。

第二个测试方法将使用 HTTP `POST` 向系统添加一个新的类别:

```cs
[Test]
public void AddNewCategory()
{
    var client = CreateWebClient();

    const string url = ApiUrlRoot + "/categories";
    const string method = "POST";
    const string newCategory =
            "{\"Name\":\"Project Red\",\"Description\":\"Tasks that belong to project Red\"}";

    client.Headers.Add("Content-Type", "application/json");
    var response = client.UploadString(url, method, newCategory);

    Console.Write(response);
}
```

在这个例子中，一些代码看起来有所不同。首先，你使用了 `WebClient` 的 `UploadString()` 方法，而不是 `DownloadString()`。这不仅允许您上传 JSON 文本，还允许您设置客户端的 HTTP 方法。其次，您需要为 `Content-Type` 添加一个 HTTP 头，它告诉服务上传的数据被格式化为 JSON 。如果不这样做，`CategoriesController` 的 `Post()` 方法将接收一个空的 `Category` 对象——因为 MVC 不知道将数据解析为 JSON。

最后，在调用 `UploadString()` 时，需要设置想要的 HTTP 动作进行 `POST`。实际上，`UploadString()` 方法的默认动作是 `POST`。但是，将它包含在调用中是一个好主意，这样可以避免简单的错误，并有助于使代码更加清晰易读。

从这两个示例调用中，您应该能够为任务管理服务中所有其他可用的调用编写客户端代码。您只需要调整包含的 JSON、URL 和 HTTP 方法。

# 自动错误记录

本章的最后一节将简要介绍从控制器动作过滤器执行的错误日志记录，您在第 5 章中了解到了控制器动作过滤器—当您查看管理工作和事务的数据库单元时。同一个动作过滤器/属性是放置错误日志的最佳位置，因为过滤器的 `OnActionExecuted()` 方法将始终执行，即使控制器动作生成异常。

在处理由控制器动作生成的异常时，您有两个主要目标:

*   将错误记录到 `log4net`。

*   向调用者返回一个状态代码 500，包括错误消息本身的一部分。

第二个目标有些争议，因为有人可能会说你不想向用户公开内部错误消息。但是，如果向将记录错误的调用者或用户返回一个准确的错误消息，那么故障诊断和修复错误会容易得多。此外，一些消息需要返回给调用者。例如，验证错误当然应该对 API 的消费者可见。一个公平的方法可能是让这个选项可配置，只返回某些类型错误的完整错误消息，或者只在某些环境中返回。

您可以通过在 `LoggingNHibernateSessionAttribute` 动作过滤器中使用以下代码来满足这两个目标:

```cs
private void LogException(HttpActionExecutedContext filterContext)
{
    var exception = filterContext.Exception;
    if (exception == null) return;

    var container = GetContainer();
    var logger = container.Get <ILog> ();

    logger.Error("Exception occured:", exception);

    var reasonPhrase = GetExceptionMessage(exception);
    if (reasonPhrase.Length>  MaxStatusDescriptionLength)
    {
        reasonPhrase = reasonPhrase.Substring(0, MaxStatusDescriptionLength);
    }

    reasonPhrase = reasonPhrase.Replace(Environment.NewLine, " ");

    filterContext.Response = new HttpResponseMessage
                                {
StatusCode = HttpStatusCode.InternalServerError,
                                    ReasonPhrase = reasonPhrase
                                };
}

private string GetExceptionMessage(Exception ex)
{
    var message = ex.Message;
    var innerException = ex.InnerException;
    while (innerException != null)
    {
        message += " -- >" + innerException.Message;
        innerException = innerException.InnerException;
    }

    return message;
}
```

首先，检查是否有异常；如果没有，就没必要继续了。接下来，假设您有一个要处理的异常，您可以从容器中获取日志并将该异常记录为一个错误。

下一步是将异常堆栈转换成字符串——遍历 `InnerException` 树,直到到达底部。这在 `GetExceptionMessage()` 方法中实现。接下来，获取该字符串并确保它不要太长(任何超过 512 个字符的字符串都会导致无法处理的异常)。此外，从字符串中删除任何行尾字符(因为这也将导致无法处理的异常)。

最后一步是设置对新的 `HttpResponseMessage` 对象的响应，将返回代码设置为“500 内部服务器错误”您还将响应的 `ReasonPhrase` 设置为已清理的异常消息。一旦 MVC 完成了动作过滤器/属性的执行，它将把那个特定的 `HttpResponseMessage` 对象返回给调用者。

所有这些都是从动作过滤器的 `OnActionExecuted()` 方法中调用的:

```cs
public override void OnActionExecuted(HttpActionExecutedContext actionExecutedContext)
{
    EndTransaction(actionExecutedContext);
    CloseSession();
    LogException(actionExecutedContext);
    LogAction(actionExecutedContext.ActionContext.ActionDescriptor, "EXITING  ");
}
```

# 摘要

在这一章中，您最终构建了允许您使用任务管理服务的代码。尽管您没有具体地遍历所需的每一行代码，但您确实触及了所有的亮点——您可以从 Apress 或从位于 `https://github.com/jamiekurtz/Mvc4ServicesBook` 的相应 GitHub 库下载功能完整的源代码。

任务管理服务现在已经完成。此外，它遵循 REST 架构的原则，充分利用 HTTP 协议中的关键功能。在这一点上，应该非常清楚 RESTful 服务确实与 SOAP 风格的服务有很大的不同，ASP.NET MVC 4 和 Web API 提供了一个构建这种服务的优秀平台。