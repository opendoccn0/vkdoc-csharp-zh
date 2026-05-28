# 7. 使用 ASP.NET Core 构建 Web 应用程序，第 1 部分

SpyStore 拼图的最后一块是 `SpyStore.Mvc` Web 应用程序。该应用程序使用基于模型-视图-控制器模式（以前称为 ASP.NET MVC）的 ASP.NET Core 模板。它通过第 7 章中构建的 ASP.NET Core RESTful 服务与数据库交互。

本章首先为应用程序添加额外的 NuGet 包。接下来，探讨模型验证，并创建自定义验证属性。自定义验证属性用于构建额外的视图模型。接下来的部分创建自定义应用程序配置和 `HttpClientFactory`，以封装与 SpyStore 服务的所有交互。本章最后创建应用程序的所有控制器。

## 添加额外的 NuGet 包

Web 应用程序需要几个 NuGet 包，包括 `AutoMapper`、`Newtonsoft.Json`、`Library Manager` 和 `WebOptimizer`。在解决方案目录中打开命令提示符，并输入以下命令：

```
dotnet add SpyStore.Mvc package AutoMapper
dotnet add SpyStore.Mvc package Newtonsoft.Json
dotnet add SpyStore.Mvc package LigerShark.WebOptimizer.Core -v 1.0.236
dotnet add SpyStore.Mvc package LigerShark.WebOptimizer.Sass -v 1.0.34-beta
dotnet add SpyStore.Mvc package Microsoft.Web.LibraryManager.Build
```

## ASP.NET Core 验证

输入到 Web 应用程序的数据应在客户端和服务器端都进行验证。客户端验证使用 JavaScript 进行，并对用户立即响应。但是，如果用户在浏览器中关闭了 JavaScript，则验证不会执行，并且可能将有害数据（或脚本攻击）发送到服务器。服务器端验证在模型绑定时发生，并确保即使客户端验证以某种方式被绕过，验证也会发生。

内置的数据注解（其中许多已在数据访问层中使用），例如 `MaxLength` 和 `Required`，也参与服务器端和客户端验证。例如，以下 `FullName` 属性的长度限制为 50 个字符：

```
[DataType(DataType.Text), MaxLength(50), Display(Name = "Full Name")]
public string FullName { get; set; }
```

如果提交的值超过 50 个字符，客户端验证将阻止表单提交到服务器。然后向用户显示错误以进行更正。如果客户端验证被绕过（例如，用户禁用了 JavaScript），数据将发布到服务器，模型绑定器将执行服务器端验证。如果验证失败，则会向 `ModelState` 字典添加该属性的错误，并且 `ModelState.IsValid` 属性返回 `false`。然后，这些值通常会返回给用户进行更正。此过程在控制器中执行，稍后将在本章中展示。

### 自定义验证属性

SpyStore 应用程序使用了两个自定义验证属性。第一个用于检查用户输入的值是否大于零，用于在将商品添加到购物车时验证数量。第二个用于检查模型中某个属性的值是否小于或等于另一个属性的值，以确保用户添加到购物车的商品数量不超过库存量。

#### 大于零验证属性

在 `SpyStore.MVC` 项目中创建一个名为 `Validation` 的新目录。添加一个名为 `MustBeGreaterThanZeroAttribute.cs` 的新类。在文件顶部添加以下 `using` 语句：

```
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding.Validation;
```

将类设为 `public`，继承自 `ValidationAttribute`（提供服务器端验证的基础结构），并实现 `IClientModelValidator` 接口（客户端验证所需）。将代码更新如下：

```
public class MustBeGreaterThanZeroAttribute : ValidationAttribute, IClientModelValidator
{}
```

当验证失败时（无论是服务器端还是客户端），必须向用户显示一条消息，以便他们能够纠正数据问题。创建自定义验证属性时，必须通过基类构造函数向基类提供错误消息。应提供默认错误消息，同时也允许使用自定义错误消息。

为自定义属性创建两个构造函数。第一个无参数，用于生成默认错误消息；第二个接受自定义错误消息。为了正确格式化消息，请重写基类的 `FormatErrorMessage` 方法。该方法将属性名称添加到消息中，属性名称是该方法的唯一参数。如果属性上存在 `DisplayNameAttribute`，则将该值作为参数传入；否则，使用实际的属性名称。将清单 7-1 中的代码添加到类中。

```
public MustBeGreaterThanZeroAttribute()
:  this("{0} must be greater than 0") { }
public MustBeGreaterThanZeroAttribute(string errorMessage)
:  base(errorMessage) { }
public override string FormatErrorMessage(string name)
{
return string.Format(ErrorMessageString, name);
}
```

清单 7-1
构造函数与 `FormatErrorMessage` 重写

##### 服务器端验证

服务器端验证在 `IsValid` 方法中执行。该方法接收提交的值（作为对象）和一个 `ValidationContext` 实例。`ValidationContext` 提供了对正在验证的属性（包括其 `DisplayName`）以及其所属类实例其余部分的访问。返回除 `ValidationResult.Success` 之外的任何内容都表示验证失败。

该方法检查传入的值是否可以转换为整数，如果可以，则验证转换后的值是否大于零。如果这两个条件都成立，则返回 `ValidationResult.Success`。否则，返回一个包含格式化错误消息的 `ValidationResult` 类实例。该方法的代码如清单 7-2 所示。

```
protected override ValidationResult IsValid(
object value, ValidationContext validationContext)
{
if (!int.TryParse(value.ToString(), out int result))
{
return new
ValidationResult(FormatErrorMessage(validationContext.DisplayName));
}
if (result > 0)
{
return ValidationResult.Success;
};
return new
ValidationResult(FormatErrorMessage(validationContext.DisplayName));
}
```

清单 7-2
`IsValid` 方法

##### 客户端验证

客户端验证通过 JavaScript 和 HTML5 属性结合进行。ASP.NET Core 通过 `data-val` HTML5 属性接入 `jQuery.Validate` 和 `jQuery.Validate.Unobtrusive` 库。内置的 `Required` 属性就是 HTML5 属性的一个示例。当某个属性被此特性标记时，ASP.NET Core 渲染引擎会向该元素添加以下属性：

```
data-val-required="The Quantity field is required." data-val="true"
```

将 `data-val` 属性设置为 `true` 可启用客户端验证。即使分配了多个验证属性，此属性也只会向元素添加一次。`data-val-required` 属性表示用于验证的 JavaScript 函数名为 `required`，错误消息设置为 `"The Quantity field is required."`。所有内置验证属性都已配置了客户端和服务器端验证。

### 注意

要利用内置的客户端验证，请确保在视图中包含 `_ValidationScriptsPartial.cshml` 视图。更多内容将在下一章介绍。

`IClientModelValidator` 接口有一个方法 `AddValidation`。它用于使用 HTML5 验证属性配置渲染后的元素。该方法首先使用 `ClientModelValidationContext` 获取正在验证的属性的显示名称（如果存在），否则获取实际属性名称。该名称用于构建格式化错误消息。用于验证的 JavaScript 方法将被命名为 `greaterthanzero`，因此属性将被命名为 `data-val-greaterthanzero`，其值设置为格式化后的错误消息。该方法的代码如清单 7-3 所示。

```csharp
public void AddValidation(ClientModelValidationContext context)
{
    string propertyDisplayName = context.ModelMetadata.DisplayName
        ?? context.ModelMetadata.PropertyName;
    string errorMessage = FormatErrorMessage(propertyDisplayName);
    context.Attributes.Add("data-val-greaterthanzero", errorMessage);
}
```
**清单 7-3** `AddValidation` 方法

