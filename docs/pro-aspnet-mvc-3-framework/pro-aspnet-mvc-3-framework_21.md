# URL、路由和区域

在引入 MVC 之前，ASP.NET 假设请求的 URL 与服务器硬盘上的文件之间存在直接关系。服务器的工作是接收来自浏览器的请求，并交付相应文件的输出，如下所示：

| 请求 URL | 对应文件 |
|-------------|-------------------|
| `http://mysite.com/default.aspx` | `e:\webroot\default.aspx` |
| `http://mysite.com/admin/login.aspx` | `e:\webroot\admin\login.aspx` |
| `http://mysite.com/articles/AnnualReview` | 文件未找到！发送错误 404。 |

这种方法对于 Web Forms 来说效果很好，因为每个 ASPX 页面既是一个文件，也是对请求的独立响应。但对于 MVC 应用程序来说，这没有意义，因为请求由控制器类中的操作方法处理，并且与磁盘上的文件没有一一对应的关系。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


为了处理 MVC URL，ASP.NET 平台使用了路由系统。在本章中，我们将向你展示如何设置和使用路由系统，为你的项目创建强大且灵活的 URL 处理。

正如你将看到的，路由系统允许你创建任何你想要的 URL 模式，并以清晰简洁的方式表达它们。

### 路由系统简介

路由系统有两个功能：

- 检查**传入 URL**（`1100.210`）并确定请求的目标控制器和操作。正如你所料，这是我们在收到客户端请求时希望路由系统执行的操作。
- 生成**传出 URL**。这些 URL 出现在从视图渲染的 HTML 中，以便用户在点击链接时调用特定操作（此时，它又变成了一个传入 URL）。

在本章的第一部分，我们将重点介绍如何定义路由并使用它们处理传入 URL，以便用户能够访问你的控制器和操作。然后，我们将向你展示如何使用这些相同的路由来生成你需要在 HTML 中包含的传出 URL。

### 路由系统程序集

尽管 ASP.NET MVC 框架需要路由系统，但它也旨在与其他 ASP.NET 技术（包括 Web Forms）一起使用。因此，路由系统类位于`System.Web`程序集中，而不是`System.Web.Mvc`中。

当你创建一个新的 MVC 应用程序时，你会看到 Visual Studio 已经添加了对`System.Web.Routing`程序集的引用。这是为了支持 .NET 3.5 而遗留的，对你的项目没有影响。如果你愿意，可以删除此引用。

我们专注于在 MVC 框架中使用路由，但大部分信息也适用于在 ASP.NET 平台的其他部分使用路由。Adam 在他的书 *Applied ASP.NET 4 in Context* 中包含了大量关于在基础 ASP.NET 平台和 Web Forms 中使用路由的信息。

### 创建路由项目

为了演示路由系统，我们需要一个可以添加路由的项目。我们使用 Internet 应用程序模板创建了一个新的 MVC 应用程序，并将项目命名为`UrlsAndRoutes`。

我们选择这个模板是因为它提供了一些现成的控制器和操作。

路由在`Global.asax`中定义。如果你在 Visual Studio 中打开此文件，你会看到路由占据了该文件（虽然很短）的很大一部分。清单 11-1 显示了我们项目中的`Global.asax`，我们对其进行了少量编辑以使其更具可读性。

> **注意**：严格来说，路由是在`Global.asax.cs`中定义的，它是`Global.asax`的代码隐藏文件。
> 当你在解决方案资源管理器中双击`Global.asax`时，Visual Studio 实际上会打开`Global.asax.cs`。因此，我们将这两个文件统称为`Global.asax`。

*清单 11-1. 默认的 Global.asax.cs 文件*

```csharp
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();
            RegisterGlobalFilters(GlobalFilters.Filters);
            RegisterRoutes(RouteTable.Routes);
        }

        public static void RegisterRoutes(RouteCollection routes) {
            // routes are defined here...
        }

        public static void RegisterGlobalFilters(GlobalFilterCollection filters) {
            filters.Add(new HandleErrorAttribute());
        }
    }
}
```

当应用程序首次启动时，底层 ASP.NET 平台会调用`Application_Start`方法，这会导致调用`RegisterRoutes`方法。该方法的参数是静态属性`RouteTable.Routes`的值，它是`RouteCollection`类的一个实例。

我们从`RegisterRoutes`方法中删除了默认添加的路由，因为我们想向你展示创建路由的各种技术以及可用的不同类型路由。但在我们这样做之前，我们需要退一步，看看路由系统的核心：URL 模式。

### URL 模式简介

路由系统通过一组**路由**来施展其魔力。这些路由共同构成了应用程序的 URL **模式**或**方案**，即你的应用程序将识别并响应的 URL 集合。

我们不需要手动输入所有我们愿意支持的单个 URL。相反，每条路由都包含一个**URL 模式**，该模式会与传入的 URL 进行比较。如果模式与 URL 匹配，则路由系统会使用它来处理该 URL。

让我们从 SportsStore 应用程序中的一个示例 URL 开始：

`http://mysite.com/Admin/Index`

这是我们用来访问产品目录管理员视图的 URL。如果你回顾第 9 章，你会看到这个 URL 指向`AdminController`类中的`Index`操作方法。

