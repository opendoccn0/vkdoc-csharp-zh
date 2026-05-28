# 2. 处理特殊场景

在第 1 章中，你学习了任务的各个方面，包括延续任务和嵌套任务。在本章中，我将继续讨论任务编程，但这次的重点是处理特殊场景，例如异常和取消。让我们开始吧。

## 异常简介

在多线程环境中，处理异常可能很棘手。原因显而易见：不同的任务可能抛出不同的异常。由于你正在阅读编程的高级概念，我假设你熟悉异常的基础知识以及如何在 C# 项目中处理它们，因此本书不会讨论基础知识。相反，我将重点介绍在多线程环境中使用任务编程时可能出现的异常场景。

### 理解挑战

让我们从一个名为 `Product` 的简单类开始。该类有一个名为 `CheckUser` 的方法，用于识别用户是否为有效用户。为简单起见，我们假设以下特征：每个有效的用户 ID 都以 u 开头。否则，`CheckUser` 方法会抛出一个 `UnauthorizedAccessException` 实例。

#### 演示 1

现在，让我模拟系统来创建此异常并在 `try-catch` 块中处理它。以下是示例演示：

```
using static System.Console;
WriteLine("Exception handling demo.");
try
{
    var validateUser = Product.CheckUser("abc");
    WriteLine(validateUser);
}
catch (Exception e)
{
    WriteLine($"Caught error: {e.Message}");
}

class Product
{
    /// <summary>
    /// 当用户 ID 不以 'u' 开头时，此方法会抛出异常
    /// </summary>
    /// <param name="userId"> 用户 ID</param>
    /// <returns>确认有效用户</returns>
    /// <exception cref="UnauthorizedAccessException"> 当用户 ID 无效时抛出异常</exception>
    public static string CheckUser(string userId)
    {
        string msg;
        if (userId.StartsWith("u"))
        {
            msg = $"{userId} is a valid user";
        }
        else
        {
            throw new UnauthorizedAccessException($"Id:
{userId} is invalid.");
        }
        return msg;
    }
}
```

#### 输出

毫不意外，执行此程序后，你将看到以下输出：

```
Exception handling demo.
Caught error: Id: abc is invalid.
```

你可能熟悉此类程序，到目前为止没有什么新内容。

注意要点

如果你愿意，Visual Studio 仍然可以显示此异常。例如，在 Visual Studio 的异常设置（`Ctrl+Alt+E`）中，如果你希望程序在抛出特定异常时中断，可以启用该特定异常的复选框。例如，我对公共语言运行时异常进行了如图 2-1 所示的设置。

![](img/617342_1_En_2_Fig1_HTML.jpg)

一个显示异常设置窗格的屏幕截图。启用了以下异常：`System.TypeInitialization`、`System.TypeLoad`、`System.TypeUnloaded`、`System.UnauthorizedAccess` 和 `System.UriFormat`。

图 2-1

Visual Studio 中公共语言运行时异常的异常设置

执行程序时，你将看到如图 2-2 所示的异常。

![](img/617342_1_En_2_Fig2_HTML.jpg)

一个工作区屏幕截图，被异常抛出弹出框覆盖。异常设置中用于中断该异常类型的选项已启用。

图 2-2

程序运行时，Visual Studio 显示 `UnauthorizedAccessException`

请注意，程序尚未崩溃；你可以单击“继续”按钮恢复执行。

#### 演示 2

现在稍微修改程序并再次分析情况。这次，让我们通过在主线程中创建的任务来调用 `CheckUser` 方法，如下所示：

```
using static System.Console;
WriteLine("Exception handling demo.");
try
{
    var validateUser = Task.Run(() => Product.CheckUser("abc"));
    WriteLine("End");
}
catch (Exception e)
{
    WriteLine($"Caught error: {e.Message}");
}
// Product 类相同。为避免重复，此处未显示。
```

#### 输出

执行此程序后，您可能会看到以下输出：

```
Exception handling demo.
End
```

您可以看到，这次输出中没有显示任何关于异常的信息。为什么会这样？请注意，这次主线程并未遇到异常，而是由主线程创建的一个名为 `validateUser` 的任务遇到了异常。然而，未被观察到的异常可能会在后续阶段引发问题。因此，您可能希望监控所有异常，并根据优先级决定如何处理它们。这是您需要记住的一个重要提示。

注意要点

