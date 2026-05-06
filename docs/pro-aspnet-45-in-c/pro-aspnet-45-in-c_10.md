# PropertyTemplate 中可用的项目属性

| 名称 | 描述 |
| --- | --- |
| `PropertyName` | 当前属性的名称 |
| `ValidationAttributes` | 一个字符串，包含执行非介入式验证所需的 HTML 元素属性，这些属性基于模型类中应用于当前属性的 C# 验证特性 |

其效果是，我们能够像上一节所述那样利用非介入式验证特性的优势，而无需在模型类和 Web Form 中重复定义验证策略。我们创建的控件虽然有些取巧，且不支持所有验证特性，但它确实展示了如何结合前几章演示的各种技术，来规避 ASP.NET 客户端验证的某些局限性。

### 综合运用

为了完成本章，我们将把第 40 章中创建的 Web 服务集成到 `CreateProduct.aspx` Web Form 中，从而将客户端验证与使用 Ajax 创建新的 `Product` 对象结合起来。

### 更新 Web 服务

我们的 Web Form 会显示所创建的 `Product` 对象的详细信息。我们需要更新 `ProductController` 类，以便返回新数据对象的详细信息，从而使 Ajax 体验与常规方式提交表单数据保持一致。你可以在代码清单 41-10 中看到我们如何更新 `Post` 方法。

**代码清单 41-10.** 更新 ProductController.cs 文件中的 Post 方法

```csharp
...
public HttpResponseMessage Post([FromBody] Product value) {
    if (ModelState.IsValid) {
        new Repository().AddProduct(value);
        return Request.CreateResponse(HttpStatusCode.OK, new ProductView(value));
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
...
```

我们将参数类型从 `ProductView` 改为 `Product`，以便模型绑定能够使用应用于 `Product` 类的验证特性。同时，我们将方法返回类型从 `void` 改为 `HttpResponseMessage`，以便向 Ajax 客户端发送回信息——要么发送新创建的 `Product` 对象的详细信息（通过 `ProductView` 类呈现），要么发送模型绑定错误的详细信息。

### 更新模型对象

模型绑定的灵活性意味着我们可以在 Web 服务中自由混合使用 `ProductView` 和 `Product` 对象，从而利用视图模型类来规避第 40 章中描述的序列化问题。我们仍然可以受益于应用于 `Product` 类的验证特性来进行模型绑定。

嗯，这几乎是无缝实现的。Web API 功能依赖于一种反序列化技术，这要求我们对 `Product` 类进行一些修改，并向项目添加一个新程序集。需要添加的程序集是 `System.Runtime.Serialization`。你可以通过从 Visual Studio 的 `Project` 菜单中选择 `Add Reference` 来找到它。该程序集包含我们需要应用于 `Product` 类的特性类，如代码清单 41-11 所示。

**代码清单 41-11.** 将特性应用于 Models/Product.cs 文件

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using System.Runtime.Serialization;

namespace ClientDev.Models {
    [Serializable]
    [DataContract]
    public class Product {

        public int ProductID { get; set; }

        [Required]
        [StringLength(20, MinimumLength=5)]
        public string Name { get; set; }

        public string Description { get; set; }

        [Required]
        [Range(typeof(Decimal), "1", "100000")]
        [DataMember(IsRequired=true)]
        public decimal Price { get; set; }