URL 可以分解为**段**。这些是 URL 中除主机名和查询字符串之外的部分，由`/`字符分隔。在示例 URL 中，有两个段，如图 11-1 所示。

*图 11-1. 示例 URL 中的段*

第一个段包含单词`Admin`，第二个段包含单词`Index`。对人类来说，很明显第一个段与控制器相关，第二个段与操作相关。但是，当然，我们需要以一种路由系统能够理解的方式来表达这种关系。以下是实现此目的的 URL 模式：

`{controller}/{action}`

在处理传入 URL 时，路由系统的工作是将 URL 与模式匹配，然后从 URL 中为模式中定义的**段变量**提取值。段变量使用花括号（`{`和`}`字符）表示。示例模式有两个段变量，名称为`controller`和`action`。

我们说匹配到**一个**模式，因为一个 MVC 应用程序通常会有多个路由，并且路由系统会将传入 URL 与每个路由的 URL 模式进行比较，直到找到匹配项。

> **注意**：路由系统对控制器和操作没有特殊了解。它只是提取段变量的值，并将它们沿着请求管道传递。稍后在管道中，当请求到达 MVC 框架本身时，才会为`controller`和`action`变量赋予含义。这就是路由系统可以与 Web Forms 一起使用的原因，也是我们能够创建自己的变量的原因。

默认情况下，URL 模式将匹配任何具有正确段数的 URL。例如，示例模式将匹配任何具有两个段的 URL，如表 11-1 所示。

*表 11-1. 匹配 URL*

| 请求 URL | 段变量 |
| :--- | :--- |
| `http://mysite.com/Admin/Index` | `controller` = `Admin`<br>`action` = `Index` |
| `http://mysite.com/Index/Admin` | `controller` = `Index`<br>`action` = `Admin` |
| `http://mysite.com/Apples/Oranges` | `controller` = `Apples`<br>`action` = `Oranges` |
| `http://mysite.com/Admin` | 不匹配——段太少 |
| `http://mysite.com/Admin/Index/Soccer` | 不匹配——段太多 |

表 11-1 突出了 URL 模式的两个关键行为：

- URL 模式是**保守的**，只会匹配与模式具有相同段数的 URL。你可以在表中的第四个和第五个示例中看到这一点。



### URL 模式与路由

URL 模式是*宽松的*。只要 URL 包含正确数量的段，模式就会提取段变量的值，无论其具体内容是什么。

这些是默认行为，也是理解 URL 模式如何运作的关键。本章稍后将介绍如何更改这些默认设置。

如前所述，路由系统对 MVC 应用程序一无所知，因此即使没有与从 URL 中提取的值相对应的控制器或操作，URL 模式也会匹配。你可以在表 11-1 的第二个示例中看到这一点。我们调换了 URL 中 `Admin` 和 `Index` 段的位置，因此从 URL 中提取的值也被调换了。

### 创建并注册简单路由

一旦你构思好了一个 URL 模式，就可以用它来定义路由。清单 11-2 展示了如何在 `Global.asax` 的 `RegisterRoutes` 方法中使用上一节的示例 URL 模式创建路由。

**清单 11-2. 注册路由**

```csharp
public static void RegisterRoutes(RouteCollection routes) {
    Route myRoute = new Route("{controller}/{action}", new MvcRouteHandler());
    routes.Add("MyRoute", myRoute);
}
```

我们创建了一个新的路由对象，将 URL 模式作为构造函数参数传入。我们还传入了一个 `MvcRouteHandler` 实例。不同的 ASP.NET 技术提供不同的类来定制路由行为，而这是我们用于 ASP.NET MVC 应用程序的类。创建路由后，我们使用 `Add` 方法将其添加到 `RouteCollection` 对象中，传入我们希望该路由被识别的名称以及我们创建的路由。

> **提示：** 为路由命名是可选的，并且有观点认为这样做会牺牲路由本应带来的清晰关注点分离。我们对命名持相当宽松的态度，但本章后面的“从特定路由生成 URL”部分将解释为什么这可能会成为一个问题。

一种更方便的注册路由方式是使用 `RouteCollection` 类中定义的 `MapRoute` 方法。清单 11-3 展示了如何使用此方法注册路由。

**清单 11-3. 使用 MapRoute 方法注册路由**

```csharp
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("MyRoute", "{controller}/{action}");
}
```

这种方法稍微简洁一些，主要是因为我们不需要创建 `MvcRouteHandler` 类的实例。`MapRoute` 方法仅用于 MVC 应用程序。ASP.NET Web Forms 应用程序可以使用同样在 `RouteCollection` 类中定义的 `MapPageRoute` 方法。

### 单元测试：测试传入 URL

我们建议你对路由进行单元测试，以确保它们按预期处理传入的 URL，即使你选择不对应用程序的其余部分进行单元测试。在大型应用程序中，URL 模式可能会变得相当复杂，很容易创建出产生意外结果的东西。

在前面的章节中，我们避免创建在测试之间共享的通用辅助方法，以保持每个单元测试描述的自包含性。在本章中，我们将采用不同的方法。

当可以在单个方法中批量处理多个测试时，测试应用程序的路由模式最为方便，而借助一些辅助方法，这会变得容易得多。

