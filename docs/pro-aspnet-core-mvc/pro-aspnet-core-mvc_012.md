# 排版后的文档

在正常开发过程中，快速的迭代周期能让你立即看到更改的效果，无论是添加新操作还是更改视图模型数据的选择方式。对于此类开发，Visual Studio 支持在收到来自浏览器的 HTTP 请求时立即检测更改，并自动重新编译类。要了解其工作原理，请从 Visual Studio 的 **“调试”** 菜单中选择 **“开始执行(不调试)”** 。当浏览器显示应用程序数据后，对 `Home` 控制器进行清单 6-10 所示的更改。

```
using Microsoft.AspNetCore.Mvc;
using WorkingWithVisualStudio.Models;
using System.Linq;
namespace WorkingWithVisualStudio.Controllers {
public class HomeController : Controller {
public IActionResult Index()
=> View(SimpleRepository.SharedRepository.Products
.Where(p => p.Price < 50));
}
}
清单 6-10.
在 HomeController.cs 文件中筛选模型数据
```

这些更改使用 LINQ 来筛选 `Product` 对象，以便仅将 `Price` 属性小于 50 的对象传递给视图。保存对控制器类文件的更改，然后重新加载浏览器窗口，无需在 Visual Studio 中停止或重新启动应用程序。来自浏览器的 HTTP 请求将触发编译过程，应用程序将使用修改后的控制器类重新启动，产生如图 6-9 所示的结果，该结果从表中省略了 `Kayak` 产品。

![A338050_6_En_6_Fig9_HTML.jpg](img/A338050_6_En_6_Fig9_HTML.jpg)

图 6-9. 自动编译类

当一切按计划进行时，自动编译功能非常有用。其缺点是编译器和运行时错误会显示在浏览器中，而不是 Visual Studio 中，这可能会使问题出现时难以查明原因。例如，清单 6-11 展示了在存储库的模型对象集合中添加了一个 `null` 引用。

```
using System.Collections.Generic;
namespace WorkingWithVisualStudio.Models {
public class SimpleRepository {
private static SimpleRepository sharedRepository = new SimpleRepository();
private Dictionary products
= new Dictionary();
public static SimpleRepository SharedRepository => sharedRepository;
public SimpleRepository() {
var initialItems = new[] {
new Product { Name = "Kayak", Price = 275 M },
new Product { Name = "Lifejacket", Price = 48.95 M },
new Product { Name = "Soccer ball", Price = 19.50 M },
new Product { Name = "Corner flag", Price = 34.95 M }
};
foreach (var p in initialItems) {
AddProduct(p);
}
products.Add("Error", null);
}
public IEnumerable Products => products.Values;
public void AddProduct(Product p) => products.Add(p.Name, p);
}
}
清单 6-11.
在 SimpleRepository.cs 文件中添加 null 引用
```

Visual Studio 的 IntelliSense 功能会高亮显示语法问题，但像 `null` 引用这样的问题直到应用程序运行时才会显现。重新加载浏览器页面将导致 `SimpleRepository` 类被编译，并且应用程序将重新启动。当 MVC 创建一个控制器类实例来处理来自浏览器的 HTTP 请求时，`HomeController` 构造函数将实例化 `SimpleRepository` 类，该类随后会尝试处理清单中添加的 `null` 引用。

这个 null 值会导致问题，但问题并不明显，因为浏览器没有显示有用的消息（而且，如果你使用的是 Chrome，它根本不会显示任何消息，而是显示一个空白标签页）。

## 启用开发人员异常页面

在开发过程中，当出现问题时，在浏览器窗口中显示更有用的信息会很有帮助。这可以通过启用开发人员异常页面来实现，这需要在 `Startup` 类中进行配置更改，如清单 6-12 所示。

我将在第 14 章详细解释 `Startup` 类的作用，但目前只需知道调用 `UseDeveloperExceptionPage` 扩展方法可以设置描述性错误页面就足够了。

```
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
namespace WorkingWithVisualStudio {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env,
ILoggerFactory loggerFactory) {
app.UseDeveloperExceptionPage();
app.UseMvcWithDefaultRoute();
}
}
}
清单 6-12.
在 Startup.cs 文件中启用开发人员异常页面
```

如果你重新加载浏览器窗口，自动编译过程将重新生成应用程序，并在浏览器中显示更有用的错误消息，如图 6-10 所示。

![A338050_6_En_6_Fig10_HTML.jpg](img/A338050_6_En_6_Fig10_HTML.jpg)

