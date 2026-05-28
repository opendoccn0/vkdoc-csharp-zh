# C# 与 .NET 异步方法

C# 和 .NET 对异步方法提供了出色的支持，但代码往往显得冗长，不习惯并行编程的开发者常因不寻常的语法而陷入困境。例如，清单 4-38 展示了一个名为 `GetPageLength` 的异步方法，我在一个名为 `MyAsyncMethods` 的类中定义了它，并将其添加到 `Models` 文件夹下的 `MyAsyncMethods.cs` 类文件中。

```csharp
using System.Net.Http;
using System.Threading.Tasks;
namespace LanguageFeatures.Models {
public class MyAsyncMethods {
public static Task GetPageLength() {
HttpClient client = new HttpClient();
var httpTask = client.GetAsync("http://apress.com");
// 在 HTTP 请求执行期间，我们可以在这里做其他事情
return httpTask.ContinueWith((Task antecedent) => {
return antecedent.Result.Content.Headers.ContentLength;
});
}
}
}
```
清单 4-38. `Models` 文件夹中 `MyAsyncMethods.cs` 文件的内容

此方法使用 `System.Net.Http.HttpClient` 对象请求 Apress 主页的内容，并返回其长度。.NET 将异步完成的工作表示为 `Task`。`Task` 对象根据后台工作产生的结果进行强类型化。因此，当我调用 `HttpClient.GetAsync` 方法时，返回的是一个 `Task<HttpResponseMessage>`。这告诉我，请求将在后台执行，并且请求的结果将是一个 `HttpResponseMessage` 对象。

> **提示**
>
> 当我使用“后台”等词语时，我跳过了许多细节，以便突出对 MVC 领域至关重要的关键点。.NET 对异步方法和并行编程的支持总体上非常出色，如果您想创建能够充分利用多核和多处理器硬件的高性能应用程序，我鼓励您进一步了解它。在本书介绍不同功能的过程中，您将看到 MVC 如何使创建异步 Web 应用程序变得简单。

大多数程序员感到困惑的部分是延续（continuation），这是一种机制，用于指定后台任务完成时你想要发生的事情。在示例中，我使用了 `ContinueWith` 方法来处理从 `HttpClient.GetAsync` 方法获得的 `HttpResponseMessage` 对象，我通过一个 lambda 表达式来实现，该表达式返回一个属性的值，该属性包含我从 Apress Web 服务器获取的内容的长度。以下是延续代码：

```csharp
...
return httpTask.ContinueWith((Task antecedent) => {
return antecedent.Result.Content.Headers.ContentLength;
});
...
```

请注意，我使用了两次 `return` 关键字。这正是引起混淆的部分。第一次使用 `return` 关键字指定我返回一个 `Task<HttpResponseMessage>` 对象，当任务完成时，它将 `return` `ContentLength` 标头的长度。`ContentLength` 标头返回一个 `long?` 结果（一个可为 null 的 long 值），这意味着我的 `GetPageLength` 方法的结果是 `Task<long?>`，如下所示：

```csharp
...
public static Task GetPageLength() {
...
```

如果这让你感到困惑，请不要担心——感到困惑的不止你一人。正是出于这个原因，微软向 C# 添加了关键字来简化异步方法。

## 应用 `async` 和 `await` 关键字

微软为 C# 引入了两个关键字，专门用于简化使用像 `HttpClient.GetAsync` 这样的异步方法。这两个关键字是 `async` 和 `await`，你可以在清单 4-39 中看到我如何使用它们来简化示例方法。

```csharp
using System.Net.Http;
using System.Threading.Tasks;
namespace LanguageFeatures.Models {
public class MyAsyncMethods {
public async static Task GetPageLength() {
HttpClient client = new HttpClient();
var httpMessage = await client.GetAsync("http://apress.com");
return httpMessage.Content.Headers.ContentLength;
}
}
}
```
清单 4-39. 在 `MyAsyncMethods.cs` 文件中使用 `async` 和 `await` 关键字

我在调用异步方法时使用了 `await` 关键字。这告诉 C# 编译器，我想等待 `GetAsync` 方法返回的 `Task` 的结果，然后继续执行同一方法中的其他语句。

应用 `await` 关键字意味着我可以将 `GetAsync` 方法的结果视为常规方法的结果，并直接将返回的 `HttpResponseMessage` 对象赋值给一个变量。更棒的是，我可以以正常方式使用 `return` 关键字来从其他方法产生结果——在本例中，就是 `ContentLength` 属性的值。这是一种更自然的技术，意味着我不必担心 `ContinueWith` 方法和多次使用 `return` 关键字。