要测试路由，我们需要模拟三个类：`HttpRequestBase`、`HttpContextBase` 和 `HttpResponseBase`（最后一个类用于测试传出 URL，我们将在本章后面介绍）。这些类共同重建了足以支持路由系统的 MVC 基础设施。

以下是我们添加到单元测试项目中的用于创建模拟对象的辅助方法：

```csharp
private HttpContextBase CreateHttpContext(string targetUrl = null,
    string httpMethod = "GET") {
    // 创建模拟请求
    Mock<HttpRequestBase> mockRequest = new Mock<HttpRequestBase>();
}
```


```csharp
mockRequest.Setup(m => m.AppRelativeCurrentExecutionFilePath).Returns(targetUrl); 
mockRequest.Setup(m => m.HttpMethod).Returns(httpMethod);

// 创建模拟响应对象
Mock<HttpResponseBase> mockResponse = new Mock<HttpResponseBase>();
mockResponse.Setup(m => m.ApplyAppPathModifier(
    It.IsAny<string>())).Returns<string>(s => s);

// 使用请求和响应对象创建模拟上下文
Mock<HttpContextBase> mockContext = new Mock<HttpContextBase>();
mockContext.Setup(m => m.Request).Returns(mockRequest.Object);
mockContext.Setup(m => m.Response).Returns(mockResponse.Object);

// 返回模拟的上下文对象
return mockContext.Object;
```

这里的设置相对简单。我们通过 `HttpRequestBase` 类的 `AppRelativeCurrentExecutionFilePath` 属性暴露要测试的 URL，并通过模拟的 `HttpContextBase` 类的 `Request` 属性暴露 `HttpRequestBase`。

下一个辅助方法让我们能够测试路由：

```csharp
private void TestRouteMatch(string url, string controller, string action, object
    routeProperties = null, string httpMethod = "GET") {
    // 准备
    RouteCollection routes = new RouteCollection();
    MvcApplication.RegisterRoutes(routes);

    // 执行 - 处理路由
    RouteData result = routes.GetRouteData(CreateHttpContext(url, httpMethod));

    // 断言
    Assert.IsNotNull(result);
    Assert.IsTrue(TestIncomingRouteResult(result, controller, action, routeProperties));
}
```

该方法的参数允许我们指定要测试的 URL、控制器和操作段变量的预期值，以及包含我们定义的其他任何变量预期值的对象。我们将在本章后面展示如何创建此类变量。我们还为 HTTP 方法定义了一个参数，这将在“约束路由”部分进行解释。

`TestRouteMatch` 方法依赖于另一个方法 `TestIncomingRouteResult`，用于将路由系统获得的结果与我们预期的段变量值进行比较。该方法使用了 .NET 反射，以便我们可以使用匿名类型来表达任何额外的段变量。如果这个方法难以理解，不必担心，这只是为了让测试更方便；它并不是理解 MVC 的必要条件。以下是 `TestIncomingRouteResult` 方法：

```csharp
private bool TestIncomingRouteResult(RouteData routeResult, string controller,
    string action, object propertySet = null) {
    Func<object, object, bool> valCompare = (v1, v2) => {
        return StringComparer.InvariantCultureIgnoreCase.Compare(v1, v2) == 0;
    };

    bool result = valCompare(routeResult.Values["controller"], controller)
        && valCompare(routeResult.Values["action"], action);

    if (propertySet != null) {
        PropertyInfo[] propInfo = propertySet.GetType().GetProperties();
        foreach (PropertyInfo pi in propInfo) {
            if (!(routeResult.Values.ContainsKey(pi.Name)
                && valCompare(routeResult.Values[pi.Name],
                pi.GetValue(propertySet, null)))) {
                result = false;
                break;
            }
        }
    }
    return result;
}
```

我们还需要一个方法来检查 URL 是否无效。正如你将看到的，这可能是定义 URL 架构的重要部分。

```csharp
private void TestRouteFail(string url) {
    // 准备
    RouteCollection routes = new RouteCollection();
    MvcApplication.RegisterRoutes(routes);

    // 执行 - 处理路由
    RouteData result = routes.GetRouteData(CreateHttpContext(url));

    // 断言
    Assert.IsTrue(result == null || result.Route == null);
}
```

`TestRouteMatch` 和 `TestRouteFail` 方法中调用了 `Assert` 方法，如果断言失败，该方法会抛出异常。由于 C# 异常会沿着调用堆栈向上传播，我们可以创建简单的测试方法，用于测试一组 URL 并获得所需的测试行为。以下是一个测试方法，用于测试我们在清单 11-3 中定义的路由：

```csharp
[TestMethod]
public void TestIncomingRoutes() {
    // 检查我们希望接收的 URL
    TestRouteMatch("~/Admin/Index", "Admin", "Index");

    // 检查是否从段中获取了值
    TestRouteMatch("~/One/Two", "One", "Two");
```



// 确保段数过多或过少时匹配失败

`TestRouteFail("~/Admin/Index/Segment");`

`TestRouteFail("~/Admin");`

}

此测试使用 `TestRouteMatch` 方法来检查我们期望的 URL，同时检查相同格式的 URL，以确保通过 URL 段正确获取控制器和操作的值。我们还使用 `TestRouteFail` 方法来确保应用程序不会接受段数不同的 URL。测试时，我们必须为 URL 添加波浪号（`~`）前缀，因为 ASP.NET Framework 正是通过这种方式将 URL 呈现给路由系统的。