### 添加 JavaScript 验证方法

在 `wwwroot/js` 文件夹中添加一个名为 `validations` 的文件夹，并在该文件夹中创建一个名为 `validators.js` 的 JavaScript 文件。第一步是将 `greaterthanzero` 函数添加到验证框架中。如果函数返回 `true`，则值有效。该函数接受三个参数：

*   `value` – 元素的值
*   `element` – 元素本身
*   `params` – 传入验证函数的任何参数

如果函数返回 `false`，则验证失败。该方法如下所示：

```javascript
$.validator.addMethod("greaterthanzero", function (value, element, params) {
    return value > 0;
});
```

第二步是配置适配器，将验证函数集成到 jQuery 验证框架中。函数的参数暴露了验证消息和属性上配置的任何参数。必须在 `options` 参数上配置的一项内容是 `rules[functionname]` 属性。必须将其设置为 `true` 才能启用验证。对于此场景，将该值设置为 `true` 就足够了。最后，将错误消息注册到验证框架中。将清单 7-4 中的代码添加到 `validators.js` 文件中。

```javascript
$.validator.addMethod("greaterthanzero", function (value, element, params) {
    return value > 0;
});
$.validator.unobtrusive.adapters.add("greaterthanzero", function (options) {
    options.rules["greaterthanzero"] = true;
    options.messages["greaterthanzero"] = options.message;
});
```
**清单 7-4** 为大于零函数配置 JavaScript

### MustNotBeGreaterThan 特性

该特性用于检查目标属性是否小于或等于类中的另一个属性。在 `Validation` 目录中新建一个名为 `MustNotBeGreaterThanAttribute` 的类。在文件顶部添加以下 `using` 语句：

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using System.Linq;
using System.Reflection;
using Microsoft.AspNetCore.Mvc.ModelBinding.Validation;
```

将类设为 `public`，继承自 `ValidationAttribute`（该类提供了服务器端验证的基础结构），并实现 `IClientModelValidator` 接口（客户端验证所需）。将代码更新如下：

```csharp
public class MustNotBeGreaterThanAttribute : ValidationAttribute, IClientModelValidator
{}
```

此特性可能用于多个属性，因此必须设置该特性以允许在同一属性上多次使用。这可以通过 `AttributeUsage` 特性实现。按如下方式更新类定义：

```csharp
[AttributeUsage(AttributeTargets.Property, AllowMultiple = true)]
public class MustNotBeGreaterThanAttribute : ValidationAttribute
{
}
```

除了错误消息外，构造函数还需要被比较的属性的名称。该特性也可以在属性名称带有前缀的情况下工作，例如在列表中显示时。前缀也需要传入，默认为空字符串。添加以下两个构造函数和类级变量（用于保存另一个属性的名称和显示名称），如清单 7-5 所示。

```csharp
readonly string _otherPropertyName;
string _otherPropertyDisplayName;
readonly string _prefix;

public MustNotBeGreaterThanAttribute(
    string otherPropertyName, string prefix = "")
    : this(otherPropertyName, "{0} must not be greater than {1}", prefix) { }

public MustNotBeGreaterThanAttribute(
    string otherPropertyName, string errorMessage, string prefix)
    : base(errorMessage)
{
    _otherPropertyName = otherPropertyName;
    _otherPropertyDisplayName = otherPropertyName;
    _prefix = prefix;
}
```
**清单 7-5** 构造函数与类级变量

接下来，重写 `FormatErrorMessage` 方法，如清单 7-6 所示。

```csharp
public override string FormatErrorMessage(string name)
{
    return string.Format(
        ErrorMessageString, name, _otherPropertyDisplayName);
}
```
**清单 7-6** 重写 `FormatErrorMessage` 方法

添加一个名为 `SetOtherPropertyName` 的新内部方法，该方法将根据通过 `ValidationContext` 访问的 `PropertyInfo` 获取另一个属性的显示名称。代码如清单 7-7 所示。

```csharp
internal void SetOtherPropertyName(PropertyInfo otherPropertyInfo)
{
    var displayAttribute = otherPropertyInfo
        .GetCustomAttributes()
        .FirstOrDefault();
    _otherPropertyDisplayName = displayAttribute?.Name ?? _otherPropertyName;
}
```
**清单 7-7** `SetOtherPropertyName` 方法

#### 服务器端验证

`IsValid` 方法使用 `ValidationContext` 获取另一个属性的 `PropertyInfo` 和值。该方法尝试将输入值转换为整数，并将其与目标值（假定为整数）进行比较。如果属性的值小于或等于另一个属性的值，则该方法返回 `ValidationResult.Success`。添加清单 7-8 中的代码。

```
# 添加 ViewModel

正如在创建数据访问层时所讨论的，ViewModel 将不同的基础模型组合到一个实体类中，以便在层之间传递数据时提供便利。在 UI 层中，ViewModel 还允许向类添加验证特性。

除了已创建的 ViewModel 之外，UI 还需要一些额外的 ViewModel。在`SpyStore.Mvc`项目的 Models 目录下创建一个名为`ViewModels`的新目录。

## AddToCartViewModel

在`ViewModels`目录下，创建一个名为`AddToCartViewModel.cs`的新类，并添加以下`using`语句：

```csharp
using System.ComponentModel.DataAnnotations;
using SpyStore.Models.ViewModels;
using SpyStore.Mvc.Validation;
```

将类设为公开，继承自`CartRecordWithProductInfo`，并添加一个隐藏基类中 Quantity 属性的新属性。添加`Required`、`MustBeGreaterThanZero`和`MustNotBeGreaterThan`特性。数量不能大于库存单位属性。将类更新为清单 7-12。

```csharp
public class AddToCartViewModel : CartRecordWithProductInfo
{
    [Required]
    [MustNotBeGreaterThan(nameof(UnitsInStock))]
    [MustBeGreaterThanZero]
    public new int Quantity { get; set; }
}
```

## CartRecordViewModel

添加另一个名为`CartRecordViewModel.cs`的类，并添加以下 using 语句：

```csharp
using System.ComponentModel.DataAnnotations;
using SpyStore.Models.ViewModels;
using SpyStore.Mvc.Validation;
```

该 ViewModel 将用于更新购物车，因此允许输入零（表示从购物车中移除该商品）。该类与前一个类相同，只是省略了`MustBeGreaterThanZero`特性。将代码更新为清单 7-13。

## 客户端验证

`AddValidation`方法使用`ClientModelValidationContext`获取验证目标属性及其所比较属性的显示名称，然后将 HTML5 特性添加到目标属性。添加`AddValidation`方法，如清单 7-9 所示。

```csharp
public void AddValidation(ClientModelValidationContext context)
{
    string propertyDisplayName = context.ModelMetadata.GetDisplayName();
    var propertyInfo = context
        .ModelMetadata.ContainerType.GetProperty(_otherPropertyName);
    SetOtherPropertyName(propertyInfo);
    string errorMessage = FormatErrorMessage(propertyDisplayName);
    context.Attributes.Add("data-val-notgreaterthan", errorMessage);
    context.Attributes
        .Add("data-val-notgreaterthan-otherpropertyname", _otherPropertyName);
    context.Attributes
        .Add("data-val-notgreaterthan-prefix", _prefix);
}
```

## 格式化客户端验证错误

客户端验证的最后一项是在发生错误时更改显示默认值。在`validations`目录中创建一个名为`errorFormatting.js`的新文件，并输入清单 7-11 所示的代码。