        [Required]
        public string Category { get; set; }
    }
}
```

我们必须将 `DataContract` 特性应用于整个类，并将 `DataMember` 特性应用于任何具有 `Required` 特性的值类型属性，同时将 `IsRequired` 属性设置为 `true`。我们不喜欢进行这些修改——也不明白为什么微软不能坚持使用一套统一的验证特性——但如果不进行这些修改，当 Web 服务尝试根据通过 Ajax 发送的表单数据创建 `Product` 对象时，将会抛出异常。

### 创建 JavaScript

我们在 `Scripts` 文件夹中创建了一个名为 `CreateProduct.js` 的新 JavaScript 文件。如代码清单 41-12 所示，我们使用 jQuery 来检测表单何时提交，并向 Web 服务发起 Ajax 请求。

**代码清单 41-12.** Scripts/CreateProduct.js 文件的内容

```javascript
(function () {
  $(document).ready(function () {
    var form = $("form");
    form.submit(function (e) {
        if (!form.valid()) {
            return;
        } else {
            e.preventDefault();

            var errorList = $("#errorSummary ul");
            var formData = {
                Name: $("#Name").val(),
                Category: $("#Category").val(),
                Price: $("#Price").val()
            };
            $.ajax({
                url: "/api/product",
                type: "POST",
                data: formData,
                dataType: "json",
                success: function (product) {
                    errorList.empty();
                    $("table tbody").append(
                                "<tr><td>" + product.ProductID
                                + "</td><td>" + product.Name
                                + "</td><td>" + product.Category
                                + "</td><td>" + product.Price + "</td></tr>");
                },
                error: function (jqXHR, status, error) {
                    var errData = JSON.parse(jqXHR.responseText);
                    for (var i = 0; i < errData.length; i++) {
                        errorList.append("<li>" + errData[i] + "</li>");
                    }
                }
            });
        }
    });
  });
})();
```

除了调用 `valid` 函数之外，其余都是使用前几章技术的标准 jQuery 和 Ajax 代码：

```javascript
...
if (!form.valid()) {
...
```

`valid` 函数由 jQuery Validation 库定义。我们用它来确保在存在未解决的客户端验证问题时，不会发起 Ajax 请求。在代码清单 41-13 中，你可以看到我们添加到 `CreateProduct.aspx` Web Form 中的 script 元素，用于导入我们的 JavaScript 代码。

**代码清单 41-13.** 向 CreateProduct.aspx 文件添加 script 元素

```html
...
<head runat="server">
    <title></title>
    <style>
        th { text-align: left; }
        td[colspan="2"] { text-align: center; padding: 10px 0; }
        .error { color: red; }
        .input-validation-error { border: medium solid red;}
    </style>
    <%: System.Web.Optimization.Scripts.Render("∼/bundle/validation") %>
    <script src="Scripts/CreateProduct.js"></script>
</head>
...
```

### 总结

在本章中，我们向你展示了处理表单数据客户端验证的不同方法。



### 排版后的内容

我们向您展示了新的 HTML5 验证功能，这些功能具有潜力，但尚未足够一致以值得依赖。我们还向您展示了 ASP.NET 框架提供的验证控件。我们不喜欢使用这些控件——但我们喜欢它们生成的 HTML 属性，这些属性为不显眼的验证库提供支持——并且我们向您展示了如何直接使用它们。我们还向您展示了如何通过使用自定义控件从模型类自动生成 HTML 来避免重复验证策略。我们通过向您展示如何将客户端验证与 Ajax 结合，完全在客户端验证数据并创建`Product`对象来结束本章。在第 42 章中，我们将通过向您展示如何使用 ASP.NET 框架针对移动设备来结束本书。

## 第 42 章 ![image](img/frontdot.jpg) 针对移动设备

在本章（本书的最后一章）中，我们将向您展示可用于针对不同类型设备的 ASP.NET 框架功能。移动设备越来越强大，其浏览器也越来越符合标准，但功能各不相同，并非所有浏览器都能一致地渲染——也并非所有 HTML 都能最佳地利用设备功能。

在编写 Web 应用程序时，处理移动设备有三种基本方法。我们将在以下各节中描述每种方法。第一种方法最简单：什么都不做，以相同的方式对待移动设备和桌面设备。这并不像听起来那么疯狂，因为术语*移动设备*用于描述从高分辨率显示屏的平板电脑到廉价且小巧的手机——以及介于两者之间的所有设备。制造商之间正在竞相填补每一个可能的硬件细分市场，您会发现许多设备只需最少的修改就能显示您的 HTML。不采取任何措施来支持移动设备是最简单的方法，但其缺点是呈现的 HTML 未针对设备进行优化，可能无法正确显示，并且不太可能很好地处理触摸交互。

第二种方法是让客户端完成工作。HTML5 和 CSS3 包含一些功能，使得根据设备能力调整 HTML 内容的布局相对容易。我们非常喜欢这种方法，并且经常使用它——它允许根据设备能力以不同方式呈现相同内容的优雅适配。Adam 在他的书 *Pro JavaScript for Web Apps*（由 Apress 出版）中介绍了这种方法。这种方法的缺点是需要高级的 HTML 和 CSS 技能以及大量的测试，因为并非所有功能在所有移动浏览器上都能一致地实现（尽管这种情况正在改善）。

第三种方法是让服务器完成工作。这是我们在本章中将描述的方法。我们识别设备并交付专门为匹配可用功能而创建的内容。在本章中，我们将向您展示如何检测不同的设备并调整您的应用程序内容以适应它们。

### 准备示例项目

我们将继续使用我们在第 39 章中创建的`ClientDev`项目。我们创建了一个名为`Simple.aspx`的 Web 表单，您可以在清单 42-1 中看到它。

***清单 42-1***。`Simple.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" 
    CodeBehind="Simple.aspx.cs" Inherits="ClientDev.Simple" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        div { margin-bottom: 10px; }
        span.message { font-size: xx-large;}
    </style>
</head>
<body>
    <div>
        <span class="message">This is Simple.aspx</span>
    </div>
    <div>
        <button>Button 1</button>
        <button>Button 2</button>
    </div>
</body>
</html>
```

我们将在本章中向您展示如何根据发出请求的设备来区分内容，因此`Simple.aspx` Web 表单包含一个文字字符串，以明确哪个 Web 表单被请求，以及几个`button`元素。

您可以通过启动应用程序并请求`Simple.aspx` Web 表单来查看 Web 表单的输出，如图 42-1 所示。

![9781430242543_Fig42-01.jpg](img/9781430242543_Fig42-01.jpg)

图 42-1。`Simple.aspx` Web 表单的输出

## 添加 jQuery Mobile 包

对于本章，我们需要向示例项目添加一个 NuGet 包。从 Visual Studio 的`Project`菜单中选择`Manage NuGet Packages`，选择`Online`类别，找到并安装`Jquery.Mobile`包。此包将 jQuery Mobile 库文件添加到`Scripts`文件夹，并将支持的 CSS 添加到`Content`文件夹。在清单 42-2 中，您可以看到我们对`App_Start/BundleConfig.cs`文件所做的添加，以添加 jQuery Mobile 的脚本和样式包。

***清单 42-2***。为 jQuery Mobile 向`App_Start/BundleConfig.cs`文件添加包

```
using System.Web;
using System.Web.Optimization;
using System.Web.UI;

//namespace ClientDev.App_Start {
namespace ClientDev {
    public class BundleConfig {

        public static void RegisterBundles(BundleCollection bundles) {

            Bundle jquery = new CdnScriptBundle("~/bundle/jquery")
                .CdnInclude("~/Scripts/jquery-{version}.js",
                    "http://ajax.aspnetcdn.com/ajax/jQuery/jquery-{version}.min.js");

            Bundle jqueryui = new ScriptBundle("~/bundle/jqueryui");
            jqueryui.CdnPath =
                "http://ajax.aspnetcdn.com/ajax/jquery.ui/1.10.2/jquery-ui.min.js";
            jqueryui.Include("~/Scripts/jquery-ui-{version}.js");

            Bundle validation = new ScriptBundle("~/bundle/validation")
                .Include("~/Scripts/jquery-{version}.js",
                    "~/Scripts/jquery.validate.js",
                    "~/Scripts/jquery.validate.unobtrusive.js");

            Bundle jqmobile = new ScriptBundle("~/bundle/jquerymobile")
                .Include("~/Scripts/jquery-{version}.js",
                    "~/Scripts/jquery.mobile-{version}.js");

            Bundle jqmobileCSS =
                new StyleBundle("~/bundle/jquerymobileCSS")
                    .Include("~/Content/jquery.mobile-{version}.css");

            Bundle basicStyles = new StyleBundle("~/bundle/basicCSS")
                    .Include("~/MainStyles.css", "~/ErrorStyles.css");

            Bundle jqueryUIStyles = new StyleBundle("~/Content/themes/base/jqueryUICSS")
                    .IncludeDirectory("~/Content/themes/base", "*.css");

            bundles.UseCdn = true;

            ScriptManager.ScriptResourceMapping.AddDefinition("jquery",
                new ScriptResourceDefinition { Path = "~/bundles/jquery" });

            bundles.Add(jquery);
            bundles.Add(jqueryui);
            bundles.Add(validation);
            bundles.Add(jqmobile);
            bundles.Add(jqmobileCSS);
            bundles.Add(basicStyles);
            bundles.Add(jqueryUIStyles);
        }
    }
}
```

## 识别移动设备

`HttpRequest`类定义了一个`Browser`属性，该属性返回一个`HttpBrowserCapabilities`对象。此对象提供有关发出请求的浏览器的信息。在清单 42-3 中，您可以看到我们如何在`Simple.aspx` Web 表单中使用此功能。

***清单 42-3***。通过`Simple.aspx`中的`HttpRequest.Browser`属性识别设备



```aspx
<%@ Page Language="C#" AutoEventWireup="true" 
    CodeBehind="Simple.aspx.cs" Inherits="ClientDev.Simple" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <style>
        div { margin-bottom: 10px; }
        span.message { font-size: xx-large;}
    </style>
</head>
<body>
    <div>
        <span class="message">这是 Simple.aspx</span>
    </div>
    <div> 移动设备: <%: Request.Browser.IsMobileDevice %> </div>
    <div>
        <button>按钮 1</button>
        <button>按钮 2</button>
    </div>
</body>
</html>
```

我们添加了一个代码片段，用于插入 `IsMobileDevice` 属性的值，这是 `HttpBrowserCapabilties` 对象提供的最有用的属性。我们在表 42-1 中列出了其他有用的功能属性。

表 42-1. 有用的 HttpBrowserCapabilities 属性

| 名称 | 描述 |
| --- | --- |
| `Cookies` | 如果浏览器支持 Cookie，则返回 **true**。 |
| `EcmaScriptVersion` | 返回浏览器支持的 JavaScript 版本。值为 1 或更大表示支持 JavaScript。值为零表示不支持 JavaScript。 |
| `IsMobileDevice` | 如果浏览器在移动设备上运行，则返回 **true**。 |
| `Request.Browser.MobileDeviceManufacturer` `Request.Browser.MobileDeviceModel` | 返回移动设备的制造商和型号详细信息。 |
| `ScreenPixelsHeight` `ScreenPixelsWidth` | 返回设备屏幕的高度和宽度，以像素为单位。 |
| `SupportsXmlHttp` | 如果浏览器可以发出 Ajax 请求，则返回 **true**。 |

![image](img/sq.jpg) **提示**   请注意，我们还在 Web 窗体中添加了一个 `meta` 元素。许多移动浏览器会假设 HTML 内容是为桌面浏览器设计的，因此它们会缩小以显示尽可能多的信息。然后用户会放大到他们感兴趣的页面部分。我们添加到 Web 窗体中的 `meta` 元素禁用了此功能，并确保移动浏览器在不缩放的情况下显示我们的内容。

还有更多属性可用，但现在移动设备的功能几乎与桌面设备相当，这些属性已不那么有用。关于这些属性，需要注意的一点是，这些值*并非*从请求中获取。这是因为 HTTP 不要求设备在请求内容时提供如此详细的信息。相反，请求中可用的信息（尤其是 `user-agent` 标头）用于标识*浏览器文件*中的条目。这是一组静态文本文件，包含在 .NET Framework 中，用于描述最常见的浏览器。

浏览器文件的确切位置取决于您运行的 Windows 和 .NET 版本，但对于我们的 64 位 Windows 8 开发机器，这些文件位于以下位置：

```
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Config\Browsers
```

这些文件仅包含关于不同浏览器的最基本信息，但对于本章来说已经足够，因为我们将使用 Opera Mobile Emulator 来模拟移动设备。（我们在第 5 章中介绍了此模拟器。）

![image](img/sq.jpg) **提示**   要获取更完整的浏览器信息，请安装 `51Degrees.mobi` NuGet 包。该包包含更全面的移动浏览器识别信息和类，提供了描述浏览器功能的附加属性。基础包是开源的，可免费使用。还有商业产品提供针对新设备的更快速更新以及更多描述性属性。我们一直对免费包的使用体验良好，但如果浏览器检测在您的应用程序中特别重要，请参阅 `http://51degrees.mobi/Home.aspx` 了解商业产品的详细信息。

您可以看到，如果我们从 Opera Mobile Emulator 请求 `Simple.aspx` Web 窗体，`IsMobileDevice` 的值会发生变化，如图 42-2 所示。

![9781430242543_Fig42-02.jpg](img/9781430242543_Fig42-02.jpg)

图 42-2. 在移动浏览器模拟器中显示 Simple.aspx Web 窗体

此图显示了 HTC Desire 配置文件的横向模式。该模拟器能够模拟各种智能手机和平板设备，以及包括触摸在内的不同输入类型。它不能替代使用真实设备进行测试，但我们发现在开发早期阶段，模拟器非常有用。（我们仅使用横向模式，因为它可以最大限度地减少每个图在页面上占用的空间。）

![image](img/sq.jpg) **提示**   在我们撰写本文时，Opera 网站上移动模拟器的链接已失效。我们能够通过 FTP 从链接 `ftp://ftp.opera.com/pub/opera/sdlbream/1210/Opera_Mobile_Emulator_12.1_Windows.exe` 获取最新版本（尽管在您阅读本文时可能有更新的版本可用）。

## 为移动设备切换母版页

一旦您知道如何检测移动设备，就可以以不同方式为移动设备定制内容。最简单的方法是根据 `IsMobileDevice` 属性的值设置母版页。当您需要向所有设备呈现相同的基本内容，但样式上有所调整时，此技术非常有用。为了向您展示如何实现，我们创建了一个名为 `Site.Master` 的新母版页，其内容如清单 42-4 所示。

***清单 42-4***.  Site.Master 文件的内容

```aspx
<%@ Master Language="C#" AutoEventWireup="true" 
    CodeBehind="Site.master.cs" Inherits="ClientDev.Site" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        div { margin-bottom: 10px; }
        span.message { font-size: xx-large;}
    </style>
</head>
<body>
    <asp:ContentPlaceHolder ID="ContentPlaceHolder1" runat="server">
    </asp:ContentPlaceHolder>
    <div>使用 Site.Master</div>
</body>
</html>
```

此母版页包含 `Simple.aspx` Web 窗体使用的 `style` 元素，以及一条明确表明正在使用该母版页的消息。我们需要明确何时使用 `Site.Master` 页面，因为我们还创建了一个名为 `Site.Mobile.Master` 的母版页，其内容如清单 42-5 所示。

***清单 42-5***.  Site.Mobile.Master 文件的内容

```aspx
<%@ Master Language="C#" AutoEventWireup="true" 
    CodeBehind="Site.Mobile.master.cs" Inherits="ClientDev.Site_Mobile" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <style>
        div { margin-bottom: 10px; }
        span.message { font-size: xx-large; font-family: sans-serif;
                       color: white; background-color: black}
    </style>
</head>
<body>
    <asp:ContentPlaceHolder ID="ContentPlaceHolder1" runat="server">
    </asp:ContentPlaceHolder>
    <div>使用 Site.Mobile.Master</div>
</body>
</html>
```

这两个母版页类似，但我们将用于移动浏览器的 `meta` 元素放在了 `Site.Mobile.Master` 文件中，更改了 CSS 样式，并在一个 `div` 元素中包含了母版文件的名称。在清单 42-6 中，您可以看到我们如何重新设计了 `Simple.



### 排版后的内容

`aspx` Web Form 需要适配母版页模型，我们在第 12 章中对此进行了描述。

***列表清单 42-6***。更新 `Simple.aspx` 文件以配合母版页使用

```
<%@ Page Title="" Language="C#" MasterPageFile="∼/Site.Master" 
    AutoEventWireup="true" CodeBehind="Simple.aspx.cs" Inherits="ClientDev.Simple" %>

<asp:Content ID="Content1" ContentPlaceHolderID="ContentPlaceHolder1" runat="server">
    <div>
        <span class="message">This is Simple.aspx</span>
    </div>
    <div> Mobile: <%: Request.Browser.IsMobileDevice %> </div>
    <div>
        <button>Button 1</button>
        <button>Button 2</button>
    </div>
</asp:Content>
```

最后一步是根据发出请求的浏览器是否被识别为移动设备，在代码隐藏类中选择 Web Form 将使用的母版页。您可以在列表清单 42-7 中看到我们是如何实现这一点的，该清单展示了 `Simple.aspx.cs` 代码隐藏文件的内容。

***列表清单 42-7***。`Simple.aspx.cs` 文件的内容

```
using System;

namespace ClientDev {
    public partial class Simple : System.Web.UI.Page {

        protected void Page_PreInit(object sender, EventArgs e) {
            MasterPageFile = Request.Browser.IsMobileDevice ?
                "Site.Mobile.Master" : "Site.Master";
        }
    }
}
```

`MasterPageFile` 属性指定了用于呈现 Web Form 的母版页路径，我们根据 `Request.Browser.IsMobileDevice` 属性来设置该值。母版页在页面生命周期的早期阶段被使用，因此我们必须在响应 `PreInit` 事件时设置 `MasterPageFile` 属性。（我们在第 16 章中描述了完整的 `Page` 事件集。）其结果是，我们根据请求 Web Form 的浏览器类型应用不同的标记和内容，如图 42-3 所示，该图展示了使用桌面版 Internet Explorer 和 Opera Mobile 模拟器显示的 `Simple.aspx` Web Form。

![9781430242543_Fig42-03.jpg](img/9781430242543_Fig42-03.jpg)

图 42-3。为移动设备更改母版页

## 通过母版页应用 JavaScript 库

对于某些内容，您只需应用不同的样式，以适合设备的方式呈现 HTML，特别是如果您采用了我们在本章开头提到的某些响应式设计特性。我们还可以使用特定于移动设备的母版页来更改发送给不同类型客户端的 JavaScript。这在涉及诸如 jQuery Mobile 之类的 JavaScript UI 工具包时尤其有用。

jQuery Mobile 会转换 HTML 文档，使其在移动设备上更易于访问。诸如按钮之类的元素会变得更大，更适合触摸交互。在列表清单 42-8 中，您可以看到我们是如何将 jQuery Mobile 应用到 `Site.Mobile.Master` 文件中的。

***列表清单 42-8***。将 jQuery Mobile 添加到 `Site.Mobile.Master` 文件

```
<%@ Master Language="C#" AutoEventWireup="true" 
    CodeBehind="Site.Mobile.master.cs" Inherits="ClientDev.Site_Mobile" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <style>
        div { margin-bottom: 10px; }
        span.message { font-size: xx-large; }
    </style>
    <%: System.Web.Optimization.Styles.Render("∼/bundle/jquerymobileCSS") %>
    <%: System.Web.Optimization.Scripts.Render("∼/bundle/jquerymobile") %>
</head>
<body>
    <div data-role="page">
        <div data-role="content">
            <asp:ContentPlaceHolder ID="ContentPlaceHolder1" runat="server">
            </asp:ContentPlaceHolder>
        </div>
        <div data-role="footer">Uses Site.Mobile.Master</div>
    </div>
</body>
</html>
```

我们添加了本章开头定义的 jQuery Mobile 捆绑包，并在 Web Form 内容周围的元素上应用了一些带有 `data-role` 属性的 `div` 元素。jQuery Mobile 使用这些 `data-role` 属性来识别不同类型的内容，因此，无论元素类型如何，`data-role` 值为 `footer` 的元素都会被样式化为固定页脚。您可以通过启动应用程序并使用移动模拟器请求 `Simple.aspx` Web Form 来查看应用 jQuery Mobile 的效果，如图 42-4 所示。

![9781430242543_Fig42-04.jpg](img/9781430242543_Fig42-04.jpg)

图 42-4。在移动站点母版页中应用 jQuery Mobile 的效果

![image](img/sq.jpg) **注意** 本书不打算深入介绍 jQuery Mobile，但 Adam 在其由 Apress 出版的《Pro jQuery》一书中提供了完整细节。

## 提供不同的 Web Form

另一种方法是创建和维护针对移动设备的不同 Web Form 集合。当您希望为移动用户提供不同的体验时，这非常有用。您可以添加或省略功能，也可以重构桌面用户接收的功能，以更好地适应移动设备屏幕和触摸交互。

为了演示这种方法，我们将使用在第 22 章中介绍的 Friendly URL 包。它不仅允许我们从 Web Form 请求中省略 ASPX 扩展名（这样我们就可以使用 URL `/Simple` 请求 `/Simple.aspx`），而且还支持向移动设备提供不同的 Web Form。

### 安装和配置包

从 Visual Studio 的 `Project` 菜单中选择 `Manage NuGet Packages`，然后在 `Online` 类别中找到 `Microsoft.AspNet.FriendlyUrls` 包。安装该包后，您会看到项目中添加了一些新的程序集引用，以及一个名为 `ViewSwitcher.aspx` 的用户控件（我们稍后会回到这一点）。我们需要启用友好 URL 支持，这在 `App_Start/RouteConfig.cs` 文件中完成，如列表清单 42-9 所示。

![image](img/sq.jpg) **提示** 系统可能会询问您是否要替换 `Site.Mobile.Master` 文件。请不要这样做，因为您将丢失本章前面创建的内容。

***列表清单 42-9***。在 `App_Start/RouteConfig.cs` 文件中启用友好 URL

```
using System.Web.Routing;
using System.Web.Http;
using Microsoft.AspNet.FriendlyUrls;

namespace ClientDev {
    public class RouteConfig {

        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapHttpRoute(name: "WebApiRoute",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional });

            routes.EnableFriendlyUrls();
        }
    }
}
```

### 提供自定义内容

当 Friendly URL 包找到与当前请求对应且文件后缀为 `.Mobile.aspx` 的 Web Form 时，它会向移动设备提供自定义内容。我们想要创建 `Simple.aspx` Web Form 的移动版本，因此必须创建一个名为 `Simple.Mobile.aspx` 的新 Web Form。您可以在列表清单 42-10 中看到该文件的内容。

***列表清单 42-10***。`Simple.Mobile.aspx` 文件的内容

```
<%@ Page Title="" Language="C#" MasterPageFile="∼/Site.Mobile.
```



```asp
<%@ Master Language="C#" AutoEventWireup="true" CodeBehind="Simple.aspx.cs" Inherits="ClientDev.Simple" %>
<asp:Content ID="Content1" ContentPlaceHolderID="ContentPlaceHolder1" runat="server">
    <div>
        <span class="message">这是 Simple.Mobile.aspx</span>
    </div>
    <div> 移动设备: <%: Request.Browser.IsMobileDevice %> </div>
    <div>
        <button>按钮 1</button>
        <button>按钮 2</button>
    </div>