我想提醒您，许多开发者更喜欢使用 `Task.Run` 而不是 `Task.Factory.StartNew`。我也属于这一类。因此，从现在开始，我将更多地使用 `Task.Run`，相比之下会较少使用 `Task.Factory.StartNew`。在此背景下，您可能需要重新回顾第 1 章中的问答 1.2。最终，这取决于您自己，请选择您偏好的方法。当您读完本书的第 6 章后，可以阅读一篇在线文章，该文章在 [`https://devblogs.microsoft.com/pfxteam/task-run-vs-task-factory-startnew/`](https://devblogs.microsoft.com/pfxteam/task-run-vs-task-factory-startnew/) 上比较了这两种方法。虽然这篇文章是较早前写的，但至今仍有参考价值。

### 获取错误详情

如何向您展示异常信息呢？一个显而易见的方法是在任务内部处理异常。例如，我可以将下面这行代码：

```
var validateUser = Task.Run(() => Product.CheckUser("abc"));
```

替换为类似下面的代码：

```
var validateUser = Task.Run(
    () =>
    {
        string msg = string.Empty;
        try { msg = Product.CheckUser("abc"); }
        catch (Exception e)
        {
            WriteLine($"Caught error inside the task:
{e.Message}");
        }
        return msg;
    });
```

然而，您明白在主线程中，我们可以启动许多任务，如果都这样编码，将会导致大量代码重复。

因此，让我们寻找替代方法。有趣的是，在主线程中，如果您在 `try` 块内使用 `WriteLine(validateUser.Result);` 或 `validateUser.Wait();`，就可以观察到异常。让我们来看下一个程序。

#### 演示 3

下面是一个示例演示，我在 `try` 块内使用了 `validateUser.Wait()` 语句，如下所示：

```
// 之前的代码保持不变
try
{
    //Product.CheckUser("abc");
    var validateUser = Task.Run(() => Product.CheckUser("abc"));
    validateUser.Wait();
    WriteLine("End");
}
// 其余代码也没有变化
```

#### 输出

再次执行程序后，您将看到以下输出：

```
Exception handling demo.
Caught error: One or more errors occurred. ('abc' is an invalid user.)
```

输出显示 `abc` 是一个无效用户，这正是我想要展示的关键信息。如果您按照图 2-3 所示，在 `catch` 块内设置断点并调试此代码，您可以看到显示的值。

![](img/617342_1_En_2_Fig3_HTML.jpg)

一张工作区截图，显示运行 C 代码，其中 write 命令被高亮。它列出了名称和值，其中名称为 `e`、值为 `count = 1` 的项被选中。箭头指向“abc 是无效用户”以及“发生更多异常”。

图 2-3

来自 Visual Studio 的部分截图，显示了一个 `InnerException`

您可以看到“`'abc' is an invalid user.`”是一个 `InnerException`。对于这种情况，我们可以直接遍历内部异常并显示错误详情。

#### 问答环节

**Q2.1 在前面的输出中，我看到“'abc' is an invalid user.”被包装成了一个 `InnerException`。这有什么特殊原因吗？**

问得好。这是因为程序捕获到了 `AggregateException` 异常。要看到这一点，您可以稍微修改 `catch` 块，如下所示：

```csharp
catch (Exception e)
{
    WriteLine($"Caught error: {e.Message}");
    WriteLine($"Exception name: {e.GetType().Name}");
}
```

如果您再次执行应用程序，将看到以下输出：

```
Exception handling demo.
Caught error: One or more errors occurred. ('abc' is an invalid user.)
Exception name: AggregateException
```

现在的问题是，什么是 `AggregateException`？别担心！您将在下一节中熟悉它。

## 考虑使用 AggregateException

当考虑异常处理时，我们会尝试识别潜在的错误位置，并相应地放置 `try`-`catch`（或 `try`-`catch`-`finally`）块。对此不应有任何混淆。然而，在任务编程中，异常处理是一项具有挑战性的任务。这是因为在应用程序运行期间，不同的任务可能会在不同层级抛出不同的异常。您也看到了，如果不够小心，某些异常可能会被忽略。这显然是一个问题，因为任何异常都可能导致系统进入不一致的状态。那么，问题来了：在任务编程中，我们该如何处理异常呢？

确实有不同的方法，但您首先应该注意的是，在 `System` 命名空间中，有一个名为 `AggregateException` 的类，它继承自 `Exception` 类。您应该优先使用这个类，而不是其他任何异常类。这个类是专门为处理涉及任务时的异常处理场景而设计的。微软指出（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/exception-handling-task-parallel-library`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/exception-handling-task-parallel-library)）：

> *为了将所有异常传播回调用线程，Task 基础结构将它们包装在一个* `AggregateException` *实例中。* `AggregateException` *异常具有一个* `InnerExceptions` *属性，可以枚举该属性来检查所有被抛出的原始异常，并单独处理（或不处理）每个异常。*

这就是为什么您会看到 `AggregateException` 在开发代码中被大量用于整合并发环境中的多个失败/错误，尤其是在使用任务并行库（TPL）和/或并行 LINQ（PLINQ）时。因此，从下次开始，您会看到我在 `catch` 块中也使用 `AggregateException`。

> **注意**
> PLINQ 将在第 5 章中讨论。

### 异常管理

我们应该如何处理异常？不同的编程模型遵循不同的策略。例如，如果您遵循面向对象编程（OOP），您会倾向于使用 `try`、`catch` 和 `finally` 块。然而，这些在函数式编程（FP）中通常是不存在的。在我的另一本书《使用 C# 进行函数式编程入门》中，我对这个话题进行了详细讨论。现在，我们无需深究这些细节。相反，让我们通过将总体策略归为以下几类来简化它们：

*   在单个位置处理可能的异常
*   在多个位置处理可能的异常

#### 在单个位置处理异常

在本节中，让我们考虑第一类，即如何在一个地方处理可能的异常。

#### 演示 4

以下是一个完整程序，我使用一些简单代码模拟了异常情况。在这个程序中，除了 `Product` 类之外，你还会看到另一个名为 `Database` 的类。该类包含一个名为 `StoreData` 的方法，当用户尝试存储超过 500 MB 的数据时，该方法会抛出 `InsufficientMemoryException` 异常。以下是示例代码：

```csharp
class Database
{
    /// <summary>
    /// 当请求大小超过 500MB 时，此方法会抛出异常
    /// </summary>
    /// <param name="sizeInMB"> 请求分配的大小（以 MB 为单位）</param>
    /// <returns> 确认存储</returns>
    /// <exception cref="InsufficientMemoryException"> 当请求大小超过 500MB 时抛出异常</exception>
    public static string StoreData(int sizeInMB)
    {
        string allocation;
        if (sizeInMB > 500)
        {
            throw new InsufficientMemoryException($"无法存储 {sizeInMB} MB 的数据。");
        }
        else
        {
            // 分配相关代码
            allocation = $"{sizeInMB} 已分配";
        }
        return allocation;
    }
}
```

现在，我在主线程中创建两个不同的任务，并模拟代码使两个任务都遇到异常。正如上一节所讨论的，你只需遍历内部异常并显示错误详情即可。现在来看完整程序：

```csharp
using static System.Console;

WriteLine("异常处理演示。");
try
{
    var task1 = Task.Run(() => Product.CheckUser("abc"));
    var task2 = Task.Run(() => Database.StoreData(501));
    Task.WaitAll(task1, task2);
}
catch (AggregateException ae)
{
    foreach (Exception e in ae.InnerExceptions)
    {
        WriteLine($"捕获到错误：{e.Message}");
    }
}
// Product 类和 Database 类未显示
// 以避免重复。
```

#### 输出

以下是该程序的示例输出：

```
异常处理演示。
捕获到错误：Id: abc 无效。
捕获到错误：无法存储 501 MB 的数据。
```

#### 替代方法

你已经看到了一种简单的异常处理方法。现在让我向你展示另外两种可在类似场景中使用的方法。

##### 替代方法 1

注意之前的 `catch` 块。你可以看到我使用了 `ae.InnerExceptions` 来在输出中显示错误。以下是另一种版本，其中**我将内部实例展平，然后开始遍历异常**，如下所示：

```csharp
catch (AggregateException ae)
{
    // 替代方法-1
    var exceptions = ae.Flatten().InnerExceptions;
    foreach (Exception e in exceptions)
    {
        WriteLine($"捕获到错误：{e.Message}");
    }
}
```

##### 替代方法 2

在 `AggregateException` 类中，你可以看到一个名为 `Handle` 的方法，其形式如下：

```csharp
public void Handle(Func<Exception, bool> predicate)
{
    // 方法体未显示
}
```

使用此方法，你可以对 `AggregateException` 中包含的每个异常调用一个处理程序。例如，让我们将演示 4 中 `catch` 块内的 `foreach` 循环替换为以下新代码块（为了便于比较，我使用代码注释展示了我们目前讨论过的所有不同方法）：

```csharp
catch (AggregateException ae)
{
    //// 初始方法
    // foreach (Exception e in ae.InnerExceptions)
    // {
    //     WriteLine($"捕获到错误：{e.Message}");
    // }

    //// 替代方法-1
    // var exceptions = ae.Flatten().InnerExceptions;
    // foreach (Exception e in exceptions)
    // {
    //    WriteLine($"捕获到错误：{e.Message}");
    //}

    // 替代方法-2
    ae.Handle(e =>
    {
        WriteLine($"捕获到错误：{e.Message}");
        return true;
    });
}
```

如果现在执行程序，你将看到相同的输出。

#### 问答环节

**问 2.2 我看到你从两个不同的任务中抛出了两个不同的异常。如果两个任务抛出相同类型的异常，我该如何区分它们？**

这很简单。你可以将任务 ID 与异常的 `Source` 属性关联起来。例如，如果你将以下代码行：

```csharp
throw new UnauthorizedAccessException($"Id: {userId} 无效。");
throw new InsufficientMemoryException($"无法存储 {sizeInMB} MB 的数据。");
```

替换为前一个程序中的以下代码行：

```
# 异常处理演示

并按如下方式修改 `catch` 块：

```csharp
catch (AggregateException ae)
{
    ae.Handle(e =>
    {
        WriteLine($"捕获到错误：{e.Message}\n来源：{e.Source}");
        return true;
    });
}
```

那么你可以得到如下输出：

```
异常处理演示。
捕获到错误：Id: abc 无效。来源：1
捕获到错误：无法存储 501 MB 的数据。来源：2
```

类似地，如果多个任务抛出相同的异常，你可以设置 `Source` 属性来标识错误的来源。

## 演示 5

以下是一个完整程序，用于说明这一思路：

```csharp
WriteLine("关于异常处理的问答。");
try
{
    var task1 = Task.Run(
        () => throw new InsufficientMemoryException($"无法
存储 500 MB 的数据。"){ Source = "task1" });
    var task2 = Task.Run(
        () => throw new InsufficientMemoryException($"无法
存储 500 MB 的数据。"){ Source = "task2" });
    Task.WaitAll(task1, task2);
}
catch (AggregateException ae)
{
    ae.Handle(e =>
    {
        WriteLine($"捕获到错误：{e.Message} [来自
{e.Source}]");
        return true;
    });
}
```

## 输出

以下是示例输出：

```
关于异常处理的问答。
捕获到错误：无法存储 500 MB 的数据。 [来自 task1]
捕获到错误：无法存储 500 MB 的数据。 [来自 task2]
```

## 在多个位置处理异常

我想你已经了解了如何处理多个异常。这没问题，而且可能是最常见的方法。接下来，我将向你展示一种机制，你可以在一个位置处理聚合异常的一部分，而在另一个位置处理剩余部分。更具体地说，你将异常的剩余部分向上传播到层次结构中，并在那里处理它。这样做是有原因的：我想向你展示 `Handle` 方法的有效性。

首先，请看以下代码。这段代码片段表明你捕获了可能的一组异常，但只处理了其中一个：`InsufficientMemoryException`。

```csharp
// 之前的代码
catch (AggregateException ae)
{
    ae.Handle(
        e =>
        {
            if (e is InsufficientMemoryException)
            {
                WriteLine($"捕获到错误：{e.Message}");
                return true;
            }
            else
            {
                return false;
            }
        });
}
```

通过返回 `true`，你表明这个特定的异常已被处理。更具体地说，这段代码片段表明你希望在此位置只处理 `InsufficientMemoryException`，而不处理其他异常。

## 演示 6

例如，在接下来的程序中，主线程调用了 `InvokeTasks` 方法，该方法依次创建并运行了三个新任务，如下所示：

```csharp
var task1 = Task.Run(() => Product.CheckUser("abc"));
var task2 = Task.Run(() => Database.StoreData(501));
var task3 = Task.Run(
    () => throw new DllNotFoundException("the dll is missing!"));
```

前两个任务已在之前的演示中展示过。你知道这些任务会引发异常。第三个任务，名为 `task3`，是为了讨论而添加的，这样你就不会假设需要在每个位置处理相同数量的任务。

你会看到我在 `InvokeTasks` 内部捕获了所有可能的异常集合，但只处理了其中一个：`InsufficientMemoryException`。因此，剩余的异常将被传递到调用层次结构的上层。所以，我在 `Main` 方法（即主线程）中处理了它们。现在让我们来看完整的程序。

> **注意**
> 我提醒一下，在本书的 C# 项目中，我大量使用了顶级语句并启用了隐式 `using` 语句。这些特性分别出现在 C# 9.0 和 C# 10.0 中。这就是为什么你在这个程序中看不到名为 `Main` 的方法。

```csharp
using static System.Console;
WriteLine("Exception handling demo.");
try
{
    InvokeTasks();
}
catch (AggregateException ae)
{
    ae.Handle(e =>
    {
        WriteLine($"Caught error inside Main(): {e.Message}");
        return true;
    });
}
static void InvokeTasks()
{
    try
    {
        var task1 = Task.Run(() => Product.CheckUser("abc"));
        var task2 = Task.Run(() => Database.StoreData(501));
        var task3 = Task.Run(() => throw new
            DllNotFoundException("the dll is missing!"));
        Task.WaitAll(task1, task2, task3);
    }
    catch (AggregateException ae)
    {
        // 仅处理 InsufficientMemoryException，其他异常
        // 将向上传播到层次结构
        ae.Handle(
            e =>
            {
                if (e is InsufficientMemoryException)
                {
                    WriteLine($"Caught error inside
                        InvokeTasks(): {e.Message}");
                    return true;
                }
                else
                {
                    return false;
                }
            });
    }
}
// “Product”类和“Database”类内部没有变化。
// 因此，为避免重复，不再展示它们。
```

> **注意**
> 你可以从 Apress 网站下载项目 `Demo6_HandlingExceptionsSeparately` 来查看并运行完整程序。

## 输出

以下是该程序的一个示例输出：

```
Exception handling demo.
Caught error inside InvokeTasks(): Cannot store 501 MB data.
Caught error inside Main(): Id: abc is invalid.
Caught error inside Main(): the dll is missing!
```

# 最终建议

我希望你已经了解了如何在并行执行环境中处理异常。我想与你分享最后一点想法：如果你没有在任务内部处理异常，那么你应该尽量在等待任务完成和/或检索任务调用结果的地方附近处理它们。

# 理解取消操作

如果你想在印度开立定期存款（FD），银行会给你两个选择：可赎回 FD 和不可赎回 FD。通常，不可赎回 FD 的利率略高于可赎回 FD。这是因为你不允许在指定日期前取消 FD 并提取金额。但你知道，在危机情况下，客户可能需要取消 FD。因此，如果客户没有足够的备用金，他可能会选择可赎回 FD。在编程中也会观察到类似的情况。你可能需要处理多个任务，而在这些任务运行期间，你可能需要由于各种原因取消其中一个或多个任务。一些例子包括终止长时间运行的进程或释放关键资源。这就是为什么你可能希望使用可取消的任务。让我们看看如何取消一个任务。

## 取消的不同方式

为了支持可能的取消操作，从现在开始你会看到我使用取消令牌。要生成这样的令牌，你需要 `CancellationTokenSource` 和 `CancellationToken` 的实例。你可能会看到以下代码行：

```csharp
CancellationTokenSource tokenSource = new();
CancellationToken token = tokenSource.Token;
```

显然，使用 `var` 关键字，你可以看到如下细微变化：

```csharp
var tokenSource = new CancellationTokenSource();
var token = tokenSource.Token;
```

接下来，你将此令牌传递给目标任务。之前，你在图 1-1（第 1 章）中看到，`Task` 构造函数有多个重载版本。其中一些接受 `CancellationToken` 实例作为方法参数。示例如下：

```csharp
public Task(Action action, CancellationToken cancellationToken);
```

`TaskFactory` 类的 `StartNew` 方法也有重载版本，其中一些也接受 `CancellationToken` 实例作为方法参数。示例如下：

```csharp
public Task StartNew(Action action, CancellationToken cancellationToken);
```

类似地，`Task` 类的 `Run` 方法也有类似的重载。

这些构造为你提供了如何将 `CancellationToken` 实例传递给任务的线索。很快，你会看到我使用以下版本：

```csharp
public static Task Run(Action action, CancellationToken cancellationToken)
```

在接下来的演示中，我创建了一个可以持续打印从 0 到 99 的数字的任务。如今计算机处理器速度非常快。因此，这个任务可以非常快地完成执行。为了防止这种情况，我在它打印一个数字后施加一个短暂的休眠。我还选择了在执行过程中支持取消。因此，我创建了一个名为 `token` 的 `CancellationToken` 实例，并按如下方式传递：

```csharp
var printTask=Task.Run
(
() =>
{
// 一个运行 100 次的循环
for (int i = 0; i < 100 ; i++)
{
// 此处省略了一些其他代码
WriteLine($"{i}");
// 施加休眠以产生一些延迟
Thread.Sleep(500);
}
}, token
);
```

但是，你必须记住微软的以下指南（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-cancel-a-task-and-its-children`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-cancel-a-task-and-its-children)）：

> *调用线程不会强制结束任务；它只是发出请求取消的信号。如果任务已经在运行，则由用户委托来注意该请求并做出适当响应。*

**注意**

这条预先消息表明，当调用线程发出取消请求时，正在运行的任务可能已经完成执行。因此，如果你想取消一个正在运行的任务，你应该尽快发出取消请求。

让我向你展示一些取消技术。

### 初始方法

在第一种方法中，你可以使用 `if` 条件来评估是否发出了取消请求。如果是，你可以在取消任务之前做一些事情。例如，你可以引入一条消息，说明此任务将自行取消（并在需要时清理资源），然后你可以放置一个 `break` 或 `return` 语句。可能我们大多数人都熟悉这种“软退出”机制。让我给你看一个例子。

### 演示 7

以下演示展示了一个示例，我在之前的代码段中添加了一个新的代码块，并将其加粗以供参考：

```csharp
using static System.Console;
WriteLine("Simple cancellation demonstration.");
var tokenSource = new CancellationTokenSource();
var token = tokenSource.Token;
var printTask = Task.Run
(
() =>
{
// 一个循环 100 次的循环
for (int i = 0; i < 100; i++)
{
if (token.IsCancellationRequested)
{
WriteLine("Cancelling the print activity.");
// 如有需要，执行一些清理工作
return;
}
WriteLine($"{i}");
// 强制休眠以产生一些延迟
Thread.Sleep(500);
}
}, token
);
WriteLine("Enter c to cancel the task.");
char ch = ReadKey().KeyChar;
if (ch.Equals('c'))
{
WriteLine("\nTask cancellation requested.");
tokenSource.Cancel();
}
// 等待任务执行完毕
while (!printTask.IsCompleted) { }
WriteLine($"The final status of printTask is: {printTask.Status}");
WriteLine("End of the main thread.");
```

**注意要点**

该程序使用了以下代码行：

```csharp
while (!someTask.IsCompleted) { }
```

微软建议避免在生产代码中使用这种轮询方式，因为它效率非常低下（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/exception-handling-task-parallel-library`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/exception-handling-task-parallel-library)）。因此，更好的解决方案是使用 `printTask.Wait();`。但如果我使用 `Wait()` 方法，就需要使用 `try-catch` 块来防范可能的异常。为了避免这种情况，我在本程序及接下来的几个演示中使用了这行代码，因为我希望纯粹专注于取消操作，而不是将其与异常处理混在一起。

