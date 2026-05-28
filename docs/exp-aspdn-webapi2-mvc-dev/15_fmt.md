# 十五、绑定简单数据类型

在本章中，我将深入描述参数绑定系统，向您展示获取简单类型参数值的不同方法，并解释 Web API 如何使用一系列不同的组件来获取调用动作方法所需的数据值。我在本章中描述的特性也用于使用来自 URL 的数据绑定复杂类型，我将在第 16 章中解释。表 [15-1](#Tab1) 总结了这一章。

表 15-1。Chapter Summary

| 问题 | 解决办法 | 列表 |
| --- | --- | --- |
| 为绑定简单操作方法参数类型添加新的数据源。 | 实现自定义的值提供者和值提供者工厂。 | 1–9 |
| 将值提供程序应用于单个操作方法参数。 | 使用`ValueProvider`属性或从`ModelBindingAttribute`或`ParameterBindingAttribute`类派生一个新属性。 | 10–15 |
| 将自定义值提供者集成到默认的 Web API 行为中，以便在不需要属性的情况下使用它。 | 向服务集合注册值提供者工厂。确保定制工厂实现了`IUriValueProviderFactory`接口，并且 action method 参数是可选的。 | 16–19 |
| 集成自定义值提供程序，以便根据操作方法参数的名称来使用它。 | 定义参数绑定规则。 | Twenty |
| 集成自定义值提供程序，以便仅当没有来自其他提供程序的值时才使用它。 | 定义一个参数绑定，查询所有已注册的值提供者。 | 21–24 |

## 准备示例项目

我将继续使用前几章的 ExampleApp 项目，但是我将清理前一章的内容，删除从`HttpRequestMessage`对象手动获取数据的代码。清单 15-1 显示了修改后的`BindingsController`类。

清单 15-1。整理 BindingsController.cs 文件中的代码

```csharp
using System.Web.Http;
using ExampleApp.Models;

namespace ExampleApp.Controllers {
    public class BindingsController : ApiController {
        private IRepository repo;
        public BindingsController(IRepository repoArg) {
            repo = repoArg;
        }
        [HttpGet]
        [HttpPost]
        public int SumNumbers(Numbers numbers) {
            return numbers.First + numbers.Second;
        }
    }
}
```

Tip

请记住，您不必自己创建示例项目。你可以从[press 免费下载每一章的源代码。com](http://apress.com/) 。

我已经返回使用`Numbers`模型类作为`SumNumbers`动作方法的参数。清单 15-2 显示了对`Bindings.cshtml`文件的相应更改，允许用户更改用于目标动作方法的数据值。

清单 15-2。重置 Bindings.cshtml 文件的内容

```html
@{ ViewBag.Title = "Bindings"; }
@section Scripts { <script src="∼/Scripts/bindings.js"></script> }
<div class="alert alert-success" data-bind="css: { 'alert-danger': gotError }">
    <span data-bind="text: response()"></span>
</div>
<div class="form-group">
    <label>First Number</label>
    <input class="form-control" data-bind="value: viewModel().first" />
</div>
<div class="form-group">
    <label>Second Number</label>
    <input class="form-control" data-bind="value: viewModel().second" />
</div>
<button class="btn btn-primary" data-bind="click: sendRequest">Send Request</button>
```

清单 15-3 显示了`bindings.js`文件的内容，其中我已经返回到使用 POST 请求，该请求包含由客户端视图模型定义的属性。

清单 15-3。重置 bindings.js 文件的内容

```javascript
var viewModel = ko.observable({ first: 2, second: 5 });
var response = ko.observable("Ready");
var gotError = ko.observable(false);
var sendRequest = function (requestType) {
    $.ajax("/api/bindings/sumnumbers", {
        type: "POST",
        data: viewModel(),
        success: function (data) {
            gotError(false);
            response("Total: " + data);
        },
        error: function (jqXHR) {
            gotError(true);
            response(jqXHR.status + " (" + jqXHR.statusText + ")");
        }
    });
};
$(document).ready(function () {
    ko.applyBindings();
});
```

最后的准备工作是从`WebApiConfig.cs`文件中移除绑定规则，如清单 15-4 所示，并整理路由配置语句以移除我不再需要的语句。

清单 15-4。重置 WebApiConfig.cs 文件的内容

```csharp
using System.Web.Http;
using ExampleApp.Infrastructure;

namespace ExampleApp {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.DependencyResolver = new NinjectResolver();
            config.MapHttpAttributeRoutes();
            config.Routes.MapHttpRoute(
                name: "Binding Example Route",
                routeTemplate: "api/{controller}/{action}/{first}/{second}"
            );
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );
        }
    }
}
```

## 准备通用代码

在本章的第一部分，我将重点介绍如何通过参数绑定过程定制简单数据类型的绑定方式。Web API 附带了一套完整的类，可以绑定内置的简单类型，这样一个`string`或`int`参数就可以与请求 URL 或主体中的一个值相匹配，正如我在[第 14 章](14.html)中演示的那样。

我将向您展示如何将参数绑定到请求头，而不是复制这个功能。这在实际项目中并不十分有用，但它为展示可用的定制技术提供了合适的基础。

在接下来的几节中，我将向您展示如何以不同的方式绑定头部，为了减少重复，我将处理头部的代码放入了它自己的类文件中。清单 15-5 显示了我添加到`Infrastructure`文件夹中的`HeadersMap.cs`类文件的内容。

清单 15-5。HeadersMap.cs 文件的内容

```csharp
using System.Collections.Generic;
using System.Linq;
using System.Net.Http.Headers;

namespace ExampleApp.Infrastructure {
    public class HeadersMap {
        private Dictionary<string, string> headersCollection;
```

# HeadersMap 类与值提供者

`HeadersMap`类维护一个字典，其中填充了来自`HttpHeaders`对象的标题名和值。为了更容易地使用标题名作为动作方法参数，我去掉了连字符并将名称转换成小写，这样`User-Agent`就存储为`useragent`。

在`System.Net.Http`名称空间中定义了`HttpHeaders`类，当我开始构建绑定代码时，我将通过`HttpRequestMessage.Headers`属性获得实例。`HttpHeader`类是一个集合，对于请求中的每个头部，它将包含头部名称的`string`映射到包含一个或多个值的`IEnumerable<string>`。可以通过表 [15-2](#Tab2) 中描述的方法访问各个标题。

> **Note**
> 表 [15-2](#Tab2) 中的一些方法可以用来修改报头，因为`HttpResponseMessage`也使用`HttpHeader`类来定义将在 HTTP 响应中发送的报头。

## 表 15-2。The Methods Defined by the HttpHeaders Class

| 名字 | 描述 |
| --- | --- |
| `Add(header, IEnumerable<value>)` | 将具有值枚举的指定标头添加到集合中 |
| `Add(header, value)` | 将指定的标头和值添加到集合中 |
| `Clear()` | 从集合中移除所有标头 |
| `Contains(header)` | 如果集合中有指定名称的标题，则返回`true` |
| `GetValues(header)` | 返回一个包含指定标题值的`IEnumerable<string>` |
| `Remove(header)` | 从集合中移除指定的标头 |

我不能直接处理`HttpHeaders`对象，因为我想允许一个参数，比如`userAgent`匹配`User-Agent`头，这意味着我需要提取头数据并处理它，以便更容易处理。`HttpHeader`类实现了`IEnumerable<KeyValuePair<string, IEnumerable<string>>>`接口，该接口可用于枚举所有收集的头。这是我在第 14 章中使用查询字符串参数时遇到的同一个接口，我以同样的方式处理它:使用 LINQ `ToDictionary`方法创建一个更容易使用的数据结构，就像这样:

```csharp
headersCollection = headers.ToDictionary(
    x => x.Key.ToLower().Replace("-", string.Empty), x => string.Join(",", x.Value));
```

我处理每个头名称，使其与我将用于参数名称的格式相匹配，并使用`string.Join`方法将多个头值连接成一个字符串。

> **Tip**
> 这一节我省略了一些细节。事实上，`HttpHeaders`类有两个子类——`HttpRequestHeaders`和`HttpResponseHeaders`——它们提供了额外的成员，使得获取和设置 HTTP 规范允许在请求和响应消息中使用的头部集合变得容易。我在本章后面的“创建参数绑定规则”一节中使用了`HttpRequestHeaders`类，但是我更喜欢直接使用`HttpHeaders`类。

## 使用价值提供者和价值提供者工厂

值提供者负责获取一个简单的数据值。值提供者被赋予所需数据项的名称，并返回其值。值通常来自请求，但是可以使用任何数据源，包括数据模型。数据项的名称取决于使用值提供程序的上下文。对于参数绑定，它将是动作方法参数的名称，而对于模型绑定，它将是正在被实例化的类的属性的名称。

值提供者工厂负责根据操作方法参数的描述创建值提供者的实例。工厂往往在处理请求时做大部分工作，准备多个数据值的源(如请求的头),然后当请求到达时，值提供者返回单个值。表 [15-3](#Tab3) 将价值提供者和他们的工厂放在上下文中。

## 表 15-3。Putting Value Providers and Value Provider Factories in Context

| 问题 | 回答 |
| --- | --- |
| 它们是什么？ | 值提供者负责在处理操作方法之前为单个参数提供值。值提供者工厂负责决定值提供者是否能够提供值并向 Web API 提供值的实例。 |
| 你应该什么时候使用它？ | 当您希望从请求的部分(而不是 URL 或正文)或从其他数据源完全绑定参数值时，请使用值提供者和值提供者工厂。 |
| 你需要知道什么？ | 值提供者和值提供者工厂也在模型绑定过程中使用。详见[第十六章](16.html)和[第十七章](17.html)。 |

### 了解价值提供商和价值提供商工厂

值提供者实现了在`System.Web.Http.ValueProviders`名称空间中定义的`IValueProvider`接口。清单 15-6 显示了`IValueProvider`接口的定义。

**清单 15-6。IValueProvider 接口**

```csharp
namespace System.Web.Http.ValueProviders {
    public interface IValueProvider {
        bool ContainsPrefix(string prefix);
        ValueProviderResult GetValue(string key);
    }
}
```

我在第 16 章和第 17 章的[中描述了`ContainsPrefix`方法的作用，但是目前最感兴趣的是`GetValue`方法。当需要一个值时调用该方法，结果用`ValueProviderResult`类的实例表示，该类定义了表](16.html) [15-4](#Tab4) 中所示的属性和方法。

## 表 15-4。The Properties and Method Defined by the ValueProviderResult Class

| 名字 | 描述 |
| --- | --- |
| `RawValue` | 此属性用于存储值提供程序从请求中获取的值。 |
| `AttemptedValue` | 该属性最初被设置为与`RawValue`相同，但是如果存在模型验证错误，将用于包含错误消息。有关 Web API 模型验证的详细信息，请参见[第 18 章](18.html)。 |
| `Culture` | 获取值的区域性。这在转换由`RawValue`属性返回的对象时使用，并且如果值没有文化考虑，则应该设置为`CultureInfo.InvariantCulture`。 |
| `ConvertTo(T)` | 尝试将值转换为指定的类型。详见[第 16 章](16.html)。 |

`RawValue`和`AttemptedValue`属性会引起混淆，但是您只需将这两个属性设置为从请求中提取的值，如果有模型验证问题，就让 Web API 更改`AttempedValue`。您不能直接设置表 [15-4](#Tab4) 中的属性，但是`ValueProviderResult`类提供了一个接受所有三个属性参数的构造函数，您可以在清单 15-8 中看到它的使用。

注意，由`IValueProvider`接口定义的方法不提供对请求细节的访问。这是因为`IValueProvider`的实例是由`ValueProviderFactory`类创建的，这些类负责让值提供者访问它所需要的上下文信息。清单 15-7 显示了抽象`ValueProviderFactory`类的定义。

**清单 15-7。抽象 ValueProviderFactory 类**

```csharp
using System.Web.Http.Controllers;

namespace System.Web.Http.ValueProviders {
```

# Caution

不要试图使用用于执行数据操作的值提供者。例如，对于`BindingsController`中的`SumNumbers`动作方法，值提供者可能会在请求中找到`first`和`second`值，并将它们相加，为动作方法提供一个`sum`参数。这打破了有助于应用易于理解和维护的关注点分离。顾名思义，只使用值提供者来提供数据值，并将操作留在它们所属的地方。

`ValueProviderFactory`类定义了一个名为`GetValueProvider`的抽象方法，当一个动作方法参数需要一个值时，就会调用这个抽象方法。一个`HttpActionContext`对象被传递给`GetValueProvider`，这允许从`ValueProviderFactory`派生的类检查请求，并决定它们负责的`IValueProvider`实现是否能够为请求提供值。(如果这没有立即的意义，不要担心；我将向您展示如何创建定制工厂和提供者。)表 [15-5](#Tab5) 描述了由`HttpActionContext`类定义的属性。

表 15-5。The Properties Defined by the HttpActionContext Class

| 名字 | 描述 |
| --- | --- |
| `ActionArguments` | 返回一个`Dictionary<string, object>`，它将动作方法参数的名称映射到它们的类型。 |
| `ActionDescriptor` | 返回一个描述将要调用的动作方法的`HttpActionDescriptor`对象。参见[第二十二章](22.html)。 |
| `ControllerContext` | 返回一个描述控制器的`HttpControllerContext`对象，在该控制器中定义了动作方法。见[第 19 章](19.html)关于这个类的细节。 |
| `ModelState` | 返回一个在模型验证过程中使用的`ModelStateDictionary`对象，我在第 18 章的[中描述过。](18.html) |
| `Request` | 返回描述当前请求的`HttpRequestMessage`对象。 |
| `RequestContext` | 返回提供请求补充信息的`HttpRequestContext`对象。 |
| `Response` | 返回将用于向客户端产生响应的`HttpResponseMessage`对象。 |

`HttpActionContext`类提供了大量的上下文信息，但是大多数`ValueProviderFactory`实现要么总是创建并返回一个值提供者，要么基于`HttpRequestMessage`对象的某些方面来这样做，比如用于请求的 HTTP 动词。

## 创建自定义值提供者和工厂

由值提供者定义的`GetValue`方法可以被多次调用以获得不同参数的值，这意味着在工厂类的`GetValueProvider`方法内的值提供者构造函数中执行任何请求数据解析都是明智的。为了演示，我在`Infrastructure`文件夹中添加了一个名为`HeaderValueProvider.cs`的类文件，并用它来定义清单 15-8 中所示的值提供者。

清单 15-8。HeaderValueProvider.cs 文件的内容

```csharp
using System.Globalization;
using System.Web.Http.ValueProviders;

namespace ExampleApp.Infrastructure {
    public class HeaderValueProvider : IValueProvider {
        private HeadersMap headers;

        public HeaderValueProvider(HeadersMap map) {
            headers = map;
        }

        public ValueProviderResult GetValue(string key) {
            string value = headers[key];
            return value == null
                ? null
                : new ValueProviderResult(value, value, CultureInfo.InvariantCulture);
        }

        public bool ContainsPrefix(string prefix) {
            return false;
        }
    }
}
```

# Caution

Web API 接口和类的名称与 MVC 框架定义的名称相同。两个框架都有一个`IValueProvider`接口和一个`ValueProviderFactory`类(如果你看一下源代码，你会发现在幕后有很多共同的代码)。当使用 Visual Studio 解析类名时，很容易选择错误的命名空间，并以无法编译的类告终。Web API 值提供者类型在`System.Web.Http.ValueProviders`名称空间中定义。

`HeaderValueProvider`类定义了一个接收`HeadersMap`类实例的构造函数，`GetValue`方法检查`HeadersMap`是否包含一个匹配属性名的头。如果有，它创建并返回一个包含头值的`ValueProviderResult`类的实例。

不要求`GetValue`方法返回值，如果没有对应的头，我就返回`null`，表示值提供者代表的数据不能用来绑定参数。Web API 在尝试进行参数绑定时，一般会使用多个值提供者工厂和值提供者，当一个值提供者返回`null`时，Web API 会转移到下一个值提供者，再次尝试。

为了定义值提供者工厂，我在`Infrastructure`文件夹中添加了一个名为`HeaderValueProviderFactory.cs`的类文件，并用它来定义清单 15-9 中所示的类。

清单 15-9。HeaderValueProviderFactory.cs 文件的内容

```csharp
using System.Net.Http;
using System.Web.Http.Controllers;
using System.Web.Http.ValueProviders;

namespace ExampleApp.Infrastructure {
    public class HeaderValueProviderFactory : ValueProviderFactory {
        public override IValueProvider GetValueProvider(HttpActionContext context) {
            if (context.Request.Method == HttpMethod.Post) {
                return new HeaderValueProvider(new HeadersMap(context.Request.Headers));
            } else {
                return null;
            }
        }
    }
}
```

当您开始与价值提供者合作时，很容易认为工厂是绑定过程的被动参与者，但事实并非如此。工厂的工作是检查`HttpActionContext`对象，并决定它所负责的值提供者是否可以用于绑定当前请求的值。

这并不意味着工厂必须弄清楚值提供者是否能够为特定的参数生成一个值——只是这个请求提供者是否能够处理。这允许值提供者工厂返回不同的值提供者来处理一系列请求类型，或者决定根本不创建值提供者。

为了演示这是如何工作的，我将`GetValueProvider`方法做得比`HeaderValueProviderFactory`类中需要的稍微复杂一些。我使用由`HttpActionContext`类定义的`Request.Method`属性来确定请求是否是使用 POST 动词发出的。如果有，那么我创建并返回一个`HeaderValueProvider`的实例。如果没有，我返回`null`，表示工厂不愿意贡献一个值提供者来为这个请求绑定参数。发生这种情况时，Web API 将尝试通过另一个值提供者工厂进行绑定，或者，如果没有可用的值提供者工厂，则生成一个绑定错误。

## 应用自定义值提供者和工厂

创建自定义值提供者和工厂只是该过程的一部分；您还必须应用它，以便 Web API 使用它来获取参数值。有几种不同的方式来配置值提供者及其工厂的使用方式，我将在下面的小节中进行描述。我描述的一些技术不如其他技术有用和方便，但是它们允许我演示一些最重要的 Web API 组件如何组合在一起，以及您如何定制或替换它们的行为。

### 了解 Web API 如何查找值

当 Web API 需要一个简单类型参数的值时，它会尝试以三种不同的方式找到一个值。在接下来的小节中，我将向您展示它们中的每一个，并演示如何使用它们来设置值提供者工厂，以便从值提供者获得参数值。

首先，Web API 检查模型绑定属性是否已经直接应用于该属性。在第 14 章的[中，当我使用`FromBody`属性来指导 Web API 在请求体中查找值时，您看到了一个这样的例子。](14.html)

如果没有这样的属性，Web API 会寻找一个参数绑定规则。我在第 14 章中也演示了这些，当时我向你展示了如何在应用中应用一个属性。这是一条基本规则；正如您将了解到的，绑定规则系统可以做更多的事情。

最后，如果没有直接应用的属性，也没有参数绑定规则，那么 Web API 的行为就好像参数已经用`FromUri`属性进行了修饰。这是默认行为，意味着如果没有指定值的替代来源，则从请求路由或查询字符串中获取值。

特定参数的值的来源可以在应用的配置阶段静态地计算出来。Web API 可以查看参数以了解是否有属性，检查参数绑定规则集以了解是否有针对特定参数的规则，或者决定使用默认行为，所有这些都在应用开始处理请求之前进行。

在配置阶段确定如何绑定特定的参数，可以在处理请求时更快地获得值，因为分析已经执行，结果已经缓存，避免了每次调用操作方法时都需要对操作方法进行反射。

缓存绑定信息需要 Web API 定义一个类来描述每个参数的值的来源，这是`HttpParameterBinding`类的工作，它在`System.Web.Http.Controllers`命名空间中定义，并定义表 [15-6](#Tab6) 中描述的属性和方法。

表 15-6。

The Properties and Method Defined by the `HttpParameterBinding` Class

| 名字 | 描述 |
| --- | --- |
| `Descriptor` | 返回与该绑定相关联的`HttpParameterDescriptor`对象(并将其传递给构造函数)。 |
| `ErrorMessage` | 返回一个字符串，该字符串在绑定失败时用作错误信息。如果没有被覆盖，这个属性将返回`null`。 |
| `IsValid` | 如果绑定成功，则返回`true`。如果未被覆盖，则当`ErrorMessage`属性返回`null`时，该属性返回 true。 |
| `WillReadBody` | 如果将从请求体中读取参数值，则返回`true`。该属性用于检测何时从主体中读取多个参数值，以便报告错误(如第 14 章中的[所示)。](14.html) |
| `ExecuteBindingAsync(metadata, context, cancelToken)` | 调用此方法来执行绑定并获取参数值。有关详细信息，请参见以下内容。 |
| `SetValue(context, value)` | 这个受保护的方法用于设置参数值。参数是传递给`ExecuteBindingAsyncMethod`的`HttpActionContext`对象和参数值。 |

`HttpParameterBinding`类是抽象的，被派生来提供绑定实现类，这些类覆盖`ExecuteBindingAsync`方法来提供来自不同数据源的值，包括请求 URL 和主体。

目前不要太担心`HttpParameterBinding`类，要记住的是，我在接下来的小节中展示的每种技术都会产生一个`HttpParameterBinding`类的实例，Web API 将缓存该实例，然后在需要参数值时使用它。在“基于 `ParameterBindingAttribute` 类创建自定义属性”一节中，我将向您展示如何创建自定义的`HttpParameterBinding`实现。

### 应用带有属性的值提供者工厂

当 Web API 需要一个值时，它首先会查看已经应用于 action 方法中的参数的属性。特别是，Web API 寻找从抽象的`ParameterBindingAttribute`类派生的属性，该类在`System.Web.Http.Controllers`名称空间中定义。清单 15-10 显示了`ParameterBindingAttribute`类的定义。

清单 15-10。`ParameterBindingAttribute` 类的定义

```csharp
using System.Web.Http.Controllers;

namespace System.Web.Http
{
    [AttributeUsage(AttributeTargets.Class | AttributeTargets.Parameter,
        Inherited = true, AllowMultiple = false)]
    public abstract class ParameterBindingAttribute : Attribute
    {
        public abstract HttpParameterBinding GetBinding(HttpParameterDescriptor
            parameter);
    }
}
```

一旦知道 Web API 试图为每个参数找到一个`HttpParameterBinding`对象，属性的定义就很简单了。`ParameterBindingAttribute`定义了一个抽象的`GetBinding`方法，它接受一个`HttpParameterDescriptor`对象并返回一个`HttpParameterBinding`，该对象可以被缓存，然后在 Web API 处理一个针对定义参数的 action 方法的请求时使用。

`HttpParameterDescriptor`类用于描述 Web API 正在寻找绑定的参数。它定义了表 [15-7](#Tab7) 中所示的属性。其中一些属性仅在绑定和验证复杂类型时使用，我在第 18 章的[中描述过。](18.html)

表 15-7。

The Properties Defined by the `HttpParameterDescriptor` Class

| 名字 | 描述 |
| --- | --- |
| `ActionName` | 返回操作方法的名称。 |
| `Configuration` | 返回`HttpConfiguration`对象。 |
| `DefaultValue` | 返回参数类型的默认值。 |
| `IsOptional` | 如果参数是可选的，则返回`true`。(有关使用可选参数的有趣方面，请参见“扩展默认行为”一节。) |
| `ParameterBindingAttribute` | 返回应用于参数以控制绑定的属性(如果有)。 |
| `ParameterName` | 返回参数的名称。 |
| `ParameterType` | 返回参数的类型。 |
| `Prefix` | 返回参数的前缀。我在第 16 章和第 17 章解释前缀。 |

`ParameterBindingAttribute.GetBinding`方法的工作是处理一个描述参数的`HttpParameterDescriptor`对象，并产生一个能够在运行时为该参数产生一个值的`HttpParameterBinding`对象。这种模式——产生一个`HttpParameterBinding`来交换一个`HttpParameterDescriptor`——在本章的这一部分反复出现，因为它是 Web API 用来处理参数绑定的基本机制。

#### 使用内置参数绑定属性

Web API 包括一个`ValueProvider`属性，它可以应用于属性，以便通过值提供者工厂获得值。在清单 15-11 中，您可以看到我如何更新了`Bindings`控制器中的`SumNumbers`动作方法来定义一个新的参数，并使用`ValueProvider`属性来告诉 Web API 应该从我在上一节中定义的值提供者工厂中获取值。

清单 15-11。在 `BindingsController.cs` 文件中添加由值提供程序工厂绑定的参数

```csharp
using System.Web.Http;
using ExampleApp.Models;
using System.Web.Http.ValueProviders;
using ExampleApp.Infrastructure;

namespace ExampleApp.Controllers
{
    public class BindingsController : ApiController
    {
        private IRepository repo;

        public BindingsController(IRepository repoArg)
        {
            repo = repoArg;
        }

        [HttpGet]
        [HttpPost]
        public string SumNumbers(Numbers numbers,
```

我定义了一个名为`accept`的新参数，并对其应用了`ValueProvider`属性。除了定义新参数和应用属性之外，我还将方法的返回类型更改为`string`，这样我就可以在发送给客户端的响应中包含`accept`参数的值。

`accept`参数是一个简单类型，如果没有`ValueProvider`属性，默认行为将无法找到它的值。(如果没有该属性，默认行为将是就像应用了`FromUri`属性一样，并尝试在路由数据或查询字符串中查找`accept`的值。)

为了覆盖默认行为，我使用了`ValueProvider`属性，该属性接受一个参数，该参数指定应该用来获取参数值的值提供者工厂的类型，如下所示:

```
[ValueProvider(typeof(HeaderValueProviderFactory))] string accept) {

return string.Format("{0} (Accept: {1})",

numbers.First + numbers.Second, accept);

}

}

}
```

要测试参数绑定属性，启动应用，使用浏览器导航到`/Home/Bindings`，并单击 Send Request 按钮。显示的数据包括`Accept`标题。对于 jQuery，`Accept`头默认为`*/*`，如图 [15-1](#Fig1) 所示。

![A978-1-4842-0085-8_15_Fig1_HTML.jpg](img/A978-1-4842-0085-8_15_Fig1_HTML.jpg)

图 15-1。

Displaying a value obtained from a request header via parameter binding

### 基于 `ModelBindingAttribute` 类创建自定义属性

使用`ValueProvider`属性是可行的，但是在每个参数旁边包含值提供者工厂的名称会导致代码难以阅读。幸运的是，通过从`ModelBinderAttribute`类派生，创建一个定制的属性类来适应特定的值提供者工厂是一件简单的事情。(不可能从`ValueProviderAttribute`类派生，因为它是`sealed`。)

`ModelBindingAttribute`类是从`ParameterBindingAttribute`中派生出来的，它用于指定创建复杂类型参数的方法——我在第 16 章的[中详细描述了这个过程。出于本章的目的，`ModelBindingAttribute`类很有趣，因为它定义了一个`GetValueProviderFactories`方法，该方法可以被覆盖以返回一个`ValueProviderFactory`类的枚举，该枚举应该用于获取一个简单类型参数的值。](16.html)

清单 15-12 显示了我添加到`Infrastructure`文件夹中的`FromHeaderAttribute.cs`类文件的内容，该文件用于定义来自`ModelBindingAttribute`类的自定义属性。

清单 15-12。`FromHeaderAttribute.cs` 文件的内容

```
using System.Collections.Generic;

using System.Web.Http;

using System.Web.Http.ModelBinding;

using System.Web.Http.ValueProviders;

namespace ExampleApp.Infrastructure {

public class FromHeaderAttribute : ModelBinderAttribute {

public override IEnumerable<ValueProviderFactory>

GetValueProviderFactories(HttpConfiguration configuration) {

return new ValueProviderFactory[] { new HeaderValueProviderFactory() };

}

}

}
```

我已经覆盖了`GetValueProviderFactories`方法，因此它返回了`HeaderValueProviderFactory`类的一个实例，在清单 15-13 中你可以看到我是如何将`FromHeader`属性应用到`Bindings`控制器的。

清单 15-13。在 `BindingsController.cs` 文件中应用自定义绑定属性

```
...

[HttpGet]

[HttpPost]

public string SumNumbers(Numbers numbers, [FromHeader] string accept) {

return string.Format("{0} (Accept: {1})", numbers.First + numbers.Second, accept);

}

...
```

我的自定义属性允许我将参数绑定到头值，而不必在操作方法签名中指定值提供者工厂的类型。

### 基于 `ParameterBindingAttribute` 类创建自定义属性

使用`ModelBindingAttribute`创建一个定制属性是最简单的技术，但是我也将演示如何基于`ParameterBindingAttribute`类创建一个属性，而不使用任何在 Web API 中有其他角色的中间类。

第一步是从`HttpParameterBinding`类派生出一个实现，它的`ExecuteBindingAsync`方法通过我的自定义值提供者工厂获取它的值。清单 15-14 显示了我添加到`Infrastructure`文件夹中的`HeaderValueParameterBinding.cs`类文件的内容。

清单 15-14。`HeaderValueParameterBinding.cs` 文件的内容

```
using System.Threading;

using System.Threading.Tasks;

using System.Web.Http.Controllers;

using System.Web.Http.Metadata;

using System.Web.Http.ValueProviders;

namespace ExampleApp.Infrastructure {

public class HeaderValueParameterBinding : HttpParameterBinding {

private HeaderValueProviderFactory factory;

public HeaderValueParameterBinding(HttpParameterDescriptor descriptor)

: base(descriptor) {

factory = new HeaderValueProviderFactory();

}

public override Task ExecuteBindingAsync(ModelMetadataProvider metadataProvider,

HttpActionContext context, CancellationToken cancellationToken) {

IValueProvider valueProvider = factory.GetValueProvider(context);

if (valueProvider != null) {

ValueProviderResult result

= valueProvider.GetValue(Descriptor.ParameterName);

if (result != null) {

SetValue(context, result.RawValue);

}

}

return Task.FromResult<object>(null);

}

}

}
```

请记住，参数绑定的目标是调用`SetValue`方法，以提供当参数的 action 方法被调用时将用于该参数的值。`ExecuteBindingAsync`方法是异步的，但是我所依赖的所有类都是同步的，所以我通过使用`Task.FromResult`方法来满足该方法的返回类型，该方法返回一个立即完成的`Task`，就像这样:

```
return Task.FromResult<object>(null);
```

这种技术对于短而简单的方法来说是完全可以接受的，因为创建和启动一个`Task`的成本可能比同步执行工作需要更多的工作和时间。

现在我有了一个自定义的`HttpParameterBinding`类的派生，我可以更新自定义的绑定属性，如清单 15-15 所示。

清单 15-15。从 `FromHeaderAttribute.cs` 文件中的 `ParameterBindingAttribute` 类派生

```csharp
using System.Collections.Generic;
using System.Web.Http;
using System.Web.Http.ModelBinding;
using System.Web.Http.ValueProviders;
using System.Web.Http.Controllers;

namespace ExampleApp.Infrastructure {
    public class FromHeaderAttribute : ParameterBindingAttribute {
        public override HttpParameterBinding GetBinding(HttpParameterDescriptor param) {
            return new HeaderValueParameterBinding(param);
        }
    }
}
```

`FromHeaderAttribute` 类直接遵循我之前描述的模式：处理一个 `HttpParameterDescriptor` 对象以创建一个 `HttpParameterBinding` 对象，Web API 将缓存该对象并在请求指向其动作方法时使用它来获取参数值。

### 扩展默认行为

我将跳到 Web API 在参数绑定期间查找值的第三个地方。如果没有直接应用的参数绑定属性，也没有绑定规则（我在“创建参数绑定规则”一节中描述了这一点），那么绑定就像参数已经用 `FromUri` 属性修饰过一样，即使它没有。

> **Tip**
> 这仅适用于简单类型参数。复杂类型参数的默认行为是像应用了 `FromBody` 属性一样继续进行。我会在第 16 章和第 17 章解释这是如何工作的。

清单 15-16 显示了 `FromUriAttribute` 类的定义，经过整理并删除了一些错误处理语句。您可以看到这个属性是从 `ModelBinderAttribute` 派生出来的，并且覆盖了 `GetValueProviderFactories` 方法来产生一个值提供者工厂的枚举。

清单 15-16。`FromUriAttribute` 类的定义

```csharp
using System.Collections.Generic;
using System.Web.Http.ModelBinding;
using System.Web.Http.ValueProviders;

namespace System.Web.Http {
    [AttributeUsage(AttributeTargets.Class | AttributeTargets.Parameter,
        Inherited = true, AllowMultiple = false)]
    public sealed class FromUriAttribute : ModelBinderAttribute {
        public override IEnumerable<ValueProviderFactory>
            GetValueProviderFactories(HttpConfiguration configuration) {
            foreach (ValueProviderFactory f
                in base.GetValueProviderFactories(configuration)) {
                if (f is IUriValueProviderFactory) {
                    yield return f;
                }
            }
        }
    }
}
```

属性类很简单，但是它有两个方面需要解释，其中之一是给粗心的人设的陷阱。首先，注意到 `FromUriAttribute.GetValueProviderFactories` 实现从同一个方法的基类实现中获取数据。

```csharp
foreach (ValueProviderFactory f in base.GetValueProviderFactories(configuration)) {
```

这很重要，因为我想将我的值提供者工厂添加到由 `FromUri` 属性使用的集合中，以便它成为默认行为的一部分。下面是 `ModelBinderAttribute` 类中 `GetValueProviderFactories` 方法的实现：

```csharp
public virtual IEnumerable<ValueProviderFactory>
    GetValueProviderFactories(HttpConfiguration configuration) {
    return configuration.Services.GetValueProviderFactories();
}
```

属性使用的值提供者工厂是从配置服务集合中获得的，我在第九章中描述过。

属性工作方式的第二个方面是需要注意的。并非所有的值提供者工厂类都用于定位值。

```csharp
foreach (ValueProviderFactory f in base.GetValueProviderFactories(configuration)) {
    if (f is IUriValueProviderFactory) {
        yield return f;
    }
}
```

只有那些实现了 `IUriValueProviderFactory` 接口的值提供者工厂类才会从 `FromUriAttribute.GetValueProviderFactories` 方法中返回。`IUriValueProviderFactory` 接口没有定义方法，如果你没有在自定义工厂类中声明接口，也不会报错；它只是不用于获取简单类型值作为默认行为的一部分。

#### 注册值提供者工厂

知道了 `FromUri` 属性是如何工作的，我就可以轻松地将标题值集成到我的应用中。首先我必须更新 `HeaderValueProviderFactory` 类来实现 `IUriValueProviderFactory` 接口，如清单 15-17 所示。

清单 15-17。在 `HeaderValueProviderFactory.cs` 文件中实现 `IUriValueProviderFactory`

```csharp
using System.Net.Http;
using System.Web.Http.Controllers;
using System.Web.Http.ValueProviders;

namespace ExampleApp.Infrastructure {
    public class HeaderValueProviderFactory : ValueProviderFactory,
        IUriValueProviderFactory {
        public override IValueProvider GetValueProvider(HttpActionContext context) {
            if (context.Request.Method == HttpMethod.Post) {
                return new HeaderValueProvider(new HeadersMap(context.Request.Headers));
            } else {
                return null;
            }
        }
    }
}
```

现在，我可以将我的值提供者工厂注册为服务集合的一部分，或者通过依赖注入系统，或者直接在应用配置期间注册。清单 15-18 显示了我对 `WebApiConfig.cs` 文件所做的修改，以注册提供者工厂。

清单 15-18。在 `WebApiConfig.cs` 文件中注册值提供者工厂

```csharp
using System.Web.Http;
using ExampleApp.Infrastructure;
using System.Web.Http.ValueProviders;

namespace ExampleApp {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.DependencyResolver = new NinjectResolver();
            config.MapHttpAttributeRoutes();
            config.Routes.MapHttpRoute(
                name: "Binding Example Route",
                routeTemplate: "api/{controller}/{action}/{first}/{second}"
            );
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
```

## 使用依赖注入注册工厂

我已经使用了我在[第 9 章](09.html)中描述的`Add`方法注册了一个`HeaderValueProviderFactory`类的实例。

```csharp
defaults: new { id = RouteParameter.Optional }
);
config.Services.Add(typeof(ValueProviderFactory),
    new HeaderValueProviderFactory());
}
}
}
```

您还可以通过依赖解析器类注册值提供者工厂，在应用启动期间会要求提供`ValueProviderFactory`类的实例。下面是需要对`NinjectResolver.cs`文件进行的更改:

```csharp
...
private void AddBindings(IKernel kernel) {
    kernel.Bind<IRepository>().To<Repository>().InSingletonScope();
    kernel.Bind<ValueProviderFactory>().To<HeaderValueProviderFactory>();
}
...
```

您只需要注册一次值提供者工厂，要么直接注册，如清单 15-18 所示，要么在解析器中注册。

### 更新控制器

扩展默认行为的最后一步是更新动作方法签名中的参数。有两个必需的更改:删除我在清单 15-12 中添加的属性`FromHeader`,并通过赋予默认值使参数可选，如清单 15-19 所示。

清单 15-19。更新`BindingsController.cs`文件中的操作方法参数

```csharp
using System.Web.Http;
using ExampleApp.Models;
using System.Web.Http.ValueProviders;
using ExampleApp.Infrastructure;
namespace ExampleApp.Controllers {
    public class BindingsController : ApiController {
        private IRepository repo;
        public BindingsController(IRepository repoArg) {
            repo = repoArg;
        }
        [HttpGet]
        [HttpPost]
        public string SumNumbers(Numbers numbers, string accept = null) {
            return string.Format("{0} (Accept: {1})",
                numbers.First + numbers.Second, accept);
        }
    }
}
```

我需要删除该属性，这样 Web API 就可以使用默认行为，正如本节开始时所解释的那样。使参数成为可选参数的需要稍微复杂一些，这是因为我正在做一些与 Web API 选择操作方法处理请求的方式的优化背道而驰的事情。

对于收到的每个请求，Web API 需要选择一个操作方法。我在[第 22 章](22.html)中描述了选择过程，但是为了本章的目的，重要的部分是 Web API 用来减少可能的候选人池的优化。对于具有一个或多个参数的操作方法，Web API 会检查每个参数名称与从路由数据和查询字符串获得的组合属性集中的值之间是否存在映射。知道有不同的数据源(包括尚未读取的请求正文)，优化只检查以下参数:

*   不是可选的(参数定义中没有指定默认值)
*   是我在[第 14 章](14.html)中列出的简单类型之一
*   有一个绑定，它将从实现`IUriValueProviderFactory`接口的提供者工厂获得一个值

在选择过程中还会进行其他检查，但是如果一个参数满足所有这三个条件，Web API 会假设查询字符串或路由数据中必须有一个值，以便操作方法能够接收请求。这是我的`accept`头的一个问题，它满足所有三个条件，但是没有从 URL 中获得它的值。效果是客户端发送的请求不再选择`SumNumbers`动作方法，生成 404(未找到)响应。

为了解决这个问题，我必须确保我的`accept`参数不满足所有三个条件。我不能从值提供者工厂中移除`IUriValueProviderFactory`接口的实现，因为`FromUriAttribute`类会忽略工厂作为参数值的潜在来源。

我可以改变参数，使它不是一个简单的类型，但这将把我带入模型绑定过程，我在第 16 章和第 17 章[中描述了这个过程。在本章中，我想把重点放在简单的类型参数上。](17.html)

这样就剩下了第一个需要检查的条件:参数是否是可选的。通过为参数`accept`指定一个默认值，我允许 Web API 将 action 方法与没有路由或查询字符串属性`accept`的请求相匹配，从而解决了这个问题。

### 创建参数绑定规则

参数绑定规则是接收一个`HttpParameterDescriptor`对象并返回一个`HttpParameterBinding`对象的函数，如果它们表示的绑定能够为参数提供一个值的话。

这些函数在配置 Web API 时和处理任何请求之前被调用，这意味着这些函数做出的决定是基于参数的定义，而没有任何请求上下文。

在第 14 章的[中，我向您展示了如何创建一个参数绑定规则，该规则具有在整个应用中为特定类型应用`FromUri`或`FromBody`属性的效果。下面是我添加到`WebApiConfig.cs`文件中以创建规则的语句:](14.html)

```csharp
...
config.ParameterBindingRules.Insert(0, typeof(Numbers),
    x => x.BindWithAttribute(new FromUriAttribute()));
...
```

我使用扩展方法`BindWithAttribute`来创建一个`HttpParameterBinding`对象，其`ExecuteBindingAsync`方法从类型为`Numbers`的参数的`FromUriAttribute`类中获取值。

大多数参数绑定规则都是针对特定类型的，这对于复杂类型的参数来说很好，因为规则的效果是有限的。我不能对我的头值使用特定于类型的规则，因为该规则会应用于所有的`string`参数，甚至那些值应该来自其他地方的参数。我需要更具体地说明我的规则所适用的参数，或者确保我可以为所有简单类型的参数提供值。在接下来的小节中，我将向您展示这两种方法。

#### 依赖于参数名

为了识别一个对应于头值的参数，我需要使用由`HttpParameterDescriptor`类定义的属性，如表 [15-7](#Tab7) 中所述。这是我的规则函数所拥有的唯一信息来源，这意味着我需要某种方法来根据参数的名称、类型、可选性或定义它们的操作方法来检测我感兴趣的参数。

显而易见的选择是使用参数名，并将其与请求头列表进行比较。这并不理想，因为它创建了一个特殊的保留名称类，不能用于不从头部绑定的动作方法参数，但这是一个有趣的技术，让我演示参数绑定规则系统是如何工作的。

在本章的开始，我解释了请求头由`HttpHeaders`类表示，并通过`HttpRequestMessage.Headers`属性访问。事实上，`Headers`属性返回了一个`HttpRequestHeaders`对象，该对象派生自`HttpHeaders`，并为 HTTP 规范允许的请求头定义了方便的属性。我发现使用便利属性相当令人沮丧，因为它们返回解析头值的对象，而不是让我直接处理字符串值，所以我更喜欢直接处理由`HttpHeaders`类定义的成员。然而，`HttpRequestHeaders`便利属性在这里对我很有用，因为我可以将它们视为参数名称的权威列表，应该从请求头中获取这些参数名称的值。

在清单 15-20 中，您可以看到我添加到`WebApiConfig.cs`文件中的绑定参数规则。该规则告诉 Web API，当属性名对应于值 HTTP 头名时，使用清单 15-14 中定义的`HeaderValueParameterBinding`类。

清单 15-20。向`WebApiConfig.cs`文件添加参数绑定规则

```csharp
using System.Web.Http;
using ExampleApp.Infrastructure;
using System.Web.Http.ValueProviders;
using System.Net.Http.Headers;
namespace ExampleApp {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.DependencyResolver = new NinjectResolver();
```

# 参数绑定与值提供者

`config.MapHttpAttributeRoutes();`

`config.Routes.MapHttpRoute(`
`name: "Binding Example Route",`
`routeTemplate: "api/{controller}/{action}/{first}/{second}"`
`);`

`config.Routes.MapHttpRoute(`
`name: "DefaultApi",`
`routeTemplate: "api/{controller}/{id}",`
`defaults: new { id = RouteParameter.Optional }`
`);`

`config.Services.Add(typeof(ValueProviderFactory),`
`new HeaderValueProviderFactory());`

`config.ParameterBindingRules.Add(x =>`
`typeof(HttpRequestHeaders).GetProperty(x.ParameterName) != null`
`? new HeaderValueParameterBinding(x)`
`: null);`
`}`
`}`
`}`

我已经将参数绑定规则表达为 lambda 表达式。我用标准的 .NET 反射查看`HttpRequestHeaders`类是否有与参数名匹配的属性；如果是，我返回一个`HeaderValueParameterBinding`类的实例。

如果没有匹配的 HTTP 头，那么我返回`null`，告诉 Web API 这个绑定规则不能为参数提供值。搜索将继续通过已经定义的任何其他参数绑定规则，如果没有规则提供一个`HttpParameterBinding`对象，将使用前一节中描述的默认行为。

> **Tip**
> 使用清单 15-21 所示规则绑定的参数必须仍然是可选的。我已经更改了参数值的定位方式，但是这对我在操作方法选择过程中描述的优化没有影响。

## 处理所有简单类型值

前一节中的技术的问题是它创建了一个保留参数名的列表。这不是一个大问题，因为您可以将`FromUri`属性应用于需要从 URL 获取值的参数，这些值也是标题名称，但是这可能会给粗心的人造成混淆。

我需要某种方法来判断哪些参数应该具有从请求头绑定的值，从而允许我尽可能窄地关注于`HeaderValueParameterBinding`类。

另一种方法是为更大范围的参数提供值，但是负责为它们寻找值，即使没有相应的头。最简单的方法是构建内置功能，并通过使用服务集合中的所有值提供者工厂来遵循`FromUriAttribute`所采用的方法。

为了演示如何做到这一点，我在`Infrastructure`文件夹中添加了一个`MultiFactoryParameterBinding.cs`文件，并用它来定义清单 15-21 中所示的类。

### 清单 15-21。`multifactoryparameterbinding.cs` 文件的内容

```csharp
using System.Threading;
using System.Threading.Tasks;
using System.Web.Http;
using System.Web.Http.Controllers;
using System.Web.Http.Metadata;
using System.Web.Http.ValueProviders;

namespace ExampleApp.Infrastructure {
    public class MultiFactoryParameterBinding : HttpParameterBinding {
        public MultiFactoryParameterBinding(HttpParameterDescriptor descriptor)
            : base(descriptor) {
            // do nothing
        }

        public override Task ExecuteBindingAsync(ModelMetadataProvider metadataProvider,
            HttpActionContext actionContext, CancellationToken cancellationToken) {
            foreach (ValueProviderFactory factory in
                GlobalConfiguration.Configuration.Services.GetValueProviderFactories()) {
                if (factory is HeaderValueProviderFactory
                    || factory is IUriValueProviderFactory) {
                    IValueProvider provider = factory.GetValueProvider(actionContext);
                    ValueProviderResult result = null;
                    if (provider != null && (result =
                        provider.GetValue(Descriptor.ParameterName)) != null) {
                        SetValue(actionContext, result.RawValue);
                        break;
                    }
                }
            }
            return Task.FromResult<object>(null);
        }
    }
}
```

> **Tip**
> 该类依赖于值提供者在服务集合中的注册顺序。这允许您控制数据值的来源，但是如果您希望优先从请求 URL 定位数据，您必须确保内置工厂出现在自定义工厂之前。内置工厂在定制工厂之前注册，所以在注册工厂时应该使用`Add`方法。如果您希望您的工厂优先于内置类，那么使用`Insert`方法。

`ExecuteBindingAsync`方法获取服务集合中的一组`ValueProviderFactory`对象，并使用一个`foreach`循环来调用每个对象的`GetValueProvider`方法，以尝试获取一个`IValueProvider`对象，进而获取参数值。这一直持续到提供一个值，这时我调用`SetValue`方法并退出循环。

> **Tip**
> `ExecuteBindingAsync`方法是异步的，如果您需要从数据库中查找数据值或执行复杂的计算，这很有用。但是，如果您只是从请求中获取一个值，那就太过分了。我没有创建一个`Task`来获取数据值，而是同步执行工作并调用`Task.FromResult<object>(null)`来创建一个没有结果的已完成的`Task`。

这与我在上一节中描述的默认行为采用的方法相同，只是我添加了对`HeaderValueProviderFactory`类以及实现`IUriValueProviderFactory`接口的工厂的显式支持。默认情况下，有三个价值提供者工厂可能能够提供一个价值——我的定制工厂和表 15-8 中描述的两个内置工厂。

### 表 15-8。内置值提供者工厂类

| 名字 | 描述 |
| --- | --- |
| `QueryStringValueProviderFactory` | 提供查询字符串中的值。 |
| `RouteDataValueProviderFactory` | 提供路由数据中的值。有关 Web API 路由的详细信息，请参见第 20 章和第 21 章。 |

我添加对`HeaderValueProviderFactory`类的显式支持的原因是，这样我就可以解决我前面描述的动作方法选择优化问题。当我依赖默认行为时，我必须在`HeaderValueProviderFactory`中实现`IUriValueProviderFactory`接口，然后使`accept`参数可选，以便动作方法匹配请求——但是有了参数绑定中的显式支持，我可以移除`IUriValueProviderFactory`接口，并且`accept`参数不再需要可选。清单 15-22 显示了我是如何修改`HeaderValueProviderFactory`类来移除`IUriValueProviderFactory`接口的。

### 清单 15-22。移除 `HeaderValueProviderFactory.cs` 文件中的接口

```csharp
using System.Net.Http;
using System.Web.Http.Controllers;
using System.Web.Http.ValueProviders;

namespace ExampleApp.Infrastructure {
    public class HeaderValueProviderFactory : ValueProviderFactory {
```

### 清单 15-23。在 `BindingsController.cs` 文件中更改参数定义

```csharp
public override IValueProvider GetValueProvider(HttpActionContext context) {
    if (context.Request.Method == HttpMethod.Post) {
        return new HeaderValueProvider(new HeadersMap(context.Request.Headers));
    } else {
        return null;
    }
}
```

清单 15-23 显示了我对 `Bindings` 控制器所做的更改，因此由 `SumNumbers` 动作方法定义的 `accept` 参数不是可选的。

```csharp
[HttpGet]
[HttpPost]
public string SumNumbers(Numbers numbers, string accept) {
    return string.Format("{0} (Accept: {1})", numbers.First + numbers.Second, accept);
}
```

### 清单 15-24。在 `WebApiConfig.cs` 文件中定义参数绑定规则

最后一步是在 `WebApiConfig.cs` 文件中创建参数绑定规则，如清单 15-24 所示。

```csharp
using System.Web.Http;
using ExampleApp.Infrastructure;
using System.Web.Http.ValueProviders;
using System.Net.Http.Headers;

namespace ExampleApp {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.DependencyResolver = new NinjectResolver();
            // ...routing statements omitted for brevity...
            config.Services.Add(typeof(ValueProviderFactory),
                new HeaderValueProviderFactory());
            config.ParameterBindingRules.Add(x => {
                return x.ParameterType.IsPrimitive || x.ParameterType == typeof(string)
                    ? new MultiFactoryParameterBinding(x) :
                    null;
            });
        }
    }
}
```

我使用带有一个 `Func<HttpParameterDescriptor, HttpParameterBinding>` 参数的 `Add` 方法版本创建了参数绑定规则。当使用 lambda 表达式时，这意味着 `HttpParameterDescriptor` 会转到 `HttpParameterBinding` 实例，但前提是参数是规则想要支持的参数。我使用 `HttpParameterDescriptor.ParameterType` 属性来查看该属性是原始类型还是 `string`，如果是，返回一个 `MultiFactoryParameterBinding` 类的实例。如果参数不是我想要使用的类型，我返回 `null` 来表示我不想提供绑定，Web API 应该继续检查其他规则。

## 摘要

在这一章中，我向你展示了价值提供者和价值提供者工厂是如何工作的，以及 ASP.NET Web API 是如何使用它们的。我解释了 Web API 在应用启动过程中用来定位参数绑定的顺序，以及当请求到达时，如何使用结果来获取动作方法参数的值，从而允许自定义值提供者和工厂补充标准数据源。在第 16 章中，我解释了值提供者如何形成模型绑定特性的基础，它允许从值提供者获得的数据中绑定复杂类型。