# 排版后的内容

**注意**：任何筛选器、方法选择器或其他属性都必须应用于`Async`方法，它们将按预期工作。`Completed`方法上的任何属性都将被忽略。

## 启动异步任务

`Async`方法是您创建异步任务的地方，并且关键的是，告诉 MVC 框架您已启动了多少个操作。以下是我们的`DataAsync`方法的骨架：

```csharp
public void DataAsync() {
    AsyncManager.OutstandingOperations.Increment();
    Task.Factory.StartNew(() => {
        // ...perform async operation here
        AsyncManager.OutstandingOperations.Decrement();
    });
}
```

我们做的第一件事是告诉 MVC 框架我们已经启动了一个异步操作。我们通过`AsyncManager`类，调用`OutstandingOperations.Increment`方法来实现这一点。

接下来，我们实际创建并启动异步操作。在.NET Framework 中有多种执行异步活动的方式。我们选择使用任务并行库（TPL），它是在.NET 4 中引入的。这是一个非常好的库，用于在.NET 应用程序中创建和管理并发。我们不打算详细讨论 TPL，只需说明，在`StartNew`方法的括号字符（`{`和`}`）之间放置的任何语句都将使用不属于 ASP.NET 工作线程池的线程异步执行。

**提示**：如果您想了解更多关于 TPL 的信息，请参阅 Adam 关于该主题的书籍。书名为*Pro .NET 4 Parallel Programming in C#*（Apress，2010）。

您可以在一个`Async`操作方法中启动多个异步任务，如清单 14-25 所示。

*清单 14-25. 启动多个异步操作*

```csharp
public void DataAsync() {
    AsyncManager.OutstandingOperations.Increment(3);
    Task.Factory.StartNew(() => {
        // ...perform async operation here
        AsyncManager.OutstandingOperations.Decrement();
    });
    Task.Factory.StartNew(() => {
        // ...perform async operation here
        AsyncManager.OutstandingOperations.Decrement();
    });
    Task.Factory.StartNew(() => {
        // ...perform async operation here
        AsyncManager.OutstandingOperations.Decrement();
    });
}
```

在此清单中，我们创建了三个异步任务。请注意我们如何向`Increment`方法传递一个参数来指定任务数量。还要注意，在每个任务结束时，我们调用了`Decrement`方法。

## 完成异步任务

MVC 框架无法知道您在`<Action>Async`方法中正在做什么，因此您需要提供它所需的信息。这就是调用`AsyncManager`的目的。在`Async`方法结束时，`Increment`调用使`AsyncManager`知道您已启动的任务数量，并且随着每个任务完成，该数量会减少。

当未完成任务数量达到零时，MVC 框架就知道您希望`Async`方法完成的所有工作都已结束，并且您已准备好向客户端创建结果。工作线程池中的一个工作线程被分配来完成您的请求，它通过调用`<Action>Completed`方法来实现。以下是我们的`DataCompleted`方法：

```csharp
public ActionResult DataCompleted(string data) {
    return View((object)data);
}
```

`DataCompleted`方法看起来更像我们在其他章节中使用的同步操作方法。我们接受传递进来的参数，并使用它们来创建 MVC 框架可以处理的结果。我们可以生成与同步操作方法相同的所有操作结果类型（详见第 12 章）。在我们的示例中，我们接受`string`参数，并将其作为视图模型对象传递给`View`方法（将其转换为`object`，以便数据值不会被解释为视图名称）。

## 将参数从异步方法传递到已完成方法

MVC 框架会执行其常规操作，并根据请求为 `Async` 方法创建参数，但你需要负责为 `Completed` 方法创建参数。你可以通过 `AsyncManager` 类，使用 `Parameters` 集合来定义键/值对，如清单 14-26 中的粗体语句所示。

*清单 14-26. 在异步操作方法中创建参数*

```csharp
public void DataAsync() {
    AsyncManager.OutstandingOperations.Increment();
    Task.Factory.StartNew(() => {
        // 创建模型对象
        RemoteService service = new RemoteService();
        // 调用 IO 密集型、耗时的函数
        string data = service.GetRemoteData();
        AsyncManager.Parameters["data"] = data;
        AsyncManager.OutstandingOperations.Decrement();
    });
}
```

