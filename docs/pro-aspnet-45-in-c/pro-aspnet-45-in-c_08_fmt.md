# 第 40 章

![image](img/frontdot.jpg)

## Ajax 与 Web 服务

在本章中，我们将向你展示 ASP.NET 4.5 中新增的 Web API 功能，该功能允许轻松创建 Web 服务。我们将向你展示如何创建 Web 服务，并使用 jQuery 和 Ajax 请求来消费它。

![image](img/sq.jpg) **注意** 你对 ASP.NET 的了解足以理解 Web API Web 服务是如何创建的，但你需要理解 JavaScript 和 jQuery 才能理解我们在 Web Form 中消费 Web 服务的示例。

本书篇幅有限，无法对 jQuery 进行超出第 4 章简要介绍之外的深入讲解。如需了解 jQuery 及其对 Ajax 支持的完整细节，请参阅 Adam 所著的、同样由 Apress 出版的 *Pro jQuery* 一书。

ASP.NET 框架内置了对 Ajax 请求的支持，主要基于一个名为 `UpdatePanel` 的控件。这是一个早已过时且非常糟糕的功能。它极不适合现代 Web 应用程序开发，因此我们选择不演示其用法。

### 准备示例项目

本章中，我们将继续使用在第 39 章中创建的 `ClientDev` 项目。本章我们将处理数据。我们将重新创建在第 3 部分中用于演示内置数据控件的内存中 `Product` 仓库。我们创建了一个名为 `Models` 的文件夹，并在其中添加了一个名为 `Product.cs` 的类文件，其内容如代码清单 40-1 所示。

***代码清单 40-1***. `Models/Product.cs` 文件的内容

```
using System;

namespace ClientDev.Models {
    [Serializable]
    public class Product {
        public int ProductID { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { get; set; }
    }
}
```

`Product` 类与我们在第 1 部分的 `SportsStore` 应用程序中使用的类相同。我们创建了 `Models/Repository` 文件夹，并添加了一个名为 `Repository.cs` 的新类文件，其内容如代码清单 40-2 所示。

***代码清单 40-2***. `Models/Repository/Repository.cs` 文件的内容

```
using System.Collections.Generic;
using System.Linq;

namespace ClientDev.Models.Repository {
    public class Repository {
        private static Dictionary<int, Product> data = new Dictionary<int,Product>();

        public IEnumerable<Product> Products {
            get {
                return data.Values;
            }
        }

        public void SaveProduct(Product product) {
            data[product.ProductID] = product;
        }

        public void DeleteProduct(Product product) {
            if (data.ContainsKey(product.ProductID)) {
                data.Remove(product.ProductID);
            }
        }

        public void AddProduct(Product product) {
            product.ProductID = Products.Select(p => p.ProductID).Max() + 1;
            SaveProduct(product);
        }

        static Repository() {
            Product[] dataArray = new Product[] {
                new Product { Name = "Kayak", Category = "Watersports", Price = 275M},
                new Product { Name = "Lifejacket", Category = "Watersports",Price = 48.95M},
                new Product { Name = "Soccer Ball", Category = "Soccer", Price = 19.50M},
                new Product { Name = "Corner Flags", Category = "Soccer", Price = 34.95M},
                new Product { Name = "Stadium", Category = "Soccer", Price = 79500M},
                new Product { Name = "Thinking Cap", Category = "Chess", Price = 16M},
                new Product { Name = "Unsteady Chair", Category = "Chess",Price = 29.95M},
                new Product { Name = "Human Chess Board", Category = "Chess", Price = 75M},
                new Product { Name = "Bling-Bling King", Category = "Chess", Price = 1200M},
            };

            for (int i = 0; i < dataArray.Length; i++) {
                dataArray[i].ProductID = i;
                data[i] = dataArray[i];
            }
        }
    }
}
```

`Repository` 类定义了一个用于检索可用 `Product` 对象的属性，以及用于更新、删除和插入 `Product` 对象的 `SaveProduct`、`DeleteProduct` 和 `AddProduct` 方法。我们通过静态构造函数来填充仓库。这意味着，只要应用程序在运行，我们对数据所做的更改就会持久存在，但应用程序重启后，数据将重置为初始状态。

### 使用 Web API 创建 Web 服务

多年来，ASP.NET 框架包含了一系列用于创建 Web 服务的不同技术，每种技术都针对当时的主流开发实践进行了定制。ASP.NET 4.5 包含了 *Web API* 功能，可用于创建简单轻量的 Web 服务，这些服务紧密模拟 HTTP 的本质，使用不同类型的 HTTP 方法（`GET`、`PUT`、`POST`、`DELETE` 等）来指定不同的数据操作。这是 Web API 的*表述性状态转移*（REST）风格的基础，通常被称为 *RESTful* 服务，其中操作由 URL 和用于请求它的 HTTP 方法的组合来指定。

![image](img/sq.jpg) **注意** REST 是一种 API 风格，而非明确定义的规范。关于什么才算是真正的 RESTful Web 服务，存在分歧。一个争议点是，纯粹主义者认为返回 JSON 的 Web 服务不是 RESTful 的。就像任何关于架构模式的争论一样，分歧的原因既随意又乏味。我们尽量以务实的态度看待模式的应用，就我们而言，JSON 服务就是 RESTful 的。

Web API 功能使得创建可通过 Ajax 调用并能以 JSON 格式生成数据的 Web 服务变得简单，而 JSON 格式特别易于使用 JavaScript 处理。（请参阅“使用 JSON”边栏。）

#### 使用 JSON

Ajax 中的 *X* 代表 XML。当 Ajax 开始被广泛采用时，XML 是首选的数据格式。近年来，XML 在很大程度上已被 JavaScript 对象表示法（JSON）所取代，JSON 是一种基于 JavaScript 表示数据方式的更简单的数据格式。举个简单的例子，下面是一个 `Product` 对象使用 JSON 表示的方式：

