# 十八、模型验证

Web API 绑定复杂类型的方式是有用且灵活的，但是 Web API 有点过于信任，并且试图进行到可以执行操作方法的点，即使已经发送到客户端的数据不能用于绑定到操作方法需要的参数，或者如果数据不能在应用中使用。

处理客户数据时会出现三个主要问题:欠报、过报和不可用的数据。在本章中，我将依次描述每一个问题，并解释为什么它会给 web 服务开发带来问题，然后向您展示可以用来防范这些问题的 Web API 特性。表 [18-1](#Tab1) 总结了本章内容。

表 18-1。Chapter Summary

| 问题 | 解决办法 | 列表 |
| --- | --- | --- |
| 检查作为参数传递给操作方法的模型对象的有效性。 | 读取`ModelStateDictionary`类的`IsValid`属性以获得整体有效性，并枚举`Keys`和`Values`集合以获得特定验证错误的详细信息。 | 1–9 |
| 防止张贴不足和过多。 | 使用绑定控件属性。 | 10, 11 |
| 防范不良数据。 | 使用验证属性或创建自验证模型对象。 | 12–14 |
| 创建模型对象时验证数据。 | 在自定义媒体类型格式化器中使用`IFormatterLogger`对象。 | 15–17 |

## 准备示例项目

我将继续使用我在第 10 章中创建的 ExampleApp 项目，从那以后我一直使用它作为例子。在本章中，我将添加一个简单的表单，使用 Ajax POST 请求向 web 服务发送数据，这样我就可以演示模型验证是如何工作的。我的第一个变化是给`Home`控制器添加一个新的动作方法，这样我就可以呈现一个 MVC Razor 视图来生成 HTML 表单，如清单 18-1 所示。

清单 18-1。向 HomeController.cs 文件添加操作方法

```csharp
using System.Web.Mvc;
using ExampleApp.Models;

namespace ExampleApp.Controllers {
    public class HomeController : Controller {
        IRepository repo;
        public HomeController(IRepository repoImpl) {
            repo = repoImpl;
        }
        public ActionResult Index() {
            return View(repo.Products);
        }
        public ActionResult Formats() {
            return View();
        }
        public ActionResult Bindings() {
            return View();
        }
        public ActionResult Validation() {
            return View();
        }
    }
}
```

清单 18-2 显示了我在`Views/Home`目录中创建的`Validation.cshtml`视图文件的内容。这是当调用 MVC `Home`控制器中的`Validation`动作方法时将呈现的视图文件。

清单 18-2。Views/Home/Validation.cshtml 文件的内容

```html
@{ ViewBag.Title = "Model Validation"; }
@section Scripts {
    <script src="∼/Scripts/validation.js"></script>
}
<div class="alert alert-success" data-bind="css: { 'alert-danger': gotError }">
    <span data-bind="text: response()"></span>
</div>
<div class="form-group">
    <label>ProductID</label>
    <input class="form-control" data-bind="value: viewModel().productID" />
</div>
<div class="form-group">
    <label>Name</label>
    <input class="form-control" data-bind="value: viewModel().name" />
</div>
<div class="form-group">
    <label>Price</label>
    <input class="form-control" data-bind="value: viewModel().price" />
</div>
<button class="btn btn-primary" data-bind="click: sendRequest">Send Request</button>
```

该视图包含一组更新挖空可观察对象的`input`元素和一个从`Scripts`文件夹导入`validation.js`文件的`script`元素。这个文件包含将 Ajax 请求发送到 web 服务的 JavaScript 代码，如清单 18-3 所示。

清单 18-3。Scripts/validation.js 文件的内容

```javascript
var viewModel = ko.observable({
    productID: 1,
    name: "Emergency Flare",
    price: 12.99
});
var response = ko.observable("Ready");
var gotError = ko.observable(false);
var sendRequest = function (requestType) {
    $.ajax("/api/products", {
        type: "POST",
        data: viewModel(),
        success: function (data) {
            gotError(false);
            response("Success");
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

JavaScript 代码向`/api/products` URL 发送 POST 请求，并根据响应更新 HTML 内容。最后一步是在`Products`控制器上创建 action 方法，当 web 服务收到 Ajax 请求时将调用该方法，如清单 18-4 所示。

清单 18-4。在 ProductsController.cs 文件中定义操作方法

```csharp
using System.Collections.Generic;
using System.Web.Http;
using ExampleApp.Models;

namespace ExampleApp.Controllers {
    public class ProductsController : ApiController {
        IRepository repo;
        public ProductsController(IRepository repoImpl) {
            repo = repoImpl;
        }
        public IEnumerable<Product> GetAll() {
            return repo.Products;
        }
        public void Delete(int id) {
            repo.DeleteProduct(id);
        }
        public void Post(Product product) {
            repo.SaveProduct(product);
        }
    }
}
```

`Products`方法是一个 RESTful Web API 控制器，这意味着当 Web API 接收到针对`/api/products` URL 的 HTTP POST 请求时，将调用`Post`方法。我将在本书的第 3 部分解释 RESTful 控制器是如何工作的，以及 Web API URLs 是如何定义的。

### 测试变更

要测试更改，启动应用并导航到`/Home/Validation` URL。将呈现`Validation.cshtml`视图以生成如图 [18-1](#Fig1) 所示的 HTML 表单，其中的`input`元素填充了我在`validation.js`文件中定义的默认值。

![A978-1-4842-0085-8_18_Fig1_HTML.jpg](img/A978-1-4842-0085-8_18_Fig1_HTML.jpg)

图 18-1。

The HTML form rendered by the Validation.cshtml view

单击 Send Request 按钮将发送一个 Ajax 请求，该请求针对的是`Products`控制器中的新`Post`方法。这将触发模型绑定过程，从而可以向`Post`方法传递一个`Product`对象，然后通过存储库将该对象添加到模型中。

您可以通过使用浏览器导航到显示存储库内容的`/Home/Index` URL 来查看产品是否已经被创建，如图 [18-2](#Fig2) 所示。

![A978-1-4842-0085-8_18_Fig2_HTML.jpg](img/A978-1-4842-0085-8_18_Fig2_HTML.jpg)

图 18-2。

Adding a new product to the repository

## 了解常见的数据问题

在处理 web 服务中的数据时，您将面临三个主要问题:太少的数据(提交不足)、太多的数据(提交过多)和坏数据(这是一个非常好的术语)。在向您展示可以用来处理这些问题的 Web API 特性之前，我将在接下来的小节中描述和演示每一种问题。

### 了解发布不足

当请求不包含由模型对象定义的所有属性值时，就会发生提交不足。这通常是因为客户端不验证用户提供的数据，但也可能是故意攻击，旨在利用选择不当的默认值。

潜在的问题是模型绑定过程对模型对象的使用方式没有内在的理解。创建参数所需的模型类的实例，并从请求中寻找它定义的所有属性值。如果存在请求未提供值的属性，并且将使用属性类型的默认值，则不会报告错误。为了演示欠提交，我更改了客户端发送给 web 服务的数据，因此不提供`Price`属性。清单 18-5 显示了对`validation.js`文件的修改。

清单 18-5。validation.js 文件中的过账不足

```
var viewModel = ko.observable({
    productID: 1,
    name: "Emergency Flare",
    price: 12.99
});
```

Tip

更改`validation.js`文件时，不要忘记清除浏览器缓存；否则，更改可能不会生效，您也不会得到预期的结果。

```
var response = ko.observable("Ready");
var gotError = ko.observable(false);

var sendRequest = function (requestType) {
    $.ajax("/api/products", {
        type: "POST",
        data: { productID: viewModel().productID, name: viewModel().name },
        success: function (data) {
            gotError(false);
            response("Success");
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

为了测试省略的效果，启动应用并使用浏览器导航到`/Home/Validate` URL。单击 Send Request 按钮触发 Ajax 请求，这将导致模型绑定特性创建一个`Product`对象的实例，并从请求中寻找`Product`属性的值。因为`Price`属性没有值，所以当调用 action 方法时，创建实例时分配的`Price`属性类型的默认值将保持不变。`decimal`值的默认值为零，您可以通过使用浏览器导航到`/Home/Index` URL 来查看结果，这将显示存储库中`Product`对象的列表，如图 [18-3](#Fig3) 所示。

![A978-1-4842-0085-8_18_Fig3_HTML.jpg](img/A978-1-4842-0085-8_18_Fig3_HTML.jpg)

图 18-3。

The effect of under-posting on the repository

欠报的影响取决于受影响的属性类型和模型对象的使用方式。对于店面应用来说，允许以零价格将产品添加到目录中是在无利可图的销售中赔钱的快速方法。当默认值推断请求的某种特殊状态时，最麻烦的问题就出现了，比如默认为`true`的`IsAdminUser`属性。

### 了解超额过账

当请求包含开发人员期望来自其他地方的模型属性值时，就会发生过度提交。这通常发生在模型对象包含赋予请求特殊状态的属性时，比如我描述的 under-post 的属性`IsAdminUser`。默认的绑定过程将在一个模型对象中寻找所有对象的请求值，即使您期望在应用的其他地方设置这些值。作为示范，清单 18-6 显示了我添加到`Product`类中的一个属性，它表示价格的折扣率。

清单 18-6。在 Product.cs 文件中添加属性

```
namespace ExampleApp.Models {
    public class Product {
        public int ProductID { get; set; }
        public string Name { get; set; }
        public decimal Price { get; set; }
        public bool IncludeInSale { get; set; }
    }
}
```

我的应用可能希望完全独立于填充存储库的过程来设置`IncludeInSale`属性，但是 Web API 绑定过程无法知道这一点，如果请求中有相应的值，它将设置该属性。清单 18-7 显示了我对客户端代码所做的修改，包括了一个新属性的值。

清单 18-7。在 validation.js 文件中覆盖数据

```
var viewModel = ko.observable({
    productID: 1,
    name: "Emergency Flare",
    price: 12.99
});

var response = ko.observable("Ready");
var gotError = ko.observable(false);

var sendRequest = function (requestType) {
    var requestData = viewModel();
    requestData.IncludeInSale = true;
    $.ajax("/api/products", {
        type: "POST",
        data: requestData,
        success: function (data) {
            gotError(false);
            response("Success");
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

过度发布并不总是恶意的，当客户端发送由模型对象定义的所有属性的值时，即使用户没有直接提供值，也会发生这种情况。这种影响可能从不一致的数据(例如，在没有销售的情况下销售的产品)到安全漏洞(帐户或请求被授予对应用的高级访问权限)不等。

Tip

虽然我向您展示了如何使用 Web API 验证特性来处理过量发布，但是最好的解决方案是避免定义导致问题的模型属性，这样可以防止请求导致不必要的影响。如果您不能在模型类中区分安全和不安全的属性，那么可以考虑使用数据传输对象(DTO ),它是一个单独用作动作方法参数的类，只包含安全属性。绑定过程将设置 DTO 属性，然后您可以将这些属性复制到 action 方法中的模型类的实例中。

### 了解不良数据

最后一类问题是坏数据，客户端发送无法使用的数据值，因为这些值无法解析为数据模型所需的类型，或者因为这些值没有意义。大多数坏数据的出现是因为用户犯了一个错误，但它也可以表示有意让 web 服务以意想不到或不可预测的方式运行。

要查看无法解析为模型属性的值的效果，请启动应用，使用浏览器导航到`/Home/Validation` URL，并更改`Price`属性的值，使其不是数值。点击发送请求按钮，导航到`/Home/Index`网址查看效果，如图 [18-4](#Fig4) 所示。

![A978-1-4842-0085-8_18_Fig4_HTML.jpg](img/A978-1-4842-0085-8_18_Fig4_HTML.jpg)

图 18-4。

The effect of a data value that cannot be parsed to a model property value

当 Web API 绑定进程试图使用请求中的值(在本例中是 T0)来设置`Product`对象的`Price`属性时，它不会抛出异常。相反，它只是悄悄地失败，并使用属性类型的默认值(在本例中为零，因为`Price`属性是一个`double`)。

另一种坏数据问题出现在当请求包含一个可以被解析成正确类型但没有意义的值时。要查看这类问题的效果，重复该过程创建一个新产品，但是将`Price`字段设置为`-1`，如图 [18-5](#Fig5) 所示。

![A978-1-4842-0085-8_18_Fig5_HTML.jpg](img/A978-1-4842-0085-8_18_Fig5_HTML.jpg)

图 18-5。

The effect of a data value that can be parsed but is still invalid

绑定过程不了解它所设置的属性的含义，也不知道价格的负值没有意义。这类问题的影响往往会在应用的其他地方显现出来，比如在计算一篮子产品的总成本时。

# 使用 Web API 模型验证

为了帮助管理数据验证过程，Web API 跟踪模型状态，模型状态包含绑定过程中遇到的任何问题的详细信息，可以在 action 方法中检查和处理这些信息。默认情况下，模型状态将只包含基本错误的详细信息，例如将值转换为属性类型的问题，但是 Web API 提供了一种可扩展的机制来定义不同类型的验证，这些验证可用于检测和报告更复杂的问题。表 [18-2](#Tab2) 将 Web API 模型验证放在上下文中。

表 18-2。

Putting Web API Model Validation in Context

| 问题 | 回答 |
| --- | --- |
| 这是什么？ | 模型验证是对从客户处收到的数据进行检查的过程，以防止欠报、多报和坏数据。 |
| 你应该什么时候使用它？ | 您应该始终验证从客户端接收的数据。 |
| 你需要知道什么？ | Web API 通过模型状态提供关于模型验证过程的信息。 |

## 了解模型状态

请求的模型状态用一个`ModelStateDictionary`类的实例来描述，这个类是在`System.Web.Http.ModelBinding`名称空间中定义的。一个`ModelStateDictionary`物体的生命有两个截然不同的部分。当您编写动作方法时，您将使用`ModelStateDictionary`对象来检查验证过程的整体状态，并获得关于个别错误的详细信息。对于这些任务，`ModelStateDictionary`类定义了表 [18-3](#Tab3) 中描述的属性。

表 18-3。

The Properties Defined by the ModelStateDictionary Class Used to Check Validation

| 名字 | 描述 |
| --- | --- |
| `IsValid` | 如果没有验证错误，则返回`true` |
| `Count` | 返回验证错误的数量 |
| `Keys` | 返回存在验证错误的属性名集合 |
| `Values` | 返回特定属性名的`ModelState`对象的枚举 |

`ModelStateDictionary`还提供了一个数组风格的索引器，它提供了另一种访问用于表示验证错误的`ModelState`对象的方法。这是获取处理请求时出现的验证错误的最常见方式。

清单 18-8 显示了我如何改变了控制器`Products`中的`Post`动作方法，以便我检查模型状态错误，枚举它们，并改变对包含无效数据的请求的响应。

清单 18-8。在 ProductsController.cs 文件中使用模型状态

```csharp
using System.Collections.Generic;
using System.Web.Http;
using ExampleApp.Models;
using System.Diagnostics;
using System.Web.Http.ModelBinding;

namespace ExampleApp.Controllers {
    public class ProductsController : ApiController {
        IRepository repo;

        public ProductsController(IRepository repoImpl) {
            repo = repoImpl;
        }

        public IEnumerable<Product> GetAll() {
            return repo.Products;
        }

        public void Delete(int id) {
            repo.DeleteProduct(id);
        }

        public IHttpActionResult Post(Product product) {
            if (ModelState.IsValid) {
                repo.SaveProduct(product);
                return Ok();
            } else {
                foreach (string property in ModelState.Keys) {
                    ModelState mState = ModelState[property];
                    IEnumerable<ModelError> mErrors = mState.Errors;
                    foreach (ModelError error in mErrors) {
                        Debug.WriteLine("Property: {0}, Error: {1}",
                            property, error.ErrorMessage);
                    }
                }
                return BadRequest(ModelState);
            }
        }
    }
}
```

我已经把`Post`动作方法做得比在真实应用中更复杂，这样我就可以描述模型状态中涉及的所有类型；在“删除调试输出代码”一节中，我将向您展示一个更典型的用法。

`ApiController`类是 Web API 控制器的默认基类，`ModelStateDictionary`对象通过其`ModelState`属性公开。在`Post`动作方法中，我检查了`ModelState.IsValid`属性，查看在处理请求时是否有任何验证错误。如果没有验证错误，我将新的`Product`对象添加到存储库中，并调用`Ok`方法从该方法生成结果。

> **Tip**
> 当使用模型验证时，您需要从 action 方法返回一个`IHttpActionResult`,即使您不想向客户端返回数据。这允许操作方法区分正确处理的请求和存在验证错误的请求。

如果存在验证错误，当`IsValid`属性返回`false`时，我会使用`ModelStateDictionary.Keys`属性来获取存在问题的属性名的枚举。

每个属性由一个`ModelState`对象表示。`ModelState`类与`ApiController`类定义的`ModelState`属性是分开的，但是同一个名字被使用两次的事实导致了这个令人困惑的陈述:

```csharp
ModelState mState = ModelState[property];
```

`ModelState`属性返回`ModelStateDictionary`对象，该对象定义了返回`ModelState`类实例的数组风格的索引器。`ModelState`类定义了表 [18-4](#Tab4) 中所示的属性。

表 18-4。

The Properties Defined by the ModelState Class

| 名字 | 描述 |
| --- | --- |
| `Errors` | 返回代表属性验证错误的`ModelError`对象的集合 |
| `Value` | 返回与属性相关联的`ValueProviderResult` |

个别验证错误由`ModelError`类的实例表示，该类定义了表 [18-5](#Tab5) 中所示的属性。

表 18-5。

The Properties Defined by the ModelError Class

| 名字 | 描述 |
| --- | --- |
| `ErrorMessage` | 返回描述验证问题的错误消息 |

# Web API 中的模型验证

| `Exception` | 返回与验证问题相关联的异常 |

我使用`Post`操作方法中的`ModelState`和`ModelError`类来枚举绑定过程中遇到的任何验证错误，并将每个错误的描述写入 Visual Studio 输出窗口。

## 测试模型状态

为了测试模型状态，启动应用并使用浏览器导航到`/Home/Validation` URL。将`Price`字段的值更改为`free`，并点击发送请求按钮。

模型绑定过程将尝试使用`free`作为`Product.Price`属性的值，但会失败，因为`free`不能转换为`double`。Web API 中几乎没有内置的验证，但是默认情况下会报告转换值的问题，`ModelState.IsValid`属性会返回`true`，触发我的验证问题处理代码。在 Visual Studio 输出窗口中，您将看到以下输出:

`Property: product.Price, Error: The value 'free' is not valid for Price.`

发送回客户端的响应将包含 400(错误请求)状态代码。如果您使用浏览器 F12 工具来检查 HTTP 响应，您将看到它包含一个 JSON 对象，该对象包含了我写入输出窗口的相同错误信息。

```json
{"Message":"The request is invalid.",
"ModelState": { "product.Price":["The value 'free' is not valid for Price."] }}
```

在 HTTP 响应中表示数据验证错误没有标准格式，但是专门为 Web API web 服务编写的客户端可以解析 JSON 对象并向用户显示适当的错误消息。

> **Tip**
> 包含在响应中的 JSON 对象是更广泛的 Web API 错误处理功能的一部分，我在第 25 章中对此进行了详细描述。

## 删除调试输出代码

我在`Post`动作方法中加入了写出验证错误细节的代码，这样我就可以解释如何使用`ModelState`和`ModelError`类。在清单 18-9 中，你可以看到我是如何从 action 方法中删除这段代码的，留下了一个更简单、更易读的 action 方法。

**清单 18-9。从 ProductsController.cs 文件中删除调试代码**

```csharp
public IHttpActionResult Post(Product product) {
    if (ModelState.IsValid) {
        repo.SaveProduct(product);
        return Ok();
    } else {
        return BadRequest(ModelState);
    }
}
```

这是处理验证错误的典型模式:检查`ModelState.IsValid`属性，并通过执行操作并返回 200 (OK)响应或通过用 400(错误请求)响应向客户端报告错误来进行响应。

# 使用绑定控件属性

防止提交不足和提交过多的最简单方法是使用 Web API 提供的属性之一来控制绑定过程。属性在`System.Web.Http`命名空间中定义，并在表 [18-6](#Tab6) 中描述。

**表 18-6。The Binding Control Attributes**

| 名字 | 描述 |
| --- | --- |
| `HttpBindNever` | 该属性告诉内置模型绑定器忽略它所应用到的属性的任何请求值。 |
| `HttpBindRequired` | 如果请求不包含它所应用到的属性值，此属性将报告验证错误。 |

清单 18-10 展示了我如何将这些属性应用到`Product`模型类中，以防止`Price`属性的欠报和`IncludeInSale`属性的过报。

**清单 18-10。在 Product.cs 文件中应用绑定控件属性**

```csharp
using System.Web.Http;

namespace ExampleApp.Models {
    public class Product {
        public int ProductID { get; set; }
        public string Name { get; set; }
        [HttpBindRequired]
        public decimal Price { get; set; }
        [HttpBindNever]
        public bool IncludeInSale { get; set; }
    }
}
```

为了测试这些属性，我改变了客户端代码在 Ajax 请求中发送的数据，如清单 18-11 所示。

**清单 18-11。更改 validation.js 文件中的请求数据**

```javascript
var sendRequest = function (requestType) {
    $.ajax("/api/products", {
        type: "POST",
        data: { Name: viewModel().name, IncludeInSale: true },
        success: function (data) {
            gotError(false);
            response("Success");
        },
        error: function (jqXHR) {
            gotError(true);
            response(jqXHR.status + " (" + jqXHR.statusText + ")");
        }
    });
};
```

该请求不包含将触发验证错误的`Price`属性的值，也不包含将被忽略的`IncludeInSale`属性的值。

# 使用验证属性执行验证

绑定控制属性是处理欠发和过发的有效方法，但是它们不能解决坏数据问题。增加验证数量的最简单方法是应用在`System.ComponentModel.DataAnnotations`名称空间中定义的属性，这与它们在 MVC 框架中的工作方式完全一样。属性被应用到模型类，以限制可接受值的范围，然后可以在操作方法中检查验证的结果。表 [18-7](#Tab7) 将数据验证属性放在上下文中。

**表 18-7。Putting Data Validation Attributes in Context**

| 问题 | 回答 |
| --- | --- |
| 这是什么？ | 数据验证属性允许您防止请求中的坏数据。 |
| 你应该什么时候使用它？ | 只要应用无法处理某个属性类型的完整范围的值，就应该使用验证属性。 |
| 你需要知道什么？ | 如果验证属性所应用的属性的请求中没有值，则验证属性不会报告验证错误。 |

## 使用内置的验证属性

有一组内置的验证属性可用于执行常见的验证任务，如表 [18-8](#Tab8) 中所述。有些内置属性可以在应用时进行配置，所以我为每个属性都提供了一个使用示例。

**表 18-8。The Built-in Validation Attributes**

| 名字 | 例子 | 描述 |
| --- | --- | --- |
| `Compare` | `[Compare("OtherProperty")]` | 如果应用该属性的属性的值与名称被指定为配置字符串的属性的值不同，则该属性会报告一个验证错误。该属性对于电子邮件地址和密码非常有用。 |
| `CreditCard` | `[CreditCard]` | 如果应用该属性的属性值不是信用卡号，则该属性会报告验证错误。该属性只检查号码的格式，而不检查卡本身是否有效。 |
| `Email` | `[Email]` | 如果应用该属性的属性值不是有效的电子邮件地址，则该属性会报告验证错误。只检查格式，不检查地址是否存在以及是否可以接受电子邮件。 |
| `Enum` | `[Enum(typeof(MyEnum)]` | 如果应用该属性的属性值无法解析为指定的`enum`的值，则该属性会报告验证错误。 |
| `MaxLength` | `[MaxLength(10)]` | 该属性应用于`string`属性，如果值超过特定的字符数(本例中为 10)，则报告一个验证错误。 |
| `MinLength` | `[MinLength(2)]` | 该属性应用于`string`属性，如果值中的字符数小于特定值(本例中为 2)，则报告验证错误。 |
| `Range` | `[Range(10, 20)]` | 此属性应用于数值属性，如果值超出指定的限制，则报告验证错误。 |
| `RegularExpression` | `[RegularExpression("blue&#124;green")]` | 如果值与特定的正则表达式不匹配，此属性将报告验证错误。 |

## 使用验证属性

| `Required` | `[Required]` | 如果没有为应用该属性的属性提供值，则该属性会报告验证错误。这在功能上等同于`HttpBindRequired`属性。 |
| --- | --- | --- |
| `StringLength` | `[StringLength(10)]` | 该属性应用于`string`属性，如果值包含的字符数超过了特定的数目，则报告一个验证错误。 |

`HttpBindRequired`绑定控制属性确保请求包含模型属性的值，但是它对值没有任何限制。为了防止坏数据，必须使用其他一些验证属性。在清单 18-12 中，您可以看到我是如何应用`Range`属性来约束由`Product`类定义的`Price`属性的一组可接受值的。

### 清单 18-12。限制 Product.cs 文件中有效值的范围

```csharp
using System.Web.Http;
using System.ComponentModel.DataAnnotations;

namespace ExampleApp.Models {
    public class Product {
        public int ProductID { get; set; }
        public string Name { get; set; }
        [HttpBindRequired]
        [Range(1, 20000)]
        public decimal Price { get; set; }
        [HttpBindNever]
        public bool IncludeInSale { get; set; }
    }
}
```

我应用了`Range`属性，将可接受的值范围限制在 1 到 20，000 之间(包括 1 和 20，000，所以 1 和 20，000 都是有效的)。为了测试这一变化，我需要修改客户端的 JavaScript 代码，以便它为`Price`属性发送一个值，如清单 18-13 所示。

### 清单 18-13。恢复 validation.js 文件中的价格属性

```javascript
...
var sendRequest = function (requestType) {
    $.ajax("/api/products", {
        type: "POST",
        data: viewModel(),
        success: function (data) {
            gotError(false);
            response("Success");
        },
        error: function (jqXHR) {
            gotError(true);
            response(jqXHR.status + " (" + jqXHR.statusText + ")");
        }
    });
};
...
```

要测试组合属性，启动应用，使用浏览器导航到`/Home/Validation` URL，为`Price`字段输入一个值，然后单击 Send Request 按钮。如果该值介于 1 和 20，000 之间，则模型有效，请求将会成功，但是对于该范围之外的值，将会发送 400(错误请求)响应。

> **Caution**
>
> 务必注意将表 [18-8](#Tab8) 中的属性与`HttpBindRequired`或`Required`属性相结合。其他属性只有在对它们所应用的属性的请求中有一个值时才执行验证，这意味着提交不足不会导致验证错误被添加到`ModelStateDictionary`中，除非也使用了`HttpBindRequred`或`Required`属性。

## 创建自验证模型类

使用属性的一种替代方法是将验证逻辑放入模型类并实现在`System.ComponentModel.DataAnnotations`名称空间中定义的`IValidatableObject`接口。`IValidatableObject`接口定义了`Validate`方法，该方法接收一个`ValidationContext`对象并返回一个验证错误的枚举，表示为`ValidationResult`对象。

`ValidatonContext`和`ValidatonResult`对象不提供任何特定于 Web API 验证的功能，但是实现`Validate`方法提供了注入特定于模型类的验证逻辑的机会。在清单 18-14 中，你可以看到我是如何从`Product`类中移除验证属性并实现`IValidatableObject`接口的。

### 清单 18-14。在 Product.cs 文件中应用 IValidatableObject 接口

```csharp
using System.ComponentModel.DataAnnotations;
using ExampleApp.Infrastructure;
using System.Collections.Generic;

namespace ExampleApp.Models {
    public class Product : IValidatableObject {
        public int ProductID { get; set; }
        public string Name { get; set; }
        public decimal Price { get; set; }
        public bool IncludeInSale { get; set; }

        public IEnumerable<ValidationResult> Validate(ValidationContext
            validationContext) {
            List<ValidationResult> errors = new List<ValidationResult>();
            if (Name == null || Name == string.Empty) {
                errors.Add(new ValidationResult(
                    "A value is required for the Name property"));
            }
            if (Price == 0) {
                errors.Add(new ValidationResult(
                    "A value is required for the Price property"));
            } else if (Price < 1 || Price > 2000) {
                errors.Add(new ValidationResult("The Price value is out of range"));
            }
            if (IncludeInSale) {
                errors.Add(new ValidationResult(
                    "Request cannot contain values for IncludeInSale"));
            }
            return errors;
        }
    }
}
```

当验证逻辑不太可能用于其他模型对象时，这种技术最有效。如果验证逻辑是可重用的，那么我建议创建定制的验证属性。

## 在媒体类型格式化器中执行验证

在第 17 章中，我向你展示了如何创建一个定制的媒体类型格式化器，从请求中读取模型对象。媒体类型格式化器的基类`MediaTypeFormatter`为其子类提供了对模型验证功能的访问，这意味着您可以在创建模型对象时执行验证。表 [18-9](#Tab9) 将在自定义媒体类型格式化器中执行验证置于上下文中。

### 表 18-9。Putting Media Type Formatter Validation Context

| 问题 | 回答 |
| --- | --- |
| 这是什么？ | 媒体类型格式化器基类支持在创建模型对象时报告验证错误。 |
| 你应该什么时候使用它？ | 您应该对在自定义媒体类型格式化器中设置的每个模型属性执行基本验证。 |
| 你需要知道什么？ | 绑定控件属性由默认的复杂模型格式化器实现，不会自动应用于自定义类。 |

### 创建验证媒体类型格式化器

清单 18-15 显示了我添加到`Infrastructure`文件夹中的`ValidatingProductFormatter.cs`文件的内容，该文件用于创建一个报告验证错误的自定义媒体格式化器。

### 清单 18-15。ValidatingProductFormatter.cs 文件的内容

```csharp
using System;
using System.IO;
using System.Linq;
using System.Net.Http;
using System.Net.Http.Formatting;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using ExampleApp.Models;
using Newtonsoft.Json.Linq;

namespace ExampleApp.Infrastructure {
```

# 自定义媒体类型格式化器与验证

## 代码示例：ValidatingProductFormatter

```csharp
public class ValidatingProductFormatter : MediaTypeFormatter {

    long bufferSize = 256;

    public ValidatingProductFormatter() {
        SupportedMediaTypes.Add(new MediaTypeHeaderValue("application/json"));
        SupportedMediaTypes.Add(new MediaTypeHeaderValue("text/json"));
    }

    public override bool CanReadType(Type type) {
        return type == typeof(Product);
    }

    public override bool CanWriteType(Type type) {
        return false;
    }

    public async override Task<object> ReadFromStreamAsync(Type type,
        Stream readStream, HttpContent content,
        IFormatterLogger formatterLogger) {
        byte[] buffer = new byte[Math.Min(content.Headers.ContentLength.Value,
            bufferSize)];
        string jsonString = Encoding.Default.GetString(buffer, 0,
            await readStream.ReadAsync(buffer, 0, buffer.Length));
        JObject jData = JObject.Parse(jsonString);
        if (jData.Properties().Any(p =>
            string.Compare(p.Name, "includeinsale", true) == 0)) {
            formatterLogger.LogError("IncludeInSale",
                "Request Must Not Contain IncludeInSale Value");
        }
        return new Product {
            Name = (string)jData["name"],
            Price = (decimal)jData["price"]
        };
    }
}
}
```

调用`ReadFromStreamAsync`方法来解析请求中的数据，并向其传递一个`IFormatterLogger`参数。`IFormatterLogger`接口在`System.Net.Http.Formatting`名称空间中定义，并定义了表 [18-10](#Tab10) 中所示的方法。

### 表 18-10。IFormatterLogger 定义的方法

| 名字 | 描述 |
| --- | --- |
| `LogError(name, message)` | 为指定的属性名和消息注册验证错误 |
| `LogError(name, exception)` | 为指定的属性名和异常注册验证错误 |

在清单中，如果请求包含一个针对`IncludeInSale`属性的值，我使用`IFormatterLogger`参数来注册一个验证错误。(我不建议你在实际项目中这么做——参见“用错误消息奖励不良行为”侧栏)。

### 用错误消息奖励不良行为

在清单 18-15 中，我拒绝了包含`IncludeInSale`属性值的请求，并报告了一个描述性错误。这是使用`HttpBindNever`属性的一种不同方法，它会悄悄地忽略它所应用到的属性的值。

当涉及到验证消息时，很难找到一个平衡点。一方面，您希望提供有意义的消息，以便用户和第三方开发人员能够找出问题所在。另一方面，你不想透露任何关于你的应用内部结构的信息来刻意夸大其词。

没有绝对正确的答案，但是我的建议是在验证您公开描述的属性时报告错误，并悄悄地忽略使用`HttpBindNever`属性过度发布的尝试。也就是说，沉默不是对确定的攻击的适当防御，您还应该考虑使用专业的渗透测试人员来确保您的应用不容易受到明显的安全弱点的影响。

## 注册和使用自定义媒体类型格式化器

在测试之前，我需要注册媒体类型格式化器。清单 18-16 显示了我对`WebApiConfig.cs`文件的修改。

### 清单 18-16。在 WebApiConfig.cs 文件中注册媒体类型格式化器

```csharp
using System.Web.Http;
using System.Web.Http.ModelBinding;
using System.Web.Http.ModelBinding.Binders;
using System.Web.Http.ValueProviders;
using ExampleApp.Infrastructure;
using ExampleApp.Models;
using System.Web.Http.Controllers;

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
            config.Services.Add(typeof(ValueProviderFactory),
                new HeaderValueProviderFactory());
            config.Services.Insert(typeof(ModelBinderProvider), 0,
                new SimpleModelBinderProvider(typeof(Numbers), new NumbersBinder()));
            config.Formatters.Add(new XNumbersFormatter());
            config.Formatters.Insert(0, new UrlNumbersFormatter());
            config.Formatters.Insert(0, new JsonNumbersFormatter());
            config.Formatters.Insert(0, new XmlNumbersFormatter());
            config.Formatters.Insert(0, new ValidatingProductFormatter());
            config.Services.Replace(typeof(IActionValueBinder),
                new CustomActionValueBinder());
        }
    }
}
```

我还需要更改客户端在 Ajax 请求中发送的数据格式，以便我的验证媒体类型格式化器将用于绑定模型对象。清单 18-17 显示了我所做的修改，数据被格式化为 JSON。

### 清单 18-17。在 validation.js 文件中发送 JSON 数据

```javascript
var viewModel = ko.observable({
    productID: 1,
    name: "Emergency Flare",
    price: 12.99
});

var response = ko.observable("Ready");
var gotError = ko.observable(false);

var sendRequest = function (requestType) {
    $.ajax("/api/products", {
        type: "POST",
        data: JSON.stringify(viewModel()),
        contentType: "application/json",
```

```markdown
```
success: function (data) {

gotError(false);

response("Success");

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

当您测试更改时，验证将由媒体类型格式化器和应用于`Product`类的属性来执行。能够混合和匹配验证技术允许您创建灵活的验证策略，将一般的(例如可接受的值范围)与特定的(例如请求不会试图设置属性值)混合在一起。

## 摘要

在这一章中，我描述了执行验证以保护模型对象免受三种最常见的 web 服务数据问题影响的不同方法:欠报、过报和坏数据。在本书的第 3 部分中，我描述了 Web API 请求分派过程，并提供了到目前为止我所描述的特性存在的环境。