### 输出

以下是示例输出：

```
Simple cancellation demonstration.
Enter c to cancel the task.

c
Task cancellation requested.
Cancelling the print activity.
The final status of printTask is: RanToCompletion
End of the main thread.
```

### 问答环节

**问 2.3 在之前的演示中，你取消了任务，但在输出中，任务的最终状态显示为 `RanToCompletion`，而不是 `Canceled`。这是 bug 吗？**

不是。让我们看看微软对此的说法。在线文档说明如下（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-cancellation`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-cancellation)）：

> *在 `Task` 类中，取消涉及用户委托（代表可取消操作）与请求取消的代码之间的协作。成功的取消包括请求代码调用 `CancellationTokenSource.Cancel` 方法以及用户委托及时终止操作。你可以通过以下选项之一来终止操作：*

*   *从委托中返回。在许多场景下，此选项已足够。然而，以这种方式取消的任务实例会转换为 `TaskStatus.RanToCompletion` 状态，而不是 `TaskStatus.Canceled` 状态。*

*   *通过抛出 `OperationCanceledException` 并将请求取消的令牌传递给它。执行此操作的首选方法是使用 `ThrowIfCancellationRequested` 方法。以这种方式取消的任务会转换为 `Canceled` 状态，调用代码可以使用该状态来验证任务是否响应了其取消请求。*

第一个要点很容易理解，也解释了演示 7 中 `printTask` 的最终状态。在下一节中，我将向你展示另一种方法，你会注意到最终状态是 `Canceled`。

### 替代方法

让我们也看看取消的替代方法。在类似的上下文中，开发者通常喜欢像下面这样抛出 `OperationCanceledException` 异常：

```csharp
if (token.IsCancellationRequested)
{
WriteLine("Cancelling the print activity.");
throw new OperationCanceledException(token);
}
```

### 演示 8

是时候进行另一个演示了。你可以将演示 7 中的任务定义更新如下：

```
var printTask = Task.Run
(
() =>
{
// 一个循环 100 次的循环
for (int i = 0; i < 100; i++)
{
// 方法-1
// if (token.IsCancellationRequested)
// {
//     WriteLine("Cancelling the print activity.");
//     // 如有需要，执行一些清理工作
//     return;
// }
// 方法-2
if (token.IsCancellationRequested)
{
WriteLine("Cancelling the print activity.");
// 如有需要，执行一些清理工作
throw new OperationCanceledException(token);
}
WriteLine($"{i}");
// 强制休眠以产生一些延迟
Thread.Sleep(500);
}
}, token
);
```

现在再次执行程序。

### 输出

以下是示例输出。请注意，在演示 7 中，任务的最终状态是 `RanToCompletion`，但在本演示中，它显示为 `Canceled`。

```
Simple cancellation demonstration.
Enter c to cancel the task.