```json
{"ProductID":0, "Name":"Kayak", "Description":null, "Price":275.0, "Category":"Watersports"}
```

JSON 被设计为人类可读且便于跨平台数据交换——这一目标在很大程度上已经实现。每种主流编程语言和平台都能以某种形式处理 JSON 数据。

我们特别喜欢 JSON，因为它在 JavaScript 代码中使用起来非常简单，考虑到其本质，这也在意料之中。在本章后面，你将看到我们如何使用 Ajax 获取和使用 JSON 数据，并且你会发现我们无需做任何特殊处理来解析或处理接收到的数据。

### 理解目标

我们将使用 Web API 功能创建一个 Web 服务，该服务将提供对我们仓库中 `Product` 对象的访问，然后使用 Web 表单中的 JavaScript 通过 Ajax 使用这些对象。我们的 Web 服务的 URL 将遵循 Web API 的约定 `/api/<datatype>`，对我们而言，这意味着我们将把 Ajax 请求发送到 `/api/product` URL。正如我们解释过的，用于发出请求的 HTTP 方法告诉 Web 服务我们想要执行哪种操作，如表 40-1 所述。

表 40-1. 我们的 Web 服务将支持的操作

| 操作 | 描述 |
| --- | --- |
| 获取所有数据对象 | 向 `/api/product` 发送 HTTP GET 请求。 |
| 删除一个对象 | 发送 HTTP DELETE 请求，并将唯一标识符指定为 URL 段。例如，一个 `DELETE` 请求到 `/api/product/3` 将是一个从仓库中移除 `ProductID` 属性为 3 的 `Product` 对象的请求。 |
| 更新对象 | 发送一个 HTTP `PUT` 请求，将唯一 ID 指定为 URL 段，并将更新后的属性值作为表单数据。例如，一个 `PUT` 请求到 URL `/api/product/3` 将是一个使用表单数据提供的值来更新仓库中 `ProductID` 值为 3 的 `Product` 对象的请求。 |
| 创建新对象 | 发送一个 HTTP `POST` 请求，将新对象的属性值作为表单数据。例如，一个 `POST` 请求到 `/api/product` 将是一个使用表单数据值创建新对象的请求。 |

你可能之前没有遇到过 HTTP `PUT` 和 `DELETE` 方法，因为它们在 Web 服务之外并不常用。

![image](img/sq.jpg) **提示** 一些较旧的浏览器无法识别这些 HTTP 方法。作为一种变通方案，你可以发送一个 `POST` 请求，并将 `X-Requested-With` 请求头设置为你原本想使用的 HTTP 方法名称。

### 创建 Web API 控制器

Web API 功能基于 ASP.NET Framework MVC 框架，该框架采用了一种与 Web Forms 截然不同的 Web 应用程序开发方法。我们将展示如何使用 Web API 功能创建 Web 服务，但不会解释 MVC 工作原理的任何幕后细节。为此，你应该查阅 Adam 的著作 *Pro ASP.NET MVC 4*（由 Apress 出版）。（MVC 版本号与主 ASP.NET Framework 的版本号不同步。MVC 4 版与 ASP.NET 4.5 一同发布。）

要创建 Web 服务，我们需要使用 `Web API Controller Class` 项模板向 Visual Studio 项目添加一个新项。MVC 框架依赖于一种称为“约定优于配置”的原则，该原则摒弃了复杂的配置文件，并依赖程序员遵循既定的约定，例如类和方法的命名约定。其中一个约定是，Web API 类的名称应为 Web 服务所操作的数据类型名称与 `Controller` 一词的拼接。在我们的示例中，这意味着我们要创建一个名为 `ProductController.cs` 的 Web API 控制器类。你可以在清单 40-3 中看到 Visual Studio 放入此文件的初始内容。

***清单 40-3***. `ProductController.cs` 文件的初始内容

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Web.Http;

namespace ClientDev
{
    public class ProductController : ApiController
    {

        // GET api/<controller>
        public IEnumerable<string> Get()
        {
            return new string[] { "value1", "value2" };
        }

        // GET api/<controller>/5
        public string Get(int id)
        {
            return "value";
        }

        // POST api/<controller>
        public void Post([FromBody]string value)
        {
        }

        // PUT api/<controller>/5
        public void Put(int id, [FromBody]string value)
        {
        }

        // DELETE api/<controller>/5
        public void Delete(int id)
        {
        }
    }
}
```

![image](img/sq.jpg) **提示** 控制器是 MVC 框架 Web 应用程序的构建块，它们定义的方法用于处理 HTTP 请求。Web API 控制器是一种特殊类型的控制器，用于创建 Web 服务。

Visual Studio 创建了一个大纲类，我们可以用它来入门。其中有 `Get`、`Post`、`Put` 和 `Delete` 方法，它们与我们将要使用的 HTTP 方法相对应，但只有 `Get` 方法实现了功能。

不带参数的 `Get` 方法旨在通过 `GET` 请求到 `/api/product` 返回所有可用的数据对象，而带有 `id` 参数的 `Get` 方法旨在通过 `GET` 请求到 `/api/product/<id>` 获取特定对象，其中 `id` 唯一标识所需的对象。我们稍后将实现这些方法，并将其数据类型更改为 `Product` 对象。

![image](img/sq.jpg) **提示** 应用于 `Post` 和 `Put` 方法参数的 `FromBody` 属性是一个 Web API 功能，它确保用于模型绑定的数据值来自请求正文，而不是来自 URL 路由段。与之互补的是 `FromUri` 属性，它确保值来自请求的 URL。

### 创建路由配置

默认情况下，Web API 控制器是不可访问的，因此我们必须使用 URL 路由功能将 URL 映射到类。我们向 `App_Start` 文件夹添加了一个名为 `RouteConfig.cs` 的类文件，并定义了 `ProductController` 类所需的路由，如清单 40-4 所示。

***清单 40-4***. `App_Start/RouteConfig.cs` 文件的内容

```markdown
## 测试 Web 服务