我们创建了一个名为 `data` 的参数，并将其值赋给了同样名为 `data` 的局部变量。当我们完成所有异步任务后，MVC 框架会使用我们放入 `AsyncManager.Parameters` 集合中的键，将参数值传递给已完成方法。在这种情况下，这意味着 `Async` 方法中局部变量 `data` 的值将作为 `data` 参数的值传递给已完成方法：

```csharp
...
public ActionResult DataCompleted(string data) {
...
```

你需要确保添加到 `AsyncManager.Parameters` 集合中的对象类型与 `Completed` 方法的参数类型匹配。如果类型不匹配，不会抛出异常。MVC 框架仍然会调用 `Completed` 方法，但会使用该参数类型的默认值（通常是 `null`）。

**警告** 务必在调用 `AsyncManager.Decrement` *之前*，使用 `AsyncManager.Parameters` 设置所有参数值。否则，你可能会面临在设置参数值之前 `Completed` 方法就被调用的风险，在这种情况下，`Completed` 的参数值将为 `null`。

## 管理超时

默认情况下，MVC 框架会给你 45 秒的时间来完成所有异步操作，并将 `AsyncManager` 类中未完成的操作数减少到零。如果你在 45 秒内没有完成，请求将被放弃，并抛出 `System.TimeoutException` 异常。

超时异常的处理方式与其他任何异常相同，大多数 MVC 应用程序都会有一个 ASP.NET 全局异常处理程序。但如果你希望将异步超时作为特殊情况处理，可以重写控制器的 `OnException` 方法，如清单 14-27 所示。

*清单 14-27. 处理超时异常*

```csharp
protected override void OnException(ExceptionContext filterContext) {
    if (filterContext.Exception is System.TimeoutException) {
        filterContext.Result = RedirectToAction("TryAgainLater");
        filterContext.ExceptionHandled = true;
    }
}
```

在此清单中，我们选择重定向到另一个操作，该操作将生成一个特殊的“请稍后重试”页面。

你可以使用 `<Action>Async` 方法上的 `AsyncTimeout` 属性来更改超时时间，如清单 14-28 所示。

*清单 14-28. 更改异步操作超时时间*

```csharp
...
[AsyncTimeout(10000)]
public void DataAsync() {
...
```

`AsyncTimeout` 属性的参数是 MVC 框架应等待 `<Action>Async` 方法启动的异步操作完成的毫秒数。在清单中，我们指定了 10 秒的时间。

你可以通过使用 `NoAsyncTimeout` 属性来完全消除超时，如`清单 14-29`所示。

*清单 14-29. 移除异步操作超时*

```
...
[NoAsyncTimeout]
public void DataAsync() {
...
```

### 异步操作与超时处理

当使用`NoAsyncTimeout`属性时，MVC 框架将永远等待未完成的异步操作完成。这可能是一个危险的设置。如果某个操作有可能无法完成，从而无法调用`AsyncManager.OutstandingOperations.Decrement`，那么即使用户已经放弃等待，你仍有可能长时间占用一个线程。

**注意**：当发生超时时，MVC 框架无法也不会停止任何异步操作。任务会像往常一样运行到结束，但`<Action>Completed`方法不会被调用。

### 中止异步操作

你可以通过在一个任务中调用`AsyncManager.Finish`方法来中止异步操作方法。这告诉 MVC 框架你已经准备好立即调用`<Action>Completed`方法，并且应该忽略任何未完成的操作。任何已通过`AsyncManager.Parameters`集合设置的参数值都将传递给`Completed`方法。

在调用`Finish`方法时尚未设置值的参数将被设置为该类型的默认值（对象为`null`，内部数值类型为`0`，依此类推）。

**注意**：调用`AsyncManager.Finish`不会终止任何可能仍在运行的异步操作。它们会正常完成，但任何它们创建的参数值都将被丢弃。

### 使用.NET 异步编程模式

.NET 框架支持不同的异步编程方法。其中一种方法称为异步编程模型（APM）。.NET 类库中的许多有用类都遵循 APM。你可以通过`Begin<Operation>`和`End<Operation>`方法对来识别它们。

