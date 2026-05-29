# 场景是第二个长时间运行的任务因无效输入数据而失败。你可以在方法开头添加检查（也应该这样做），但由于整个方法是异步的，无法保证检查何时执行。更好的做法是在调用代码继续执行之前立即进行检查。在以下更新中，检查以同步方式完成，然后私有函数以异步方式执行。

```csharp
static async Task MethodWithProblemsFixed(int firstParam, int secondParam)
{
    Console.WriteLine("Enter");
    if (secondParam < 0 || secondParam > 100)
    {
        throw new ArgumentOutOfRangeException(nameof(secondParam));
    }
    await Task.Run(() =>
    {
        //调用长时间运行的方法
        Thread.Sleep(4_000);
        Console.WriteLine("First Complete");
        //调用另一个因第二个参数超出范围而失败的长时间运行的方法
        Console.WriteLine("Something bad happened");
    });
}
```

## 总结 `async` 和 `await`

本节包含大量示例；以下是本节的关键要点：

*   方法（以及 lambda 表达式或匿名方法）可以使用 `async` 关键字标记，以使方法能够以非阻塞方式执行工作。
*   使用 `async` 关键字标记的方法（以及 lambda 表达式或匿名方法）将同步运行，直到遇到 `await` 关键字。
*   单个 `async` 方法可以包含多个 `await` 上下文。
*   当遇到 `await` 表达式时，调用线程将被挂起，直到等待的任务完成。在此期间，控制权将返回给方法的调用者。
*   `await` 关键字会隐藏返回的 `Task` 对象，使其看起来像是直接返回底层返回值。没有返回值的方法仅返回 `void`。
*   参数检查和其他错误处理应在方法的主体部分完成，而实际的 `async` 部分应移至私有函数。
*   对于栈变量，`ValueTask` 比 `Task` 对象更高效，后者可能导致装箱和拆箱。
*   作为命名约定，要异步调用的方法应使用 `Async` 后缀标记。

### 源代码

你可以在第 `19` 章的 `FunWithCSharpAsync` 项目中找到相关代码。

## 本章小结

本章首先探讨了如何配置 .NET 委托类型以异步方式执行方法。如你所见，`BeginInvoke()` 和 `EndInvoke()` 方法允许你以最小的麻烦间接操纵辅助线程。在此讨论中，你还了解了 `IAsyncResult` 接口和 `AsyncResult` 类类型。如你所知，这些类型提供了多种方式来同步调用线程并获取可能的方法返回值。

本章的下一部分探讨了 `System.Threading` 命名空间的作用。如你所知，当应用程序创建额外的执行线程时，结果是该程序能够（看似）同时执行多项任务。你还研究了保护线程敏感代码块的几种方法，以确保共享资源不会变成不可用的虚假数据单元。

接着，本章探讨了 .NET 4.0 引入的用于多线程开发的一些新模型，特别是任务并行库（TPL）和 PLINQ。最后，我通过介绍 `async` 和 `await` 关键字的作用来结束本章。如你所见，这些关键字在后台使用了 TPL 框架的许多类型；然而，编译器完成了大部分工作，为你创建了复杂的线程和同步代码。