我们已经到了可以测试 Web 服务的阶段。最简单的方法是使用 Web 浏览器。启动应用程序，并将浏览器请求的 URL 更改为 `/api/product`。（例如，如果你的应用程序启动后浏览器请求 `http://localhost:6000/Default.aspx`，那么请请求 `http://localhost:6000/api/product`。）接下来发生的情况将取决于你的浏览器。如果你使用的是 Internet Explorer 10，系统会提示你打开一个名为 `product.json` 的文件，其中包含以下数据：

```json
["value1","value2"]
```

这是字符串数组的 JSON 表示形式，包含 `ProductController` 类中 `Get` 方法返回的值。

然而，如果你使用的是谷歌浏览器，你会看到以下数据以内联方式显示（即不是单独的文件）：

```xml
<ArrayOfstring xmlns:i="http://www.w3.org/2001/XMLSchema-instance"
        xmlns="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
    <string>value1</string>
    <string>value2</string>
</ArrayOfstring>
```

使用 Web API 创建的 Web 服务能够以 XML 或 JSON 数据格式进行响应，并根据请求中 `Accept` 头的值选择数据编码方式。不同的浏览器声明它们可以接受不同类型的数据，而 Web API 会尝试适应。我们可以通过创建一个 Web 表单并发出 Ajax 请求来进行更全面的测试。在清单 40-6 中，你可以看到我们创建的一个名为 `ProductTest.aspx` 的 Web 表单的内容。

### 清单 40-6. `ProductTest.aspx` 文件的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="ProductTest.aspx.cs" Inherits="ClientDev.ProductTest" %>

<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Product Test</title>
    <script src="Scripts/jquery-1.7.1.js"></script>
    <script>
        $(document).ready(function () {
            $.ajax({
                url: "/api/product",
                success: function (data) {
                    $("#results").append("<li>" + data[0] + "</li>");
                    $("#results").append("<li>" + data[1] + "</li>");
                }
            });
        });
    </script>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <h2>Product Test</h2>
            <ul id="results"></ul>
        </div>
    </form>
</body>
</html>
```

我们使用一种与第 23 章和第 24 章中所示不同的技术来注册 Web API 控制器类的路由。我们使用来自 `System.Web.Http` 命名空间的名为 `MapHttpRoute` 的扩展方法，将 Web 服务路由添加到集合中。（我们在第 3 章中解释了扩展方法的工作原理。）尽管扩展方法是新的，但路由结构与我们在第 23 章中展示的相同，不同之处在于 `controller` 变量会自动附加 `Controller`，以便对 `/api/product` 的请求映射到 `ProductController` 类。我们必须在应用程序启动时初始化 URL 路由。在清单 40-5 中，你可以看到我们对全局应用程序类所做的添加。

### 清单 40-5. 在 `Global.asax.cs` 文件中初始化路由配置

```csharp
using System;
using System.Web.Optimization;
using System.Web.Routing;

namespace ClientDev
{
    public class Global : System.Web.HttpApplication
    {

        protected void Application_Start(object sender, EventArgs e)
        {
            BundleConfig.RegisterBundles(BundleTable.Bundles);
            RouteConfig.RegisterRoutes(RouteTable.Routes);
        }
    }
}
```

![image](img/sq.jpg) **提示** 在此示例中，我们仅为 Web 服务创建了一个路由，但 Web 服务和 Web Forms 路由可以在同一应用程序中并存，而不会出现任何问题。

```csharp
using System.Web.Routing;
using System.Web.Http;

namespace ClientDev
{
    public class RouteConfig
    {

        public static void RegisterRoutes(RouteCollection routes)
        {

            routes.MapHttpRoute(name: "WebApiRoute",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional });
        }
    }
}
```

# ProductTest.aspx Web 表单示例

```html
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="ProductTest.aspx.cs" Inherits="ClientDev.ProductTest" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        div { margin-bottom: 10px; }
    </style>
    <%: System.Web.Optimization.Scripts.Render("~/bundle/jquery") %>
    <script>
        function GetObjectString(dataObject) {
            if (typeof dataObject === "string") {
                return dataObject;
            } else {
                var message = "";
                for (var prop in dataObject) {
                    message += prop + ": " + dataObject[prop] + "\n";
                }
                return message;
            }
        }

        $(document).ready(function () {
            $("button").click(function (e) {
                var action = $(e.target).attr("data-action");
                $.ajax({
                    url: action == "all" ? "/api/product" : "/api/product/1",
                    type: "GET",
                    dataType: "json",
                    success: function (data) {
                        if (Array.isArray(data)) {
                            var message = "";
                            for (var i = 0; i < data.length; i++) {
                                message += "Item " + [i] + "\n"
                                    + GetObjectString(data[i]) + "\n\n";
                            }
                            $("#results").text(message);
                        } else {
                            $("#results").text(GetObjectString(data));
                        }
                    }
                });
                e.preventDefault();
            });
        });
    </script>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <button data-action="all">获取全部</button>
            <button data-action="one">获取一个</button>
        </div>
        <textarea id="results" cols="40" rows="10"></textarea>
    </form>