</asp:Content>
```

这与我们用于 `Simple.aspx` 的基本结构相同，但我们将 `MasterPageFile` 属性的值修改为指向移动母版页。我们还更改了 `span` 元素的内容，以便在显示 Web Form 时能够清晰区分。启动应用程序并请求 `/Simple` URL 即可看到效果。桌面浏览器和移动浏览器将无缝获得相应的 Web Form，如图 42-5 所示。

![9781430242543_Fig42-05.jpg](img/9781430242543_Fig42-05.jpg)

图 42-5. 根据设备类型提供不同的 Web Form

![image](img/sq.jpg) **注意** 此友好 URL 功能仅适用于友好 URL。这意味着，如果移动浏览器请求 `/Simple`，它将收到 `Simple.Mobile.aspx` Web Form。但是，如果移动浏览器请求 `/Simple.aspx`，友好 URL 库将不会拦截该请求，桌面版 Web Form 将被传送。

## 允许用户选择

友好 URL 包包含一个名为 `ViewSwitcher` 的用户控件，您可以将其包含在 Web Form 或母版页中，为用户提供在 Web Form 的移动版和桌面版之间切换的手段。如果您的应用程序向移动设备提供不同的 Web Form，建议包含此控件，因为某些移动设备完全能够显示为桌面设计的內容。强制用户使用移动版应用程序可能会引起用户不满。在清单 42-11 中，您可以看到我们如何将此控件应用于 `Site.Mobile.Master` 文件。

***清单 42-11***. 将 `ViewSwitcher` 控件应用于 `Site.Mobile.Master` 文件

```asp
<%@ Master Language="C#" AutoEventWireup="true"
    CodeBehind="Site.Mobile.master.cs" Inherits="ClientDev.Site_Mobile" %>