```javascript
$.validator.setDefaults({
    highlight: function (element, errorClass, validClass) {
        if (element.type === "radio") {
            this.findByName(element.name)
                .addClass(errorClass).removeClass(validClass);
        } else {
            $(element).addClass(errorClass).removeClass(validClass);
            $(element).closest('.form-group').addClass('has-error');
        }
    },
    unhighlight: function (element, errorClass, validClass) {
        if (element.type === "radio") {
            this.findByName(element.name)
                .removeClass(errorClass).addClass(validClass);
        } else {
            $(element).removeClass(errorClass).addClass(validClass);
            $(element).closest('.form-group').removeClass('has-error');
        }
    }
});
```

上述代码通过挂钩验证框架的`highlight`和`unhighlight`事件来设置 Bootstrap 样式。

## 添加 JavaScript 验证方法

这与之前的验证器非常相似。第一个代码块定义了`notgreaterthan`方法。第二个代码块将验证方法注册到验证框架中。`options.rules`值将前缀与另一个属性名称组合起来，该组合值将作为参数传递给`notgreaterthan`函数。

```javascript
$.validator.addMethod("notgreaterthan", function (value, element, params) {
    return +value <= +$(params).val();
});

$.validator.unobtrusive.adapters.add("notgreaterthan", ["otherpropertyname","prefix"], function (options) {
    options.rules["notgreaterthan"] = "#" + options.params.prefix + options.params.otherpropertyname;
    options.messages["notgreaterthan"] = options.message;
});
```

```csharp
protected override ValidationResult IsValid(
    object value, ValidationContext validationContext)
{
    var otherPropertyInfo =
        validationContext.ObjectType.GetProperty(_otherPropertyName);
    SetOtherPropertyName(otherPropertyInfo);
    if (!int.TryParse(value.ToString(), out int toValidate))
    {
        return new ValidationResult(
            $"{validationContext.DisplayName} must be numeric.");
    }
    var otherValue = (int)otherPropertyInfo
        .GetValue(validationContext.ObjectInstance, null);
    return toValidate > otherValue
        ? new ValidationResult(
            FormatErrorMessage(validationContext.DisplayName))
        : ValidationResult.Success;
}
```

```markdown
```
public class CartRecordViewModel : CartRecordWithProductInfo
{
[Required]
[MustNotBeGreaterThan(nameof(UnitsInStock))]
public new int Quantity { get; set; }
}
清单 7-13
AddToCartViewModel
```

### `CartViewModel`

添加另一个名为 `CartViewModel.cs` 的类，并添加以下 using 语句：

```
using System.Collections.Generic;
using SpyStore.Models.Entities;
```

`CartViewModel` 包含客户记录和该客户的购物车记录。将代码更新为清单 7-14。

```
public class CartViewModel
{
public Customer Customer { get; set; }
public IList CartRecords { get; set; }
}
清单 7-14
CartViewModel
```

### `ProductViewModel`

要添加的最后一个 ViewModel 是 `ProductViewModel`。添加另一个名为 `ProductViewModel.cs` 的类，并添加以下 using 语句：

```
using SpyStore.Models.Entities.Base;
```

该 ViewModel 将 `Product` 类与相关的 `Category` 信息结合起来。将代码更新为清单 7-15。

```
public class ProductViewModel : EntityBase
{
public ProductDetails Details { get; set; } = new ProductDetails();
public bool IsFeatured { get; set; }
public decimal UnitCost { get; set; }
public decimal CurrentPrice { get; set; }
public int UnitsInStock { get; set; }
public int CategoryId { get; set; }
public string CategoryName { get; set; }
}
清单 7-15
ProductViewModel
```

## 配置应用程序

`SpyStore` 应用程序的配置涉及更新应用程序的 JSON 设置文件，并创建一个自定义类，将设置注入到服务包装器中（将在下一节中介绍）。

### `CustomerId`

为简洁起见，`SpyStore` 应用程序在数据库中使用单个客户。配置系统用于设置客户 ID 的值，以便应用程序处理诸如在数据库中创建其他客户等场景。

#### 更新 `AppSettings.JSON` 文件

`CustomerId` 是 JSON 文件中的一个单一值。将 `appsettings.json` 文件更新为与清单 7-16 一致（更新内容以粗体显示）。

```
{
"Logging": {
"LogLevel": {
"Default": "Warning"
}
},
"AllowedHosts": "*",
"CustomerId" : 0
}
清单 7-16
appsettings.json 文件
```

#### 在 `BaseController` 文件中使用设置

如第 5 章所述，可以使用 `IConfiguration` 类的实例检索设置，并通过 DI 容器将其注入到类中。首先，我们需要一个类来注入 `Configuration` 类。

在 `SpyStore.Mvc` 项目的 `Controllers` 文件夹下创建一个名为 `Base` 的新文件夹。创建一个名为 `BaseController` 的新类，并在文件顶部添加以下 using 语句：

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.Extensions.Configuration;
```

将类设为 `public`，并继承自 `Controller`。添加一个类型为 `IConfiguration` 的私有只读变量，以及一个接受单个 `IConfiguration` 参数的公共构造函数，该构造函数将参数赋值给私有变量：

```
public class BaseController : Controller
{
private readonly IConfiguration _configuration;
public BaseController(IConfiguration configuration) =>
_configuration = configuration;
}
```

重写 `OnActionExecuting` 方法，并使用 `IConfiguration` 实例检索 `CustomerId` 的值。完整的类如清单 7-17 所示（更新内容以粗体显示）。

```
public class BaseController : Controller
{
private readonly IConfiguration _configuration;
public BaseController(IConfiguration configuration) =>
_configuration = configuration;
public override void OnActionExecuting(ActionExecutingContext context)
{
ViewBag.CustomerId = _configuration.GetValue("CustomerId");
}
}
清单 7-17
BaseController 类
```

### `ServiceSettings`

下一个更改是通过环境配置 Web 服务的基本 URI 和每个 RESTful 端点的特定 URI。这通过将值添加到特定于环境的 JSON 文件中、创建一个类来保存这些值、使用 DI 容器创建该类的实例，最后将实例注入到需要它的类（`SpyStoreServiceWrapper`）中来实现。`SpyStoreServiceWrapper` 将在下一节中创建。

#### 更新 `AppSettings.Development.JSON` 文件

如前所述，每个环境都可以有自己的设置文件，从而允许特定于环境的配置。`AppSettings.Development.JSON` 文件将添加本地机器的服务信息。当代码在不同环境中移动时，设置将在每个环境的特定文件中更新，以匹配该环境的基本 URI 和端点。在此示例中，您仅更新开发环境的设置。打开 `appsettings.Development.json` 文件并将其更新为与清单 7-18 一致（更改内容以粗体显示）。

```
{
"Logging": {
"LogLevel": {
"Default": "Debug",
"System": "Information",
"Microsoft": "Information"
}
},
"ServiceSettings": {
"Uri": "http://localhost:55882/",
"CartBaseUri": "api/ShoppingCart",
"CartRecordBaseUri": "api/ShoppingCartRecord",
"CategoryBaseUri": "api/Category",
"CustomerBaseUri": "api/Customer",
"ProductBaseUri": "api/Product",
"SearchBaseUri": "api/Search",
"OrdersBaseUri": "api/Orders",
"OrderDetailsBaseUri": "api/OrderDetails"
}
}
清单 7-18
ProductViewModel
```

### 注意

确保端口号与 `docker-compose.yml` 文件中的端口号匹配。

通过利用 ASP.NET Core 配置系统并更新特定于环境的文件（例如 `appsettings.staging.json` 和 `appsettings.production.json`），您的应用程序将拥有适当的值，而无需更改任何代码。