</body>
</html>
```

这个 Web 表单包含 `button` 元素，我们将通过 Ajax 请求调用 `ProductController` 类中 `Get` 方法的两个版本。你可以使用 HTML DOM API 中的对象发出 Ajax 请求，但 jQuery 使其更简单、更容易。我们强调 Web 服务与 HTTP 方法之间的关系，因此将使用底层的 jQuery `ajax` 函数，但也有更简洁的辅助函数可用。

当 HTML 文档加载完成后，我们使用 jQuery 定位 `button` 元素，并为 `click` 事件注册一个处理函数。当其中一个 `button` 被点击时，我们调用 jQuery 的 `ajax` 函数，传入一个配置对象，该对象使用了我们在表 40-2 中描述的属性。（还有许多其他可设置的选项属性，但这里列出的只是本章所需的。）

表 40-2. `ProductTest.aspx` 文件中使用的 jQuery Ajax 函数的配置属性

| 属性 | 描述 |
| --- | --- |
| `url` | 设置 Ajax 请求的 URL。根据点击的 `button` 元素，我们请求 `/product/api` 或 `product/api/1`。 |
| `type` | 设置请求的 HTTP 方法。在此示例中，我们发出 GET 请求。 |
| `data` | 设置随请求发送的表单数据。 |
| `dataType` | 设置 Ajax 请求期望的数据类型。我们指定了 `json`，表示 JSON 数据，该值也会设置 Ajax 请求的 `Accept` 头。 |
| `error` | 设置一个函数，当 Ajax 请求失败时调用。 |
| `success` | 设置一个函数，当 Ajax 请求成功时调用。该函数接收从 Web 服务检索到的数据，我们将其显示在 `textarea` 元素中。jQuery 会自动将 JSON 数据转换为 JavaScript 对象。 |

目前我们只发出 GET 请求，但你可以看到默认方法实现返回的数据。启动应用程序，请求 `ProductTest.aspx` Web 表单，然后点击按钮，如图 图 40-1 所示。

![9781430242543_Fig40-01.jpg](img/9781430242543_Fig40-01.jpg)

图 40-1. 测试 Product Web 服务

![image](img/sq.jpg) **提示** 我们通过查找 `data-action` 属性来确定按下了哪个按钮。名称以 `data-` 开头的属性被称为*数据属性*，它允许你将 HTML 元素的用途与其 id 或标签类型分离开来（很像 ASP.NET 富 UI 控件使用的命令模式，如第 38 章所述）。数据属性已经使用了一段时间，但它们被正式纳入 HTML5 规范。

### 实现控制器方法

下一步是实现 `ProductController` 类中的方法，以便我们对存储库中的 `Product` 对象进行操作，如清单 40-7 所示。该过程类似于在代码隐藏类中创建数据方法，使用了我们在第 37 章中描述的技术。

***清单 40-7***。实现 `ProductController` 类中的方法

```
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Web.Http;
using ClientDev.Models;
using ClientDev.Models.Repository;

namespace ClientDev {
    public class ProductController : ApiController {

        public IEnumerable<Product> Get() {
            return new Repository().Products;
        }

        public Product Get(int id) {
            return new Repository().Products
                .Where(p => p.ProductID == id).FirstOrDefault();
        }

        public void Post([FromBody] Product value) {
            new Repository().AddProduct(value);
        }

        public void Put(int id, [FromBody] Product value) {
            new Repository().SaveProduct(value);
        }

        public void Delete(int id) {
            Repository repo = new Repository();
            Product product = repo.Products
                .Where(p => p.ProductID == id).FirstOrDefault();
            if (product != null) {
                repo.DeleteProduct(product);
            }
        }
    }
}
```

我们更改了 `Get` 方法的返回类型为 `Product`，以及 `Post` 和 `Put` 方法的参数。Web API 使用了我们在第 34 章中描述的模型绑定功能，这意味着我们可以将 `Product` 对象指定为参数，并且将使用表单数据中的值创建一个对象。

![image](img/sq.jpg) **提示** 在第 37 章中。

### 序列化问题修复

在之前的章节中，我们解释了使用模型绑定过程创建的对象而非由仓库创建的对象所带来的风险。这一点对于 Web API 模型绑定同样适用，但我们将保持示例简单，因为很快会有一些相关改动。

我们可以通过 `ProductTest.aspx` Web Form 来测试 `Get` 方法的实现——稍后我们会回到其他方法。启动应用程序，请求 `ProductTest.aspx` Web Form，点击任意按钮，你会发现结果不正确。`textarea` 元素中显示的不是 `Product` 数据，而是类似这样的内容：

```
<ProductID>k__BackingField: 1 <Name>k__BackingField: Lifejacket <Description>k__BackingField: null <Price>k__BackingField: 48.95 <Category>k__BackingField: Watersports
```

#### 修复序列化问题

Web 服务发送的数据出现问题，是由于负责为对象创建 JSON 表示的 Web API 类（称为 *JSON 格式化器*）导致的。JSON 格式化器被我们用来装饰 `Product` 模型类的 `Serializable` 属性搞糊涂了，生成了 JSON 和 C# 序列化对象表示的奇怪混合体。

我们可以通过几种方式修复这个问题。第一种也是最简单的方法是移除 `Serializable` 属性。这可以修复 JSON 问题，但会阻止我们在第 36 章和第 37 章中描述的数据控件将数据存储为视图状态。因此，这种解决方案仅在你打算不使用数据控件或禁用视图状态时才适用。

第二种解决问题的方法是通过向模型类添加更多属性来给 JSON 格式化器提供指导。Web API 使用的 JSON 格式化器是开源 Json.NET 包（`http://json.codeplex.com`），它支持通过属性来控制对象如何渲染为 JSON。你可以在清单 40-8 中看到我们如何将其中一个属性应用到 `Product` 类。

***清单 40-8***.  将 JSON 属性应用到 `/Models/Product.cs` 文件

```csharp
using System;
using Newtonsoft.Json;

namespace ClientDev.Models
{
    [Serializable]
    [JsonObject]
    public class Product {
        public int ProductID { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { get; set; }
    }
}
```

我们使用 `JsonObject` 属性来修复序列化问题。启动应用程序，请求 `ProductTest.aspx` Web Form，点击其中一个按钮。这次你会看到类似这样的数据：

```
ProductID: 1 Name: Lifejacket Description: null Price: 48.95 Category: Watersports
```

我们已经修复了问题，但只是通过使用微软为 Web API 采用的包的功能。我们喜欢 `Json.Net` 包，但不喜欢创建对微软未通过 Web API 公开暴露的功能的依赖。

我们在这种情况下采用的方法是创建未应用 `Serializable` 属性的视图模型对象。我们在本书前面使用视图模型来创建我们想要处理的数据子集，这种方法在这里也很适用。在清单 40-9 中，你可以看到我们如何为 `ProductController` 定义和使用视图模型类。