<%@ Register Src="∼/ViewSwitcher.ascx" TagPrefix="friendlyUrls" TagName="ViewSwitcher" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <style>
        div { margin-bottom: 10px; }
        span.message { font-size: xx-large; }
    </style>
    <%: System.Web.Optimization.Styles.Render("∼/bundle/jquerymobileCSS") %>
    <%: System.Web.Optimization.Scripts.Render("∼/bundle/jquerymobile") %>
</head>
<body>
    <div data-role="page">
        <div data-role="content">
            <asp:ContentPlaceHolder ID="ContentPlaceHolder1" runat="server">
            </asp:ContentPlaceHolder>
        </div>
        <div data-role="footer">
            <friendlyUrls:ViewSwitcher runat="server" />
        </div>
    </div>
</body>
</html>
```

我们需要将相同的控件添加到 `Site.Master` 文件中，以便用户可以切换回来，如清单 42-12 所示。

***清单 42-12***. 将 `ViewSwitcher` 控件应用于 `Site.Master` 文件

```asp
<%@ Master Language="C#" AutoEventWireup="true"
    CodeBehind="Site.master.cs" Inherits="ClientDev.Site" %>

<%@ Register Src="∼/ViewSwitcher.ascx" TagPrefix="friendlyUrls" TagName="ViewSwitcher" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        div { margin-bottom: 10px; }
        span.message { font-size: xx-large;}
    </style>
