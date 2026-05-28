# 三、Blazor 服务器端

本章是对 Blazor 服务器端技术的介绍，它允许你使用 C# 编程语言在后端运行你的前端逻辑。

在本章中，您将学习

*   Blazor 服务器端如何运行
*   处理注射
*   导航和相关事项

## 默认模板概述

Blazor 是一项复杂的技术，包含许多元素，但微软通过提供三种不同的模板来处理这种复杂性——服务器端、客户端和托管。在这一节中，您将需要使用服务器端，这就是我们将在这里探讨的。

### 启动

任何 Blazor 应用都是标准的 web 应用，或者实际上，它是一个控制台应用。.NET 核心 web 应用有通常的 `main` `Program.cs` 类（包含 `Main` 方法）和 `Startup.cs` 类（包含所有启动逻辑）。在清单 [3-1](#PC1) 中，显示了默认创建的 `Program.cs`。

```cs
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Hosting;

namespace WebApplication1
{
    public class Program
    {
        public static void Main(string[] args)
        {
            CreateHostBuilder(args).Build().Run();
        }

        public static IHostBuilder CreateHostBuilder(string[] args) =>
            Host.CreateDefaultBuilder(args)
                .ConfigureWebHostDefaults(webBuilder =>
                {
                    webBuilder.UseStartup<Startup>();
});
    }
}
```

清单 3-1 `Program.cs` 内容

保持默认的 `Program.cs`，如清单 [3-1](#PC1) 所示。一旦程序启动，该方法创建一个主机并将启动类型设置为 `Startup.cs`，这就是 Blazor 部分开始的地方。

```cs
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using WebApplication1.Data;

namespace WebApplication1
{
    public class Startup
    {
        public Startup(IConfiguration configuration)
        {
            Configuration = configuration;
        }

        public IConfiguration Configuration { get; }

        public void ConfigureServices(IServiceCollection services)
        {
            services.AddRazorPages();
            services.AddServerSideBlazor();
            services.AddSingleton<WeatherForecastService>();

            services.AddSingleton<Data.TestService>();
        }

        public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }
            else
            {
                app.UseExceptionHandler("/Home/Error");

                app.UseHsts();
            }

            app.UseHttpsRedirection();
            app.UseStaticFiles();

            app.UseRouting();

            app.UseEndpoints(endpoints =>
            {
                endpoints.MapBlazorHub();
                endpoints.MapFallbackToPage("/_Host");
            });
        }
    }
}
```

清单 3-2 `Startup.cs`

清单 [3-2](#PC2) 中显示的 `Startup.cs` 的大部分内容非常普通，在任何 .NET 核心 web 应用模板中都能看到。第一个重要部分是 `ConfigureServices` 方法，其中每一行代码都用于配置 Blazor。使用 `AddRazorPages` 来允许 Razor 页面，这是初始的 `.cshtml` 文件，包含在“导航”一节中。`AddServerSideBlazor` 方法处理服务器端 Blazor 的所有事情。`AddSingleton` 用于注册服务，这将在后面介绍。在 `Configure` 方法中，重要的一点是 `UseEndpoints` lambda，这是处理 Blazor 的端点配置所在的位置。回退页是 `_Host.cshtml` 文件。

### 注射

注入样本可以在默认模板中看到，但是我们将添加一个定制的模板来查看到底需要做什么。图 [3-1](#Fig1) 显示了带有两个服务和一个具有公共属性的实体对象的数据文件夹。`TestService.cs` 代码文件是自定义服务。

![img/487978_1_En_3_Fig1_HTML.jpg](img/487978_1_En_3_Fig1_HTML.jpg)

图 3-1 具有自定义服务的数据文件夹

```cs
using System.Linq;
using System.Threading.Tasks;

namespace WebApplication1.Data
{
    public class TestService
    {
        public Task<double> TestCalculationAsync(double a, double b)
        {
            return Task.FromResult(a * b);
        }
    }
}
```

清单 3-3 `TestService.cs`

在清单 [3-3](#PC3) 中，显示了 `TestService.cs` 文件，它是一个简单的类，包含一个静态方法。为了使服务可以在服务器端 Blazor 的上下文中使用，一个重要的事情是将其注册为服务。如果服务未注册，浏览器窗口中将显示错误——`InvalidOperationException:无法为类型“WebApplication1”的属性“tstservice”提供值。Pages.Index。没有“WebApplication1”类型的注册服务。Data.TestService。`

# Blazor 服务注入与导航

## 服务注入

```cs
@page "/"

@inject Data.TestService tstservice

<p><input @bind="a" /></p>
<p><input @bind="b" /></p>
<p><button onclick="@(new Action(() => tstservice.TestCalculationAsync(a, b)))">test 1</button></p>
<p><button onclick="@(new Action(() => testcalculation()))">test 2</button></p>

<p>@todisplay</p>
 @code {
     double a;
     double b;
     double todisplay;

     async Task testcalculation()
     {
         todisplay = await tstservice.TestCalculationAsync(a, b);
     }

 }

Listing 3-4Page with injected data service
```

清单 [3-4](#PC4) 中显示的 `Index.razor` 文件已经定制了两个服务实现，一个是同步的，另一个是异步的，都是通过点击按钮来调用的。要使用该服务，必须对其进行注入，注入的工作方式与简单构造相同。访问方法和类的其他成员是可能的。注入以关键字 `@inject` 开始，然后是名称空间和类名，使用通常的点符号，最后是对象名。所有这些都在一行代码中完成。

```cs
public void ConfigureServices(IServiceCollection services)
{
  services.AddRazorPages();
  services.AddServerSideBlazor();
  services.AddSingleton<WeatherForecastService>();

  services.AddSingleton<Data.TestService>();
}

Listing 3-5Service registry
```

在 `Startup.cs` 中，如清单 [3-5](#PC5) 所示，`ConfigureServices` 方法用于通过使用 `IServiceCollection` 的 `AddSingleton` 方法来注册自定义服务。

`Index.razor` 页面(清单 [3-4](#PC4) )包含两个按钮，它们被绑定到两个 `double` 变量 `a` 和 `b`，还有一个段落显示结果 `double` 值。来自注入的方法可以在按钮的 `onclick` 事件中直接调用；但是，如果您需要分配返回值，最好在清单部分创建一个方法，并在那里执行您的注入方法。内容为“Test 1”的按钮直接执行方法，而内容为“Test 2”的按钮执行代码中的本地方法，该方法又将返回值赋给 `todisplay` 变量，并显示出来。

## 航行

导航简单明了；正如你很快就会看到的，这在很大程度上只是一个问题。Blazor 允许你在布局中打开一个页面，但是它也允许你使用一个页面作为一个组件，或者换句话说，作为一个 HTML 元素。

![img/487978_1_En_3_Fig2_HTML.jpg](img/487978_1_En_3_Fig2_HTML.jpg)

图 3-2

HTML 和 Razor 页面

如图 [3-2](#Fig2) 所示，有两个文件夹，`Pages` 和 `Shared`，用于存储 HTML 和 Razor 页面。布局元素应使用共享文件夹，页面应使用页面文件夹。`MainLayout.razor` 文件包含主布局，包含所有其他页面显示的一小部分，`NavMenu.razor` 是 `MainLayout.razor` 中的一个组件。要访问页面，我们只需查看 `_Host.cshtml`、`_Imports.razor`，然后是 `index.razor`。`counter.razor` 和 `FetchData.razor` 是嵌入在模板和 `TestPage` 中的示例页面。Razor 是为了这本书而创造的。我们将从查看 `MainLayout.razor` 开始，看看页面是如何显示的。

```cs
@inherits LayoutComponentBase

<div class="sidebar">
    <NavMenu />
</div>

<div class="main">
    <div class="top-row px-4">
        <a href="https://docs.microsoft.com/en-us/aspnet/" target="_blank">About</a>
    </div>

    <div class="content px-4">
        @Body
    </div>
</div>

Listing 3-6Layout component
```

在模板提供的 `MainLayout.razor` 的内容中，如清单 [3-6](#PC6) 所示，您只需要注意两件事: `LayoutComponentBase` 的继承和来自 `LayoutComponentBase` 的 `@Body`。一旦你有了这两个，你只需要知道无论 `@Body` 在哪里，你的页面都会显示在那里。现在，让我们看看你如何进入你的主布局。

### 页

现在我们知道了页面将出现在哪里，我们需要找出它们将如何到达那里。如前所述，建立到页面的路由只需要一行代码。

```cs
@page "/"
@namespace WebApplication1.Pages
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>WebApplication1</title>
    <base href="~/" />
    <link rel="stylesheet" href="css/bootstrap/bootstrap.min.css" />
    <link href="css/site.css" rel="stylesheet" />
</head>
<body>
    <app>@(await Html.RenderComponentAsync<App>(RenderMode.ServerPrerendered))</app>

    <script src="_framework/blazor.server.js"></script>
</body>
</html>

Listing 3-7Html entry point page
```

服务器端 Blazor 不在浏览器中运行 C# 代码；所以需要一个从 Razor 到 Blazor 的切入点。您会发现 in `_Host.cshtml`，如清单 [3-7](#PC7) 所示。这一页照原样使用，不得更改。现在，如果你确实需要 JavaScript，这是你引用它的地方，样式表也一样。`RenderComponentAsync` 方法初始化组件 `App.razor`，在那里你会发现处理所有页面路由的东西。

```cs
<Router AppAssembly="@typeof(Program).Assembly">
    <Found Context="routeData">
        <RouteView RouteData="@routeData" DefaultLayout="@typeof(MainLayout)" />
    </Found>
    <NotFound>

        <LayoutView Layout="@typeof(MainLayout)">
            <p>Sorry, there's nothing at this address.</p>
        </LayoutView>
    </NotFound>
</Router>

Listing 3-8Default contents of App.razor
```

当有人试图访问一个不存在的路由时，`NotFound` 组件(见清单 [3-8](#PC8) )将被使用，并且它不应该被修改。但是，您可以更改 `NotFound` 的内容，并在其中添加您自定义的错误页面。既然我们已经完成了默认设置，我们将看看一些更自定义的内容。

### 成分

组件可以放在 HTML 代码中的任何地方，就像你处理任何 HTML 元素一样；它只是没有任何默认特性——事件或值。组件是与页面相同类型的文件；事实上，页面可以作为组件使用，反之亦然。您会发现它们在显示列表输出时特别有用，我们将在整本书中研究它们。

### TestComponent

`@testparameter`

```cs
@code {
    [Parameter]
    public string testparameter { get; set; }
}
```

清单 3-9 Component parameter

正如您在清单 [3-9](#PC9) 中 `TestComponent.razor` 页面的内容中所看到的，它和任何其他页面一样非常简单。唯一的区别是参数，这是相当大的区别；它像 HTML 元素上的任何参数一样工作，就好像它是“style”、“class”或“href”一样，只是在这种情况下它是 custom。这里我们有一个简单的字符串，它显示在段落中。请注意，尽管这看起来像任何 HTML 元素，但它的功能并不像。没有像“样式”或“类”这样的默认参数；因此，如果您确实需要使用它们，最好的方法是将组件的内容包装在一个 `<div>` 标签中，并将参数传递给该元素。

```cs
@page "/TestPage"

<p>New test page</p>

<p><WebApplication1.Components.TestComponent testparameter="this is the test parameter for test component"></WebApplication1.Components.TestComponent></p>
```

清单 3-10. Test page for component parameter

每个页面都必须有一个如清单 [3-10](#PC10) (第一行)所示的路径，除非你将页面作为一个组件使用。路线的申报很简单；您需要使用 `@page` 后跟路线。这个特殊的页面上还有一个组件，像声明一个类一样声明，使用完整的名称空间，使用点符号。该组件有一个设置参数 `testparameter`。

### 因素

处理参数非常重要。您可以使用参数来确定不同的状态，并传递认证令牌、折扣券等。这可能非常简单，也可能有点复杂，你必须根据自己的需要选择两种方法中的一种。

```cs
@page "/TestPage1/{param1}/{param2}"

<p>Parameter 1</p>
<p>@param1</p>

<p>Parameter 2</p>
<p>@param2</p>

@code {
    [Parameter]
    public string param1 { get; set; }

    [Parameter]
    public string param2 { get; set; }
}
```

清单 3-11 Parameter display

第一个选项是为页面列出 route 中的参数，如清单 [3-11](#PC11) 所示。您可以通过在 `@code` 部分声明一个变量并使用属性 `[Parameter]` 来访问它们；变量的名称必须与路由中的名称相匹配。然而，这个选项的缺点是，你必须以正确的顺序排列所有的变量，所以如果你有两个强制参数，它会工作得很好。但是，如果您有三个参数，但没有一个是强制的，那么您可以有一个、两个或全部三个参数，该怎么办呢？答案是第二个更复杂的选择。此外，您可以有几个声明了不同参数的不同路由，或者一个没有参数的路由；如果您只有一条路线且参数缺失，将找不到该路线。

```cs
@page "/TestPage2"
@inject NavigationManager navmanager
@using System.Web;

<p>Parameter 1</p>
<p>@param1</p>

<p>Parameter 2</p>
<p>@param2</p>

@code {
    string param1;
    string param2;

    protected override Task OnInitAsync()
    {
        var qparams = HttpUtility.ParseQueryString(new Uri(navmanager.GetAbsoluteUri()).Query);

        param1 = qparams["param1"];
        param2 = qparams["param2"];

        return base.OnInitAsync();
    }
}
```

清单 3-12 Page with navigation manager

清单 [3-12](#PC12) 中显示的 `TestPage2.razor` 页面在 `@code` 部分包含两个变量，`param1` 和 `param2`。在页面初始化时，我们首先需要从当前 url 获取一个查询。为此，您将需要注入 `NavigationManager` 并使用 `GetAbsoluteUri` 方法，该方法进入一个新 `Uri` 的构造函数，通过该构造函数您可以访问属性查询。该查询被传递给 `ParseQueryString` 方法，该方法可以在 `System` 中找到。它返回一个带有查询字符串参数的键值对。

### 已完成的示例项目

现在，我们将看看另一个 Blazor 项目，它将把所有的导航技巧结合在一起。这个例子非常简单，一个包含主页、我们做什么页面和联系页面的基本演示网站。

![img/487978_1_En_3_Fig3_HTML.jpg](img/487978_1_En_3_Fig3_HTML.jpg)

图 3-3 已完成的示例项目

在我们开始之前，我们将删除所有不必要的默认设置，图 [3-3](#Fig3) 显示了删除所有内容并添加额外文件后的样子。

```cs
<div style="width:100%" >
<label></label>
<a href="" >Home</a>
<a href="InfoPage" >What we do</a>
<a href="ContactPage" >Contact us</a>
</div>
<div style="width:100%" >
@Body
</div>
```

清单 3-13 Layout page

我们的布局，如清单 [3-13](#PC13) 所示，非常基本，但是没有使用你在模板中看到的侧栏(清单 [3-6](#PC6) ，我们只有一个顶栏用于页面之间的导航。

```cs
@page "/"
<div style="width:33%">
    <h1>Painting</h1>
</div>
<div style="width:33%">
    <h1>Sketching</h1>
</div>
<div style="width:33%">
    <h1>Paints and other products</h1>
</div>
```

清单 3-14 Home page

对于主页，如清单 [3-14](#PC14) 所示，我们只有一些简单的 HTML 来填充空间和默认路径。一旦我们有了主页，我们可以做一些更有趣的事情，完成信息页面。

```cs
using System.Collections.Generic;

namespace WebApplication1
{
    public class Program
    {
        public static Dictionary<string, int> couponDictionary = new Dictionary<string, int>();
        public static void Main(string[] args)
        {
            for (int i = 0; i < 10; i++)
            {
                var rnd = new Random();
                couponDictionary.Add(Guid.NewGuid().ToString(), rnd.Next(10, 70));
            }
            CreateHostBuilder(args).Build().Run();
        }
    }
}
```

清单 3-15 Program.cs contents

为了进行测试，我们将通过简单地在 `Program.cs` 中建立一个字典来生成 10 个随机优惠券，如清单 [3-15](#PC15) 所示，并为它们分配 `Guid` 值作为它们的 id 以及折扣金额的随机值。您可以在循环之后中断，以获得单个优惠券的测试值。

```cs
using System.Threading.Tasks;

namespace WebApplication1.Data
{
    public class CouponService
    {
        public Task<int> CheckCoupon(string coupon)
        {
            try
            {
                int discountvalue = Program.couponDictionary[coupon];
                return Task.FromResult(discountvalue);
            }
            catch
            {
                return Task.FromResult(0);
            }
        }
    }
}
```

在清单 [3-16](#PC16) 中，我们的服务只包含一个返回整数的方法，这是您的折扣券的价值。如果没有找到优惠券，则处理错误并返回 0。

```cs
public void ConfigureServices(IServiceCollection services)
{
    services.AddRazorPages();
    services.AddServerSideBlazor();
    services.AddSingleton<CouponService>();
}
```

和往常一样，您需要在 `Startup.cs` 中注册您的服务，如清单 [3-17](#PC17) 所示；如果不这样做，将会出现错误。

```cs
@page "/InfoPage/{coupon}"
@page "/InfoPage"
@inject Data.CouponService cpnservice

<div style="width:33%">
    <h1>Painting</h1>
    <p>We do it quickly</p>
</div>
<div style="width:33%">
    <h1>Sketching</h1>
    <p>We do it accurately</p>
</div>
<div style="width:33%">
    <h1>Paints and other products</h1>
    <p>Highest quality</p>
</div>

@if (discountvalue != 0)
{
    <div>
        <p>You are eligible for @discountvalue % discount</p>
    </div>
}

@code {
    double discountvalue = 0;

    [Parameter]
    public string coupon { get; set; }

    protected override async Task OnInitializedAsync()
    {
        discountvalue = await cpnservice.CheckCoupon(coupon);
    }
}
```

清单 [3-18](#PC18) 中显示的信息页面包含两条路线，因为优惠券参数是可选的。然而，由于我们只有一个简单的参数，我们可以使用默认的方式（列表 [3-11](#PC11)）来实现它。有了这些，我们就有了一些基本的 HTML 来看看页面之间的区别。在那之后，我们得到了优惠券检查。

首先，优惠券服务以 `cpnservice` 的名称注入，然后我们为折扣值设置一个变量和一个 `if` 语句来检查它是否等于 0。显示折扣框，如果该值不同于 0，则该值显示在段落中。我们只对变量求值一次，那是在页面加载的时候。只需执行 `CheckCoupon` 并将返回值赋给 `discountvalue` 变量即可。

完成信息页面后，我们将进入联系页面，该页面将包含一般信息和联系表单组件。首先，我们需要建立一个组件，该组件还需要一个将消息发送到电子邮件的服务。

```cs
using System;
using System.Net.Mail;
using System.Threading.Tasks;

namespace WebApplication1.Data
{
    public class ContactService
    {
        public Task<bool> SendMessage(string name, string email, string messagebody)
        {
            try
            {
                MailMessage message = new MailMessage(email, "yoursupportemail", "question by " + name, messagebody);
                message.IsBodyHtml = true;
                SmtpClient client = new SmtpClient("emailclient", 465);
                client.EnableSsl = true;
                client.Timeout = 30;

                client.Credentials = new System.Net.NetworkCredential("youremail", "youremailpass");

                client.Send(message);
                return Task.FromResult(true);
            }
            catch (Exception ex)
            {
                return Task.FromResult(false);
            }
        }
    }
}
```

如清单 [3-19](#PC19) 所示，这个服务也给你一个如何发送邮件的例子。我们在服务中只有一个简单的方法，它接收名称并将其放在电子邮件的标题中，然后接收电子邮件，并将其设置为目的地址，最后接收消息并将其插入电子邮件的正文中。服务方法的回报很简单；你要么成功（真）或失败（假）发送电子邮件。

```cs
public void ConfigureServices(IServiceCollection services)
{
    services.AddRazorPages();
    services.AddServerSideBlazor();
    services.AddSingleton<CouponService>();
    services.AddSingleton<ContactService>();
}
```

在继续之前，您需要注册您的服务，如清单 [3-20](#PC20) 所示。在您完成之后，我们可以继续到 `contact form` 组件。

## 摘要

当谈到特定类型的 Blazor 时，您最终会注意到它们在总体上非常相似。主要的区别在于它们是如何开始的，以及它们是如何运作的；关于服务器端要记住的一点是，它是在服务器端运行的。在下一章，我们将介绍客户端 Blazor，一种在浏览器上运行的 Blazor。

清单 [3-21](#PC21) 中显示的组件充满了许多有用的东西和巧妙的技巧；我们将在适当的时候讨论这些问题。首先，我们需要注意服务的注入，因为这是一个组件，所以没有路由。有三个输入框和三个变量，如您所见，`textarea` 标签也可以像 `input` 标签一样被绑定。这样，我们就有了另一组变量，一组用于检查是否应该显示一个显示框(`displayboxopened`)及其内容——即成功消息或失败警告。当然，这是快速的方法，但这是一种粗糙的方法；如果你想让盒子以一种更时尚的方式弹出，你应该插入或移除不同的 CSS 类。该组件只有一个方法，在单击按钮时执行。它只是发送消息并返回一个布尔值，该值在 `if` 语句中进行计算。这里有趣的是消失的通知框；如你所见，我们很容易做到这一点，只需添加一个延迟，然后将盒子的状态改回隐藏。

```cs
@inject Data.ContactService cnservice

<p>Name</p>
<p><input bind="@name"></p>

<p>Email</p>
<p><input bind="@email"></p>

<p>Message</p>
<p><textarea bind="@message"></textarea></p>

<p><button onclick="@(new Action (() => SendMessageAsync()))">Send</button></p>

@if (displayboxopened)
{
    <p>@displayboxmessage</p>
}

@code {
    public string name;
    public string email;
    public string message;

    public bool displayboxopened = false;
    public string displayboxmessage;

    public async void SendMessageAsync()
    {
        if (await cnservice.SendMessage(name,email,message))
        {
            displayboxmessage = "Message sent succesfully";
            displayboxopened = true;
            await Task.Delay(7000);
            displayboxopened = false;
        }
        else
        {
            displayboxmessage = "Sending failed, try again";
            displayboxopened = true;
            await Task.Delay(7000);
            displayboxopened = false;
        }
    }

}
```

最后，我们有一个如清单 [3-22](#PC22) 所示的联系页面，带有一个简单的路由声明。这样，您将找到一些位置信息，在页面的一侧，我们插入了联系人表单组件。

如您所见，我们根本没有使用 JavaScript。这将节省你很多时间，在这种情况下，你只需要雇用一个设计师来做 HTML 的 CSS 其他的都可以用 C# 来做。

```cs
@page "/ContactPage"
<div style="width:50%">
    <p>We are located in</p>
    <p>Address, City, Country</p>
</div>

<div style="width:50%">
    <WebApplication1.ContactComponents.ContactFormComponent>
    </WebApplication1.ContactComponents.ContactFormComponent>
</div>
```