***清单 40-9***.  在 `ProductController.cs` 文件中使用视图模型对象

```csharp
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Web.Http;
using ClientDev.Models;
using ClientDev.Models.Repository;

namespace ClientDev
{
    public class ProductView {

        public ProductView() {}

        public ProductView(Product product) {
            this.ProductID = product.ProductID;
            this.Name = product.Name;
            this.Price = product.Price;
            this.Category = product.Category;
        }

        public int ProductID { get; set; }
        public string Name { get; set; }
        public decimal Price { get; set; }
        public string Category { get; set; }

        public Product ToProduct() {
            return new Product {
                ProductID = this.ProductID,
                Name = this.Name,
                Price = this.Price,
                Category = this.Category
            };
        }
    }

    public class ProductController : ApiController {

        public IEnumerable<ProductView> Get() {
            return new Repository().Products
                .Select(p => new ProductView(p));
        }

        public ProductView Get(int id) {
            return new Repository().Products
                .Where(p => p.ProductID == id)
                .Select(p => new ProductView(p)).FirstOrDefault();
        }

        public void Post([FromBody] ProductView value) {
            new Repository().AddProduct(value.ToProduct());
        }

        public void Put(int id, [FromBody] ProductView value) {
            Repository repo = new Repository();
            Product current = repo.Products
                .Where(p => p.ProductID == id).FirstOrDefault();
            if (current != null) {
                current.Name = value.Name;
                current.Price = value.Price;
                current.Category = value.Category;
            }
        }

        public void Delete(int id) {
            Repository repo = new Repository();
            Product product = repo.Products
                .Where(p => p.ProductID == id).FirstOrDefault();
            if (product != null) {
                repo.DeleteProduct(product);
            }
        }
    }
}
```

![image](img/sq.jpg) 提示 使用视图模型对象意味着为每个 Web 服务请求创建然后丢弃对象，这会让一些程序员觉得效率低下。我们的观点是，对于每个 ASP.NET 请求（`HttpRequest`、`HttpResponse`、`HttpContext` 等），对象都会被大量创建和销毁，而创建短生命周期对象正是 Web 应用程序的本质，垃圾回收器的工作就是清理它们。

`ProductView` 类是我们的视图模型类，它包含 `Product` 模型类定义的属性子集。（本章中我们不会使用 `Description` 属性，因此我们选择将其从视图模型中省略。）`ProductView` 类还包含一个构造函数和一个 `ToProduct` 方法，使得在这些类的实例之间切换变得容易。

我们已经更新了 `ProductController` 中的方法，以使用 `ProductView` 类。作为这些更改的结果，我们只对来自仓库的 `Product` 对象执行操作，而不是对模型绑定过程创建的对象执行操作。

![image](img/sq.jpg) 提示 我们还没有完全完成序列化。在第 41 章中，我们将展示如何使用 POST 请求调用 Web 服务。我们还将展示如何更新模型对象以支持 Web API 依赖的反序列化。

### 使用 Web 服务

我们已经创建了 Web 服务，并进行了一些基本测试。现在我们将创建一个更复杂的 Web Form，并以更有用的方式使用它来消费 Web 服务。我们创建了一个名为 `Data.aspx` 的 Web Form，其内容见清单 40-10。

***清单 40-10***. `Data.aspx` Web Form 的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Data.aspx.cs" Inherits="ClientDev.Data" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
```

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        th { text-align: left; border-bottom: thin solid black; }
        input[type=text][name=Price] { width: 75px; }
        input[type=text][name=Category] { width: 100px; }
        .error { color: red; }
    </style>
    <%: System.Web.Optimization.Scripts.Render("∼/bundle/jquery") %>
    <script src="Scripts/Data.js"></script>
    <script type="text/template" id="rowTemplate">
        <tr>
            <td>{ProductID}</td>
            <td><input type="text" name="Name" Value="{Name}"></td>
            <td><input type="text" name="Category" Value="{Category}"></td>
            <td><input type="text" name="Price" Value="{Price}"></td>
            <td>
                <button data-id={ProductID} data-action="update">更新</button>
                <button data-id={ProductID} data-action="delete">删除</button>
            </td>
        </tr>
    </script>
</head>
<body>
    <form id="form1" runat="server">
        <table id="dataTable">
            <thead>
                <tr>
                    <th>ID</th><th>名称</th><th>类别</th><th>价格</th>
                    <th></th>
                </tr>
            </thead>
            <tbody></tbody>
        </table>
    </form>
</body>
</html>
```

此 Web Form 包含一个 `table` 元素，我们将用它来容纳从 Web 服务获取的每个数据项的行。其中有一个用于 jQuery 的捆绑脚本引用，以及一个名为 `Data.js` 的脚本元素，我们将用它来包含此 Web Form 的页面特定 JavaScript 代码。

此外，还有一个 `script` 元素，其 `type` 属性设置为 `text/template`。这允许我们定义要为每个数据对象实例化的标记，而浏览器不会尝试解释或执行该元素的内容。在本例中，模板包含一个表格行的标记，其中每个属性对应一个单元格。`ProductID` 属性的单元格是只读的，但对于其他属性，我们使用了 `input` 元素，以便可以编辑数据并更新存储库。单元格的内容通过花括号中的属性名称设置，例如 `{Name}`，我们将用从 Web 服务获取的数据值替换这些内容。