</head>
<body>
    <asp:ContentPlaceHolder ID="ContentPlaceHolder1" runat="server">
    </asp:ContentPlaceHolder>
    <div>
        <friendlyUrls:ViewSwitcher runat="server" />
    </div>
</body>
</html>
```

`ViewSwitcher` 控件会向页面添加链接，允许用户选择他们接收的内容类型。这同样适用于桌面浏览器和移动浏览器，如图 42-6 所示。

![9781430242543_Fig42-06.jpg](img/9781430242543_Fig42-06.jpg)

图 42-6. 在移动版和桌面版 Web Form 之间切换

![image](img/sq.jpg) **提示** 尽管 Web Form 发生了变化，但母版页保持不变。这是因为友好 URL 包会根据请求动态更改母版页。

### 综合运用

为了结束本章——以及本书——我们想向您展示 ASP.NET 框架的各项功能是如何紧密结合的，并将移动设备检测与本书中介绍的各种功能整合在一起。为此，我们将创建一个模块，该模块会自动将移动设备对 `Simple.aspx` 等 Web Form 的请求映射到 `Simple.Mobile.aspx`。友好 URL 包将为其路由的请求执行此操作，而我们的模块将通过直接处理 Web Form 请求来补充此功能。您可以在清单 42-13 中看到我们是如何实现这一点的，该清单显示了添加到项目中的 `MobileModule.cs` 类文件的内容。

***清单 42-13***. `MobileModule.cs` 文件的内容

```csharp
using System.IO;
using System.Web;