c
Task cancellation requested.
Cancelling the print activity.
The final status of printTask is: Canceled
End of the main thread.
```

### 简化代码

微软表示，`ThrowIfCancellationRequested` 方法在功能上等同于以下几行代码（参见 [`https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.throwifcancellationrequested?view=net-8.0`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.throwifcancellationrequested%253Fview%253Dnet-8.0)）：

```
if (token.IsCancellationRequested)
throw new OperationCanceledException(token);
```

这意味着你可以使用 `ThrowIfCancellationRequested` 方法来完成以下两件事：

*   检查是否发出了取消请求。

*   当发出此类请求时，抛出 `OperationCanceledException` 异常。

这就是为什么你可以将代码简化为如下形式：

```
var printTask = Task.Run
(
() =>
{
// 一个循环 100 次的循环
for (int i = 0; i < 100; i++)
{
// 方法-3
token.ThrowIfCancellationRequested();
WriteLine($"{i}");
// 强制休眠以产生一些延迟
Thread.Sleep(500);
}
}, token
);
```

这是一种常见且广泛使用的方法。通常，我倾向于使用这种方法。如果你喜欢在此调用之前执行一些清理工作，也可以编写如下代码：

```
if (token.IsCancellationRequested)
{
// 如有需要，执行一些清理工作
token.ThrowIfCancellationRequested();
}
```

### 问答环节

**问 2.4 在演示 7 中，你只是简单地进行了软退出，最终任务状态为 `RanToCompletion`，而在演示 8 中，最终任务状态是已取消。我理解这是一个设计决策，但我想听听你对此的看法。**

通常，我倾向于遵循演示 8 中所示的方法。这是因为在企业级应用中，我们通常会处理多个任务，并且经常需要理解日志/输出。在这些情况下，我可以查看日志来了解哪个任务被取消了。但是，如果你只是简单地从方法中退出而不做任何操作，就不会留下这样的记录供你参考。

### 最后说明

在撰写本文时，`OperationCanceledException` 类有 7 个重载构造函数，可接受 0、1 或 2 个参数。你可以根据需要，使用它们来初始化 `OperationCanceledException` 的新实例。这里我列出其中一些供你参考：

*   [`OperationCanceledException(CancellationToken)`](https://learn.microsoft.com/en-us/dotnet/api/system.operationcanceledexception.-ctor%253Fview%253Dnet-7.0%2523system-operationcanceledexception-ctor%2528system-threading-cancellationtoken%2529)：使用取消令牌初始化新实例。（你在演示 8 中已经见过）。

*   [`OperationCanceledException(String)`](https://learn.microsoft.com/en-us/dotnet/api/system.operationcanceledexception.-ctor%253Fview%253Dnet-7.0%2523system-operationcanceledexception-ctor%2528system-string%2529)：使用指定的错误消息初始化新实例。

*   [`OperationCanceledException()`](https://learn.microsoft.com/en-us/dotnet/api/system.operationcanceledexception.-ctor%253Fview%253Dnet-7.0%2523system-operationcanceledexception-ctor)：使用系统提供的错误消息初始化新实例。

请注意，你可以避免传递 `CancellationToken` 实例来初始化 `OperationCanceledException` 的新实例，或者，你也可以使用不同的令牌来实例化它。在这种情况下，最终状态会变为 `Faulted`（而不是 `Canceled`）。

为了试验这一点，我们创建一个新令牌，比如 `token2`，并更新演示 8 中的 `if` 块，如下所示：

```
// 方法-2
if (token.IsCancellationRequested)
{
WriteLine("正在取消打印活动。");
// 如果需要，执行一些清理工作
throw new OperationCanceledException(token2);
}
```

再次执行程序。注意最终状态显示为 `Faulted`，而不是 `Canceled`。以下是一个示例：

```
简单的取消演示。
输入 c 取消任务。

c
已请求取消任务。
正在取消打印活动。
printTask 的最终状态是：Faulted
主线程结束。
```

### 问答环节

**Q2.5 为什么输出显示最终状态是 `Faulted` 而不是 `Canceled`？**

这是一个设计决策。文档说明如下（[`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-cancellation`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-cancellation)）：

> *如果令牌的* `IsCancellationRequested` *属性返回 false，或者异常的令牌与任务的令牌不匹配，则* `OperationCanceledException` *会被视为普通异常，导致任务转换为* `Faulted` *状态。其他异常的存在也会导致任务转换为* `Faulted` *状态。*

## 监控任务取消

你注意到演示 7 和演示 8 的输出了吗？在这两种情况下，你都看到了以下行：`正在取消打印活动。`。我在取消操作之前使用这行代码来监控被取消的任务。有趣的是，还有其他替代方法。让我们看看其中一些。

### 使用 Register

你可以订阅事件通知。例如，在以下代码中，我注册了一个委托，当令牌被取消时会调用该委托：

```
token.Register(
() =>
{
WriteLine("正在取消打印活动。[使用事件订阅]");
// 如果你想，可以执行其他操作
}
);
```

### 使用 WaitHandle.WaitOne

让我再展示一种方法，它比前一种相对复杂。不过，这也会让你了解如何监控任务取消。文档对 `WaitHandle` 的 `WaitOne` 方法描述如下（参见 [`https://learn.microsoft.com/en-us/dotnet/api/system.threading.waithandle.waitone?view=net-8.0`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.waithandle.waitone%253Fview%253Dnet-8.0)）：

