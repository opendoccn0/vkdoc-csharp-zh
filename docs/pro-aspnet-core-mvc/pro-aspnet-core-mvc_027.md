# 绑定到数组和集合

模型绑定过程具有一些将请求数据绑定到数组和集合的便捷功能，我将在以下各节中演示这些功能。

## 绑定到数组

默认模型绑定器的一个优雅特性是它支持作为数组的操作方法参数。为了演示这一点，我在 `Home` 控制器中添加了一个名为 `Names` 的新方法，如清单 26-24 所示。

```
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;
namespace MvcModels.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) {
repository = repo;
}
// ...为简洁起见，省略了其他操作方法...
public ViewResult Names(string[] names) => View(names ?? new string[0]);
}
}
清单 26-24.
在 HomeController.cs 文件中添加操作方法
```

`Names` 操作方法有一个名为 `names` 的 `string` 数组参数。模型绑定器会查找任何名为 `names` 的数据项，并创建一个包含这些值的数组。为了给操作方法提供一个视图，我在 `Views/Home` 文件夹中创建了一个名为 `Names.cshtml` 的 Razor 文件，并添加了清单 26-25 中所示的标记。

```
@model string[]
@{
ViewBag.Title = "Names";
Layout = "_Layout";
}
@if (Model.Length == 0) {

@for (int i = 0; i 
Name @(i + 1):

}
Submit

} else {

@foreach (string name in Model) {
Name:@name
}

Back
}
清单 26-25.
Views/Home 文件夹中 Names.cshtml 文件的内容
```

此视图根据视图模型中项目的数量显示不同的内容。如果没有项目，则视图显示一个包含三个相同 `input` 元素的表单，如下所示：

```
...

Name 1:

Name 2:

Name 3:

Submit

...
```

当表单提交时，模型绑定过程会看到目标操作方法接受一个数组，并查找与操作方法参数同名的数据项。对于此示例，这意味着所有 `name` 属性为 `names` 的 `input` 元素的值将被收集在一起以创建一个数组，并用作调用操作方法的参数。要查看效果，请启动应用程序，导航到 `/Home/Names` URL，并填写表单。提交表单后，您将看到输入的所有值都被显示出来，如图 26-8 所示。

![A338050_6_En_26_Fig8_HTML.jpg](img/A338050_6_En_26_Fig8_HTML.jpg)

图 26-8. 数组的模型绑定

## 绑定到集合

模型绑定过程不仅能创建数组，还支持集合类。在清单 26-26 中，我将 `Names` 操作方法参数的类型更改为强类型列表。

```
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;
using System.Collections.Generic;
namespace MvcModels.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) {
repository = repo;
}
// ...为简洁起见，省略了其他操作方法...
public ViewResult Names(IList names) =>
View(names ?? new List());
}
}
清单 26-26.
在 HomeController.cs 文件中使用强类型集合
```

我使用了 `IList<T>` 接口。我不需要指定具体的实现类，尽管如果愿意也可以指定。在清单 26-27 中，我修改了 `Names.cshtml` 视图文件以使用新的模型类型。

```
@model IList
@{
ViewBag.Title = "Names";
Layout = "_Layout";
}
@if (Model.Count == 0) {

@for (int i = 0; i 
Name @(i + 1):

}
Submit

} else {

@foreach (string name in Model) {
Name:@name
}

Back
}
清单 26-27.
在 Names.cshtml 文件中使用集合作为模型类型
```

`Names` 操作的功能没有改变，但我现在可以使用集合类而不是数组了。

### 绑定到复杂类型的集合

您还可以将单个数据值绑定到复杂类型的数组，这允许从单个请求中收集多个对象（例如示例中的 `AddressSummary` 模型类）。在清单 26-28 中，我向 `Home` 控制器添加了一个名为 `Address` 的操作方法，其参数是 `AddressSummary` 对象的列表。

```
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;
using System.Collections.Generic;
namespace MvcModels.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) {
repository = repo;
}
// ...为简洁起见，省略了其他操作方法...
public ViewResult Address(IList addresses) =>
View(addresses ?? new List());
}
}
清单 26-28.
在 HomeController.cs 文件中定义操作方法
```

为了给新的操作方法提供一个视图，我在 `Views/Home` 文件夹中添加了一个名为 `Address.cshtml` 的文件，并添加了清单 26-29 中所示的标记。

```
@model IList
@{
ViewBag.Title = "Address";
Layout = "_Layout";
}
@if (Model.Count() == 0) {

@for (int i = 0; i 
Address @(i + 1)

City:

Country:

}
Submit

} else {

CityCountry
@foreach (var address in Model) {
@address.City@address.Country
}

Back
}
清单 26-29.
Views/Home 文件夹中 Address.cshtml 文件的内容
```

如果模型集合中没有项目，此视图会渲染一个 `form` 元素。该表单由成对的 `input` 元素组成，其 `name` 属性以数组索引为前缀，如下所示：

```
...

Address 1

City:

Country:

Address 2

City:

Country:

Address 3

City:

Country:

Submit

...
```

当表单提交时，模型绑定器会意识到它需要创建一个 `AddressSummary` 对象的集合，并使用 `name` 属性中的数组索引前缀来获取对象属性的值。以 `[0]` 为前缀的属性用于第一个 `AddressSummary` 对象，以 `[1]` 为前缀的属性用于第二个对象，依此类推。

`Address.cshtml` 视图为三个这样的索引对象定义了 `input` 元素，并在模型集合包含项目时显示它们。在演示之前，我需要从 `AddressSummary` 模型类中移除 `BindNever` 属性，如清单 26-30 所示；否则，模型绑定器将忽略 `Country` 属性。

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ModelBinding;
namespace MvcModels.Models {
public class AddressSummary {
public string City { get; set; }
//[BindNever]
public string Country { get; set; }
}
}
清单 26-30.
从 AddressSummary.cs 文件中移除 BindNever 属性
```

您可以通过启动应用程序并导航到 `/Home/Address` URL 来了解自定义对象集合的绑定过程是如何工作的。输入一些城市和国家，然后单击 Submit 按钮将表单提交到服务器。

模型绑定过程将查找并处理索引数据值，并使用它们创建 `AddressSummary` 对象的集合，这些对象被提供给操作方法，然后操作方法使用 `View` 便捷方法将它们传递回视图以便显示，如图 26-9 所示。

![A338050_6_En_26_Fig9_HTML.jpg](img/A338050_6_En_26_Fig9_HTML.jpg)

图 26-9. 绑定自定义对象的集合

## 指定模型绑定源

正如我在本章开头所解释的，默认的模型绑定过程会在三个位置查找数据：表单数据值、路由数据和请求查询字符串。