namespace ClientDev {
    public class MobileModule : IHttpModule {

        public void Init(HttpApplication context) {
            context.BeginRequest += (src, args) => {
                string requested = context.Request.Path;
                if (requested.ToLower().EndsWith(".aspx")
                        && !requested.ToLower().EndsWith(".mobile.aspx")
                        && context.Request.Browser.IsMobileDevice) {
                    string[] pathElems = requested.Split('.');
                    pathElems[pathElems.Length -1] = "Mobile.aspx";
                    string target = string.Join(".", pathElems);
                    if (File.Exists(context.Request.MapPath(target))) {
                        context.Server.Transfer(target);
                    }
                }
            };
        }

        public void Dispose() {
            // 不执行任何操作
        }
    }
}
```

我们在第 14 章中描述了模块的工作原理，在此模块中，我们处理 `BeginRequest` 事件（在第 13 章中描述）来检查请求。我们使用 `HttpRequest.Path` 属性（在第 22 章中描述）检查请求是否针对 `ASPX` 文件，并使用 `IsMobileDevice` 属性（在本章中描述）判断请求是否来自移动设备。我们还检查以确保请求不是针对以 `.Mobile.aspx` 结尾的 Web Form，因为我们不想干扰那些已经在请求移动版 Web Form 的请求。

我们也不想干扰那些没有对应移动版 Web Form 的请求，因此我们使用基本的 C# 字符串处理将诸如 `/Simple.aspx` 之类的字符串映射到 `/Simple.Mobile.aspx`，然后使用 `HttpRequest.MapPath` 方法（在第 22 章中描述）来查找移动版 Web Form 文件在磁盘上的位置（如果存在）。`MapPath` 方法会转换文件名，但不会检查文件是否存在，因此我们使用 `File.Exists` 方法来判断是否存在可用的移动版 Web Form。



如果一切条件都满足——请求的是`ASPX`文件，请求不是针对 Web Form 的移动版本，请求来自移动设备，并且存在可用的移动 Web Form——我们就使用`HttpServerUtility.Transfer`方法（如第 17 章所述）从所请求的 Web Form 的移动版本生成结果。我们需要在`Web.config`文件中注册该模块。您可以在清单 42-14 中看到我们是如何做到这一点的。我们在第 22 章中解释了 ASP.NET 如何使用配置文件，并在第 14 章中解释了如何注册模块。（`handlers`部分是由我们通过 NuGet 安装的包添加的。）

**清单 42-14**。在`Web.config`文件中注册模块

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>

  <system.webServer>
    <modules>
      <add name="Mobile" type="ClientDev.MobileModule"/>
    </modules>
     
    <handlers>
      <remove name="ExtensionlessUrlHandler-ISAPI-4.0_32bit" />
      <remove name="ExtensionlessUrlHandler-ISAPI-4.0_64bit" />
      <remove name="ExtensionlessUrlHandler-Integrated-4.0" />
      <add name="ExtensionlessUrlHandler-ISAPI-4.0_32bit" path="*."
           verb="GET,HEAD,POST,DEBUG,PUT,DELETE,PATCH,OPTIONS" modules="IsapiModule"
           scriptProcessor="%windir%\Microsoft.NET\Framework\v4.0.30319\aspnet_isapi.dll"
           preCondition="classicMode,runtimeVersionv4.0,bitness32"
           responseBufferLimit="0" />
      <add name="ExtensionlessUrlHandler-ISAPI-4.0_64bit" path="*."
           verb="GET,HEAD,POST,DEBUG,PUT,DELETE,PATCH,OPTIONS" modules="IsapiModule"
         scriptProcessor="%windir%\Microsoft.NET\Framework64\v4.0.30319\aspnet_isapi.dll"
          preCondition="classicMode,runtimeVersionv4.0,bitness64"
          responseBufferLimit="0" />
      <add name="ExtensionlessUrlHandler-Integrated-4.0" path="*."
          verb="GET,HEAD,POST,DEBUG,PUT,DELETE,PATCH,OPTIONS"
          type="System.Web.Handlers.TransferRequestHandler"
          preCondition="integratedMode,runtimeVersionv4.0" />
    </handlers>
  </system.webServer>
</configuration>
```