#### 创建 `ServiceSettings` 类

配置系统可以根据配置文件中的值填充类。在 `SpyStore.Mvc` 项目中创建一个名为 `Support` 的新文件夹。在此文件夹中，添加一个名为 `ServiceSettings.cs` 的类。此类需要与 JSON 的 `ServiceSettings` 部分中的属性名称匹配，如清单 7-19 所示。
```

```
# ServiceSettings 类

```csharp
public class ServiceSettings
{
    public ServiceSettings() { }
    public string Uri { get; set; }
    public string CartBaseUri { get; set; }
    public string CartRecordBaseUri { get; set; }
    public string CategoryBaseUri { get; set; }
    public string CustomerBaseUri { get; set; }
    public string ProductBaseUri { get; set; }
    public string SearchBaseUri { get; set; }
    public string OrdersBaseUri { get; set; }
    public string OrderDetailsBaseUri { get; set; }
}
```

清单 7-19 `ServiceSettings` 类

## 使用 DI 容器填充 ServiceSettings 类

除了简单值之外，还可以实例化类，并使用 DI 容器从相应的 `appsettings.<environment>.json` 文件中设置其值。为此，需要调用 `IServiceCollection` 实例的 `Configure` 方法，该方法类型化为 C# 类，并将配置部分作为唯一参数。这是在 `Startup` 类的 `ConfigureServices` 方法中设置的。

### 注意

要配置的类必须具有公共的无参数构造函数，并且是非抽象的。可以在该类上设置默认值。

首先，在类的顶部添加以下 using 语句：

```csharp
using SpyStore.Mvc.Support;
```

在调用 `SetCompatibilityVersion` 之后，将以下代码行添加到 `ConfigureServices` 方法中：

```csharp
services.Configure(Configuration.GetSection("ServiceSettings"));
```

## 在 SpyStoreServiceWrapper 类中使用设置

一旦添加到 DI 容器中，就可以使用 `IOptions<T>` 将配置类注入到另一个类中。此接口有多个版本，如表 7-1 所示。

表 7-1

部分 `IOptions` 接口

| 接口 | 描述 |
| --- | --- |
| `IOptionsMonitor<T>` | 检索选项并支持：更改通知（通过 `OnChange`）、配置重新加载、命名选项（通过 `Get` 和 `CurrentValue`）以及选择性选项失效 |
| `IOptionsMonitorCache<T>` | 缓存 `T` 的实例，支持完全/部分失效/重新加载 |
| `IOptionsSnaphot<T>` | 在每个请求上重新计算选项 |
| `IOptionsFactory<T>` | 创建 `T` 的新实例 |
| `IOptions<T>` | 根接口。可用于选项，但不支持 `IOptionsMonitor<T>`。保留用于向后兼容 |

为了演示这一点，在 `SpyStore.Mvc` 项目的 `Support` 目录中创建一个名为 `SpyStoreServiceWrapper` 的新类。将 using 语句更新为以下内容：

```csharp
using System;
using System.Collections.Generic;
using System.Net;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
using Microsoft.Extensions.Options;
using Newtonsoft.Json;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
using SpyStore.Mvc.Models.ViewModels;
```

将类设为公共，并添加一个构造函数，该函数接受 `IOptionsMonitor<ServiceSettings>` 的实例。创建一个 `ServiceSettings` 类型的私有变量，并使用 `IOptionsMonitor<ServiceSettings>` 参数的 `CurrentValue` 属性对其进行赋值。该类如清单 7-20 所示。

```csharp
public class SpyStoreServiceWrapper
{
    private readonly ServiceSettings _settings;
    public SpyStoreServiceWrapper(IOptionsMonitor<ServiceSettings> settings)
    {
        _settings = settings.CurrentValue;
    }
}
```

清单 7-20 使用 `IOptionsMonitor` 实例

### 注意

`CurrentValue` 用于获取默认实例。此处不涉及命名实例。有关 Options 模式的更多信息，请访问 [ASP.NET Core Options 模式](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-2.1)。

## API 服务包装器

ASP.NET Core 2.1 引入了 `IHTTPClientFactory`，它允许配置强类型类以调用 RESTful 服务。创建强类型类可以将所有 API 调用封装在一个地方。这集中了与服务的通信、HTTP 客户端的配置、错误处理等。然后可以将该类添加到依赖注入容器中，以便在应用程序中稍后使用。DI 容器和 `IHTTPClientFactory` 负责 `HTTPClient` 的创建和释放。

### ISpyStoreServiceWrapper 接口

SpyStore 服务包装器接口包含调用 `SpyStore.Service` API 的方法。在 `Support` 目录中创建一个名为 `ISpyStoreServiceWrapper.cs` 的新接口，并将 using 语句更新为以下内容：

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
using SpyStore.Mvc.Models.ViewModels;
```

将接口更新为清单 7-21 中的代码（该接口将在下一节中实现）。
```

# 清单 7-21 ISpyStoreServiceWrapper 接口

```csharp
public interface ISpyStoreServiceWrapper
{
    //CategoryController
    Task> GetCategoriesAsync();
    Task GetCategoryAsync(int id);
    Task> GetProductsForACategoryAsync(
        int categoryId);
    //Orders Controller
    Task> GetOrdersAsync(int customerId);
    Task GetOrderDetailsAsync(int orderId);
    //Product Controller
    Task GetOneProductAsync(int productId);
    Task> GetFeaturedProductsAsync();
    //Search Controller
    Task> SearchAsync(string searchTerm);
    //Shopping Cart Record Controller
    Task> GetCartRecordsAsync(int id);
    Task AddToCartAsync(int customerId, int productId, int quantity);
    Task UpdateShoppingCartRecordAsync(
        int recordId, ShoppingCartRecord item);
    Task RemoveCartItemAsync(int id, ShoppingCartRecord item);
    //Shopping Cart Controller
    Task GetCartAsync(int customerId);
    Task PurchaseAsync(int customerId, Customer customer);
    //Customer Controller
    Task GetCustomerAsync(int customerId);
    Task> GetCustomersAsync();
}
```

## SpyStoreServiceWrapper 类

重新打开 `SpyStoreServiceWrapper` 类，并将 `using` 语句更新为以下内容：

```csharp
using System;
using System.Collections.Generic;
using System.Net;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
using Microsoft.Extensions.Options;
using Newtonsoft.Json;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
using SpyStore.Mvc.Models.ViewModels;
```

为了利用 `IHttpClientFactory`，`SpyStoreServiceWrapper` 类必须将 `HttpClient` 的实例作为构造函数参数。`HttpClient` 实例的 `BaseAddress` 是使用通过 Options 模式注入到类中的 `ServiceSettings` 配置的。将类更新为以下代码（更新部分以粗体显示）：

```csharp
public class SpyStoreServiceWrapper : ISpyStoreServiceWrapper
{
    private readonly HttpClient _client;
    private readonly ServiceSettings _settings;
    public SpyStoreServiceWrapper(
        HttpClient client, IOptionsMonitor<ServiceSettings> settings)
    {
        _client = client;
        _settings = settings.CurrentValue;
        _client.BaseAddress = new Uri(_settings.Uri);
    }
}
```

## 注意
接下来的几个部分包含大量代码，没有任何错误处理。这是一个非常糟糕的主意！省略错误处理是为了节省篇幅，因为本章已经很长了。