> *阻塞当前线程，直到当前* [*WaitHandle*](https://learn.microsoft.com/en-us/dotnet/api/system.threading.waithandle%253Fview%253Dnet-7.0) *收到信号。*

`WaitOne` 方法有许多重载。在接下来的演示中，我将向你展示最简单的形式，它不需要你传递任何参数。基本思想是当前线程将考虑一个令牌并等待，直到有人取消它。一旦有人调用取消，阻塞的函数调用就会被释放。这就是为什么我可以从调用线程启动另一个任务，如下所示：

```
Task.Run(
() =>
{
token.WaitHandle.WaitOne();
WriteLine("正在取消打印活动。[使用 WaitHandle]");
// 如果你想，可以执行其他操作
}
);
```

注意，这类似于订阅事件通知，因为这里你也是在等待取消发生。这就是为什么我在这个代码块中写了类似的语句。

## 演示 9

现在是另一个演示，我将向你展示两种监控取消操作的方法。注意粗体显示的关键变化：

```
using static System.Console;
WriteLine("监控取消操作。");
var tokenSource = new CancellationTokenSource();
var token = tokenSource.Token;
token.Register(
() =>
{
WriteLine("正在取消打印活动。[使用事件订阅]");
// 如果你想，可以执行其他操作
}
);
var printTask = Task.Run
(
() =>
{
// 一个运行 100 次的循环
for (int i = 0; i < 100; i++)
{
// 模拟一些工作
}
}
);
Task.Run(
() =>
{
token.WaitHandle.WaitOne();
WriteLine("正在取消打印活动。[使用 WaitHandle]");
// 如果你想，可以执行其他操作
}
);
WriteLine("输入 c 取消任务。");
char ch = ReadKey().KeyChar;
if (ch.Equals('c'))
{
WriteLine("\n 已请求取消任务。");
tokenSource.Cancel();
}
// 等待任务完成执行
while (!printTask.IsCompleted) { }
WriteLine($"printTask 的最终状态是：{printTask.Status}");
WriteLine("主线程结束。");
```

## 输出

以下是一些示例输出。注意粗体显示的变化。

```
监控取消操作。
输入 c 取消任务。

c
已请求取消任务。
正在取消打印活动。[使用 WaitHandle]
正在取消打印活动。[使用事件订阅]
printTask 的最终状态是：Canceled
主线程结束。
```

## 取消子任务

我假设你现在已经理解了任务取消。我想提醒你，第 1 章中的演示 8 展示了如何取消子任务以回答 Q1.8。这就是为什么我在这里不再重复讨论。

## 问答环节

**Q2.6 我理解为了提供取消支持，我需要创建一个 `CancellationTokenSource` 实例并从中获取一个令牌。但是，我可能需要在程序中支持多种取消策略。如何实现这个概念？**

好问题。你可能需要处理多个令牌。接下来的演示会给你一些启发。

## 管理多个取消令牌

应用程序确实可能因各种原因被取消。在这种情况下，你可以使用多个令牌并提供必要的逻辑。在此上下文中，你可以使用 `CreateLinkedTokenSource` 方法。让我们看一个示例。

在下面的演示中，你将看到两个不同的令牌，如下所示：

```
var normalCancellation = new CancellationTokenSource();
var tokenNormal = normalCancellation.Token;
var unexpectedCancellation = new CancellationTokenSource();
var tokenUnexpected = unexpectedCancellation.Token;
```

创建令牌后，我将它们传递给 `CreateLinkedTokenSource` 方法，如下所示：

```
var compositeToken = CancellationTokenSource.
CreateLinkedTokenSource(tokenNormal,tokenUnexpected);
```

其思路是，你可以使用 `normalCancellation` 或 `unexpectedCancellation` 来触发取消。

你可能会注意到 `CreateLinkedTokenSource` 方法有不同的重载，如果需要，你可以传递更多令牌。请记住，核心思想是相同的：你可以取消其中任何一个令牌，以使最终任务状态变为 `Canceled`。

## 演示 10

在下面的程序中，用户可以触发正常取消。但你也可以观察到意外/紧急取消。为了模拟紧急取消，我依赖于生成的随机数。如果数字是 5，则会触发意外取消。以下是演示此想法的完整程序：

# 组织异常和取消

在第 1 章中，你了解到任务有三种可能的最终状态：`RanToCompletion`、`Canceled` 和 `Faulted`。在本章中，你学习了取消和异常（特别是，我们讨论了 `AggregateException` 和 `OperationCanceledException`）。然而，到目前为止，我在不同的部分讨论了异常和取消。这就是为什么在讨论取消时没有出现典型的 `try-catch` 块。但典型的软件必须为异常和取消做好准备。所以，是时候将所有知识整合到一个地方了。让我们分析一些案例研究。

## 案例研究 1：使用 Wait()

以下程序模拟了资金转账过程。它还在输出中显示进度状态。为简化起见，我们假设一次资金转账需要五秒钟。因此，每过一秒，我将进度状态增加 20%。

在接下来的程序中，有一个 `try` 块，后面跟着两个 `catch` 块。为什么？我不想在单个 `catch` 块中捕获所有异常，而是希望使用单独的 `catch` 块来处理异常和取消的可能场景。其中一个 `catch` 块处理 `AggregateException`，另一个 `catch` 块处理 `OperationCanceledException`。

### 演示 11

以下是完整的程序：

```csharp
using static System.Console;
WriteLine("Handling cancellations and exceptions.");
CancellationTokenSource cts = new();
CancellationToken token = cts.Token;
var transferMoney = Task.Run(
() =>
{
    WriteLine($"Initiating the money transfer.");
    int progressBar = 0;
    WriteLine("Press c to cancel within 5 sec.");
    // Assuming the task will take 5 seconds.
    // So, after every second, we'll increase
    // the progress by 20%
    for (int i = 0; i < 5; i++)
    {
        Thread.Sleep(1000);
        progressBar += 20;
        WriteLine($"Progress: {progressBar}%");
        token.ThrowIfCancellationRequested();
    }
    return $"Money transfer completed successfully. Progress: {progressBar}%";
}, token);

WriteLine("Press 'c' to cancel the task, or any other key for normal execution.");
char ch = ReadKey().KeyChar;
if (ch.Equals('c'))
{
    cts.Cancel();
}

try
{
    transferMoney.Wait();
}
catch (AggregateException ae)
{
    ae.Handle(e =>
    {
        WriteLine($"Caught error:  {e.Message}");
        return true;
    });
}
catch (OperationCanceledException oce)
{
    WriteLine($"Caught error due to cancellation: {oce.Message}");
}

if (transferMoney.Status == TaskStatus.RanToCompletion)
{
    WriteLine(transferMoney.Result);
}
WriteLine($"Current status: {transferMoney.Status}");
WriteLine("Thank you, visit again!");
```

### 输出

让我展示一些可能的输出。请注意这些输出中以粗体显示的重要行。

**情况 1：** 在这种情况下，你不取消任务。以下是示例输出：

```
Handling cancellations and exceptions.
Press 'c' to cancel the task, or any other key for normal execution.
Press c to cancel within 5 sec.
Progress: 20%
Progress: 40%
Progress: 60%
Progress: 80%
Progress: 100%
Money transfer completed successfully. Progress: 100%
Current status: RanToCompletion
Thank you, visit again!
```

**情况 2：** 在这种情况下，你在任务完成前取消了任务。以下是示例输出：

```
Handling cancellations and exceptions.
Press 'c' to cancel the task, or any other key for normal execution.
Press c to cancel within 5 sec.
Progress: 20%
Progress: 40%
Caught error due to cancellation: A task was canceled.
Current status: Canceled
Thank you, visit again!
```

## 微软给 Visual Studio 用户的提示

如果你是 Visual Studio 用户，并且编写处理多个取消请求的程序，我希望你记住微软的以下提示（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/threading/how-to-listen-for-multiple-cancellation-requests`](https://learn.microsoft.com/en-us/dotnet/standard/threading/how-to-listen-for-multiple-cancellation-requests)）：

> *当启用“仅我的代码”时，Visual Studio 在某些情况下会在引发异常的行中断，并显示一条错误消息，提示“异常未被用户代码处理”。此错误是良性的。你可以按 F5 继续执行。*

它继续说道：

> *要防止 Visual Studio 在第一个错误处中断，只需在“工具”、“选项”、“调试”、“常规”下取消选中“仅我的代码”复选框。*

## 取消操作的监控

以下是监控取消操作的代码示例：

```csharp
using static System.Console;
WriteLine("Monitoring the cancellation operation.");
var normalCancellation = new CancellationTokenSource();
var tokenNormal = normalCancellation.Token;
var unexpectedCancellation = new CancellationTokenSource();
var tokenUnexpected = unexpectedCancellation.Token;
tokenNormal.Register(
    () =>
    {
        WriteLine(" Processing a normal cancellation.");
        // Do something else, if you want
    }
);
tokenUnexpected.Register(
    () =>
    {
        WriteLine(" Processing an unexpected cancellation.");
        // Do something else, if you want
    }
);
var compositeToken = CancellationTokenSource.CreateLinkedTokenSource(
    tokenNormal,
    tokenUnexpected
);
var printTask = Task.Run
(
    () =>
    {
        // A loop that runs 100 times
        for (int i = 0; i < 100; i++)
        {
            compositeToken.Token.ThrowIfCancellationRequested();
            WriteLine($"{i}");
            // Imposing sleep to make some delay
            Thread.Sleep(500);
        }
    }, compositeToken.Token
);
int random = new Random().Next(1, 6);
// A dummy logic to mimic an emergency cancellation
if (random == 5)
    unexpectedCancellation.Cancel();
else
{
    WriteLine("Enter 'c' for a normal cancellation ");
    char ch = ReadKey().KeyChar;
    if (ch.Equals('c'))
    {
        WriteLine("\nTask cancellation requested.");
        normalCancellation.Cancel();
    }
}
// Wait till the task finishes the execution
while (!printTask.IsCompleted) { }
WriteLine($"The final status of printTask is: {printTask.Status}");
WriteLine("End of the main thread.");
```

### 输出

以下是用户按下 C 模拟正常取消后的一些示例输出：

```
Monitoring the cancellation operation.
Enter 'c' for a normal cancellation

c
Task cancellation requested.
Processing a normal cancellation.
The final status of printTask is: Canceled
End of the main thread.
```

以下是触发紧急取消时的一些示例输出：

```
Monitoring the cancellation operation.

Processing an unexpected cancellation.
The final status of printTask is: Canceled
End of the main thread.
```

## 处理取消和异常

```
Handling cancellations and exceptions.
Initiating the money transfer.
Press c to cancel within 5 sec.
Progress:20%
Progress:40%
Progress:60%
Progress:80%
Progress:100%
The money transfer is completed.
Current status: RanToCompletion
Thank you, visit again!
```

## 情况 2：取消任务

以下是当你尝试取消任务时程序的一些示例输出：

```
Handling cancellations and exceptions.
Initiating the money transfer.
Press c to cancel within 5 sec.
Progress:20%
Progress:40%
Progress:60%
c
Cancellation is requested.
Progress:80%
Caught error:  A task was canceled.
Current status: Canceled
Thank you, visit again!
```

### 案例研究 2：使用 `Wait(token)`

让我们将上一个程序中的 `try` 块替换为以下代码：

```
// 之前的代码没有变化
try
{
//transferMoney.Wait();
transferMoney.Wait(token);
// 其余代码没有变化
```

让我们执行这个修改后的程序，并再次分析之前的案例。首先，如果你不取消任务，你将不会观察到输出有任何变化。但是，如果你发起取消操作，就会有一些不同之处。让我展示一些示例输出：

```
处理取消和异常。
发起转账。
请在 5 秒内按 c 取消。
进度：20%
进度：40%
进度：60%
c
已请求取消。
因取消而捕获错误：操作已取消。
当前状态：Running
谢谢，欢迎再次光临！
```

你可以看到，这次 `AggregateException` 的 `catch` 块无法捕获 `OperationCanceledException`；这就是为什么我在这个程序中使用了两个不同的 `catch` 块。

#### 问答环节

**问 2.7 为什么之前的输出显示最终状态是 `Running` 而不是 `Canceled`？**

`Wait(token)` 与 `Wait()` 不同。对于 `Wait(token)`，如果在任务完成前取消了取消令牌，则等待会终止。在这种情况下，主线程提前退出了。因此，要查看任务的最终状态为 `Canceled`，你可以在以下位置引入以下代码（以粗体显示）：

```
// 之前的代码没有变化。
// 等待任务执行完毕
while (!transferMoney.IsCompleted) { }
WriteLine($"当前状态：{transferMoney.Status}");
// 其余代码没有变化。
```

以下是此更改后的一些示例输出：

```
处理取消和异常。
发起转账。
请在 5 秒内按 c 取消。
进度：20%
进度：40%
进度：60%
c
已请求取消。
因取消而捕获错误：操作已取消。
进度：80%
支付处理状态：Canceled
谢谢，欢迎再次光临！
```

**注意点**

当你仔细研究时，你会发现 `Wait()` 只能抛出 `AggregateException`，而 `Wait(CancellationToken cancellationToken)` 是可取消的，并且可以引发 `OperationCanceledException`。如果感兴趣，你可以在 [https://stackoverflow.com/questions/77833724/why-the-catch-block-of-aggregateexception-was-not-sufficient-to-handle-cancellat/77833858#77833858](https://stackoverflow.com/questions/77833724/why-the-catch-block-of-aggregateexception-was-not-sufficient-to-handle-cancellat/77833858%252377833858) 上查看关于此主题的讨论。

## 处理 I/O 密集型任务

除了运行基本任务外，有时你还需要运行一个额外的任务来监控整体活动。在后续阶段，你可以提供一个选择：用户是否希望检索活动的详细信息。在传统场景中，用户提供一些特定的输入来了解详细信息。你可能会认为这是一个常见的活动。等等！还有更多内容：由于这完全取决于用户的选择，你希望在不阻塞当前线程的情况下运行这个额外的任务。你能设计这样的应用程序吗？下一节将向你展示一种实现策略。

### 使用 `TaskCompletionSource`

你可以考虑使用 `TaskCompletionSource<TResult>` 类来实现这个想法。使用它，你可以为任何将在未来完成的操作创建一个任务。微软对此类的描述如下（参见 [https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.taskcompletionsource-1?view=net-8.0](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.taskcompletionsource-1%253Fview%253Dnet-8.0)）：

> *表示未绑定到委托的* `Task<TResult>` *的生产者端，通过* `Task` *属性提供对消费者端的访问。*

更具体地说，在幕后，使用这个类，你可以获得一个“从属”任务，你可以在操作完成（或出错）时手动驱动它。对于这种类型的 I/O 密集型工作来说，它非常理想，因为你可以获得使用任务的所有好处，而无需阻塞调用线程。

现在的问题是：你如何使用这个类？首先，你需要实例化它。一旦你实例化这个类，你将获得一些内置方法，这些方法可以满足你的需求。图 2-4 显示了 Visual Studio 中此类的详细信息。

![](img/617342_1_En_2_Fig4_HTML.jpg)

图 2-4

`TaskCompletionSource` 类详细信息

在你查看代码示例之前，我建议你注意以下几点：

*   图 2-4 确认方法名称以 `Set` 或 `TrySet` 开头。第一类返回 `void`，第二类返回 `bool`。

*   当你调用这些方法中的任何一个时，任务会进入以下最终状态之一：`RanToCompletion`、`Faulted` 或 `Canceled`。

*   你应该只调用第一类方法（即方法名称以单词 `Set` 开头的方法）一次；否则，你会看到异常。

为了说明上一点，让我给你举个例子：在接下来的程序中，有一个名为 `Job` 的自定义类。我创建了它的一个实例，称为 `job`，并在任务定义中按如下方式使用它（注意 `SetResult` 方法只被调用了一次）：

### 演示 12

```csharp
var backgroundTask = Task.Run(
() =>
{
// 此行之前的一些其他代码未显示
// 以聚焦于讨论的主要观点
// taskCompletionSource.SetResult(job);
// 现在下面这行代码将导致异常
// taskCompletionSource.SetResult(job);
});
```

现在，如果你取消注释前面代码中被注释掉的行，并等待此任务完成（例如，使用 `backgroundTask.Wait();` 这行代码），你将在最终输出中看到以下异常：

```
未处理的异常。System.AggregateException：发生一个或多个错误。（尝试将任务转换为最终状态，但任务已经完成。）
// 其余详细信息未显示
```

为了避免这种错误，我更喜欢使用 `TrySetResult` 方法而不是 `SetResult` 方法。原因很明显：它返回一个布尔值，即 `true` 或 `false`。

**注意**

在 `Demo12_UsingTaskCompletionSource` 项目中，我将错误的代码块保留为注释代码，供你实验/参考。你可以从 Apress 网站下载它。

要理解以下演示，请先了解以下几点：

*   该程序中有一个 `Job` 类。要创建它的实例，我需要传递一个作业标识号和执行者的名称。对我来说，传递执行者名称是可选的。

*   在程序开始时，我创建了一个名为 `taskCompletionSource` 的 `TaskCompletionSource<Job>` 类的实例。因此，我可以在后续阶段使用它的 `Task` 属性。

*   此应用程序的用户可以通过输入字符 `y` 来获取已创建的 `Job` 实例的详细信息。在这种情况下，结果将通过一个名为 `backgroundTask` 的任务来收集，该任务会完成 `taskCompletionSource.Task`。

*   如果用户输入任何其他字符，程序将完成执行，而不会显示作业详细信息。

现在让我们看看完整的程序：

```csharp
using static System.Console;
TaskCompletionSource taskCompletionSource = new();
Task collectInfoTask = taskCompletionSource.Task;
WriteLine($"开始处理一个作业。");
Job job = new(1)
{
Executor = "Roy"
};
// 如果需要，可以在此处执行其他操作
// 启动一个后台任务，该任务将完成
// taskCompletionSource.Task
var backgroundTask = Task.Run(
() =>
{
WriteLine(" 在设置结果之前监控活动。");
// 在设置结果之前强制延迟一段时间，以模拟真实场景
Thread.Sleep(3000);
bool setResultStatus= taskcompletionSource.TrySetResult(job);
});
// 强制延迟，以便后台任务能在执行其余代码之前开始运行
Thread.Sleep(1000);
WriteLine("按 'y' 键获取详细信息。");
var input = ReadKey();
if (input.KeyChar == 'y')
{
WriteLine(collectInfoTask.Result);
// 等同于：
// WriteLine(taskCompletionSource.Task.Result);
}
WriteLine("\n 谢谢！");
internal class Job
{
public int JobNumber { get; init; }
public string Executor { get; set; }
public Job(int jobNumber, string executor = "Anonymous")
{
JobNumber = jobNumber;
Executor = executor;
}
public override string ToString() =>
$"\n{Executor} 执行了作业编号 {JobNumber}";
}
```

### 输出

以下是示例输出：

```
情况-1（用户选择查看详情）：
开始处理一个作业。
在设置结果之前监控活动。
按 'y' 键获取详细信息。
y
Roy 执行了作业编号 1
谢谢！
情况-2（用户未选择查看详情）：
开始处理一个作业。
在设置结果之前监控活动。
按 'y' 键获取详细信息。
n
谢谢！
```

### 问答环节

**问 2.8 我看到您同时使用了属性和构造函数来实例化一个 `Job` 实例。这种设计背后有什么特殊原因吗？**

是的。您确实可以选择其中任何一种。但请注意，在此示例中我使用了 `init` 访问器。关于这个访问器，微软是这样说的（参见 [`https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/init`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/init)）：

> *在 C# 9 及更高版本中，`init` 关键字定义了属性或索引器中的访问器方法。仅限 `init` 的 setter 仅在对象构造期间为属性或索引器元素赋值。这强制了不可变性，因此一旦对象被初始化，就不能再更改*。

这就是为什么在此程序中作业编号无法更改，但其执行者可以重新分配的原因。通过固定特定作业的作业编号，我促进了不可变性。在多线程环境中，促进不可变性是一个好主意。

**问 2.9 不可变性如何适应多线程编程环境？**

不可变类型是线程安全的。它们可以防止由隐式依赖、破坏性更新和状态突变引起的讨厌的错误。因此，在多线程环境中，它们能让你的编程生活更轻松。

此外，不可变类型还可以帮助你避免副作用和时间耦合。当然，我在这本书中并没有专注于函数式编程。所以，对于简单的演示，我并不关心这些。我只是想通过这个程序让你记住这些要点。

## 练习

通过尝试以下练习来检验你的理解：

**提醒**

正如之前对第 1 章的练习所说，对于所有代码示例，Visual Studio 中启用了隐式全局使用设置。这就是为什么你不会看到我提及一些默认可用的其他命名空间。你可以放心地假设所有其他必要的命名空间对这些代码段都是可用的。同样的说明也适用于本书中的所有练习。

**E2.1** 如果你执行以下代码，你能预测输出吗？

```csharp
using static System.Console;
WriteLine("练习 2.1");
try
{
int b = 0;
Task value = Task.Run(() => 10 /b);
}
catch (Exception e)
{
WriteLine($"捕获到错误：{e.Message}");
}
WriteLine("结束");
```

**E2.2** 如果你执行以下代码，你能预测输出吗？

```csharp
using static System.Console;
WriteLine("练习 2.2");
try
{
int b = 0;
Task value = Task.Run(() => 10 / b);
WriteLine(value.Result);
}
catch (Exception e)
{
WriteLine($"遇到 {e.GetType()}");
}
WriteLine("结束");
```

**E2.3** 如果你执行以下代码，你能预测输出吗？

```csharp
using static System.Console;
WriteLine("练习 2.3");
try
{
var task1 = Task.Run(
() => throw new InvalidDataException("无效数据"));
var task2 = Task.Factory.StartNew(
() => throw new OutOfMemoryException("内存不足"));
Task.WaitAll(task1, task2);
}
catch (AggregateException ae)
{
foreach (Exception e in ae.InnerExceptions)
{
WriteLine($"捕获到错误：{e.Message}");
}
}
```

**E2.4** 如果你执行以下代码，你能预测输出吗？

## E2.5
如果你执行以下代码，你能预测输出吗？

```csharp
using static System.Console;
WriteLine("练习 2.5 和练习 2.6");
try
{
    DoSomething();
}
catch (AggregateException ae)
{
    ae.Handle(
        e =>
        {
            WriteLine($"在主方法中捕获到：{e.Message}");
            return true;
        }
    );
}

static void DoSomething()
{
    try
    {
        var task1 = Task.Run(() => throw new
            InvalidDataException("无效数据"));
        var task2 = Task.Run(() => throw new
            OutOfMemoryException("内存不足"));
        // 用于练习 2.5
        Task.WaitAll(task1, task2);
        // 用于练习 2.6
        // task1.Wait();
        // task2.Wait();
    }
    catch (AggregateException ae)
    {
        ae.Handle(
            e =>
            {
                if (e is InvalidDataException)
                {
                    WriteLine($"在 DoSomething 中捕获到：
                        {e.Message}");
                    return true;
                }
                else
                {
                    return false;
                }
            }
        );
    }
}
```

## E2.6
当你将以下行替换为上一个程序中的以下行时，预测输出：

```csharp
Task.WaitAll(task1, task2);
```

替换为：

```csharp
task1.Wait();
task2.Wait();
```

## E2.7
如果你执行以下代码，你能预测输出吗？

```csharp
using static System.Console;
WriteLine("练习 2.7");
try
{
    var task1 = Task.Run(() => throw new
        InvalidOperationException("无效操作"));
    var task2 = Task.Run(() => throw new
        OutOfMemoryException("内存不足"));
    Task.WaitAny(task1, task2);
    WriteLine("结束");
}
catch (AggregateException ae)
{
    ae.Handle(e =>
    {
        if (e is InvalidOperationException |
            e is OutOfMemoryException
        )
        {
            WriteLine($"捕获到错误：{e.Message}");
            return true;
        }
        return false;
    }
    );
}
```

## E2.8
如果你执行以下代码，你能预测输出吗？

```csharp
using static System.Console;
WriteLine("Exercise 2.8");
try
{
    var someTask = Task.Run(() => throw new
        InvalidOperationException("invalid operation")
        { Source = "Task1"});
    // 留出一些时间，让任务能够启动并运行
    while (someTask.Status != TaskStatus.Running)
    {
        Thread.Sleep(10);
    }
    // 现在等待状态变化
    while (someTask.Status == TaskStatus.Running)
    {
        Thread.Sleep(10);
    }
    WriteLine($"SomeTask 的状态: {someTask.Status}");
    WriteLine("应用程序在此处结束。");
}
catch (AggregateException ae)
{
    ae.Handle(e =>
    {
        if (e is InvalidOperationException )
        {
            WriteLine($"捕获到错误: {e.Message} Source=
                {e.Source}");
            return true;
        }
        return false;
    }
    );
}
```

## E2.9
如果你执行以下代码，能否预测输出结果？

```csharp
using static System.Console;
var tokenSource = new CancellationTokenSource();
var token = tokenSource.Token;
var printTask = Task.Run
(
    () =>
    {
        int i = 0;
        while (i != 10)
        {
            if (token.IsCancellationRequested)
            {
                WriteLine("正在取消打印活动。");
                return;
            }
            // 如果需要，执行一些工作。
            Thread.Sleep(1000);
            i++;
        }
    }, token
);
Thread.Sleep(500);
WriteLine("任务取消已发起。");
tokenSource.Cancel();
// 等待任务执行完毕
while (!printTask.IsCompleted) { }
WriteLine($"printTask 的最终状态为: {printTask.Status}");
WriteLine("主线程结束。");
```

## E2.10
在上一道练习题中，如果你将以下代码段：

```csharp
if (token.IsCancellationRequested)
{
    WriteLine("正在取消打印活动。");
    return;
}
```

替换为下面这一行：

```csharp
token.ThrowIfCancellationRequested();
```

输出结果会发生变化吗？

## E2.11
以下程序创建了一个父任务和一个嵌套任务。如果你快速输入 `C`，它还可以取消嵌套任务。检查你是否能预测输出结果。

# 第二章 任务编程（续）

## 总结

本章继续讨论了任务编程，但这次的重点是通过不同的示例和案例研究来处理各种特殊场景。简而言之，它回答了以下问题：

- 如何在并行编程环境中处理异常？
- 如何在并行编程环境中支持取消操作？
- 如何在应用程序中监控取消操作？
- 如何使用 `TaskCompletionSource` 类管理一些 I/O 密集型任务？

## 练习题解答

以下是本章练习题的示例解答集。

### E2.1

该程序产生以下输出：

```
Exercise 2.1
End
```

**附加说明：** 你没有观察到异常，因为主线程没有遇到该异常；它是由主线程创建的任务遇到的。我通过演示 2 和演示 3 介绍了这个主题。

### E2.2

这次你会看到异常名称。你可能会注意到，你看到的不是 `System.DivideByZeroException`，而是 `System.AggregateException`，如下所示：

```
Exercise 2.2
Encountered with System.AggregateException
End
```

### E2.3

该程序产生以下输出：

```
Exercise 2.3
Caught error: invalid data
Caught error: insufficient memory
```

### E2.4

对语句 `task1.Wait();` 的调用导致了 `InvalidDataException`。结果，控制权离开了 `try` 块，并产生以下输出：

```
Exercise 2.4
Caught error: invalid data
```

### E2.5

该程序产生以下输出：

```
Exercise 2.5 and Exercise 2.6
Caught inside DoSomething: invalid data
Caught inside main: insufficient memory
```

### E2.6

该程序产生以下输出（如有需要，请参阅 E2.4 的解释）：

```
Exercise 2.5 and Exercise 2.6
Caught inside DoSomething: invalid data
```

### E2.7

该程序产生以下输出：

```
Exercise 2.7
End
```

你可能想知道为什么在输出中没有看到任务的异常。这是因为当你使用 `WaitAny` 方法时，任务的异常不会传播到 `AggregateException`。我鼓励你阅读 Stephen Clearly 在 [`https://blog.stephencleary.com/2014/10/a-tour-of-task-part-5-wait.html`](https://blog.stephencleary.com/2014/10/a-tour-of-task-part-5-wait.html) 上的博客文章，该文章总结了 `WaitAny`、`Wait` 和 `WaitAll` 之间的区别如下：

> *WaitAny* *的语义与* *WaitAll* *和* *Wait* *略有不同：* *WaitAny* *仅仅等待第一个任务完成。它不会将该任务的异常传播到* *AggregateException* *中。相反，任何任务失败都需要在* *WaitAny* *返回后进行检查。* *WaitAny* *在超时时会返回 -1，如果等待被取消，则会抛出 OperationCanceledException。*

### E2.8

该程序可能产生以下输出：

```
Exercise 2.8
SomeTask's status: Faulted
The application ends here.
```

**然而，你可能还会注意到程序卡住不动了**。这是为什么？请注意，当你评估以下条件时，任务可能不处于 `Running` 状态（例如，它可能处于 `WaitingForActivation` 状态）：

```
// 留出一些时间，以便任务能够启动并运行
while (someTask.Status != TaskStatus.Running)
{
    Thread.Sleep(10);
}
```

但在循环内部调用 `Sleep` 方法时，此时任务可能已经从 `Running` 状态转换到某个终止状态。结果，程序就会卡在这里。

这就是为什么为了获得一致的输出，你应该将以下代码段：

```
// 留出一些时间，以便任务能够启动
// 并运行（程序可能卡在这里）
while (someTask.Status != TaskStatus.Running)
{
    Thread.Sleep(10);
}
// 现在等待状态改变
while (someTask.Status == TaskStatus.Running)
{
    Thread.Sleep(10);
}
```

替换为以下代码：`while (!someTask.IsCompleted) { }`

注意

我之前已经提到过，你应该避免在生产代码中使用这种轮询方式，因为它效率低下。

### E2.9

以下是可能的输出：

```
Task cancellation initiated.
Cancelling the print activity.
The final status of printTask is: RanToCompletion
End of the main thread.
```

### E2.10

这一次，最终的任务状态应该显示为 `Canceled`。以下是示例输出：

### E2.12

如果你执行以下代码，能否预测输出结果？

```
using static System.Console;
TaskCompletionSource tcs = new();
int value = 10;
var task1=Task.Run(() => value++);
Thread.Sleep(1000);
var task2=Task.Run(() =>
{
    Thread.Sleep(2000);
    tcs.SetResult(value*10);
}
);
Thread.Sleep(1000);
WriteLine($"最终结果是:{tcs.Task.Result}");
```

### E2.13

在第一章 1 中你解决了练习题 1.6。既然你已经学习了如何实现异常和取消场景，你能在这些场景下解决那道练习题吗？

### E2.11

```csharp
using static System.Console;
WriteLine("Exercise 2.11");
var tokenSource = new CancellationTokenSource();
var token = tokenSource.Token;
var parent = Task.Factory.StartNew(
    () =>
    {
        var finalResult = string.Empty;
        try
        {
            if (token.IsCancellationRequested)
            {
                finalResult = "在父任务开始之前已提出取消请求。";
                token.ThrowIfCancellationRequested();
            }
            WriteLine("父任务已启动。");
            // 创建一个嵌套任务
            var child = Task.Factory.StartNew(
                () =>
                {
                    WriteLine("嵌套任务已启动。");
                    for (int i = 0; i < 10; i++)
                    {
                        token.ThrowIfCancellationRequested();
                        WriteLine($"\t 嵌套任务 打印:{i}");
                        Thread.Sleep(100);
                    }
                    return "嵌套任务也已结束。";
                }, token);
            finalResult = "父任务：已完成。附加信息：无。";
            // 用嵌套任务的结果更新最终结果
            finalResult = $"父任务：已完成。\t 附加信息：{child.Result} ";
        }
        catch (AggregateException ae)
        {
            foreach (Exception e in ae.InnerExceptions)
            {
                WriteLine($"捕获到错误: {e.Message}");
            }
        }
        catch (OperationCanceledException oce)
        {
            WriteLine($"错误: {oce.Message}");
        }
        return finalResult;
    });
WriteLine("输入 c 以取消嵌套任务。");
char ch = ReadKey().KeyChar;
if (ch.Equals('c'))
{
    WriteLine("\n 已请求取消任务。");
    tokenSource.Cancel();
}
WriteLine($"状态: {parent.Result}");
WriteLine("主线程结束。");
```

# 练习解答

## E2.11

你已经知道，这个程序创建了一个父任务和一个嵌套任务。它还允许你快速输入 C 来取消嵌套任务。因此，你可能会看到不同的输出。例如，如果你不打算取消嵌套任务，并在最后按下 Enter 键，你会看到以下输出：

```
Exercise 2.11
Enter c to cancel the nested task.
The parent task has started.
The nested task has started.
The nested task prints:0
The nested task prints:1
The nested task prints:2
The nested task prints:3
The nested task prints:4
The nested task prints:5
The nested task prints:6
The nested task prints:7
The nested task prints:8
The nested task prints:9
Status: Parent task: completed.  Additional info: The nested task has finished too.
End of the main thread.
```

另一方面，根据取消的时间点，你可能会得到不同的输出。例如，如果你在应用程序刚开始时就按下 C，你会看到以下内容：

```
Exercise 2.11
Enter c to cancel the nested task.
c
Task cancellation requested.
Error: The operation was canceled.
Status: The cancellation request is raised before the start of the parent task.
End of the main thread.
```

否则，你可能会看到类似下面的内容：

```
Exercise 2.11
Enter c to cancel the nested task.
The parent task has started.
The nested task has started.
The nested task prints:0
The nested task prints:1
The nested task prints:2
The nested task prints:3
c
Task cancellation requested.
Caught error: A task was canceled.
Status: Parent task: completed. Additional info: n/a.
End of the main thread.
```

## E2.12

你应该会看到以下输出：

```
The final result is: 110
```

**提示**：请注意，`task1` 将初始值更新为 11，但 `task2` 进一步将其设置为 11*10=110。放置 `Sleep` 语句是为了保持求值顺序。

## E2.13

这个练习就留给你自己了。祝你好运！