请注意，我们无需在测试方法中定义路由。这是因为我们直接从 `Global.asax` 类的 `RegisterRoutes` 方法中加载它们。

启动应用程序即可看到我们创建的路由效果。当浏览器请求默认 URL（`http://localhost:<port>/`）时，应用程序将返回 404 – Not Found 响应。这是因为我们尚未为此 URL 创建路由，仅支持 `{controller}/{action}` 格式。要测试此类 URL，请导航至 `~/Home/Index`。您可以在图 11-2 中看到应用程序生成的结果。

![图片 123](img/index-331_1.png)

*图 11-2. 手动测试 URL 模式*

我们的 URL 模式已处理该 URL，并为控制器变量提取了值 `Home`，为操作变量提取了值 `Index`。MVC 框架将此请求映射到 `Home` 控制器的 `Index` 方法，该方法是在我们选择 Internet 应用程序 MVC 项目模板时自动创建的。

至此，您已创建了第一个路由，并用它来处理传入的 URL。在接下来的章节中，我们将向您展示如何创建更复杂的路由，为您的 MVC 应用程序提供更丰富、更灵活的 URL 方案。

### 定义默认值

当我们请求应用程序的默认 URL 时出错，原因在于它与我们定义的路由不匹配。默认 URL 在路由系统中表示为 `~/`，因此没有段可以与 `controller` 和 `action` 变量匹配。

我们之前解释过，URL 模式是保守的，它们只匹配具有指定段数的 URL。我们也提到这是默认行为。改变此行为的一种方法是使用*默认值*。当 URL 不包含可以匹配到值的段时，就会应用默认值。清单 11-4 提供了一个包含默认值的路由示例。

*清单 11-4. 在路由中提供默认值*

```
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("MyRoute", "{controller}/{action}", new { action = "Index" });
}
```

默认值以匿名类型的属性形式提供。在清单 11-4 中，我们为 `action` 变量提供了默认值 `Index`。此路由将匹配所有两段 URL，与之前一样。例如，如果请求 URL `http://mydomain.com/Home/Index`，路由将提取 `Home` 作为 `controller` 的值，提取 `Index` 作为 `action` 的值。

现在，我们为 `action` 段提供了默认值，该路由也将匹配单段 URL。在处理 URL 时，路由系统将从唯一的 URL 段中提取 `controller` 值，并使用 `action` 变量的默认值。这样，我们就可以请求 URL `http://mydomain.com/Home` 并调用 `Home` 控制器上的 `Index` 操作方法。

我们甚至可以更进一步，定义完全不包含任何段变量的 URL，仅依靠默认值来标识操作和控制器。我们可以使用两者的默认值来映射默认 URL，如清单 11-5 所示。

*清单 11-5. 在路由中提供操作和控制器默认值*

```
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("MyRoute", "{controller}/{action}",
        new { controller = "Home", action = "Index" });
}
```

通过为 `controller` 和 `action` 变量都提供默认值，我们创建了一个可以匹配零段、一段或两段 URL 的路由，如表 11-2 所示。

*表 11-2. 匹配 URL*

| 段数 | 示例 | 映射到 |
| --- | --- | --- |
| 0 | `mydomain.com` | `controller = Home`, `action = Index` |
| 1 | `mydomain.com/Customer` | `controller = Customer`, `action = Index` |
| 2 | `mydomain.com/Customer/List` | `controller = Customer`, `action = List` |
| 3 | `mydomain.com/Customer/List/All` | 不匹配——段数过多 |

![图片 124](img/index-333_1.png)

传入 URL 中的段数越少，我们就越依赖默认值。如果我们再次运行应用程序，浏览器将再次请求默认 URL，但这次我们的新路由将生效，并添加 `controller` 和 `action` 的默认值，从而将传入的 URL 映射到 `Home` 控制器中的 `Index` 操作，如图 11-3 所示。

*图 11-3. 为默认 URL 添加路由*

**单元测试：默认值**

如果我们使用辅助方法来测试定义了默认值的路由，则无需采取任何特殊操作。例如，以下是对清单 11-5 中路由的一个简单测试：

```
[TestMethod]
public void TestIncomingRoutes() {
    TestRouteMatch("~/", "Home", "Index");
    TestRouteMatch("~/Customer", "Customer", "Index");
    TestRouteMatch("~/Customer/List", "Customer", "List");
    TestRouteFail("~/Customer/List/All");
}
```

唯一需要注意的是，我们必须将默认 URL 指定为 `~/`，因为 ASP.NET 正是通过这种方式将 URL 呈现给路由系统的。如果我们指定用于定义路由的空字符串（`""`）或 `/`，路由系统将抛出异常，测试将失败。

### 使用静态 URL 段

URL 模式中的段并非都必须是变量。您也可以创建包含静态段的模式。假设我们想要匹配如下 URL，以支持带有 `Public` 前缀的 URL：

`http://mydomain.com/Public/Home/Index`

我们可以通过使用如清单 11-6 所示的模式来实现。

*清单 11-6. 包含静态段的 URL 模式*

```
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("MyRoute", "{controller}/{action}",
        new { controller = "Home", action = "Index" });
    routes.MapRoute("", "Public/{controller}/{action}",
        new { controller = "Home", action = "Index" });
}
```

