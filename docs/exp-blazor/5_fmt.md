# 五、Blazor 托管

前几章介绍了一种在服务器端运行的 Blazor 和一种在浏览器中运行的 Blazor。本章将介绍 Blazor 的托管类型，它本质上是结合 `web api` 项目的客户端 Blazor。

## 默认模板概述

像其他类型的 Blazor 一样，这个也有自己的模板。然而，它的大小和结构都要复杂得多。

### 总体结构

Blazor 托管项目的结构相当复杂；对我们来说幸运的是，模板中的一切都被处理好了。本质上，您有一个 `API` 项目、客户端项目和一个共享程序集。NET 标准库来保存共享数据模型。同样需要注意的是，客户端项目是由 `API` 项目提供服务的，而不是相反。

![img/487978_1_En_5_Fig1_HTML.jpg](img/487978_1_En_5_Fig1_HTML.jpg)
图 5-1 解决方案中的客户端 Blazor 项目

图 [5-1](#Fig1) 显示了解决方案的第一部分，在本例中称为客户端，它基本上是客户端 Blazor 模板。

![img/487978_1_En_5_Fig2_HTML.jpg](img/487978_1_En_5_Fig2_HTML.jpg)
图 5-2 解决方案中的服务器端 Blazor 项目

图 [5-2](#Fig2) 显示了解决方案中的 `web api` 项目。它将被用作客户端项目的后端部分。

![img/487978_1_En_5_Fig3_HTML.jpg](img/487978_1_En_5_Fig3_HTML.jpg)
图 5-3 共享库。解决方案中的 net 标准项目

如您所见(图 [5-3](#Fig3) )，托管项目包含与客户端模板相同的客户端部分模板。对于默认模板示例，服务器部件有一个简单的控制器。最后，共享库有一个样本模型。请注意，库总是要有一个类才能工作。

```cs
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.ResponseCompression;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Newtonsoft.Json.Serialization;
using System.Linq;

namespace BlazorApp1.Server
{
    public class Startup
    {
         public void ConfigureServices(IServiceCollection services)
        {
            services.AddMvc().AddNewtonsoftJson();
            services.AddResponseCompression(opts =>
            {
                opts.MimeTypes = ResponseCompressionDefaults.MimeTypes.Concat(
                    new[] { "application/octet-stream" });
            });
        }

        public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
        {
            app.UseResponseCompression();

            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
                app.UseBlazorDebugging();
            }

            app.UseStaticFiles();
            app.UseClientSideBlazorFiles<Client.Startup>();

            app.UseRouting();

            app.UseEndpoints(endpoints =>
            {
                endpoints.MapDefaultControllerRoute();
                endpoints.MapFallbackToClientSideBlazor<Client.Startup>("index.html");
            });
        }
    }
}
```
清单 5-1 `Startup.cs`

清单 [5-1](#PC1) 展示了默认模板项目中的 `Startup.cs` 文件；它是在生成时显示的。

```cs
using Microsoft.AspNetCore.Components.Builder;
using Microsoft.Extensions.DependencyInjection;

namespace BlazorApp1.Client
{
    public class Startup
    {
        public void ConfigureServices(IServiceCollection services)
        {
        }

        public void Configure(IComponentsApplicationBuilder app)
        {
            app.AddComponent<App>("app");
        }
    }
}
```
清单 5-2 `Startup.cs` for client

如前所述，客户端来自服务器端。因此，我们需要从服务器端的 `Startup.cs` 开始。首先，在 `ConfigureService`(参见清单 [5-2](#PC2) )中，您会注意到许多与 `API` 相关的东西，这是因为本质上它是一个 `API`。Blazor 部分从 `Configure` 方法开始，在这里可以找到 `UseClientSideBlazorFiles` 这就是启动客户端启动的原因，我们稍后将回到这一点。另一个重要的部分是端点——`MapDefaultControllerRoute` 基本上负责 `API` 路由，然后 `MapFallbackToClientSideBlazor` 将处理页面路由。我们还在 `UseBlazorDebugging` 中添加了 Blazor 调试，这不是强制性的。最好不要在这里做任何更改，但是如果您确实要将 `Startup.cs` 更改为另一个名称，请确保在两个地方都进行了更改。如您所见，托管的客户端部分与您在客户端模板中找到的完全相同。

### 清理模板

Visual Studio 中的模板非常有用，可以为您节省大量时间。尽管如此，模板包含示例和其他您不需要的内容。所以现在你将看到如何安全地清理它。

为了更好地理解这一点，我们有两个项目:一个包含默认内容，另一个只包含您需要的内容。

![img/487978_1_En_5_Fig4_HTML.jpg](img/487978_1_En_5_Fig4_HTML.jpg)
图 5-4 解决方案中的客户端 Blazor 项目

图 [5-5](#Fig5) 显示了服务器端项目。

![img/487978_1_En_5_Fig5_HTML.jpg](img/487978_1_En_5_Fig5_HTML.jpg)
图 5-5 解决方案中的服务器端 Blazor 项目

图 [5-6](#Fig6) 显示了共享库。net 标准项目。

![img/487978_1_En_5_Fig6_HTML.jpg](img/487978_1_En_5_Fig6_HTML.jpg)
图 5-6 共享库。解决方案中的 net 标准项目

图 [5-7](#Fig7) 为清洗后的模板。

![img/487978_1_En_5_Fig7_HTML.jpg](img/487978_1_En_5_Fig7_HTML.jpg)
图 5-7 清洁的模板

你可能已经注意到了，初始模板(图 [5-4](#Fig4) 、 [5-5](#Fig5) 和 [5-6](#Fig6) )充满了大量不必要的文件和代码。就文件而言，只需查看清理后的模板(图 [5-7](#Fig7) )并删除所有不必要的模板即可获得结果。

清理完文件后，代码在很大程度上由您决定。`Index.razor` 确实需要清理，因为它包含调查提示组件(`SurveyPromt.razor` ),该组件此时将不再存在。除此之外，您应该彻底清理 `MainLayout.razor`，因为您很可能需要定制它，从头开始会快很多。

## 导航

# hosted Blazor 中的导航工作方式

hosted Blazor 中的导航工作方式与服务器端或客户端相同，毕竟主机是客户端 Blazor 的一部分，也是 api 项目的一部分。然而，有一个很大的区别，或者更确切地说，是一些值得关注的东西。api 和 pages 部分将在同一个域下运行；因此，路由是共享的，可能会出现冲突。显然，为了避免这种情况，你不能简单地为两件事设置相同的路线。但是说起来容易做起来难，所以让我们来看看一些可能的结构。

![img/487978_1_En_5_Fig8_HTML.jpg](img/487978_1_En_5_Fig8_HTML.jpg)

图 5-8 项目的客户部分

图 [5-8](#Fig8) 显示了客户端 Blazor 部分，有两个测试页面。此外，模板已经清理干净，准备工作。

![img/487978_1_En_5_Fig9_HTML.jpg](img/487978_1_En_5_Fig9_HTML.jpg)

图 5-9 项目的 API 部分

对于这个例子，我们已经清理了模板(见图 [5-9](#Fig9) )在客户端部分设置了两个页面。对于服务器部分，我们只需要一个控制器。

```cs
using Microsoft.AspNetCore.Mvc;

namespace BlazorApp1.Server.Controllers
{
    public class TestController : Controller
    {
        [Route("conflictedroute")]
        public string conflictedroutemethod()
        {
            return "test";
        }

    }
}
```

`Listing 5-4 Test controller`

```cs
@page "/conflictedroute"

<p>test page</p>
```

`Listing 5-3 Page with conflicted route`

首先，你可以看到 `TestPage.razor` 的路由和测试控制器的路由之间的冲突(见清单 [5-3](#PC3) ， [5-4](#PC4) )。这不会导致错误，但控制器路由将优先。

```cs
@page "/secondtestpage"

<p>Second test page</p>
```

`Listing 5-5 Second test page`

避免这种情况的最好方法是创建一个命名系统。命名页面真正合理的方法是在 route 的末尾添加单词“page”(参见清单 [5-5](#PC5) )。

## API 调用

在 JavaScript 中，你只有一种方法来发出请求，当然还有成百上千的第三方实现，而在 c# 中，至少有三种主要的方法。在我们开始之前，我们将在后端准备一些路线来测试这些方法。

![img/487978_1_En_5_Fig10_HTML.jpg](img/487978_1_En_5_Fig10_HTML.jpg)

图 5-10 示例项目的共享库

```cs
namespace BlazorApp1.Shared
{
    public class TestObject
    {
            public int a { get; set; }
            public string b { get; set; }
            public double c { get; set; }

    }
}
```

`Listing 5-6 Test object model`

首先，我们为将要发布和检索的数据创建一个共享模型(见图 [5-10](#Fig10) 和清单 [5-6](#PC6) );您将看到客户端是如何工作的。正如您在代码中看到的，我们只有三个属性，具有三种不同的基本数据类型。

![img/487978_1_En_5_Fig11_HTML.jpg](img/487978_1_En_5_Fig11_HTML.jpg)

图 5-11 解决方案的 Web api 部分

```cs
using Microsoft.AspNetCore.Mvc;

namespace BlazorApp1.Server.Controllers
{
    public class TestController : Controller
    {
        [Route("api/test1")]
        public string Test1()
        {
            return "response 1";
        }

        [Route("api/test2")]
        public Shared.TestObject Test2()
        {
            return new Shared.TestObject() { a = 5, b = "test string", c = 0.5 };
        }

        [Route("api/test3")]
        public Shared.TestObject Test3([FromBody]Shared.TestObject tobj)
        {
            tobj.a += 15;
            tobj.b += " works and uses header: " + Request.Headers["headervalue"];
            tobj.c = 15;
            return tobj;
        }

        [Route("api/test4")]
        public Shared.TestObject Test4([FromForm]Shared.TestObject tobj)
        {
            tobj.a = 15;
            tobj.b += " works and uses header: " + Request.Headers["headervalue"];
            tobj.c = 15;
            return tobj;
        }
    }
}
```

`Listing 5-7 Test controller`

在控制器中(参见清单 [5-7](#PC7) )，我们有四个基本路由用于客户端的不同类型的调用。第一个简单地返回一个字符串；我们需要这样做，因为你获取一个字符串的方式不同于其他对象。在第二个例子中，我们将让 JSON 对象在响应时返回给我们。最后，第三个和第四个是相同的，它们将根据请求读取我们的对象，并在响应时返回它的修改版本。我们需要两条路线来做同一件事的原因是，我们想测试应用/JSON 和表单数据的提交方式。

![img/487978_1_En_5_Fig12_HTML.jpg](img/487978_1_En_5_Fig12_HTML.jpg)

图 5-12 带有 http 请求页面的项目

我们的客户端部分包含几个页面(见图[5-12](#Fig12))–`simplerequestpage.razor` 和 `ComplexRequestPage.razor`。在其中一个页面中，我们将尝试最简单和最有效的方法在 Blazor 上进行 API 调用，另一个页面将探索一个更复杂的选项。

```cs
@page "/"

<p> <NavLink href="complexrequestpage">complex request page</NavLink></p>
<p><NavLink href="simplerequestpage">simple request page</NavLink></p>
```

`Listing 5-8 Main page with navigation links`

在 `Index.razor` 中(参见清单 [5-8](#PC8) )，我们只需要两个导航元素就可以到达我们的页面。

### jsonfull 道

此选项允许您直接发送对象，以及将它们检索到您的对象。不需要额外的转换，但这种方法有一些限制。

```cs
try
        {

            testouput = await http.GetJsonAsync("api/test1");
        }
        catch (Exception e)
        {

            testouput = e.Message;
        }
```

`Listing 5-10 Api call`

## Blazor 中的 HttpClient 使用

正如您所看到的（清单 [5-9](#PC9)），我们在服务器部分为我们的三个路由提供了三种方法。首先，当然，我们为页面声明路由，之后，我们需要注入我们的 `HttpClient`，这将完成所有与 API 相关的工作。首先，让我们看一下 `GetTest` 方法，这可能看起来是最简单的方法，但是您必须小心使用它。当你有一个字符串时，你需要使用 `GetStringAsync` 来检索它。虽然看起来可以实现 `GetJsonAsync`，就像在其他方法中显示的那样，但实际上不可能。您可以通过用提供的代码（清单 [5-10](#PC10)）更改 `GetTest` 方法中的代码来尝试一下。此外，在 `try/catch` 语句中处理错误总是一个好主意，因为没有其他方法来检查故障。

我们的下一个选择是 `GetJsonAsync`，这就是共享模型发挥作用的地方。正如你在代码中看到的，我们有一个名为 `tobj` 的变量——这是我们的 `TestObject` 模型。对象中的变量显示在 HTML 段落中，以便我们看到结果。在 `GetTest1` 中，我们简单地分配 `GetJsonAsync` 方法的返回，它只需要我们提供返回类型和路由作为参数。稍后，我们将探索它的缺点，但是您也将看到在编码方面它是多么有效。最后，在 `GetTest2` 中，我们有一个 post 请求，它返回相同的 `TestObject` 类型。使用 `PostJsonAsync` 可以节省更多的时间，因为您不需要转换任何内容、建立许多变量以及执行其他繁琐的任务。

这种做法最大的缺点可能是，您不能为每个请求设置头。因此，您要么必须构建单独的 http 客户端并添加不同的默认头，要么简单地发送所有请求的所有头。在我们的例子中，我们有一个默认的头，它随基于 Json 的请求返回。您可以在 `OnInitializedAsync` 覆盖中找到它。此外，构建一个或几个具有不同头集的全局 http 客户端可能是个好主意。如果您决定在 .NET 标准类库中这样做，您将需要使用命名空间为 `Microsoft.AspNetCore.Components` 的语句进行声明。

```cs
@page "/simplerequestpage"
@inject HttpClient http
<p><button @onclick="@(async () => await GetTest())">get test</button></p>
<p><button @onclick="@(async () => await GetTest1())">get test with object</button></p>
<p><button @onclick="@(async () => await GetTest2())">post test</button></p>
<p>@testouput</p>
<p>@tobj.a</p>
<p>@tobj.b</p>
<p>@tobj.c</p>

@code  {
    string testouput;
    BlazorApp1.Shared.TestObject tobj = new BlazorApp1.Shared.TestObject();

    protected override Task OnInitializedAsync()
    {
        http.DefaultRequestHeaders.Add("headervalue", "tst");
        return base.OnInitializedAsync();
    }

    async Task GetTest()
    {
        try
        {

            testouput = await http.GetStringAsync("api/test1");
        }
        catch (Exception e)
        {

            testouput = e.Message;
        }
    }

    async Task GetTest1()
    {
        tobj = await http.GetJsonAsync<BlazorApp1.Shared.TestObject>("api/test2");
    }

    async Task GetTest2()
    {
        tobj = await http.PostJsonAsync<BlazorApp1.Shared.TestObject>("api/test3", tobj);
    }
}
```

### HTTP 客户端操作

现在我们知道了简单有效的方法，我们将看看另一个选项。如果您需要检查响应的状态，使用除 `Application/JSON` 之外的类型体，或者如果您需要处理每个请求的 cookies 和定制头，这将非常有用。

```cs
@page "/complexrequestpage"
@inject HttpClient http

<p><button @onclick="@(async () => await GetTest1())">get test with object</button></p>
<p><button @onclick="@(async () => await GetTest2())">post test</button></p>

<p>@tobj.a</p>
<p>@tobj.b</p>
<p>@tobj.c</p>

@code  {

    BlazorApp1.Shared.TestObject tobj = new BlazorApp1.Shared.TestObject();

    async Task GetTest1()
    {
        tobj = await http.GetJsonAsync<BlazorApp1.Shared.TestObject>("api/test2");
    }

    async Task GetTest2()
    {
        var msg = new HttpRequestMessage(HttpMethod.Post, "api/test4");
        msg.Headers.Add("headervalue", "tst");
        var formdt = new MultipartFormDataContent();
        formdt.Add(new StringContent(tobj.a.ToString()), "a");
        formdt.Add(new StringContent(tobj.b), "b");
        formdt.Add(new StringContent(tobj.c.ToString()), "c");
        msg.Content = formdt;

        var resp = await http.SendAsync(msg);
        if (resp.IsSuccessStatusCode)
        {
        var result = System.Json.JsonObject.Parse(await resp.Content.ReadAsStringAsync());
        tobj.a = result["a"];
        tobj.b = result["b"];
        tobj.c = result["c"];
        }

    }
}
```

我们的代码（见清单 [5-11](#PC11)）在这种情况下提供了两种方法；第一个是 `GetTest1`，它简单地检索一个对象，让我们使用这个简单的选项进行测试。下一个，`GetTest2`，是一切变得有趣的地方。在这种情况下，我们将在 `HttpClient` 中使用 `SendAsync` 方法，它要求我们提供一个请求消息。最初，您通过为消息提供 HTTP 方法和路由来构造请求消息。如果您需要调用第三方 API，只需使用完整的 URL。在初始构造之后，我们可以为这个特定的请求添加一个头。这里有趣的部分是内容；您可以在 `StreamContent`、`StringContent`、`ByteArrayContent`、`FormUrlEncodedContent` 和 `MultipartFormDataContent` 之间进行选择。在这种情况下，我们将使用表单数据内容，它可以包含任何其他内容类型的键/值对。如果你需要上传文件，这是非常有用的，你可以使用流或者字节数组。然后，内容被简单地分配给消息中的内容属性。在我们得到所有这些之后，我们可以发送请求并得到响应消息。在响应消息中，您可以获得很多信息——状态、内容、标题等等。在本例中，我们测试了一个内置属性 `IsSuccessStatusCode`，它检查响应状态是否为 200。如果成功了，我们就可以获取内容并以字符串的形式读取它。之后，我们需要将它转换成某个对象，正如您已经看到的 `GetJsonAsync` 或 `PostJsonAsync`，这将容易得多。最后，如果您想要快速简单的东西，您可以使用基于 JSON 的方法，如果您想要更彻底的东西，您可以选择 `SendAsync` 路线。

### 例子

这个例子将涵盖您之前所学的几乎所有内容，当然包括 API 调用。您可以称之为商店管理系统，在这里我们将能够创建一个用户，创建一个产品，删除一个产品，然后从买家和产品列表中创建一个购买。

![img/487978_1_En_5_Fig13_HTML.jpg](img/487978_1_En_5_Fig13_HTML.jpg)

图 5-13 示例项目的 Web API 和共享库

与 Blazor 托管的项目一样，我们首先要设置我们的后端部分（见图 [5-13](#Fig13)）。此外，我们将建立在控制器中使用的共享模型。

```cs
using System;
using System.Collections.Generic;

namespace BlazorApp1.Shared
{
    public class PurchaseModel
    {
        public string id { get; set; }

        public DateTime datecreated { get; set; }

        public List<string> products { get; set; }
        public string buyer { get; set; }
    }
}
```

清单 5-14 `PurchaseModel`

```cs
namespace BlazorApp1.Shared

{
    public class ProductModel
    {
        public string id { get; set; }

        public string name { get; set; }
        public string description { get; set; }

        public double value { get; set; }
        public bool available { get; set; }
    }
}
```

清单 5-13 `ProductModel`

```cs
namespace BlazorApp1.Shared
{
    public class BuyerModel
    {
        public string id { get; set; }

        public string name { get; set; }

        public decimal totalspent { get; set; }
    }
}
```

清单 5-12 `BuyerModel`

首先，我们需要建立将在客户机和服务器部分之间共享的模型。首先，我们有我们的买家模型（清单 [5-12](#PC12)），其中包含买家的 `id`、姓名和总花费。第二个模型是针对产品的（列表 [5-13](#PC13)），这也是非常基本的；这里重要的部分是 `available` 变量，因为我们希望能够删除产品，但是统计数据仍然依赖于此。比较复杂的是购买（上市 [5-14](#PC14)）车型；这里我们有一个在那次购买中购买的产品列表，但是它们被存储为字符串而不是完整的对象。你应该总是像那样存储它，尤其是在数据库中；否则，它会变得非常低效。

```cs
using System.Collections.Generic;

namespace BlazorApp1.Server
{
    public class FakeDatabase
    {
        public static List<Shared.BuyerModel> buyers = new List<Shared.BuyerModel>();
        public static List<Shared.ProductModel> products = new List<Shared.ProductModel>();
        public static List<Shared.PurchaseModel> purchases = new List<Shared.PurchaseModel>();
    }
}
```

清单 5-15 `FakeDatabase`

由于我们正在学习 Blazor，而不是数据库交互，我们有一个简单的模拟数据库（清单 [5-15](#PC15)）设置，它基本上只有三个静态列表变量，包含三个不同的模型。

```cs
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;

namespace BlazorApp1.Server.Controllers
{
    public class BuyerController : Controller
    {
        [Route("api/getbuyerlist")]
        public Task<List<string>> GetAllBuyers()
        {
            var templist = new List<string>();
            foreach (var item in FakeDatabase.buyers)
            {
                templist.Add(item.id);
            }
            return Task.FromResult(templist);
        }

        [Route("api/getbuyerdetails")]
        public Task<Shared.BuyerModel> GetDetailsForSingleBuyer(string id)
        {
            return Task.FromResult(FakeDatabase.buyers.Where(x => x.id == id).ToArray()[0]);
        }

        [Route("api/createbuyer")]
        public Task<bool> CreateBuyer([FromBody]Shared.BuyerModel buyer)
        {
            try
            {
                FakeDatabase.buyers.Add(buyer);
                return Task.FromResult(true);
            }
            catch
            {
                return Task.FromResult(false);
            }
        }

    }
}
```

清单 5-16 `BuyerController`

## 控制器与页面

第一个控制器（列表 [5-16](#PC16)）都是关于买方的；我们这里只有三条路线。第一个将获得买家列表，第二个将获得商品的详细信息。我们将这两者分开的原因是因为大多数情况下，您只想显示一组记录。当然，还有其他的方法；你也可以在数据库中直接限制和跳过，但这是更有效的方法之一。最后，我们有一个允许我们创建买家的路线。注意它是如何从请求体中取出一个模型，然后简单地将其插入到数据库中的。

```cs
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;

namespace BlazorApp1.Server.Controllers
{
    public class ProductController : Controller
    {
        [Route("api/getproductlist")]
        public Task<List<string>> GetAllproducts()
        {
            var templist = new List<string>();
            foreach (var item in FakeDatabase.products)
            {
                if (item.available)
                {
                    templist.Add(item.id);
                }

            }
            return Task.FromResult(templist);
        }

        [Route("api/getproductdetails")]
        public Task<Shared.ProductModel> GetDetailsForSingleProduct(string id)
        {
            return Task.FromResult(FakeDatabase.products.Where(x => x.id == id).ToArray()[0]);
        }

        [Route("api/createproduct")]
        public Task<bool> CreateProduct([FromBody]Shared.ProductModel product)
        {
            try

            {
                FakeDatabase.products.Add(product);
                return Task.FromResult(true);
            }
            catch
            {
                return Task.FromResult(false);
            }
        }

        [Route("api/removeproduct")]
        public Task<bool> CreateProduct(string id)
        {
            try
            {
                FakeDatabase.products.Find(x => x.id == id).available = false;
                return Task.FromResult(true);
            }
            catch
            {
                return Task.FromResult(false);
            }
        }
    }
}
```

Listing 5-17 Product controller

产品控制器（列表 [5-17](#PC17)）将与买家控制器略有不同。我们有相同的系统来检索和插入记录，但有了它，我们允许删除产品。如前所述，我们实际上并没有删除产品，我们只是将其设置为不可用。当您的统计数据或其他项目依赖于某些特定的数据集（如本例中的 `product`）时，这总是一个好的做法。

```cs
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;

namespace BlazorApp1.Server.Controllers
{
    public class PurchaseController : Controller
    {
        [Route("api/getpurchaselist")]
        public Task<List<Shared.PurchaseModel>> GetAllPurchases()
        {
            return Task.FromResult(FakeDatabase.purchases);
        }

        [Route("api/createpurchase")]
        public Task<bool> CreatePurchase([FromBody]Shared.PurchaseModel purchase)
        {
            try
            {
                FakeDatabase.purchases.Add(purchase);
                return Task.FromResult(true);
            }
            catch
            {
                return Task.FromResult(false);
            }
        }
    }
}
```

Listing 5-18 Purchase controller

我们的最后一个控制器是用于采购的，这里我们有一些更简单的东西。这次我们不需要分别进行 `id` 检索和细节检索，而是一次性获得整个“数据库”。如果您只希望有 20-30 条记录，这种方法会很好，但是一旦您达到数百条记录，这不仅会浪费您的资源，而且会降低您的用户体验，这可能比浪费资源更糟糕。

```cs
@page "/createbuyerpage"
@using datamodels = BlazorApp1.Shared;
@inject HttpClient http

@inject IJSRuntime js

<p>name</p>
<p><input @bind="@currentbuyer.name"></p>
<p><button @onclick="@(async () => await Create())">Create</button></p>

@code {
    datamodels.BuyerModel currentbuyer = new datamodels.BuyerModel() { id = Guid.NewGuid().ToString() } ;

    async Task Create()
    {
        if (await http.PostJsonAsync<bool>("/api/createbuyer",currentbuyer))
        {
            currentbuyer = new datamodels.BuyerModel(){ id = Guid.NewGuid().ToString() };
        }
        else
        {
            await js.InvokeAsync<object>("alert", "Something went wrong");
        }
    }
}
```

Listing 5-19 Buyer page

我们将从 `create buyer` 页面的客户机部分开始。这个页面是所有页面中最基本的一个。我们必须理解客户机部分有一个共享的文件夹用于布局，但也有一个名为 `shared` 的库，因此为了解决冲突，`using` 语句用于将名称空间分配给一个变量。在代码部分，我们简单地声明了一个变量 `currentbuyer`，并将其属性绑定到适当的输入字段。这样，插入系统变得非常简单，我们只需使用 `PostJsonAsync` 并检查它是否被插入，如果是，那么我们只需用一个空的构造重新分配 `currentbuyer` 变量。

# 产品页面与组件

## Listing 5-20 产品页面

```cs
@page "/createproductpage"
@using datamodels = BlazorApp1.Shared;
@inject HttpClient http
@inject IJSRuntime js

<p>name</p>
<p><input @bind="currentproduct.name"></p>
<p>description</p>
<p><input @bind="currentproduct.description"></p>
<p>value</p>
<p><input @bind="currentproduct.value"></p>
<p><button @onclick="@(async () => await SubmitProduct())">Submit</button></p>
<p>----</p>
<p>Products</p>

@if (products != null)
{
    @foreach (var item in products)
    {
        <BlazorApp1.Client.Components.ProductComponent @key="@item" id="@item" OnDelete="Remove"></BlazorApp1.Client.Components.ProductComponent>
    }

}

@code {
    datamodels.ProductModel currentproduct = new datamodels.ProductModel() { id = Guid.NewGuid().ToString(), available = true };

    List<string> products;

    protected override async Task OnInitializedAsync()
    {
        products = await http.GetJsonAsync<List<string>>("/api/getproductlist");
    }

    async Task SubmitProduct()
    {

        try
        {

            if (await http.PostJsonAsync<bool>("/api/createproduct", currentproduct))
            {
                currentproduct = new datamodels.ProductModel() { id = Guid.NewGuid().ToString(), available = true };
            }
            else
            {
                await js.InvokeAsync<object>("alert", "Something went wrong");
            }
        }
        catch (Exception e)
        {
            await js.InvokeAsync<object>("alert", e.Message);
        }
    }

    async void Remove(string id)
    {
        if (await http.GetJsonAsync<bool>("/api/removeproduct?id=" + id))
        {
            products.Remove(id);
        }

    }
}
```

清单 [5-20](#PC20) 显示了 `CreateProductPage.razor` 文件的内容，在这里我们有创建新产品的界面。

## Listing 5-21 产品组件

```cs
@using datamodels = BlazorApp1.Shared;
@inject HttpClient http
@if (product != null)
{
    <p>id: @product.id</p>
    <p>title: @product.name</p>
    <p>description: @product.description</p>
    <p>value: @product.value</p>
    <p><button @onclick="@delete">Delete</button></p>
}

@code {
    [Parameter]
    public string id { get; set; }

    [Parameter]
    public EventCallback<string> OnDelete { get; set; }

    datamodels.ProductModel product;

    protected override async Task OnParametersSetAsync()
    {
        product = await http.GetJsonAsync<datamodels.ProductModel>("/api/getproductdetails?id=" + id);
    }

    async void delete()
    {
        await OnDelete.InvokeAsync(id);
    }
}
```

我们的产品创建页面让事情变得更加有趣，同时也更加复杂。让我们从创建部分开始，这与我们在产品创建页面中看到的非常相似。相似是有原因的；这是一种非常有效的方法，如果你有类似的任务，你应该保持它们几乎相同，这样你就可以简单地复制和粘贴它，并相应地改变变量的名称。在页面(清单 [5-20](#PC20) )中，我们简单地为我们的产品模型创建一个变量，并将其属性绑定到输入。之后，我们简单地使用 `PostJsonAsync` 来插入我们的新产品。

这种安排更有趣的部分是产品的列表输出。我们将每个产品显示为在 `for` 循环中生成的组件。页面(清单 [5-20](#PC20) )在初始化时检索我们的产品列表，并将其设置为一个字符串变量列表。然后，`foreach` 循环使用每个 `id` 值创建一个组件，并将它们传递给该组件。组件(清单 [5-21](#PC21) )获取该 `id` 并检索产品的详细信息；在这种情况下，只要设置了参数，它就会这样做。产品的删除是一个更复杂的特性，因为我们希望在产品被删除后更新列表。因此，在组件(清单 [5-21](#PC21) )中，我们声明了一个事件回调，它将有一个保存 `id` 的参数。该事件在页面(清单 [5-20](#PC20) )中设置，我们只需获取 `id` 参数并删除适当的产品。

# Listing 5-22 Purchase page

清单 [5-22](#PC22) 显示了 `CreatePurchasePage.razor` 的内容，它拥有创建购买的所有用户界面。

```cs
@page "/createpurchasepage"
@using datamodels = BlazorApp1.Shared;
@inject HttpClient http

<div style="float:left;width:33%;">
    @if (buyers.Count != 0)
    {
        @foreach (var item in buyers)
        {
            <BlazorApp1.Client.Components.BuyerForPurchasePageComponent id="@item" OnSelected="BuyerCheckselected"></BlazorApp1.Client.Components.BuyerForPurchasePageComponent>
        }
    }
    else
    {
        <p>No buyers found</p>
    }

    <p><button @onclick="@(async () => await RefreshBuyers())">Refresh buyers</button></p>
</div>
<div style="float:left;width:33%;">
    @if (products.Count != 0)
    {
        @foreach (var item in products)
        {
            <BlazorApp1.Client.Components.ProductForPurchasePageComponent id="@item" OnSelected="ProductCheckselected"></BlazorApp1.Client.Components.ProductForPurchasePageComponent>
        }
    }
    else
    {
        <p>No products found</p>
    }

    <p><button @onclick="@(async () => await RefreshProducts())">Refresh products</button></p>
</div>
<div style="float:left;width:33%;">
    <button @onclick="SubmitPurchase">Create purchase</button>
</div>

@code {
    List<string> buyers = new List<string>();
    List<string> products = new List<string>();

    string buyer_selected;

    List<string> products_selected = new List<string>();

    void BuyerCheckselected(KeyValuePair<string,bool> arg)
    {
        buyer_selected = arg.Key;
    }

    void ProductCheckselected(KeyValuePair<string,bool> arg)
    {
        if (arg.Value)
        {
            products_selected.Add(arg.Key);
        }
        else
        {
            products_selected.Remove(arg.Key);
        }
    }

    async Task RefreshBuyers()
    {
        buyers = await http.GetJsonAsync<List<string>>("api/getbuyerlist");
    }

    async Task RefreshProducts()
    {
        products = await http.GetJsonAsync<List<string>>("api/getproductlist");
    }

    async Task SubmitPurchase()
    {
        var tempobj = new datamodels.PurchaseModel() { id = Guid.NewGuid().ToString(), datecreated = DateTime.UtcNow,
            buyer = buyer_selected, products = products_selected
        };

        try
        {
            if (await http.PostJsonAsync<bool>("/api/createpurchase", tempobj))
            {
            }
            else
            {
            }
        }
        catch (Exception e)
        {
        }
    }
}
```

# Listing 5-23 BuyerForPurchaseComponent.razor

“买方购买”组件(清单 [5-23](#PC23) )将用于在购买页面中显示可用的买方。

```cs
@using datamodels = BlazorApp1.Shared;
@inject HttpClient http

@if (buyer != null)
{
    <div style="float:left;width:100%;background-color:@selectioncolor">
        <div style="float:left;width:25%;">
            <p>@buyer.id</p>
        </div>
        <div style="float:left;width:25%;">
            <p>@buyer.name</p>
        </div>
        <div style="float:left;width:25%;">
            <p>@buyer.totalspent</p>
        </div>
        <div style="float:left;width:25%;">
            <p><button @onclick="@(async () => await ToggleSelection())">select</button></p>
        </div>
    </div>
}

@code {
    [Parameter]
    public string id { get; set; }

    [Parameter]
    public EventCallback<KeyValuePair<string,bool>> OnSelected { get; set; }

    string selectioncolor = "#ffd800";

    public bool is_selected { get; set; }

    datamodels.BuyerModel buyer;

    protected override async Task OnParametersSetAsync()
    {
        buyer = await http.GetJsonAsync<datamodels.BuyerModel>("/api/getbuyerdetails?id=" + id.ToString());
    }

    async Task ToggleSelection()
    {
        is_selected = is_selected ? false : true;
        selectioncolor = is_selected ? "#4cff00" : "#ffd800";
        await OnSelected.InvokeAsync(new KeyValuePair<string, bool>(id,is_selected));
    }
}
```

```markdown
# 购买页面组件详解

购买页面（清单 [5-22](#PC22)）可能看起来很简单，但它相当复杂。帮助我们保持整洁的是组件，在这种情况下，一个用于买家列表项目（列表 [5-23](#PC23)），另一个用于产品列表项目（列表 [5-24](#PC24)）。首先，我们在页面中声明两个列表变量，一个用于买家，另一个用于产品；相应地，在 `RefreshBuyers` 或 `RefreshProducts` 方法中分配列表，在这种情况下，我们使用刷新按钮，而不是简单地在 `initialized` 上获取数据。对于这两个列表，我们都有 `foreach` 循环，在这里我们生成组件并将 `id` 传递给它们；我们稍后将回到 `Onselect` 事件。产品（清单 [5-24](#PC24)）和购买者（清单 [5-23](#PC23)）组件根据传递的 `id` 检索它们的详细信息，并相应地在 HTML 中显示它们。

这种安排的另一个重要特点是项目的选择。为此，我们有 `buyer_selected` 和 `products_selected` 变量；你大概可以从这里猜到，我们只允许选择一个买家。在买方组件（清单 [5-23](#PC23)）中，我们有几个与选择相关的东西；首先是 `OnSelected` 事件回调，然后是 `is_selected` 布尔值，最后是 `selectioncolor` 字符串。颜色用于背景，选中后会改变；在这种情况下，布尔值不是必需的，但如果您必须处理组件内部的更多更改，它会很有用。其中最重要的部分是 `OnSelected` 回调，它在 `ToggleSelection` 中调用。那里发生的事情很简单；我们检查产品在点击时是否被选中，然后切换状态。这样，我们调用回调，传递产品的 `id` 和选择的新状态。产品（清单 [5-24](#PC24)）组件是一个非常相似的案例；事实上，组件本身的选择是相同的。不同之处在于页面中的 set 回调方法（清单 [5-22](#PC22)），在这里我们要么从列表中移除项目，要么插入项目。对于买家，如果买家被选中，我们只需替换字符串，而不是取消选中。

最后，对于提交，我们有一个方法 `SubmitPurchase`，在这里我们构造新的 `Purchase` 对象，并在它旁边添加细节。之后，我们只需要使用 `PostJsonAsync` 来添加到我们的数据库中。这里需要注意的一点是错误处理。虽然 Json get 和 post 方法非常简洁，但是它们缺乏对错误的处理。对我们来说幸运的是，C# 错误处理相当详细和高效。但是对于所有调用来说，一个好的实践是使用 `try catch`，然后像处理状态一样对异常进行排序。

## 产品列表项组件 (ProductForPurchasePageComponent.razor)

```cs
@using datamodels = BlazorApp1.Shared;
@inject HttpClient http

@if (product != null)
{
    <div style="float:left;width:100%;background-color:@selectioncolor">
        <div style="float:left;width:20%;">
            <p>@product.id</p>
        </div>
        <div style="float:left;width:20%;">
            <p>@product.name</p>
        </div>
        <div style="float:left;width:20%;">
            <p>@product.description</p>
        </div>
        <div style="float:left;width:20%;">
            <p>@product.value</p>
        </div>
        <div style="float:left;width:20%;">
            <p><button @onclick="@(async () => await ToggleSelection())">select</button></p>

        </div>
    </div>
}

@code {
    [Parameter]
    public string id { get; set; }

    [Parameter]

    public EventCallback<KeyValuePair<string, bool>> OnSelected { get; set; }

    string selectioncolor = "#ffd800";

    public bool is_selected { get; set; }

    datamodels.ProductModel product;

    protected override async Task OnParametersSetAsync()
    {
        product = await http.GetJsonAsync<datamodels.ProductModel>("/api/getproductdetails?id=" + id.ToString());
    }

    async Task ToggleSelection()
    {

        is_selected = is_selected ? false : true;
        selectioncolor = is_selected ? "#4cff00" : "#ffd800";
        await OnSelected.InvokeAsync(new KeyValuePair<string, bool>(id, is_selected));

    }
}
```

## 购买组件 (PurchaseComponent.razor)

```cs
@using datamodels = BlazorApp1.Shared;
@inject HttpClient http
<div style="width:300px;">
    <p>id: @id</p>
    <p>created at: @datecreated</p>
    <p>products: </p>
    @{double total = 0;}
    @foreach (var item in products)
    {
        total += item.value;
        <p>id: @item.id</p>
        <p>name: @item.name</p>
        <p>description: @item.description</p>
        <p>value: @item.value</p>
    }
    <p>total: @total</p>
    <p>buyer: @buyer</p>

</div>

@code {
    [Parameter]
    public string id { get; set; }
    [Parameter]
    public DateTime datecreated { get; set; }
    [Parameter]
    public List<string> productsparam { get; set; }
    [Parameter]
    public string buyer { get; set; }

    List<datamodels.ProductModel> products { get; set; } = new List<datamodels.ProductModel>();

    protected override async Task OnParametersSetAsync()
    {
        foreach (var item in productsparam)
        {
            products.Add(await http.GetJsonAsync<datamodels.ProductModel>("/api/getproductdetails?id=" + id.ToString()));
        }

    }

}
```

```cs
@using datamodels = BlazorApp1.Shared;
@inject HttpClient http

@if (purchases != null)
{
    @foreach (var item in purchases)
    {
        <BlazorApp1.Client.Components.PurchaseComponent id="@item.id"
                    buyer="@item.buyer" datecreated="@item.datecreated">
        </BlazorApp1.Client.Components.PurchaseComponent>
    }
}

@code {
    List<datamodels.PurchaseModel> purchases;

    protected override async Task OnInitializedAsync()
    {
        purchases = await http.GetJsonAsync<List<datamodels.PurchaseModel>>("/api/getpurchaselist");
    }

}
}
```

Listing 5-25 Buyer component

我们的最后一个特性只是显示所有的购买，这再次需要一个组件。我们的购买组件(清单 [5-26](#PC26) )将通过参数获取所有的购买数据。请注意，只要您将这些参数作为一个组件来使用，它们就会完美地工作。正如我们在前一章的例子中看到的，页面是使用查询字符串打开的，转换列表不会那么简单。我们需要获取的是每次购买的产品细节列表，这是在参数集上完成的。查找页面(列表 [5-25](#PC25) )更加简单；我们只通过 foreach 循环检索购买列表并生成组件。

## 摘要

至此，您已经看到了每种 Blazor 都提供了什么；现在，您应该能够选择项目所需的内容了。在这几章中，你可能已经注意到一种类型的大多数内容在其他类型中也能很好地工作。在下一章，我们将学习更多关于 Blazor 的知识，并探索一些额外的特性和用例。