图 6-10. 开发人员异常页面

浏览器显示的错误消息足以找出简单问题，尤其是因为迭代式开发风格意味着最近的更改很可能是原因所在。但对于更复杂的问题——以及那些不会立即显现的问题——则需要使用 Visual Studio 调试器。

## 使用调试器

Visual Studio 还支持使用调试器运行 MVC 应用程序，这允许暂停执行以检查应用程序的状态以及请求在代码中遵循的路径。这需要一种不同的开发风格，因为对 C# 类的修改只有在应用程序重新启动后才会生效（尽管对 Razor 视图的更改仍然会自动生效）。

这种开发风格不如使用自动编译功能那样动态，但 Visual Studio 调试器非常出色，并且能够比浏览器窗口中显示的消息更深入地洞察应用程序的工作方式。

要使用调试器运行应用程序，请从 Visual Studio 的 **“调试”** 菜单中选择 **“开始调试”** 。Visual Studio 将在启动应用程序之前编译项目中的 C# 类，但你也可以使用 **“生成”** 菜单中的项手动编译代码。

示例应用程序仍然包含 `null` 引用，这意味着 `SimpleRepository` 类抛出的未处理 `NullReferenceException` 将中断应用程序并将执行控制权传递给开发人员，如图 6-11 所示。

![A338050_6_En_6_Fig11_HTML.jpg](img/A338050_6_En_6_Fig11_HTML.jpg)

图 6-11. 处理未处理的异常

**提示**

如果调试器没有拦截到异常，请从 Visual Studio 的 **“调试”** 菜单中选择 **“窗口 > 异常设置”** ，并确保 **“公共语言运行时异常”** 列表中的所有异常类型都已勾选。

### 设置断点

调试器不会指出问题的根本原因，只会指出问题显现的位置。Visual Studio 高亮显示的语句表明，问题发生在使用 LINQ 筛选对象时，但需要做一些工作才能深入细节并找到根本原因。

断点是一条指令，告诉调试器暂停应用程序的执行并将控制权交给程序员。你可以检查应用程序的状态，查看正在发生的事情，并且可以选择恢复执行。


要创建断点，请右键单击代码语句，然后从弹出菜单中选择`Breakpoint` ➤ `Insert Breakpoint`。作为演示，对`SimpleRepository`类中的`AddProduct`方法应用一个断点，如图 6-12 所示。

![A338050_6_En_6_Fig12_HTML.jpg](img/A338050_6_En_6_Fig12_HTML.jpg)

*图 6-12. 创建断点*

选择`Debug` ➤ `Start Debugging`以使用调试器启动应用程序，如果应用程序已在运行，则选择`Debug` ➤ `Restart`。在来自浏览器的初始 HTTP 请求期间，`SimpleRepository`类将被实例化，代码执行将到达断点，此时应用程序的执行将停止。

此时，您可以使用 Visual Studio 调试菜单项或窗口顶部的控件来控制应用程序的执行，或者通过`Debug` ➤ `Windows`菜单使用不同的调试器视图来检查应用程序状态。

## 在代码编辑器中查看数据值

断点最常见的用途是追踪代码中的错误。在修复错误之前，您必须弄清楚发生了什么，而 Visual Studio 提供的最有用的功能之一就是能够在代码编辑器中直接查看和监视变量的值。

如果将鼠标悬停在调试器高亮显示的`AddProduct`方法的`p`参数上，将出现一个弹出窗口，显示`p`的当前值，如图 6-13 所示。弹出窗口可能难以辨认，因此我在图中显示了一个放大版本。

![A338050_6_En_6_Fig13_HTML.jpg](img/A338050_6_En_6_Fig13_HTML.jpg)

*图 6-13. 检查数据值*

这可能看起来并不令人印象深刻，因为数据对象是在与断点相同的构造函数中定义的，但此功能适用于任何变量。您可以探索值以查看其属性和字段值。每个值的右侧都有一个小的图钉按钮，您可以在代码继续执行时使用它来监视某个值。

将鼠标悬停在`p`变量上，并固定`Product`引用。展开固定的引用，以便您也可以固定`Name`和`Price`属性，从而产生如图 6-14 所示的效果。

![A338050_6_En_6_Fig14_HTML.jpg](img/A338050_6_En_6_Fig14_HTML.jpg)

*图 6-14. 在代码编辑器中固定值*

从 Visual Studio 调试菜单中选择`Continue`以继续执行应用程序。由于应用程序正在执行`foreach`循环，当再次遇到断点时，执行将再次暂停。固定的值显示了分配给`p`变量的对象及其属性如何变化，如图 6-15 所示。