此 URL 模式仅匹配包含三个段的 URL，其中第一个段*必须*是 `Public`。另外两个段可以包含任何值，并将用于 `controller` 和 `action` 变量。

我们还可以创建包含同时具有静态和可变元素的段的 URL 模式，例如清单 11-7 中所示的模式。

*清单 11-7. 包含混合段的 URL 模式*

```
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("", "X{controller}/{action}");
    routes.MapRoute("MyRoute", "{controller}/{action}",
        new { controller = "Home", action = "Index" });
    routes.MapRoute("", "Public/{controller}/{action}",
        new { controller = "Home", action = "Index" });
}
```

此路由中的模式匹配任何第一个段以字母 `X` 开头的两段 URL。`controller` 的值取自第一个段（不包括 `X`）。`action` 的值取自第二个段。例如，以下 URL 将被此路由匹配：

`http://mydomain.com/XHome/Index`

此 URL 将被定向到 `Home` 控制器上的 `Index` 操作方法。

**路由顺序**



在`Listing 11-6`中，我们在`RegisterRoutes`方法里定义了一条新路由，并将其置于所有其他路由之前。这样做是因为路由是按照它们在`RouteCollection`对象中出现的顺序应用的。`MapRoute`方法会将路由添加到集合的末尾，这意味着路由通常按照我们添加的顺序应用。之所以说“通常”，是因为存在一些方法允许我们在特定位置插入路由。我们倾向于不使用这些方法，因为按照定义顺序应用路由能让应用程序的路由理解起来更简单。

路由系统会尝试将传入的 URL 与最先定义的路由的 URL 模式进行匹配，只有在不匹配时才会继续匹配下一条路由。路由会按顺序依次尝试，直到找到匹配项或所有路由都尝试完毕。这样做的结果是，我们必须**先定义更具体的路由**。我们在`Listing 11-7`中添加的路由比它后面的路由更具体。

假设我们颠倒路由的顺序，如下所示：

```
routes.MapRoute("MyRoute", "{controller}/{action}",
    new { controller = "Home", action = "Index" });
routes.MapRoute("", "X{controller}/{action}");
```

那么，第一条匹配**任何**包含零个、一个或两个段落的 URL 的路由将被使用。

而更具体的路由（现在位于列表第二位）将永远不会被匹配到。新路由会排除 URL 开头的`X`，但旧路由不会这样做。因此，像这样的 URL：