## HTTP Get 调用
首先要添加的一组方法是 `Get` 调用，它们都遵循相同的模式。特定的 URI 从 `ServiceSettings`（以及需要时的方法参数）中获取，并附加到 `BaseAddress` 上。调用 `GetAsync` 方法会返回一个 `HttpResponseMessage`。如果调用未返回成功状态码，`HttpResponseMessage.EnsureSuccessStatusCode` 方法会抛出异常。在生产应用中，必须妥善处理此情况。

如果调用成功，则会读取响应的 `Content`（API 调用返回的 JSON），并将其转换为相应的强类型模型/视图模型（或模型/视图模型列表）。

所有 Get 方法均显示在代码清单 7-22 中。

# 代码清单 7-22 至 7-24: HTTP 调用方法

```
public async Task GetCartAsync(int customerId)
{
    var response = await _client
        .GetAsync($"{_settings.CartBaseUri}/{customerId}");
    response.EnsureSuccessStatusCode();
    var result = await response.Content.ReadAsAsync();
    return result;
}
public async Task<List<CartRecordViewModel>> GetCartRecordsAsync(
    int id)
{
    var response = await _client
        .GetAsync($"{_settings.CartRecordBaseUri}/{id}");
    response.EnsureSuccessStatusCode();
    var result = await response.Content
        .ReadAsAsync<List<CartRecordViewModel>>();
    return result;
}
public async Task<List<CategoryViewModel>> GetCategoriesAsync()
{
    var response = await _client.GetAsync($"{_settings.CategoryBaseUri}");
    response.EnsureSuccessStatusCode();
    var result = await response.Content.ReadAsAsync<List<CategoryViewModel>>();
    return result;
}
public async Task<CategoryViewModel> GetCategoryAsync(int id)
{
    var response = await _client
        .GetAsync($"{_settings.CategoryBaseUri}/{id}");
    response.EnsureSuccessStatusCode();
    var result = await response.Content.ReadAsAsync<CategoryViewModel>();
    return result;
}
public async Task<Customer> GetCustomerAsync(int customerId)
{
    var response = await _client
        .GetAsync($"{_settings.CustomerBaseUri}/{customerId}");
    response.EnsureSuccessStatusCode();
    var result = await response.Content.ReadAsAsync<Customer>();
    return null;
}
public async Task<List<CustomerViewModel>> GetCustomersAsync()
{
    var response = await _client.GetAsync($"{_settings.CustomerBaseUri}");
    response.EnsureSuccessStatusCode();
    var result = await response.Content.ReadAsAsync<List<CustomerViewModel>>();
    return result;
}
public async Task<List<ProductViewModel>> GetFeaturedProductsAsync()
{
    var response = await _client
        .GetAsync($"{_settings.ProductBaseUri}/featured");
    response.EnsureSuccessStatusCode();
    var result = await response.Content
        .ReadAsAsync<List<ProductViewModel>>();
    return result;
}
public async Task<ProductViewModel> GetOneProductAsync(int productId)
{
    var response = await _client
        .GetAsync($"{_settings.ProductBaseUri}/{productId}");
    response.EnsureSuccessStatusCode();
    var result = await response.Content.ReadAsAsync<ProductViewModel>();
    return result;
}
public async Task<OrderDetailsViewModel> GetOrderDetailsAsync(
    int orderId)
{
    var response = await _client
        .GetAsync($"{_settings.OrderDetailsBaseUri}/{orderId}");
    response.EnsureSuccessStatusCode();
    var result = await response.Content
        .ReadAsAsync<OrderDetailsViewModel>();
    return result;
}
public async Task<List<OrderViewModel>> GetOrdersAsync(int customerId)
{
    var response = await _client
        .GetAsync($"{_settings.OrdersBaseUri}/{customerId}");
    response.EnsureSuccessStatusCode();
    var result = await response.Content.ReadAsAsync<List<OrderViewModel>>();
    return result;
}
public async Task<List<ProductViewModel>> GetProductsForACategoryAsync(
    int categoryId)
{
    var response = await _client.GetAsync(
        $"{_settings.CategoryBaseUri}/{categoryId}/products");
    response.EnsureSuccessStatusCode();
    var result = await response.Content
        .ReadAsAsync<List<ProductViewModel>>();
    return result;
}
public async Task<List<ProductViewModel>> SearchAsync(string searchTerm)
{
    var response = await _client.
        GetAsync($"{_settings.SearchBaseUri}/{searchTerm}");
    response.EnsureSuccessStatusCode();
    var result = await response.Content
        .ReadAsAsync<List<ProductViewModel>>();
    return result;
}
```

*代码清单 7-22* `HttpGet` 方法

## HTTP Post 和 Put 调用

有两个方法使用 HTTP Post（添加），一个方法执行 HTTP Put（更新）。`PostAsJsonAsync` 和 `PutAsJsonAsync` 扩展方法接受一个对象作为参数，该对象会被转换为 JSON 并作为请求的正文发送到调用中。这两个方法都返回一个 `HttpResponseMessage`。

`AddToCartAsync` 方法向购物车中添加一条新记录，然后用户会被重定向到购物车页面（将在下一章中介绍）。`PurchaseAsync` 方法返回一个字符串，代表订单历史记录的 URI。这两个方法均显示在代码清单 7-23 中。

```
public async Task AddToCartAsync(
    int customerId, int productId, int quantity)
{
    var record = new ShoppingCartRecord
    {
        ProductId = productId,
        CustomerId = customerId,
        Quantity = quantity
    };
    var response = await _client
        .PostAsJsonAsync(
            $"{_settings.CartRecordBaseUri}/{customerId}", record);
    response.EnsureSuccessStatusCode();
}
public async Task PurchaseAsync(int customerId, Customer customer)
{
    var response = await _client
        .PostAsJsonAsync(
            $"{_settings.CartBaseUri}/{customerId}/buy", customer);
    response.EnsureSuccessStatusCode();
    return response.Headers.Location.Segments[3];
}
```

*代码清单 7-23* `HttpPost` 方法

`UpdateShoppingCartRecordAsync` 方法首先通过使用 `PutAsJsonAsync` 扩展方法调用 API 来更新记录。如果该调用成功，该方法随后会获取更新后记录的 `CartRecordWithProductInfo` 视图模型。然后返回该视图模型，以便购物车页面可以使用当前数据进行更新。该方法显示在代码清单 7-24 中。