添加该模块后，移动设备可以请求像`Simple.aspx`这样的 Web Form，并转而接收`Simple.Mobile.aspx` Web Form 的内容。

### 总结

在本章中，我们向您展示了 ASP.NET 框架提供的用于检测移动设备并定制发送给它们的内容的功能。我们向您展示了如何为移动设备更改母版页，以及如何提供 Web Form 的移动版本。最后，我们以一个简单的模块结束了本章，该模块整合了本书中介绍的各种功能，以无缝地向移动设备提供 Web Form 的移动版本。

这就是我们要教给您的关于 ASP.NET 框架的全部内容。我们从创建一个简单的应用程序开始，然后带您全面了解了框架中的不同组件，并向您展示了如何配置、自定义或完全替换它们。

我们祝愿您在 Web Form 项目中取得圆满成功，并且我们只希望您能像我们享受编写本书一样享受阅读它的过程。

## 索引

![images](img/square1.jpg) **A**

- `AcquireRequestState`事件
- `AddAttribute`方法
- `AddButtonClickHandlers`方法
- `addClass`函数
- `AddError`方法
- `Admin.Master`页面
- Ajax
    - `categoryFilter`
    - 事件验证
        - 禁用事件验证
        - `DropDownList`控件
        - `EventValidationDemo.aspx`文件
        - 替换
        - `span`元素
        - 触发器
    - `ModelBinding.aspx`
    - `productController.cs`文件
    - `product`仓库类
    - `UpdatePanel`
    - Web 服务
        - 应用程序数据
        - `Data.aspx` Web Form
        - `deleteData`函数
        - `Get`方法
        - 目标
        - HTTP 方法
        - JSON
        - JSON 格式化器
        - `Json.Net`包
        - `/Models/Product.cs`文件
        - 模型验证错误
        - `ProductController`类
        - `ProductController.cs`文件
        - `ProductID`属性
        - `ProductView`类
        - REST
        - 路由配置
        - `script/data.js`文件
        - 测试
        - `updateData`函数
        - Web API 功能
- `AjaxSourceModule.cs`
- `AllowPaging`属性
- `AlternatingItemTemplate`
- `AppendDataBoundItems`属性
- `Application_BeginRequest`方法
- `Application_End`方法
- `Application_End(src, args)`
- `applicationhost.config`文件
- 应用程序生命周期
    - `Application_End`方法
    - `Application_End(src, args)`
    - `Application_Start`方法
    - `Application_Start(src, args)`
    - `Default.aspx` Web Form
    - 初始化
- 应用程序设置
    - *vs.* 应用程序状态
    - 代码隐藏方法
    - 定义
    - 显示
    - 重写
- `Application_Start`方法
- `Application_Start(src, args)`
- `App_Start/BundleConfig.cs`文件
- `asp:Content`控件
- ASP.NET 4.5
- ASP.NET 应用程序