[`mydomain.com/XHome/Index`](http://mydomain.com/XHome/Index)

将被定向到一个名为`XHome`的控制器，而该控制器并不存在，从而导致向用户发送`404 – Not Found`错误。

如果你还没有阅读关于单元测试传入 URL 的部分，我们建议你现在就去阅读。如果你只对 MVC 应用程序的一个部分进行单元测试，那应该是你的 URL 架构。

我们可以将静态 URL 段和默认值结合起来，为特定的 URL 创建别名。如果你已经公开了你的 URL 架构，并且它与用户形成了契约，那么这会非常有用。在这种情况下重构应用程序时，你需要保留之前的 URL 格式。假设我们曾经有一个名为`Shop`的控制器，现在已被`Home`控制器取代。`Listing 11-8`展示了如何创建一条路由来保留旧的 URL 架构。

**第 11 章 ■ URL、路由和区域**

*Listing 11-8. 混合静态 URL 段和默认值*

```
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("ShopSchema", "Shop/{action}",
        new { controller = "Home" });
    // ...其他路由...
}
```

我们添加的路由匹配任何第一个段为`Shop`的两段 URL。`action`值取自第二个 URL 段。URL 模式不包含控制器的变量段，因此会使用我们提供的默认值。这意味着对`Shop`控制器上某个操作的请求会被转换为对`Home`控制器的请求。我们还可以更进一步，为那些已被重构掉且不再存在于控制器中的操作方法创建别名。为此，我们只需创建一个静态 URL，并提供控制器和操作值作为默认值，如`Listing 11-9`所示。

*Listing 11-9. 为控制器和操作创建别名*

```
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("ShopSchema2", "Shop/OldAction",
        new { controller = "Home", action = "Index" });
    routes.MapRoute("ShopSchema", "Shop/{action}",
        new { controller = "Home" });
    // ...其他路由...
}
```

请注意，我们再次将新路由放在最先定义的位置。这是因为它比后面的路由更具体。例如，如果对`Shop/OldAction`的请求由下一条定义的路由处理，我们将得到与预期不同的结果。该请求将导致`404 – Not Found`错误，而不是为了维护与客户的契约而被转换。

**单元测试：测试静态段**

同样，我们可以使用辅助方法来测试 URL 模式包含静态段的路由。以下是一个测试`Listing 11-8`中添加的路由的示例：

```
[TestMethod]
public void TestIncomingRoutes() {
    TestRouteMatch("~/Shop/Index", "Home", "Index");
}
```

**第 11 章 ■ URL、路由和区域**

**定义自定义段变量**

我们不仅限于使用`controller`和`action`变量。我们还可以定义自己的变量，如`Listing 11-10`所示。

*Listing 11-10. 在 URL 模式中定义额外变量*

```
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("MyRoute", "{controller}/{action}/{id}",
        new { controller = "Home", action = "Index", id = "DefaultId" });
}
```

该路由的 URL 模式定义了典型的`controller`和`action`变量，以及一个名为`id`的自定义变量。此路由将匹配任何包含零到三个段的 URL。第三个段的内容将被赋值给`id`变量，如果没有第三个段，则使用默认值。

■ **注意** 有些名称是保留的，不能用作自定义段变量名。这些名称是`controller`、`action`和`area`。前两个的含义显而易见，我们将在本章后面的“使用区域”部分解释`area`的作用。

我们可以通过`RouteData.Values`属性在操作方法中访问任何段变量。为了演示这一点，我们在`HomeController`类中添加了一个名为`CustomVariable`的方法，如`Listing 11-11`所示。

*Listing 11-11. 在操作方法中访问自定义段变量*

```
public ViewResult CustomVariable() {
    ViewBag.CustomVariable = RouteData.Values["id"];
    return View();
}
```

此方法获取路由 URL 模式中自定义变量的值，并使用`ViewBag`将其传递给视图。`Listing 11-12`显示了该方法对应的视图`CustomVariable.cshtml`，我们已将其放置在`Views/Home`文件夹中。

![Image 125](img/index-338_1.jpg)

**第 11 章 ■ URL、路由和区域**

*Listing 11-12. 显示自定义段变量的值*

```
@{
    ViewBag.Title = "CustomVariable";
}
<h2>Variable: @ViewBag.CustomVariable</h2>
```

如果你运行应用程序并导航到 URL `/Home/CustomVariable/Hello`，则会调用`Home`控制器中的`CustomVariable`操作方法，并从`ViewBag`中检索并显示自定义段变量的值，如图 11-4 所示。

*Figure 11-4. 显示自定义段变量的值*

**单元测试：测试自定义段变量**

我们在测试辅助方法中包含了测试自定义段变量的支持。`TestRouteMatch`方法有一个可选参数，该参数接受一个匿名类型，其中包含我们要测试的属性名称及其期望值。以下是一个测试`Listing 11-10`中定义的路由的方法：

```
[TestMethod]
public void TestIncomingRoutes() {
    TestRouteMatch("~/", "Home", "Index", new {id = "DefaultId"});
    TestRouteMatch("~/Customer", "Customer", "index", new { id = "DefaultId" });
    TestRouteMatch("~/Customer/List", "Customer", "List", new { id = "DefaultId" });
    TestRouteMatch("~/Customer/List/All", "Customer", "List", new { id = "All" });
    TestRouteFail("~/Customer/List/All/Delete");
}
```

**使用自定义变量作为操作方法参数**

使用`RouteData.Values`属性只是访问自定义路由变量的一种方式。另一种方式则更加优雅。如果我们为操作方法定义参数，且参数名称与 URL



### 模式变量、MVC 框架与 URL 路由

### 模式变量与操作方法参数

使用模式变量时，MVC 框架会将从 URL 中获取的值作为参数传递给操作方法。例如，我们在清单 11-8 的路由中定义的自定义变量名为 `id`。我们可以修改 `CustomVariable` 操作方法，使其包含一个匹配的参数，如清单 11-13 所示。

*清单 11-13. 将自定义 URL 段变量映射到操作方法参数*
```
public ViewResult CustomVariable(string id) {
    ViewBag.CustomVariable = index;
    return View();
}
```

当路由系统将 URL 与我们在清单 11-8 中定义的 URL 匹配时，URL 中第三个段的值会被赋给自定义变量 `index`。MVC 框架会将段变量列表与操作方法参数列表进行比较，如果名称匹配，则将 URL 中的值传递给该方法。

我们将 `id` 参数定义为字符串类型，但 MVC 框架会尝试将 URL 值转换为我们所定义的任何参数类型。如果我们将 `id` 参数声明为 `int` 或 `DateTime` 类型，那么我们将收到从 URL 解析并转换为该类型实例的值。这是一个优雅且实用的特性，省去了我们自行处理类型转换的麻烦。

> **注意** MVC 框架使用模型绑定系统将 URL 中包含的值转换为 .NET 类型，并且能够处理比本例中所示复杂得多的情况。我们将在第 17 章中介绍模型绑定。

### 定义可选的 URL 段

可选 URL 段是指用户无需指定，但也没有为其指定默认值的段。清单 11-14 展示了一个示例。我们通过将默认值设置为 `UrlParameter.Optional` 来指定某个段变量是可选的，如清单中粗体所示。

*清单 11-14. 指定可选的 URL 段*
```
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("MyRoute", "{controller}/{action}/{id}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional });
}
```

无论是否提供了 `id` 段，此路由都会匹配 URL。表 11-3 展示了该路由对不同 URL 的匹配情况。

*表 11-3. 使用可选段变量匹配 URL*

| 段数量 | 示例 URL | 映射结果 |
|-------|----------|---------|
| 0 | `mydomain.com` | `controller = Home`, `action = Index` |
| 1 | `mydomain.com/Customer` | `controller = Customer`, `action = Index` |
| 2 | `mydomain.com/Customer/List` | `controller = Customer`, `action = List` |
| 3 | `mydomain.com/Customer/List/All` | `controller = Customer`, `action = List`, `id = All` |
| 4 | `mydomain.com/Customer/List/All/Delete` | 不匹配——段数量过多 |

从表中可以看出，只有当传入的 URL 中存在对应的段时，`id` 变量才会被添加到变量集合中。需要明确的是，当没有提供对应段时，并非 `id` 的值为 `null`；而是 `id` 变量根本未被定义。

如果你需要知道用户是否提供了某个值，这个特性会很有用。如果我们为 `id` 参数提供了一个默认值，并在操作方法中接收到了该值，我们将无法判断是使用了默认值，还是用户恰好请求了一个包含该默认值的 URL。

可选段的一个常见用途是强制实现关注点分离，这样操作方法的参数默认值就不会包含在路由定义中。如果你想遵循这种做法，可以使用 C# 的可选参数特性来定义你的操作方法参数，如清单 11-15 所示。

*清单 11-15. 为操作方法参数定义默认值*
```
public ViewResult CustomVariable(string id = "DefaultId") {
    ViewBag.CustomVariable = id;
    return View();
}
```

### 单元测试：可选的 URL 段

测试可选 URL 段时唯一需要注意的问题是，除非在 URL 中找到了值，否则段变量不会被添加到 `RouteData.Values` 集合中。这意味着，除非你正在测试包含可选段的 URL，否则不应在匿名类型中包含该变量。以下是针对清单 11-14 中定义的路由的一个测试方法。

```
[TestMethod]
public void TestIncomingRoutes() {
    TestRouteMatch("~/", "Home", "Index");
    TestRouteMatch("~/Customer", "Customer", "index");
    TestRouteMatch("~/Customer/List", "Customer", "List");
    TestRouteMatch("~/Customer/List/All", "Customer", "List", new { id = "All" });
    TestRouteFail("~/Customer/List/All/Delete");
}
```

### 定义可变长度路由

改变 URL 模式默认保守性的另一种方法是接受可变数量的 URL 段。这允许你在单个路由中路由任意长度的 URL。你可以通过将其中一个段变量指定为*通配符*来支持可变段，方法是在其前面加上星号（`*`），如清单 11-16 所示。

*清单 11-16. 指定通配符变量*
```
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional });
}
```

我们扩展了上一个示例中的路由，添加了一个通配符段变量，我们富有想象力地将其命名为 `catchall`。此路由现在将匹配任何 URL。前三个段分别用于设置 `controller`、`action` 和 `id` 变量的值。如果 URL 包含额外的段，它们都会被分配给 `catchall` 变量，如表 11-4 所示。

*表 11-4. 使用通配符段变量匹配 URL*

| 段数量 | 示例 URL | 映射结果 |
|-------|----------|---------|
| 0 | `mydomain.com` | `controller = Home`, `action = Index` |
| 1 | `mydomain.com/Customer` | `controller = Customer`, `action = Index` |
| 2 | `mydomain.com/Customer/List` | `controller = Customer`, `action = List` |
| 3 | `mydomain.com/Customer/List/All` | `controller = Customer`, `action = List`, `id = All` |
| 4 | `mydomain.com/Customer/List/All/Delete` | `controller = Customer`, `action = List`, `id = All`, `catchall = Delete` |
| 5 | `mydomain.com/Customer/List/All/Delete/Perm` | `controller = Customer`, `action = List`, `id = All`, `catchall = Delete/Perm` |

此路由中的 URL 模式可以匹配的段数量没有上限。请注意，通配符捕获的段以 `segment/segment/segment` 的形式呈现。我们需要负责处理该字符串以分解出各个段。

### 单元测试：测试通配符段变量

我们可以像对待自定义变量一样对待通配符变量。唯一的区别是，我们必须预期多个段会连接成一个值，例如 `segment/segment/segment`。请注意，我们不会收到前导或尾随的 `/` 字符。以下是一个演示如何测试通配符段的方法，使用了清单 11-16 中定义的路由和表 11-4 中显示的 URL：

```
[TestMethod]
public void TestIncomingRoutes() {
    TestRouteMatch("~/", "Home", "Index");
    TestRouteMatch("~/Customer", "Customer", "Index");
    TestRouteMatch("~/Customer/List", "Customer", "List");
    TestRouteMatch("~/Customer/List/All", "Customer", "List", new { id = "All" });
    TestRouteMatch("~/Customer/List/All/Delete", "Customer", "List", new { id = "All", catchall = "Delete" });
    TestRouteMatch("~/Customer/List/All/Delete/Perm", "Customer", "List", new { id = "All", catchall = "Delete/Perm" });
}
```

### 按命名空间优先选择控制器



### 当传入 URL 匹配路由时

当传入 URL 匹配路由时，MVC 框架会获取 `controller` 变量的值并查找相应的名称。例如，当 `controller` 变量的值为 `Home` 时，MVC 框架会查找名为 `HomeController` 的控制器。这是一个*非限定*类名，这意味着如果不同命名空间中有两个或多个名为 `HomeController` 的类，MVC 框架将无法处理。发生这种情况时，会报告错误，如图 11-5 所示。

![图 126](img/index-344_1.png)

*图 11-5. 由不明确的控制器类引发的错误*

此问题出现的频率可能超出你的预期，尤其是在处理大型 MVC 项目，且该项目使用了来自其他开发团队或第三方供应商的控制器库时。例如，将与用户帐户相关的控制器命名为 `AccountController` 是很自然的，遇到命名冲突只是时间问题。

> **注意：** 为了创建图 11-5 所示的错误，我们在解决方案中添加了一个名为 `AdditionalControllers` 的类库项目，并添加了一个名为 `HomeController` 的控制器。然后，我们添加了对主项目的引用，启动应用程序，并请求 URL `/Home`。MVC 框架搜索名为 `HomeController` 的类，并找到了两个：一个在我们的原始项目中，另一个在我们的 `AdditionalControllers` 项目中。如果你阅读图 11-5 中错误的文本，可以看到 MVC 框架友好地告诉我们它找到了哪些类。

为了解决这个问题，我们可以告诉 MVC 框架在尝试解析控制器类名称时优先考虑某些命名空间，如清单 11-17 所示。

*清单 11-17. 指定命名空间解析顺序*

```csharp
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional },
        new[] { "URLsAndRoutes.Controllers"});
}
```

我们将命名空间表示为一个字符串数组。在清单中，我们告诉 MVC 框架首先在 `URLsAndRoutes.Controllers` 命名空间中查找，然后再查找其他位置。如果在该命名空间中找不到合适的控制器，MVC 框架将恢复其常规行为，在所有可用的命名空间中查找。

添加到路由中的命名空间具有相同的优先级。MVC 框架不会先检查第一个命名空间，然后再检查第二个，依此类推。例如，假设我们将两个项目命名空间都添加到路由中，如下所示：

```csharp
routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
    new { controller = "Home", action = "Index", id = UrlParameter.Optional },
    new[] { "URLsAndRoutes.Controllers", "AdditionalControllers"});
```

我们会看到与图 11-5 相同的错误，因为 MVC 框架试图在*所有*添加到路由的命名空间中解析控制器类名称。如果我们希望优先使用一个命名空间中的单个控制器，但让所有其他控制器在另一个命名空间中解析，则需要创建多个路由，如清单 11-18 所示。

*清单 11-18. 使用多个路由控制命名空间解析*

```csharp
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("AddContollerRoute", "Home/{action}/{id}/{*catchall}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional },
        new[] { "AdditionalControllers" });

    routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional },
        new[] { "URLsAndRoutes.Controllers"});
}
```

> **提示：** 在第 14 章中，我们将展示如何为整个应用程序（而不仅仅是单个路由）设置命名空间优先级。如果你发现自己需要对所有路由应用相同的优先级，这可能是一个更简洁的解决方案。

我们可以告诉 MVC 框架*仅*在我们指定的命名空间中查找。如果找不到匹配的控制器，框架将不会在其他地方搜索。清单 11-19 展示了如何使用此功能。

*清单 11-19. 禁用回退命名空间*

```csharp
public static void RegisterRoutes(RouteCollection routes) {
    Route myRoute = routes.MapRoute("AddContollerRoute", "Home/{action}/{id}/{*catchall}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional },
        new[] { "AdditionalControllers" });

    myRoute.DataTokens["UseNamespaceFallback"] = false;
}
```

`MapRoute` 方法返回一个 `Route` 对象。在之前的示例中，我们一直忽略这一点，因为我们不需要对创建的路由进行任何调整。要禁用搜索其他命名空间中的控制器，我们必须获取 `Route` 对象，并将 `DataTokens` 集合属性中的 `UseNamespaceFallback` 键设置为 `false`。此设置将传递给负责查找控制器的组件，该组件称为*控制器工厂*，我们将在第 14 章中详细讨论。

### 约束路由

在本章开头，我们描述了 URL 模式在匹配段的数量上如何保守，而在匹配段的内容上如何宽松。前几节解释了控制保守程度的不同技术——使用默认值、可选变量等使路由匹配更多或更少的段。

现在是时候看看如何控制匹配 URL 段内容时的宽松程度了——即如何限制路由将匹配的 URL 集合。一旦我们能够控制路由行为的这两个方面，我们就可以创建精确如激光般的 URL 模式。

### 使用正则表达式约束路由

我们将介绍的第一种技术是使用正则表达式约束路由。清单 11-20 包含一个示例。

*清单 11-20. 使用正则表达式约束路由*

```csharp
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional },
        new { controller = "^H.*"},
        new[] { "URLsAndRoutes.Controllers"});
}
```

我们通过将约束作为参数传递给 `MapRoute` 方法来定义约束。与默认值一样，约束也以匿名类型表示，其中类型的属性对应于我们想要约束的段变量的名称。

在此示例中，我们使用了一个带有正则表达式的约束，该正则表达式仅匹配 `controller` 变量值以字母 `H` 开头的 URL。

> **注意：** 默认值在检查约束之前使用。因此，例如，如果我们请求 URL `/`，则会应用 `controller` 的默认值 `Home`。然后检查约束，由于 `controller` 值以 `H` 开头，默认 URL 将匹配该路由。

### 将路由约束到一组特定值

我们可以使用正则表达式来约束路由，使得只有 URL 段的特定值才能导致匹配。我们使用竖线（`|`）字符来实现这一点，如清单 11-21 所示。

*清单 11-21. 将路由约束到一组特定的段变量值*

```csharp
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional },
        new { controller = "^H.*", action = "^Index$|^About$"},
        new[] { "URLsAndRoutes.Controllers"});
}
```