```markdown
### HTTP Delete 调用

要添加的最后一个方法是用于执行 HTTP Delete 的。HTTP 1.1 规范中的新特性允许在 delete 语句中传递正文，但 `HttpClient` 目前还没有用于执行此操作的扩展方法——必须从头开始构建 `HttpRequestMessage`。

第一步是将项目转换为 JSON，然后使用对象初始化创建一个请求消息，设置其 `Content`、`Method` 和 `RequestUri`。完成后，发送消息并检查响应是否成功。该方法显示在代码清单 7-25 中。

```csharp
public async Task RemoveCartItemAsync(int id, ShoppingCartRecord item)
{
    var json = JsonConvert.SerializeObject(item);
    HttpRequestMessage request = new HttpRequestMessage
    {
        Content = new StringContent(json, Encoding.UTF8, "application/json"),
        Method = HttpMethod.Delete,
        RequestUri = new Uri($"{_settings.CartRecordBaseUri}/{id}")
    };
    var response = await _client.SendAsync(request);
    response.EnsureSuccessStatusCode();
}
```

`代码清单 7-25`
`HttpDelete 方法`

### 将 `SpyStoreServiceWrapper` 添加到 DI 容器

在 `Startup` 类的 `ConfigureServices` 方法中，紧跟在调用 `services.Configure<ServiceSettings>` 之后添加以下代码行。这会将 `IHttpClientFactory` 及其相关服务添加到 DI 容器中，并添加一个到 `SpyStoreServiceWrapper` 的绑定：

```csharp
services.AddHttpClient();
```

## `Startup.cs` 文件

提醒一下，`Startup` 类配置应用程序如何处理 HTTP 请求和响应，启动配置系统，并设置依赖注入容器。

### 更新构造函数

与 `SpyStore.Service` 项目类似，更新构造函数以接受 `IHostingEnvironment` 实例，并添加一个私有变量来保存该实例，如清单 7-26 所示（更改部分以粗体显示）。

```csharp
private readonly IHostingEnvironment _env;
public Startup(IConfiguration configuration, IHostingEnvironment env)
{
    _env = env;
    Configuration = configuration;
}
```

`清单 7-26`
`HttpDelete 方法`

### 移除路由表设置

`SpyStore.Mvc` 应用程序将使用属性路由而非路由表。如第 5 章所述，属性路由将路由定义附加到满足路由的代码上，这有助于代码的调试和维护。导航到 `Configure` 方法，并将 `UseMvc` 代码修改为以下内容：

```csharp
app.UseMvc();
```

### 移除 Cookie 策略选项

`Startup.cs` 文件中有两段代码用于为 ASP.NET Core 应用程序提供添加 GDPR 支持的钩子。由于本应用程序不会使用这些钩子，可以将这些代码注释掉。

在 `Configure` 方法中，注释掉（或删除）以下代码行（此处已显示为注释状态）：

```csharp
//app.UseCookiePolicy();
```

在 `ConfigureServices` 方法中，注释掉（或删除）以下代码块（此处已显示为注释状态）：

```csharp
//services.Configure(options =>
//{
//    options.CheckConsentNeeded = context => true;
//    options.MinimumSameSitePolicy = SameSiteMode.None;
//});
```

## 构建控制器

该应用程序包含四个控制器。除了默认的 `HomeController`（需要更新以支持属性绑定并利用 `BaseController`）之外，还将创建三个新的控制器。`Products` 和 `Orders` 控制器都非常简单，因为它们用于构建仅显示页面。`ShoppingCartController` 是本示例应用程序的核心控制器，将在最后介绍。

### 注意

在创建所有控制器之前，项目将无法编译。视图将在下一章中介绍。

### Home 控制器

打开 `Controllers` 目录中的 `HomeController.cs` 文件。在文件顶部添加以下 `using` 语句：

```csharp
using Microsoft.Extensions.Configuration;
using SpyStore.Mv.Controllers.Base;
```

在类顶部添加属性路由，并将基类更改为 `BaseController`，如下所示（更新部分以粗体显示）：

```csharp
[Route("[controller]/[action]")]
public class HomeController : BaseController
{
    public HomeController(IConfiguration configuration) : base(configuration)
    {
    }
    //为简洁起见，省略其他内容
}
```

### `ProductsController`

在 `Controllers` 目录中创建一个名为 `ProductsController.cs` 的新文件。更新 `using` 语句以匹配以下内容：

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Configuration;
using SpyStore.Mvc.Controllers.Base;
using SpyStore.Mvc.Support;
using SpyStore.Mvc.Models.ViewModels;
```

继承自 `BaseController`，并添加控制器/操作的路由，如下所示：

```csharp
[Route("[controller]/[action]")]
public class ProductsController : BaseController
```

#### 构造函数

`ProductsController` 需要一个 `SpyStoreServiceWrapper` 实例来调用 `SpyStore.Service`，以及一个 `IConfiguration` 实例传递给基类以进行伪身份验证。创建一个私有变量来保存 `SpyStoreServiceWrapper`，并添加如下构造函数：

```csharp
private readonly SpyStoreServiceWrapper _serviceWrapper;
public ProductsController(
    SpyStoreServiceWrapper serviceWrapper,
    IConfiguration configuration)
    : base(configuration)
{
    _serviceWrapper = serviceWrapper;
}
```

#### `ProductList` 操作方法
```

# ASP.NET Core 控制器操作方法

## 操作方法概述

`Featured`、`ProductList` 和 `Search` 操作方法都返回相同的视图，显示 `ProductViewModel` 记录列表。区别在于选择的记录不同。每个操作方法都是异步的，首先为视图设置必要的 `ViewBag` 属性。接着，调用 `SpyStoreServiceWrapper` 从 `SpyStore.Service` 获取适当的数据，返回类型为 `IList<ProductViewModel>`。然后，每个方法返回一个 `ViewResult`，传入记录并渲染 `ProductList` 视图。除非指定了视图名称，否则 `View` 方法将渲染与操作方法名称匹配的视图名称。所有三个方法如清单 7-27 所示。

### 注意

`ViewBag`、`ViewResult` 和视图将在下一章中深入介绍。

```csharp
[HttpGet("{id}")]
public async Task ProductList(int id)
{
    var cat = await _serviceWrapper.GetCategoryAsync(id);
    ViewBag.Title = cat?.CategoryName;
    ViewBag.Header = cat?.CategoryName;
    ViewBag.ShowCategory = false;
    ViewBag.Featured = false;
    var vm = _serviceWrapper.GetProductsForACategoryAsync(id);
    return View(await vm);
}
[HttpGet]
public async Task Featured()
{
    ViewBag.Title = "特色产品";
    ViewBag.Header = "特色产品";
    ViewBag.ShowCategory = true;
    ViewBag.Featured = true;
    IList vm = await _serviceWrapper
        .GetFeaturedProductsAsync();
    return View("ProductList", vm);
}
[Route("[controller]/[action]")]
[HttpPost("{searchString}")]
public async Task Search(string searchString)
{
    ViewBag.Title = "搜索结果";
    ViewBag.Header = "搜索结果";
    ViewBag.ShowCategory = true;
    ViewBag.Featured = false;
    var vm = await _serviceWrapper.SearchAsync(searchString);
    return View("ProductList", vm);
}
```
**清单 7-27**
`ProductList`、`Featured` 和 `Search` 操作方法

`Search` 操作使用 `HttpPost` 而非 `HttpGet` 进行路由。这是因为它是从视图中的 HTML 表单调用的（将在下一章介绍）。`ProductList` 和 `Search` 操作方法都使用 `Http` 属性向定义的控制器路由添加内容。操作方法也可以使用 `Route` 属性将路由信息附加到控制器路由。例如，`Search` 操作方法可以这样路由：

```csharp
[Route("{searchString}")]
[HttpPost]
```

要在操作级别重置路由或完全更改路由，必须使用带有前导斜杠的 `Route` 属性，如下所示：

```csharp
[Route("/[controller]/[action]/{searchString}")]
```

## `Index` 操作方法

`Index` 操作方法是 Web 应用程序的默认入口点，并重定向到 `Featured` 操作。`Index` 操作方法如清单 7-28 所示，并在后续文本中进行解释。

```csharp
[Route("/")]
[Route("/Products")]
[Route("/Products/Index")]
[HttpGet]
public ActionResult Index()
{
    return RedirectToAction(nameof(Featured));
}
```
**清单 7-28**
`Index` 操作方法

这三个 `Route` 属性在功能上等同于您刚刚从 `Startup` 类的 `Configure` 方法中删除的路由表中配置的默认路由。第一个属性在未指定任何内容时触发（例如 `www.mysite.com`），第二个在仅指定 `Products` 控制器时触发（例如 `www.mysite.com/Products`），第三个用于完全限定的路由（例如 `www.mysite.com/Products/Index`）。`RedirectToAction` 方法将请求发送到 `Featured` 操作方法。

### 注意

`RedirectToAction` 接受一个字符串作为操作方法（或控制器，如果与包含重定向的控制器不同）的名称。为防止拼写错误，使用了 `nameof` 方法，该方法将方法名称转换为字符串。

## `Details` 操作方法

`Details` 操作方法（清单 7-29）使用 `RedirectToAction` 方法重定向到 `CartController` 的 `AddToCart` 操作。`RedirectToAction` 方法有多个重载，在此示例中，所有重载均被使用。第一个参数是操作方法名称，第二个参数是控制器名称，两者均通过 `nameof` 方法以字符串形式传入。ASP.NET Core 在创建路由时会自动去除控制器名称中的 `Controller` 后缀，但使用 `nameof` 方法时，必须通过 `Replace` 函数手动完成此操作。最后一个参数是一个包含路由值的匿名对象。第一个值（`productId`）用于创建路由。其他值可作为查询字符串参数传入操作方法。`cameFromProduct` 属性就是这样一个例子，`AddToCart` 操作方法用它来指示请求来源是 `ProductController Details` 操作方法。

```csharp
[HttpGet("{id}")]
public ActionResult Details(int id)
{
    return RedirectToAction(nameof(CartController.AddToCart),
        nameof(CartController).Replace("Controller", ""),
        new { productId = id, cameFromProducts = true });
}
```
**清单 7-29**
`Details` 操作方法

### 注意

提醒一下，这段代码在添加 `CartController` 之前无法编译，这进一步说明了使用 `nameof` 函数的好处。如果将操作方法名称更改为其他名称（例如 `Add`），你将收到编译时错误，而不是运行时故障。

## `Orders` 控制器

`OrdersController` 用于显示客户的订单列表或特定 `Order` 的详细信息。在 `Controllers` 目录中创建一个名为 `OrdersController.cs` 的新文件。更新 `using` 语句以匹配以下内容：

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Configuration;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
using SpyStore.Mvc.Controllers.Base;
using SpyStore.Mvc.Support;
```