![image](img/sq.jpg) `注意` 为了保持示例简单，我们将在本章中创建自己的基本模板系统。我们将在 `Data.js` 文件中添加相关代码，稍后就会定义该文件。在实际项目中我们通常不会这样做，我们建议您为应用程序寻找更好、更灵活的模板系统。有一些优秀的 JavaScript 模板包可供使用。我们使用的模板包叫做 jQuery Templates。可以在 `https://github.com/jquery/jquery-tmpl` 找到它。这个包的历史有点奇怪——微软向 jQuery 贡献了这个项目，它原本会成为官方的 jQuery 模板包。但在幕后发生了一些分歧，jQuery 决定创建自己的包，该包目前仍处于测试阶段。因此，我们使用的这个包并未得到积极开发，也不会再升级或修复，但它运行良好，我们使用起来非常顺手。如果您不愿意使用不受支持的代码（这是一个合理的担忧），那么还有许多其他好的替代方案。

我们将与 Web 服务交互并填充 Web Form 所渲染 HTML 的代码分离出来，放入一个名为 `Data.js` 的文件中，该文件已添加到 `Scripts` 文件夹。您可以在清单 40-11 中看到该 JavaScript 文件的内容。

## 清单 40-11. Script/Data.js 文件的内容

```javascript
(function () {
    String.prototype.format = function(dataObject) {
        return this.replace(/{(.+)}/g, function(match, propertyName) {
            return dataObject[propertyName];
        });
    };

    function getData() {
        $.getJSON("/api/product", null, displayData);
    };

    function displayData(data) {
        var target = $("#dataTable tbody");
        target.empty();
        var template = $("#rowTemplate");
        data.forEach(function (dataObject) {
            target.append(template.html().format(dataObject));
        });
        $(target).find("button").click(function (e) {
            $("*.errorMsg").remove();
            $("*.error").removeClass("error");
            var index = $(e.target).attr("data-id");
            if ($(e.target).attr("data-action") == "delete") {
                deleteData(index);
            } else {
                var productData = { productID: index };
                $(e.target).closest('tr').find('input')
                    .each(function (index, inputElem) {
                        productData[inputElem.name] = inputElem.value;
                    });
                updateData(index, productData);
            }
            e.preventDefault();
        });
    }

    function deleteData(index) {
        $.ajax({
            url: "/api/product/" + index,
            type: 'DELETE',
            success: getData
        });
    }

    function updateData(index, productData) {
        $.ajax({
            url: "/api/product/" + index,
            type: 'PUT',
            data: productData,
            success: getData,
            error: function (jqXHR, status, error) {
                var errorRow = $("button[data-id=" + index + "]").closest("tr");
                errorRow.find("*").addClass("error");
                var errData = JSON.parse(jqXHR.responseText);
                for (var i = 0; i < errData.length; i++) {
                    errorRow.after("<tr class='errMsg error'><td/><td colspan=3>"
                        + errData[i] + "</td></tr>");
                }
            }
        });
    }

    $(document).ready(function () {
        getData();
    });
})();
```

![image](img/sq.jpg) **注意** 正如我们在本章开头所解释的，我们没有足够的篇幅来解释如何编写 JavaScript 代码。如果您还不熟悉 JavaScript，可以跳过本节，将代码视为一个黑盒。您无需理解客户端代码，也能知道如何使用 Web API 创建 Web 服务。

我们首先为字符串类型定义了一个 `format` 函数，用于将模板中的 `{Name}` 部分替换为对象中的属性值。这就是我们在 Web Form 中实例化模板的方式。

`getData` 函数使用 Ajax 调用 `ProductController` 类中定义的 `Get` 方法。`displayData` 函数接收这些数据，并使用模板将其显示在 Web Form 中定义的 `table` 元素中。`deleteData` 函数使用 Ajax 发送 HTTP DELETE 请求（该请求将针对控制器中的 `Delete` 方法），而 `updateData` 方法则发送 PUT 请求（针对控制器的 `Put` 方法）。当 Ajax 请求成功时，`deleteData` 和 `updateData` 函数会调用 `getData` 方法来刷新接收到的数据。在实际项目中你不会这样做，因为这会向服务器发出额外的请求，但我们希望保持示例简单，并绝对确保我们的 HTML 标记能准确反映存储库中的数据。

您可以通过启动应用程序并请求 `Data.aspx` Web Form 来查看我们创建的效果。一旦 Web Form 生成的 HTML 加载完毕，浏览器将执行我们的 JavaScript 代码。这将导致调用 `getData` 方法，并将返回的数据以简单的表格布局显示出来，如图 图 40-2 所示。

![9781430242543_Fig40-02.jpg](img/9781430242543_Fig40-02.jpg)

图 40-2

### 使用 Web 服务获取应用程序数据

您可以通过点击某个 `Delete` 按钮从存储库中移除项目，或者通过编辑某个 `input` 元素的值并点击 `Update` 来进行更改。存储库中的数据仅在应用程序停止或重启前保持持久化，届时您所做的任何更改都将被撤销。

### 处理模型验证错误

如果您仔细查看 `Data.js` 文件中的 JavaScript 代码，您会注意到 `updateData` 函数使用了 Ajax 请求的 `error` 配置属性来指定一个在返回错误时应调用的函数。我们添加此代码是为了演示模型绑定的使用对 Web 服务的影响，以及当用户提供的数据无法通过验证时，我们如何利用 Web 服务向客户端返回错误消息。在清单 40-12 中，您可以看到我们对 `ProductController` 类所做的更改。

***清单 40-12***。向 `ProductController.cs` 文件添加对模型绑定错误的支持

### 处理事件验证

我们可以通过返回一个 `HttpResponseMessage` 对象来控制 Web API 控制器方法发回的状态码。我们通过 `Request.CreateResponse` 属性创建此类的实例，传入一个来自 `HttpStatusCode` 枚举的值，以及一个可选的、作为 JSON 发送到响应正文中的对象。

我们使用 `ModelState.IsValid` 属性（在第 34 章中描述过）来检查是否存在绑定错误。如果存在，我们返回一个 `BadRequest` 状态码（即数字代码 `400`），并包含一个模型绑定错误数组。我们必须自己构建错误数组，因为 JSON 格式化程序无法序列化 `ModelState` 对象。