通过调用`Begin`方法启动异步操作，并传入一个回调函数，该函数将在操作完成时被调用。传递给回调函数的参数是一个`IAsyncResult`实现，你将其传递给`End`方法以获取操作结果。这有点间接，但你可以通过使用 lambda 表达式指定回调来简化事情。

当在异步控制器方法中使用实现 APM 的类时，你不需要创建任务。这将由你使用的类处理。`清单 14-30`展示了一个使用`System.Net.WebRequest`类的异步操作，该类实现了 APM。

*清单 14-30. 从异步控制器方法中使用 APM 兼容类*

```
using System;
using System.IO;
using System.Net;
using System.Threading.Tasks;
using System.Web.Mvc;
using SpecialControllers.Models;

namespace SpecialControllers.Controllers {
    public class RemoteDataController : AsyncController {
        public void PageAsync() {
            AsyncManager.OutstandingOperations.Increment();
            WebRequest req = WebRequest.Create("http://www.asp.net");
            req.BeginGetResponse((IAsyncResult ias) => {
                WebResponse resp = req.EndGetResponse(ias);
                string content = new StreamReader(resp.GetResponseStream()).ReadToEnd();
                AsyncManager.Parameters["html"] = content;
                AsyncManager.OutstandingOperations.Decrement();
            }, null);
        }

        public ContentResult PageCompleted(string html) {
            return Content(html, "text/html");
        }
    }
}
```

**注意**：`WebRequest.BeginGetResponse`方法是一个.NET API 调用的示例，它使用我们之前提到的称为 IOCP 的 Windows 内核功能来在不阻塞任何.NET 线程的情况下发出完成信号。以这种方式执行 I/O 可以极大地提高服务器的容量，因为你的应用程序可以同时进行大量此类操作，同时仍然保持所有.NET 线程积极执行有用的工作，例如处理新请求。

### 使用异步控制器

我们使用`WebRequest`对象来检索服务器为 URL [www.asp.net](http://www.asp.net)返回的 HTML。

我们通过调用`BeginGetResponse`启动异步过程，并传递一个以 lambda 方法形式表达的回调。该回调使用我们在回调中接收的`IAsyncResult`参数调用`EndGetResponse`方法。`EndGetResponse`方法的结果是一个`WebResponse`对象，我们用它来读取远程服务器返回的结果内容。然后，我们为`PageCompleted`方法设置参数值，并递减`AsyncManager`类中的未完成操作计数。

您可以看到 APM 和异步控制器方法如何巧妙地结合使用。您会在整个.NET Framework 类库中找到遵循 APM 的类，特别是那些处理 I/O 和网络操作的类。

### 决定何时使用异步控制器

异步控制器比常规控制器复杂得多。它们需要大量额外的代码，并且更难阅读和维护。此类控制器会为细微且隐蔽的错误创造机会，这些错误需要花费无尽的时间来重现和修复。

异步控制器应谨慎使用，并且仅在以下情况下使用：

- 您的操作是 I/O 密集型而非 CPU 密集型。

- 您确实遇到了由于工作线程池耗尽而导致的问题。

- 您理解并接受异步控制器带来的额外复杂性。

- 您已尝试过更简单的解决方案，例如缓存操作结果（详见第 13 章）。

我们不想吓跑您不使用异步控制器，但它们解决的是大多数 MVC 应用程序不会遇到的特定问题，而且它们引入的复杂性很少是合理的。

# 第 14 章 ■ 控制器可扩展性

## 总结

在本章中，您了解了 MVC 框架如何创建控制器和调用方法。我们探索并自定义了关键接口的内置实现，并创建了自定义版本来演示它们的工作原理。您学习了如何使用操作方法选择器来区分不同的操作方法，并了解了一些可用于提高应用程序请求处理能力的特殊类型控制器。

本章的潜在主题是可扩展性。MVC 框架的几乎每个方面都可以被修改或完全替换。对于大多数项目来说，默认行为完全足够。但是，了解 MVC 框架如何组合在一起的工作知识有助于您做出明智的设计和编码决策（而且本身就很有趣）。