继承自 `BaseController`，并按如下方式添加控制器/操作的路由：

```csharp
[Route("[controller]/[action]")]
public class OrdersController : BaseController
```

### 构造函数

`OrdersController` 也需要一个 `SpyStoreServiceWrapper` 实例来调用 `SpyStore.Service`，以及一个 `IConfiguration` 实例传递给基类用于伪造身份验证。创建一个私有变量来保存 `SpyStoreServiceWrapper`，并按如下方式添加构造函数：

# 代码示例：控制器与操作

## Index 操作

`Index` 操作列出特定客户的所有订单。它也是此控制器的默认入口点。为 `Index` 操作方法添加以下属性和代码，如清单 7-30 所示。

```csharp
[Route("/Orders")]
[Route("/Orders/Index")]
[HttpGet]
public async Task Index()
{
ViewBag.Title = "Order History";
ViewBag.Header = "Order History";
IList orders = await _serviceWrapper
.GetOrdersAsync(ViewBag.CustomerId);
return View(orders);
}
```

**清单 7-30**  
Index 操作方法

## Details 操作

`Details` 操作方法返回单个订单的所有详细信息。使用 `HttpGet` 属性将 `orderId` 添加到路由中。添加清单 7-31 中所示的代码以完成 `OrdersController`。

```csharp
[HttpGet("{orderId}")]
public async Task Details(int orderId)
{
ViewBag.Title = "Order Details";
ViewBag.Header = "Order Details";
OrderWithDetailsAndProductInfo orderDetails =
await _serviceWrapper.GetOrderDetailsAsync(orderId);
if (orderDetails == null) return NotFound();
return View(orderDetails);
}
```

**清单 7-31**  
Details 操作方法

# Cart 控制器