`400` 错误代码会触发 `Scripts/Data.js` 文件中 `updateData` 函数的 `error` 处理程序，该处理程序会向用户发出问题警告。我们尚未对 `ProductView` 视图模型类应用任何验证属性，因此在此示例中触发模型绑定错误的唯一方法是为 `Price` 属性提供一个非数值。要查看其工作原理，请启动应用程序并请求 `Data.aspx` Web 窗体。在某个 `Price` 字段中输入 `five`，然后点击关联的 `Update` 按钮。Web 服务将报告绑定错误，产生如图 图 40-3 所示的效果。

![9781430242543_Fig40-03.jpg](img/9781430242543_Fig40-03.jpg)

图 40-3。向用户显示模型绑定错误

从 Web 服务获取数据最常见的用途之一是填充控件——当在富 UI 和服务器端 HTML 控件上执行此操作时，可能会触发 ASP.NET 一项称为*事件验证*的功能问题。为了演示该问题，我们创建了一个名为 `EventValidationDemo.aspx` 的 Web 窗体，您可以在清单 40-13 中看到其内容。

***清单 40-13***。`EventValidationDemo.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="EventValidationDemo.aspx.cs" Inherits="ClientDev.EventValidationDemo" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style> div { margin-bottom: 10px; } </style>
    <%: System.Web.Optimization.Scripts.Render("~/bundle/jquery") %>
    <script>
        $(document).ready(function () {
            var targetElem = $("#nameSelect");
            targetElem.attr("disabled", "true");
            $.ajax({
                url: "/api/product",
                type: "GET",
                success: function (data) {
                    for (var i = 0; i < data.length; i++) {
                        $("<option>" + data[i].Name
                            + "</option>").appendTo("#nameSelect");
                    }
                    targetElem.removeAttr("disabled");
                }
            });
        });
    </script>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <asp:DropDownList ID="nameSelect" runat="server">
                <asp:ListItem>All</asp:ListItem>
            </asp:DropDownList>
            <button type="submit">Submit</button>
        </div>
        <div>
            Control value: <span id="controlValue" runat="server"></span>
        </div>
        <div>
            Form value: <span id="formValue" runat="server"></span>
        </div>
    </form>
</body>
</html>
```

此 Web 窗体包含一个 `DropDownList` 控件，我们将使用它让用户选择产品。`DropDownList` 控件最初包含一个项目 `All`，我们使用 Ajax 请求来补充从 Web 服务获取的控件值。我们定义了两个服务器端 `span` 元素，用于反映 `DropDownList` 控件所表达的选择以及作为请求一部分发送的表单数据。您可以在清单 40-14 中看到我们如何设置 `span` 元素的内容，该清单显示了代码隐藏文件的内容。

***清单 40-14***。`EventValidationDemo.aspx.cs` 文件的内容

```
using System;

namespace ClientDev {
    public partial class EventValidationDemo : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            controlValue.InnerText = nameSelect.SelectedValue;
            formValue.InnerText = Request.Form["nameSelect"];
        }
    }
}
```

要查看该问题，请启动应用程序并请求 `EventValidationDemo.aspx` Web 窗体。Web 窗体生成的 HTML 将被加载，我们的 jQuery 代码将执行 Ajax 请求并用值填充 `select` 元素。（`select` 元素由 `DropDownList` 控件生成，如第 36 章所述。）

```
public HttpResponseMessage Put(int id, [FromBody] ProductView value) {
    if (ModelState.IsValid) {
        Repository repo = new Repository();
        Product current = repo.Products
            .Where(p => p.ProductID == id).FirstOrDefault();
        if (current != null) {
            current.Name = value.Name;
            current.Price = value.Price;
            current.Category = value.Category;
        }
        return Request.CreateResponse(HttpStatusCode.OK);
    } else {
        List<string> errors = new List<string>();
        foreach (var state in ModelState) {
            foreach (var error in state.Value.Errors) {
                errors.Add(error.ErrorMessage);
            }
        }
        return Request.CreateResponse(HttpStatusCode.BadRequest, errors);
    }
}
```

确保选中 `All` 并点击 `Submit` 按钮。一切正常，`span` 元素报告表单值和控件值均为 `All`。现在，使用 `select` 元素显示的任何其他值重复此过程。您将看到一个类似于图 40-4 中所示的错误。

![9781430242543_Fig40-04.jpg](img/9781430242543_Fig40-04.jpg)

图 40-4。触发事件验证问题

事件验证功能旨在防止恶意用户通过构造包含意外值的请求将意外值注入应用程序。我们的 `DropDownList` 控件仅配置了 `All` 值，因此任何其他值在 ASP.NET 看来都像是一次注入尝试。ASP.NET 不会将该值传递给控件从而使应用程序面临风险，而是显示图 40-4 中所示的错误消息。

### 禁用事件验证

解决此问题的第一种方法是禁用事件验证，我们可以通过 `Page` 指令来实现，如清单 40-15 所示。

***清单 40-15***. 在 `EventValidationDemo.aspx` 文件中禁用事件验证

```
...
<%@ Page Language="C#" AutoEventWireup="true" EnableEventValidation="false"
    CodeBehind="EventValidationDemo.aspx.cs" Inherits="ClientDev.EventValidationDemo" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
...
```

将 `EnableEventValidation` 属性设置为 `false` 会禁用 Web 窗体中所有控件的验证，并防止在接收到意外值时显示错误。然而，这只是一个部分解决方案，因为富 UI 控件无法表达它们未配置的选项。您可以通过启动应用程序，请求 `EventValidationDemo.aspx` Web 窗体，并选择除 `All` 之外的任何值来看到这一点。提交表单时，您将看到如图 40-5 所示的结果。

![9781430242543_Fig40-05.jpg](img/9781430242543_Fig40-05.jpg)

图 40-5. 选择控件未配置的值的效果

控件将重置为显示 `All` 值，并报告这是用户选择的值，尽管浏览器提交了一个完全不同的值。事件验证已被禁用，但底层控件的固有限制仍然显现出来。

### 替换控件