![A338050_6_En_6_Fig15_HTML.jpg](img/A338050_6_En_6_Fig15_HTML.jpg)

*图 6-15. 使用固定值监视状态变化*

## 使用局部变量窗口

一个相关的功能是局部变量窗口，通过选择`Debug` ➤ `Windows` ➤ `Locals`菜单项打开。局部变量窗口以类似于固定的方式显示数据值，但它显示相对于断点的所有局部对象，如图 6-16 所示。

![A338050_6_En_6_Fig16_HTML.jpg](img/A338050_6_En_6_Fig16_HTML.jpg)

*图 6-16. 局部变量窗口*

每次选择`Continue`时，应用程序的执行将恢复，并且`foreach`循环将处理另一个对象。如果继续，您将看到`null`引用出现在`Locals`窗口和代码编辑器中显示的固定值中。通过使用调试器控制应用程序的执行，您可以跟踪代码中的流程并了解正在发生的事情。

我可以通过清理`Product`对象的集合来修复`null`引用问题，但另一种方法是使控制器更加健壮，如清单 6-13 所示，其中我应用了`null`条件运算符来检查`null`值（如第 4 章所述）。

```
using Microsoft.AspNetCore.Mvc;
using WorkingWithVisualStudio.Models;
using System.Linq;
namespace WorkingWithVisualStudio.Controllers {
public class HomeController : Controller {
public IActionResult Index()
=> View(SimpleRepository.SharedRepository.Products
.Where(p => p?.Price < 50));
}
}
```
*清单 6-13. 修复 HomeController.cs 文件中的 null 引用问题*

通过右键单击已应用断点的代码语句，然后从弹出菜单中选择`Breakpoint` ➤ `Delete Breakpoint`来禁用断点。重新启动应用程序，您将看到如图 6-17 所示的简单数据表。

![A338050_6_En_6_Fig17_HTML.jpg](img/A338050_6_En_6_Fig17_HTML.jpg)

*图 6-17. 修复错误*

与需要真正错误排查的问题相比，这是一个简单的问题，但 Visual Studio 调试器非常出色，通过使用可用的多种应用程序视图并控制执行，您可以真正深入细节，找出问题所在。

### 使用浏览器链接

浏览器链接功能可以通过将一个或多个浏览器置于 Visual Studio 的控制之下，从而简化开发过程。如果您需要查看更改在一系列浏览器上的效果，此功能尤其有用。浏览器链接功能可以在使用或不使用调试器的情况下工作，但我发现它在使用自动类编译功能时最有用，因为它意味着我可以修改项目中的任何文件，并看到更改的效果，而无需切换到浏览器并手动重新加载页面。

### 设置浏览器链接

启用浏览器链接意味着向项目添加一个程序集并更改其配置。在清单 6-14 中，您可以看到我如何将`Microsoft.VisualStudio.Web.BrowserLink.Loader`程序集添加到`project.json`文件的`dependencies`部分。

```
...
"dependencies": {
"Microsoft.NETCore.App": {
"version": "1.0.0",
"type": "platform"
},
"Microsoft.AspNetCore.Diagnostics": "1.0.0",
"Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
"Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
"Microsoft.Extensions.Logging.Console": "1.0.0",
"Microsoft.AspNetCore.Mvc": "1.0.0",
"Microsoft.VisualStudio.Web.BrowserLink.Loader": "14.0.0"
},
...
```
*清单 6-14. 在 project.json 文件中添加浏览器链接程序集*

清单 6-15 显示了对`Startup`类的相应更改。

```
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
namespace WorkingWithVisualStudio {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env,
ILoggerFactory loggerFactory) {
app.UseDeveloperExceptionPage();
app.UseBrowserLink();
app.UseMvcWithDefaultRoute();
}
}
}
```
*清单 6-15. 在 Startup.cs 文件中启用浏览器链接*

### 使用浏览器链接

要了解浏览器链接的工作原理，请从 Visual Studio 调试菜单中选择`Start Without Debugging`。Visual Studio 将启动应用程序并打开一个新的浏览器选项卡以显示结果。检查发送到浏览器的 HTML，您会发现它包含一个额外的部分，如下所示：

```

Working with Visual Studio

Products

NamePrice

Lifejacket$48.95
Soccer ball$19.50
Corner flag$34.95

{"requestId":"9e00c6f8058f4369818e7ba315c9bdde","requestMappingFromServer":false}

```