当你使用 `await` 关键字时，还必须在方法签名中添加 `async` 关键字，就像我在示例中所做的那样。方法结果类型不会改变——我的示例 `GetPageLength` 方法仍然返回 `Task<long?>`。这是因为 `await` 和 `async` 是通过一些巧妙的编译器技巧实现的，这意味着它们允许更自然的语法，但不会改变它们所应用的方法内部发生的事情。调用我的 `GetPageLength` 方法的人仍然需要处理 `Task<long?>` 结果，因为仍然有一个后台操作会产生一个 `nullable` 的 long——当然，该程序员也可以选择使用 `await` 和 `async` 关键字。

这种模式延续到 MVC 控制器中，使得编写异步操作方法变得容易，如清单 4-40 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;
using System;
using System.Linq;
using System.Threading.Tasks;
namespace LanguageFeatures.Controllers {
public class HomeController : Controller {
public async Task Index() {
long? length = await MyAsyncMethods.GetPageLength();
return View(new string[] { $"长度: {length}" });
}
}
}
```
清单 4-40. 在 `HomeController.cs` 文件中定义异步操作方法

我将 `Index` 操作方法的结果更改为 `Task<ViewResult>`，这告诉 MVC，该操作方法将返回一个 `Task`，当它完成时，将产生一个 `ViewResult` 对象，该对象将提供应渲染的视图及其所需数据的详细信息。我在方法定义中添加了 `async` 关键字，这允许我在调用 `MyAsyncMethods.GetPathLength` 方法时使用 `await` 关键字。MVC 和 .NET 负责处理延续，结果是易于编写、易于阅读且易于维护的异步代码。如果你运行该应用程序，你将看到类似于以下的输出（但由于 Apress 网站内容经常变化，长度会有所不同）：

```
长度: 62164
```

## 获取名称

在 Web 应用程序开发中，有许多任务需要引用参数、变量、方法或类的名称。常见的例子包括在抛出异常或在处理用户输入时创建验证错误。传统方法是使用硬编码名称的字符串值，如清单 4-41 所示。

```markdown
## 清单 4-41. 在 `HomeController.cs` 文件中硬编码名称

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;
using System;
using System.Linq;
namespace LanguageFeatures.Controllers {
public class HomeController : Controller {
public ViewResult Index() {
var products = new [] {
new { Name = "Kayak", Price = 275M },
new { Name = "Lifejacket", Price = 48.95M },
new { Name = "Soccer ball", Price: 19.50M },
new { Name = "Corner flag", Price: 34.95M }
};
return View(products.Select(p => $"Name: {p.Name}, Price: {p.Price}"));
}
}
}
```

对 LINQ `Select` 方法的调用会生成一个字符串序列，其中每个字符串都包含对 `Name` 和 `Price` 属性的硬编码引用。运行应用程序会在浏览器窗口中产生以下输出：

```
Name: Kayak, Price: 275
Name: Lifejacket, Price: 48.95
Name: Soccer ball, Price: 19.50
Name: Corner flag, Price: 34.95
```

这种方法的问题在于容易出错，要么是因为名称拼写错误，要么是代码重构后字符串中的名称没有正确更新。结果可能会产生误导，这对于显示给用户的消息来说尤其成问题。C# 6 引入了 `nameof` 表达式，编译器负责生成名称字符串，如清单 4-42 所示。

## 清单 4-42. 在 `HomeController.cs` 文件中使用 `nameof` 表达式

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;
using System;
using System.Linq;
namespace LanguageFeatures.Controllers {
public class HomeController : Controller {
public ViewResult Index() {
var products = new [] {
new { Name = "Kayak", Price = 275M },
new { Name = "Lifejacket", Price = 48.95M },
new { Name = "Soccer ball", Price = 19.50M },
new { Name = "Corner flag", Price = 34.95M }
};
return View(products.Select(p =>
$"{nameof(p.Name)}: {p.Name}, {nameof(p.Price)}: {p.Price}"));
}
}
}
```

编译器处理诸如 `p.Name` 之类的引用，使得只有最后一部分包含在字符串中，从而产生与之前示例相同的输出。Visual Studio 为 `nameof` 表达式提供了 IntelliSense 支持，因此系统会提示您选择引用，并且在重构代码时，表达式会正确更新。由于编译器负责处理 `nameof`，使用无效引用会导致编译器错误，从而防止不正确或过时的引用被忽略。
```