事件验证的想法很好，但其实现来自客户端代码更为简单的时代。如果您想修改表单元素的内容并在提交表单时捕获新值，则必须使用常规的 HTML 元素。在清单 40-16 中，您可以看到我们如何更新 `EventValidationDemo.aspx` 文件，移除了 `DropDownList` 控件和显示 `SelectedValue` 属性的 `span` 元素。

***清单 40-16***. 在 `EventValidationDemo.aspx` 文件中应用文字 `select` 元素

```
<%@ Page Language="C#" AutoEventWireup="true" EnableEventValidation="true"
    CodeBehind="EventValidationDemo.aspx.cs" Inherits="ClientDev.EventValidationDemo" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style> div { margin-bottom: 10px; } </style>
    <%: System.Web.Optimization.Scripts.Render("~/bundle/jquery") %>
    <script>
        $(document).ready(function () {
            var targetElem = $("#nameSelect");
            targetElem.attr("disabled", "true");
            $.ajax({
                url: "/api/product",
                type: "GET",
                success: function (data) {
                    for (var i = 0; i < data.length; i++) {
                        $("<option>" + data[i].Name
                            + "</option>").appendTo("#nameSelect");
                    }
                    targetElem.removeAttr("disabled");
                }
            });
        });
    </script>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <select id="nameSelect" runat="server">
                <option>All</option>
            </select>
            <button type="submit">Submit</button>
        </div>
        <div>Form value: <span id="formValue" runat="server"></span></div>
    </form>
</body>
</html>
```

在清单 40-17 中，您可以看到我们如何更新代码隐藏类以适应这一变化。

***清单 40-17***. 更新 `EventValidationDemo.aspx.cs` 文件

```
using System;

namespace ClientDev {
    public partial class EventValidationDemo : System.Web.UI.Page {
        protected void Page_LoadComplete(object sender, EventArgs e) {
            formValue.InnerText = Request.Form["nameSelect"];
        }
    }
}
```

现在，用户选择反映了通过 Ajax 所做的添加——尽管代价是失去了内置的保护，无法防止用户构造自己的请求以尝试向应用程序注入意外值。

### 综合运用

为了结束本章，我们将向您展示如何在使用 Web API 功能时，利用 Ajax 来发挥模型绑定属性的优势。在清单 40-18 中，您可以看到我们如何在 `ProductController` 类中创建了 `Get` 方法的另一个定义。这个新方法接受一个带有 `Form` 属性注释的参数，并使用它按类别过滤产品。

![image](img/sq.jpg) **提示** 请注意，我们没有将 `categoryFilter` 参数设为可选。这是因为 Web API 控制器类中的每个方法都必须有独立的签名，即方法名和参数的组合。可选参数会与不带参数的 `Get` 方法产生冲突。当 ASP.NET 无法判断请求针对的是哪个方法时，就会导致错误。

***清单 40-18***. 向 `ProductController.cs` 文件添加方法

```
...
public IEnumerable<ProductView> Get([System.Web.ModelBinding.Form]
    string categoryFilter) {

    if (categoryFilter == null || categoryFilter == "All") {
        return Get();
    } else {
        return new Repository().Products
            .Where(p => p.Category == categoryFilter)
            .Select(p => new ProductView(p));
    }
}
...
```

我们可以利用模型绑定属性，使用 `data` 配置属性为发送到 Web 服务的 Ajax 请求添加 `categoryFilter` 表单值。为了演示这一点，我们创建了一个名为 `ModelBinding.aspx` 的 Web 窗体，其内容如清单 40-19 所示。

### 清单 40-19. `ModelBinding.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="ModelBinding.aspx.cs" Inherits="ClientDev.ModelBinding" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <%: System.Web.Optimization.Scripts.Render("~/bundle/jquery") %>
    <script>

        function getData() {
            $.ajax({
                url: "/api/product",
                type: "GET",
                data: {
                    categoryFilter: $("#category").val()
                },
                success: function (data) {
                    var list = $("#list");
                    list.empty();
                    for (var i = 0; i < data.length; i++) {
                        list.append("<li>" + data[i].Name + "</li");
                    }
                }
            });
        }

        $(document).ready(function () {
            getData();
            $("#category").change(getData);
        });
    </script>

</head>
<body>
    <form id="form1" runat="server">
        <div>
            Category:
            <select id="category">
                <option>All</option>
                <option>Watersports</option>
                <option>Soccer</option>
                <option>Chess</option>
            </select>
        </div>
        <div>
            <ol id="list"></ol>
        </div>
    </form>
</body>
</html>
```

我们定义了一个包含一些类别的 `select` 元素，以及一个 `ol` 列表，用于显示从 jQuery 代码从存储库获取的 `ProductValue` 对象中的 `Name` 属性值列表。我们作为 Ajax 请求的一部分，从 `select` 元素中为 `categoryFilter` 表单值提供一个值。这使我们能够过滤显示的数据。

您可以通过启动应用程序、请求 `ModelBinding.aspx` Web 表单并从 `select` 元素中选择值来查看效果，如图 40-6 所示。（此示例没有提交按钮。当 `select` 元素的 `value` 发生变化时，我们使用 jQuery 来更新显示的数据。）

![9781430242543_Fig40-06.jpg](img/9781430242543_Fig40-06.jpg)

**图 40-6** 在 Ajax 请求中使用模型绑定

![image](img/sq.jpg) **提示** 数据变化非常快，给人的印象是数据是在客户端进行过滤。如果您使用我们在第 39 章中展示的请求分析技术，您将能够看到每次 `select` 元素的 `value` 发生变化时，都会发送一个新的 Ajax 请求。

### 总结

在本章中，我们向您展示了如何使用 Web API 创建 Web 服务，以及如何使用 jQuery 创建 Ajax 请求来消费该服务。我们强调了在第 34 章中展示的模型绑定技术如何应用于 Web 服务。在第 41 章中，我们将讨论一个相关主题：客户端验证。