在 `Controllers` 目录中创建一个名为 `CartController.cs` 的新文件。更新 `using` 语句以匹配以下内容：

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using AutoMapper;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Configuration;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
using SpyStore.Mvc.Controllers.Base;
using SpyStore.Mvc.Models.ViewModels;
using SpyStore.Mvc.Support;
```

继承自 `BaseController`，并按如下方式添加控制器/操作的路由：

```csharp
[Route("[controller]/[action]")]
public class CartController : BaseController
```

## 构造函数

`CartController` 需要与前两个构造函数相同的参数。添加私有变量，并按如下方式添加构造函数：

```csharp
private readonly SpyStoreServiceWrapper _serviceWrapper;
public CartController(
SpyStoreServiceWrapper serviceWrapper,
IConfiguration configuration)
: base(configuration)
{
_serviceWrapper = serviceWrapper;
}
```

## 创建 AutoMapper 配置

AutoMapper（由 Jimmy Bogard 创建并维护）使用反射快速轻松地将一个对象转换为另一个对象。在类型可以转换之前，必须配置类型映射。在此示例中，配置将通过代码创建。首先创建一个类级变量来保存配置。此控制器中需要三种转换：

*   `AddToCartViewModel` → `ShoppingCartRecord`

*   `CartRecordWithProductInfo` → `CartRecordViewModel`

*   `ProductViewModel` → `AddToCartViewModel`

最简单的映射配置只需在 `CreateMap` 方法中传入两个类型。更高级的配置允许在转换过程中忽略特定属性或将其值设置为特定值。包含配置代码的更新后构造函数如清单 7-32 所示。第一个映射只是一个简单的转换。第二个将目标对象上的两个属性归零，第三个通过将子属性映射到目标类型的主属性来展平复杂对象。

```csharp
readonly MapperConfiguration _config = null;
public CartController(
SpyStoreServiceWrapper serviceWrapper,
IConfiguration configuration) : base(configuration)
{
_serviceWrapper = serviceWrapper;
_config = new MapperConfiguration(
cfg =>
{
cfg.CreateMap();
cfg.CreateMap()
.AfterMap((s, t) =>
{
t.Id = 0;
t.TimeStamp = null;
});
cfg.CreateMap()
.ForMember(x => x.Description,
x => x.MapFrom(src => src.Details.Description))
.ForMember(x => x.ModelName,
x => x.MapFrom(src => src.Details.ModelName))
.ForMember(x => x.ModelNumber,
x => x.MapFrom(src => src.Details.ModelNumber))
.ForMember(x => x.ProductImage,
x => x.MapFrom(src => src.Details.ProductImage))
.ForMember(x => x.ProductImageLarge,
x => x.MapFrom(src => src.Details.ProductImageLarge))
.ForMember(x => x.ProductImageThumb,
x => x.MapFrom(src => src.Details.ProductImageThumb));
});
}
```

**清单 7-32**  
完成的控制器和 `_config` 属性

## Index 操作

`Index` 操作方法是 Cart 控制器的默认入口点。它从 Web 服务检索购物车记录，然后使用 AutoMapper 将原始记录转换为视图模型，以便在 Index 页面上显示。该方法如清单 7-33 所示。

```csharp
[Route("/Cart")]
[Route("/Cart/Index")]
[HttpGet]
public async Task Index()
{
ViewBag.Title = "Cart";
ViewBag.Header = "Cart";
CartWithCustomerInfo cartWithCustomerInfo =
await _serviceWrapper.GetCartAsync(ViewBag.CustomerId);
var mapper = _config.CreateMapper();
var viewModel = new CartViewModel
{
Customer = cartWithCustomerInfo.Customer,
CartRecords = mapper.Map>(cartWithCustomerInfo.CartRecords)
};
return View(viewModel);
}
```

**清单 7-33**  
Index 操作方法

## AddToCart 操作

添加、删除和更新操作通过两个操作方法执行。第一个方法响应 HTTP `Get` 请求，并设置用于从用户收集数据的视图。第二个方法响应 HTTP `Post` 请求，并调用服务来执行数据更改。如果调用成功，用户将被重定向到另一个 HTTP `Get` 操作。这种模式被称为 Post-Redirect-Get (PRG) 模式，可以防止用户在再次点击提交按钮时出现重复提交的问题。如果对服务的调用失败，则会将错误添加到 `ModelState` 中，以便在视图中显示。然后，使用来自 HTTP `Post` 的数据渲染视图并显示错误消息，以便用户可以重试。

## HTTP Get 操作

用户有两种方式调用此操作方法。第一种是当用户进入产品详情页面时。这会调用 `ProductController` 的 `Details` 操作方法，你在其中编写了 `RedirectToAction` 方法，将用户重新路由到 `AddToCart` HTTP `Get` 操作方法。第二种是当用户在产品列表视图中点击“添加到购物车”按钮时。视图的渲染方式略有不同，因此使用一个参数来告知操作方法的来源。两种场景都需要产品 ID，它是路由的一部分。`cameFromProducts` 参数作为查询字符串参数传入，如果该参数不存在，则其值默认为 `False`。

该方法设置 `ViewBag`，然后从服务中获取一个 `ProductViewModel` 实例。如果未找到 `Product`，该方法将返回 `NotFoundResult` (`404`)。如果找到，则将该实例映射到 `AddToCartViewModel`，将初始 `Quantity` 设置为 `1`，并使用 `ViewActionResult` 渲染 `AddToCart.cshtml` 视图。该方法如清单 7-34 所示。

```
[HttpGet("{productId}")]
public async Task AddToCart(
    int productId, bool cameFromProducts = false)
{
    ViewBag.CameFromProducts = cameFromProducts;
    ViewBag.Title = "Add to Cart";
    ViewBag.Header = "Add to Cart";
    ViewBag.ShowCategory = true;
    ProductViewModel prod =
        await _serviceWrapper.GetOneProductAsync(productId);
    if (prod == null) return NotFound();
    var mapper = _config.CreateMapper();
    AddToCartViewModel cartRecord = mapper.Map(prod);
    cartRecord.Quantity = 1;
    return View(cartRecord);
}
清单 7-34
HttpGet AddToCart 操作方法
```

## HTTP Post 操作

为了从用户获取数据，“添加到购物车”表单通过 `HttpPost` 提交。除了 `HttpPost` 属性外，每个数据收集的 `post` 操作方法都应使用 `ValidateAntiForgeryToken` 属性进行修饰。这可以验证正确的客户端创建了 `post` 请求（假设提交的表单中包含 `AntiForgeryToken`），并有助于减少来自恶意代码的攻击。除了 `productId` 参数外，该操作方法还接受一个 `AddToCartViewModel` 参数，该参数通过隐式模型绑定从表单提交的主体中填充。

如果 `ModelState` 无效，该方法会将数据返回给视图，以便用户可以重试。然后，该方法使用 Web 服务将记录添加到用户的购物车。如果成功，该方法会重定向到 `Index` 方法。如果失败，它会返回 `AddToCart` 视图，以便用户可以重试。该方法如清单 7-35 所示。

```
[HttpPost("{productId}"), ValidateAntiForgeryToken]
public async Task AddToCart(
    int productId, AddToCartViewModel item)
{
    if (!ModelState.IsValid) return View(item);
    try
    {
        await _serviceWrapper.AddToCartAsync(
            ViewBag.CustomerId, productId, item.Quantity);
    }
    catch (Exception)
    {
        ModelState.AddModelError(string.Empty,
            "There was an error adding the item to the cart.");
        return View(item);
    }
    return RedirectToAction(nameof(CartController.Index));
}
清单 7-35
HttpPost AddToCart 操作方法
```

### HTTP Post 更新操作

`Update` 过程是通过购物车页面的 JavaScript AJAX 调用启动的，因此只有 `HTTP Post` 实现。`ShoppingCartRecord` 的 `Id` 通过 `HttpPost` 属性添加到路由中，并且同样使用了 `ValidateAntiForgeryToken` 属性。除了 `id` 参数外，该方法还接受一个 `CartRecordViewModel` 参数，该参数将使用隐式模型绑定进行填充。

该方法首先从视图模型创建一个 `ShoppingCartRecord`。本可以使用 AutoMapper 来完成此操作，但由于只有五个字段，手动操作也很容易。该记录被发送到 Web 服务进行更新，如果更新成功，则从服务返回更新后的项目。然后将该项目映射回 `CartRecordViewModel`，并返回一个分部视图作为 `ViewResult`。如果没有返回任何内容，则表示该项目已从购物车中移除，并向 AJAX 调用发送一个 `EmptyResult`。该方法如清单 7-36 所示。

```
[HttpPost("{id}"), ValidateAntiForgeryToken]
public async Task Update(int id, CartRecordViewModel record)
{
    var cartRecord = new ShoppingCartRecord
    {
        Id = record.Id,
        Quantity = record.Quantity,
        ProductId = record.ProductId,
        TimeStamp = record.TimeStamp,
        CustomerId = record.CustomerId
    };
    var item = await _serviceWrapper
        .UpdateShoppingCartRecordAsync(id, cartRecord);
    if (item == null)
    {
        return new EmptyResult();
    }
    var mapper = _config.CreateMapper();
    CartRecordViewModel vm = mapper.Map(item);
    return PartialView(vm);
}
清单 7-36
HttpPost Update 操作方法
```

### HTTP Post 删除操作

与 `Update` 操作类似，`Delete` 操作只需要一个 HTTP `Post` 实现。与 `Update` 操作不同，此操作不是通过 AJAX 调用的，因此在方法结束时，用户会被重定向到 `Index` 操作。其余代码与 `Update` 方法惊人地相似。该方法如清单 7-37 所示。

```
[HttpPost("{id}"), ValidateAntiForgeryToken]
public async Task Delete(int id, ShoppingCartRecord item)
{
    await _serviceWrapper.RemoveCartItemAsync(id, item);
    return RedirectToAction(nameof(Index));
}
清单 7-37
HttpPost Delete 操作方法
```

### HTTP Post 购买操作

此方法执行购物车的购买流程。购买购物车中的商品后，用户将被重定向到订单详情页面。该方法如清单 7-38 所示。

```
[HttpPost, ValidateAntiForgeryToken]
public async Task Buy(Customer customer)
{
var orderId = await _serviceWrapper
.PurchaseAsync(ViewBag.CustomerId, customer);
return RedirectToAction(
nameof(OrdersController.Details),
nameof(OrdersController).Replace("Controller", ""),
new {orderId});
}
清单 7-38
HttpPost Buy 操作方法
```

## 总结

本章介绍了为 `SpyStore` ASP.NET Core Web 应用程序创建服务器端代码的过程。在添加必要的 `NuGet` 包之后，创建了自定义验证属性。使用这些属性，创建了特定于应用程序的视图模型。

接下来，将必要的配置添加到 `appsettings` 文件中，并创建了由 JSON 数据填充的自定义类。完成此操作后，将配置类添加到依赖注入容器中。

Web 应用程序通过 `SpyStore.Service` 应用程序获取和更新数据，并创建了一个 `HttpClientFactory` 来封装对服务的所有调用。

最后一节构建（或更新）了应用程序中的所有控制器。在下一章中，你将探索视图、标记帮助程序和视图组件，并完成 `SpyStore.Mvc` 应用程序。