# 4. 使用并行循环

C# 开发者对使用 `foreach` 和 `for` 循环非常熟悉。通过使用这些迭代语句，我们可以重复执行一条语句或一个语句块。本章主要关注它们的并行版本。同时，它还将帮助你尝试支持并行编程的类似结构。

## 回顾顺序循环

在讨论并行循环之前，让我们分析一个通常需要使用循环的常见场景。例如，给定代码 `List<int> numbers = Enumerable.Range(1, 10).ToList();`，你能将每个数字增加 100 并显示结果吗？是的，你可以通过多种方式实现。例如，你可以使用以下三种方法中的任何一种。

在第一种方法中，你使用 `foreach` 循环，如下所示：

```
// 方法：1
foreach (int i in numbers)
{
WriteLine($"数字:{i}, 增加后的数字: {i + 100}");
}
```

如果你是 `for` 循环的爱好者，你可以编写如下代码（尽管可读性不如前一种）：

```
// 方法：2
for (int i = 0; i < numbers.Count; i++)
{
WriteLine($"数字:{numbers[i]}, 增加后的数字: {numbers[i] + 100}");
}
```

如果你喜欢函数式编程风格，你也可以编写以下等效代码：

```
// 方法：3
Numbers
.ForEach
(
i => WriteLine($"数字:{i}, 增加后的数字: {i + 100}")
);
```

我已经展示了如何在这些方法中使用 `foreach` 循环、`for` 循环和 `Foreach` 函数。但请注意，每种方法都遵循顺序执行。

## 尝试并行循环

如果数据集很小，顺序处理数据影响不大。但是，如果你需要循环处理大量数据，坚持使用顺序方法并非明智之举。原因显而易见：它非常耗时。因此，为了加快速度，你可能希望通过将数据集分成几个部分并并行执行这些部分来实现并行性。不过，好消息是，你拥有内置结构来支持 `For` 和 `ForEach` 的并行版本。

### 介绍 Parallel 类

`Parallel` 类就是为了提供这些支持而设计的。让我们来研究一下这个类。如果你输入 `Parallel` 并添加一个点，你将看到图 4-1 中的屏幕。

![](img/617342_1_En_4_Fig1_HTML.jpg)

Java 中 Parallel 类的截图。它包含诸如 for、for each、equals、for async、for each async 和 invoke 等方法。其中 For 方法被高亮显示。

图 4-1

Parallel 类的方法

图 4-1 向你展示了 `Parallel` 类中存在以下方法：`For`、`ForEach`、`ForAsync`、`ForEachAsync` 和 `Invoke`。这些是本章我们将重点介绍的方法。由于我还没有讨论 `async` 和 `await` 关键字，因此在本章中，我们将涵盖以下内容：

*   `Parallel.ForEach`（这是 C# `foreach` 循环的并行等效项）

*   `Parallel.For`（这是 C# `for` 循环的并行等效项）

*   `Parallel.Invoke`（它并行执行一个委托数组）

要点记忆

在并行编程的上下文中，一些术语经常出现在不同的书籍、博客和/或文章中。如果你不了解这些术语，理解主题或参与讨论论坛可能会很困难。显然，一旦你读完这本书，你将对其中许多术语有相当清晰的认识。现在，让我提醒（或介绍）你几个常见术语：你已经在第 1 章和第 2 章中看到了任务并行结构。现在你将看到数据并行性。任务并行库 (TPL) 通过 `System.Threading.Tasks.Parallel` 类支持数据并行性。`Parallel` 类与这些任务并行结构一起被称为任务并行库 (TPL)。在第 3 章中，你看到了并发集合，在第 5 章中，你将学习并行 LINQ (PLINQ)。在附录 A 中，我将讨论 PFX，它可以表示为 TPL + PLINQ + 并发集合。

### Parallel.ForEach

让我们从并行的 `ForEach` 开始。`Parallel` 类中的 `Foreach` 方法有许多重载（在撰写本文时，有 20 个重载）。考虑以下仅接受两个参数的版本：

```
public static ParallelLoopResult ForEach(
IEnumerable source,
Action body)
{
// 一些代码
}
```

因此，给定代码 `List<int> numbers = Enumerable.Range(1, 10).ToList();`，你现在可以使用 `foreach` 循环的并行版本显示数字，如下所示：

```
// 方法：4
Parallel.ForEach(
numbers,
i => WriteLine($"数字: {i}")
);
```

### Parallel.For

在撰写本文时，并行的 `for` 循环有 12 个重载。看一下以下形式：

```
public static ParallelLoopResult For(int fromInclusive,
int toExclusive, Action body)
{
// 一些代码
}
```

第一个参数表示起始点（包含），下一个参数用于终点（不包含）。例如，要显示 1 到 10 之间的数字，你可以编写以下代码：

```
// 方法：5
Parallel
.For
(
1,
11,
i => WriteLine($"数字: {i}")
);
```

#### 演示 1

让我们来看一个简单的演示。在回顾顺序方法时，我将数字从 1 递增到 10，每次增加 100。现在你已经看到了 `foreach` 和 `for` 循环的并行版本。让我们验证这些并行循环是否能为我们工作。在这个程序中，我还打印了任务 ID，以验证是否有不同的任务参与了这次计算。以下是完整的程序：

注意

在本演示中，我只向你展示了并行循环。不过，通过下载 `Demo1_WorkingOnParallelLoops` 项目，你也可以看到它们的顺序版本。我将它们都放在同一个地方，方便你参考。

```
using static System.Console;
List numbers = Enumerable.Range(1, 10).ToList();
#region Parallel loops
WriteLine("\nUsing Parallel ForEach");
// Approach: 4
Parallel.ForEach(
numbers,
i => WriteLine($"Number:{i}, Incremented number:{i + 100},
Id:{Task.CurrentId}")
);
WriteLine("Ending Parallel ForEach");
// Approach: 5
WriteLine("\nUsing Parallel For");
Parallel.For(
1,
numbers.Count + 1,
i => WriteLine($"Number:{i}, Incremented number:{i + 100},
Id:{Task.CurrentId}")
);
WriteLine("Ending Parallel For");
#endregion
```

#### 输出

以下是示例输出：

# Using Parallel ForEach

```
Number:7, Incremented number:107, Id:4
Number:5, Incremented number:105, Id:3
Number:1, Incremented number:101, Id:1
Number:2, Incremented number:102, Id:1
Number:4, Incremented number:104, Id:1
Number:8, Incremented number:108, Id:4
Number:6, Incremented number:106, Id:3
Number:3, Incremented number:103, Id:2
Number:9, Incremented number:109, Id:5
Number:10, Incremented number:110, Id:1
Ending Parallel ForEach
Using Parallel For
Number:3, Incremented number:103, Id:8
Number:9, Incremented number:109, Id:11
Number:10, Incremented number:110, Id:11
Number:2, Incremented number:102, Id:11
Number:6, Incremented number:106, Id:11
Number:4, Incremented number:104, Id:8
Number:7, Incremented number:107, Id:10
Number:1, Incremented number:101, Id:7
Number:5, Incremented number:105, Id:9
Number:8, Incremented number:108, Id:11
Ending Parallel For
```

## 分析

输出结果证实了以下特性：

*   不同的任务参与了此程序。

*   调用 `Parallel` 类的 `ForEach` 或 `ForAll` 方法会导致这些任务自动启动。

*   如果你持续执行此程序，你总会注意到应用程序只有在打印完这些数字后才会结束。这暗示了这些方法会阻塞，直到工作完成。

### Parallel.Invoke

`Parallel` 类还有另一个有用的方法，叫做 `Invoke`。文档说明如下（参见 [`https://learn.microsoft.com/en-us/previous-versions/msp-n-p/ff963549(v=pandp.10)?redirectedfrom=MSDN`](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/ff963549(v=pandp.10)%253Fredirectedfrom%253DMSDN)）：

> `Parallel.Invoke` 是并行任务模式最简单的表达方式。它会为其 `params` 数组参数列表中的每个委托方法创建新的并行任务。当所有任务都完成时，`Invoke` 方法返回。

在撰写本文时，`Invoke` 方法有两个重载。让我考虑以下这个：

```csharp
public static void Invoke(params Action[] actions)
```

看到这个定义，你就明白我们可以向 `Invoke` 方法传递可变数量的 `Action` 实例。让我创建三个这样的实例，并在下面的程序中传递它们。

#### 演示 2

以下是完整的演示：

```csharp
using static System.Console;
#region Parallel.Invoke
WriteLine("Using Parallel.Invoke method.");
Action greet = new(() => WriteLine($"Task {Task.CurrentId} says: Hello reader!"));
Action printMsg = new(() => WriteLine($"Task {Task.CurrentId} says: This is a beautiful day."));
Action suggest = new(() => WriteLine($"Task {Task.CurrentId} says: Relax now."));
Parallel.Invoke(greet,printMsg,suggest);
WriteLine("End Parallel.Invoke");
#endregion
```

#### 输出

以下是示例输出：

```
Using Parallel.Invoke method.
Task 3 says: Hello reader!
Task 1 says: This is a beautiful day.
Task 2 says: Relax now.
End Parallel.Invoke
```

#### 问答环节

**问 4.1 我看到任务 1 在任务 3 之后完成**。这是预期的行为吗？我还注意到你没有等待任务完成。这可以吗？**

是的。文档说明如下（参见 [`https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel.invoke?view=net-8.0`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel.invoke%253Fview%253Dnet-8.0)）：

> 此方法可用于执行一组操作，可能以并行方式执行。不保证操作的执行顺序，也不保证它们是否并行执行。此方法直到每个提供的操作都完成时才返回，无论完成是由于正常终止还是异常终止。

**问 4.2 在我看来，我可以创建单独的任务并等待它们完成执行，而不是使用 Parallel.Invoke**。这样对吗？**

很好的观察。文档确认了以下内容（参见 [`https://learn.microsoft.com/en-us/previous-versions/msp-n-p/ff963549(v=pandp.10)?redirectedfrom=MSDN`](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/ff963549(v=pandp.10)%253Fredirectedfrom%253DMSDN)）：

> 在内部，`Parallel.Invoke` 会创建新任务并等待它们。它使用 `Task` 类的方法来实现这一点。

如果你研究一下提到的链接，你就会明白我可以编写一个等效的程序，如下所示：

```csharp
using static System.Console;
Task greet2 = Task.Factory.StartNew(
() => WriteLine($"Task {Task.CurrentId} says: Hello reader!"));
Task printMsg2 = Task.Factory.StartNew(
() => WriteLine($"Task {Task.CurrentId} says: This is a beautiful day."));
Task suggest2 = Task.Factory.StartNew(
() => WriteLine($"Task {Task.CurrentId} says: Relax now."));
Task.WaitAll(greet2, printMsg2, suggest2);
```

但是，请注意，当你处理大量委托时，为每个委托创建单独的任务并进行管理并不是一个好主意。使用 `Parallel.Invoke` 可以帮到你！它在这些情况下也能高效工作。

**问 4.3 当我们使用顺序 for 循环时，步长不必是 1。例如，给定数字 0 到 50，我可以使用以下代码打印数字 0、5、10、15、…、45 和 50：**

```csharp
int step = 5;
for (int i = 0; i <= 50; i += step)
{
Write($"{i}\t");
}
```

**如何使用并行循环编写等效代码？**

你可以定义一个自定义方法。下面是一个使用名为 `InputDomain` 的自定义方法的示例代码片段，该方法可用于以首选步长（在此示例中为 5）遍历元素。

```csharp
static IEnumerable InputDomain(int start, int endInclusive, int stepCounter)
{
for (int i = start; i <= endInclusive; i += stepCounter)
{
yield return i;
}
}
```

有了这个函数，我现在可以使用 `Parallel.ForEach` 来打印数字，如下所示：

```csharp
Parallel.ForEach(
    InputDomain(0, 50, 5),
    i => Write($"{i}\t")
);
```

你可以下载项目 `Q&A_ParallelForWithCustomStep` 来执行完整的程序。以下是执行此代码生成的一些示例输出：

```
15     5      0      35     40     45     50     10     20     25     30
```

最后，你也可以使用以下代码获得等效的输出：

```csharp
Parallel.ForEach(
    Enumerable
        .Range(0, 11)
        .Select(i => i * 5),
    i => Write($"{i}\t")
);
```

## 并行执行的场景

并非所有场景都适合并行执行。例如，如果对一个较小的迭代次数执行并行 `for` 循环，或用它处理小数据集，你可能看不到性能提升。在这些情况下，你甚至可能注意到并行执行更慢。为了说明这一点，我们来分析以下案例研究。

### 案例研究 1

考虑数字 1 到 10。现在计算这些数字的平方并显示结果。让我们研究使用以下两种方式所花费的时间：

*   一个顺序的 `foreach` 循环，以及
*   一个并行的 `foreach` 循环

#### 演示 3

以下是一个示例程序：

```csharp
using System.Diagnostics;
using static System.Console;

WriteLine("检查顺序执行与并行执行。");
List<int> input = Enumerable.Range(1, 10).ToList();
ExecuteSequentialFor(input);
ExecuteParallelFor(input);

void ExecuteSequentialFor(List<int> numbers)
{
    Stopwatch sw = Stopwatch.StartNew();
    foreach (int i in numbers)
    {
        Write($"{i * i}\t");
    }
    sw.Stop();
    WriteLine($"\n 顺序执行(使用 foreach)时间: {sw.ElapsedMilliseconds} ms\n");
}

WriteLine("______________");

void ExecuteParallelFor(List<int> numbers)
{
    Stopwatch sw = Stopwatch.StartNew();
    Parallel.ForEach(
        numbers,
        i => Write($"{i * i}\t")
    );
    sw.Stop();
    WriteLine($"\n 并行执行(使用 Parallel.ForEach)时间: {sw.ElapsedMilliseconds} ms");
}
```

#### 输出

我多次执行了这个程序。每次，我的电脑都显示顺序执行更快。以下是一些示例输出：

```
检查顺序执行与并行执行。
1     4     9     16    25    36    49    64    81    100
顺序执行(使用 foreach)时间: 0 ms
81    49    25    36    4     16    64    9     1     100
并行执行(使用 Parallel.ForEach)时间:20 ms
```

### 案例研究 2

现在假设除了打印数字，我们还在做一些其他工作。为了模拟这种活动，让我在循环内部施加一个小延迟，并将之前的循环（如演示 3 所示）替换为以下循环：

```csharp
// 新的顺序循环
foreach (int i in numbers)
{
    // 施加一些延迟来做其他工作
    Thread.Sleep(500);
    Write($"{i * i}\t");
}

// 新的并行循环
Parallel.ForEach(
    numbers,
    i =>
    {
        // 施加一些延迟来做其他工作
        Thread.Sleep(500);
        Write($"{i * i}\t");
    }
);

// 程序中没有其他更改
```

现在运行这个修改后的程序。以下是一些示例输出：

```
检查顺序执行与并行执行。
1      4      9      16     25     36     49     64     81     100
顺序执行(使用 foreach)时间: 5093 ms
1      25     81     9      49     16     64     100    36     4
并行执行(使用 Parallel.ForEach)时间:1081 ms
```

由于每次迭代休眠 500 毫秒，顺序执行耗时超过 5000 毫秒并不奇怪。**然而，请注意这次并行执行比顺序执行快了近五倍。**

### 分析

毫无疑问，输出在你的系统上可能会有所不同。尽管如此，从这些案例研究中，以下几点是显而易见的：

*   并非每个场景都适合并行执行。
*   如果数据集很小，顺序执行可能比并行执行更快。
*   另一方面，当你处理大型数据集或执行独立的耗时（且阻塞）操作时，优先选择并行执行而非顺序执行可以带来好处。

#### 注意点

当然，并行化，像任何多线程代码一样，会继承复杂性。这是因为多线程环境可能受到许多其他因素的影响，例如线程创建、确保线程安全、工作负载分配、上下文切换时间等。但是，你将了解到可以进一步微调并行执行。我很快会讨论这一点。

## 有用的参数

如前所述，`Parallel.For` 和 `Parallel.ForEach` 有不同的重载。我们已经研究了一些使用并行 `foreach` 循环的案例。所以，这次我们将使用并行 `for` 循环进行后续分析。

图 4-2 展示了 `Parallel.For` 的不同参数。

![图 4-2](img/617342_1_En_4_Fig2_HTML.jpg)

公共静态类 `Parallel` 的代码片段。它有多个名为 `ParallelLoopResult` 的公共静态方法，带有不同的参数，如 `int fromInclusive`、`int toExclusive`、`Action` 和 `ParallelLoopState`。

图 4-2 显示了许多不同参数的存在。其中大部分非常常见，但也有一些新条目。让我们关注以下两个参数：

*   `ParallelLoopState`
*   `ParallelOptions`

理解这些参数可以帮助你有效地使用并行循环。

### 使用 ParallelLoopState

使用 `ParallelLoopState` 参数，你可以监视和/或操纵循环。我将向你展示以下方法的用法：

*   `Stop`
*   `Break`

#### 使用 Stop

以下是一个示例演示，我尝试使用 `Stop` 方法在第七次迭代时停止循环。（你会看到 `Break` 方法在此程序中被注释掉了。在我们分析输出后，我将注释掉 `Stop` 方法并取消注释 `Break` 方法。）

#### 演示 4

以下是一个示例演示：

```csharp
using static System.Console;

var repeatedTask = Task.Run(() =>
{
    Parallel.For(
        1,
        16,
        (int i, ParallelLoopState state) =>
        {
            if (i == 7)
            {
                WriteLine($"处理中: {i} ID:{Task.CurrentId}。即将中断循环。");
                state.Stop();
                // state.Break();
            }
            Thread.Sleep(1000);
            WriteLine($"已处理: {i} ID:{Task.CurrentId}");
        });
});

repeatedTask.Wait();
WriteLine("结束");
```

#### 输出

输出在不同机器上可能有所不同。然而，让我展示一些示例输出：

```
处理中: 7 ID:2。即将中断循环。
已处理: 1 ID:4
已处理: 4 ID:3
已处理: 10 ID:5
已处理: 7 ID:2
结束
```

#### 使用 Break

现在将前一个程序中的 `Stop()` 替换为 `Break()`。此更改后的一些示例输出如下（输出在你的计算机上可能有所不同）：

```
处理中: 7 ID:4。即将中断循环。
已处理: 1 ID:2
已处理: 4 ID:3
已处理: 10 ID:5
已处理: 7 ID:4
已处理: 2 ID:7
已处理: 5 ID:8
已处理: 3 ID:2
已处理: 6 ID:8
结束
```

#### 问答环节

**Q4.4 `Break` 与 `Stop` 有何不同？**

文档中说明如下（参见 [`https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallelloopstate.break?view=net-8.0`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallelloopstate.break%253Fview%253Dnet-8.0)）：

> *Break 表示当前迭代之后的迭代不应再运行。它实际上取消了循环的任何额外迭代。但是，它不会停止已经开始执行的任何迭代。例如，如果在一个从 0 到 1,000 的并行循环的第 100 次迭代中调用了 Break，那么所有小于 100 的迭代仍应运行，但尚未开始的第 101 到 1000 次迭代将不会执行。*

从给定的输出中，您也可以验证这一点。您可以看到，当我在第 7 次迭代中调用 `Break` 方法时，数字 1 到 6 都成功处理了。但是，当我使用 `Stop` 方法时，情况并非如此。在输出中，您可以看到 1 和 4 的存在，但 `{1,4}` 只是 `{1,2,3,4,5,6}` 的一个子集。当您使用 `Stop` 方法时，这是预期的行为。

现在您明白了，当调用 `state.Break()` 时，系统会尽早停止执行当前迭代之后的所有迭代。它不会停止当前迭代或之前的迭代。这更像是“不要再调度任何迭代，但让已经开始的那些迭代完成。”

然而，在调用 `state.Stop()` 之后，系统会尽早停止执行任何更多的迭代，即使它们是在当前迭代之前开始的。这更像是“尽快停止所有迭代。”

总之，`Break` 是一个礼貌的请求，要求在当前迭代之后逐渐停止循环，而 `Stop` 是一个更直接的请求，要求立即停止循环。

### 检索更多信息

`for` 和 `foreach` 的并行版本返回一个 `ParallelLoopResult` 对象，该对象公开了两个有用的属性，分别叫做 `IsCompleted` 和 `LowestBreakIteration`。它们帮助您识别循环是否运行完成；如果没有完成，它们可以指出循环是在哪一次迭代中断的。以下是它们的简短描述：

*   `IsCompleted`：如果循环的所有迭代都已执行，此属性返回 true；如果循环因调用 `Break` 或 `Stop` 而提前退出，则返回 false。

*   `LowestBreakIteration`：此属性返回调用 `Break` 的循环的第一个迭代的索引。如果未调用 `Break`，此属性返回 `null`。此属性有助于了解循环在中断之前完成了多少。

让我们看一个例子。在使用 `Break` 方法时，如果您在演示 4 中使用以下版本的 `repeatedTask`（更改部分以粗体显示）：

```
var repeatedTask = Task.Run(() =>
{
ParallelLoopResult result =
Parallel.For
(
1,
16,
(int i, ParallelLoopState state) =>
{
if (i == 7)
{
WriteLine($"Processing: {i} ID:{Task.
CurrentId}. About to interrupt the loop.");
//state.Stop();
state.Break();
}
Thread.Sleep(1000);
WriteLine($"Processed: {i} ID:{Task.CurrentId}");
}
);
WriteLine($"Loop completed? {result.IsCompleted}");
// 如果循环未完成，则检索更多信息
if (!result.IsCompleted)
{
if (result.LowestBreakIteration != null)
{
WriteLine($"The lowest break iteration:
{result.LowestBreakIteration}");
}
else
{
WriteLine("The Stop() method was called.");
}
}
});
```

您可以看到类似下面的输出（注意以粗体显示的重要变化）：

```
Processing: 7  ID:3\. About to interrupt the loop.
Processed: 1  ID:2
Processed: 4  ID:4
Processed: 10  ID:5
Processed: 7  ID:3
Processed: 2  ID:7
Processed: 3  ID:2
Processed: 5  ID:8
Processed: 6  ID:8
Loop completed? False
The lowest break iteration: 7
End
```

但是，如果您使用 `Stop` 方法（而不是 `Break` 方法），您可以看到类似下面的输出（注意以粗体显示的重要变化）：

```
Processing: 7 ID:4\. About to interrupt the loop.
Processed: 4 ID:3
Processed: 1 ID:2
Processed: 10 ID:5
Processed: 7 ID:4
Loop completed? False
The Stop() method was called.
End
```

注意

从 Apress 网站下载 `Demo4_ParallelLoopState_Modified` 项目以查看完整程序。

### 使用 ParallelOptions

让我们讨论一下 `ParallelOptions` 类。这个类有三个有用的属性：

*   `TaskScheduler`：此属性获取或设置用于调度任务的 `TaskScheduler`。`TaskScheduler` 负责管理任务如何以及何时执行。您可能还会注意到，默认情况下，`Parallel` 类上的方法是不可取消的，使用默认的任务调度程序（`TaskScheduler.Default`），并尝试使用所有可用的处理器。通过使用 `ParallelOptions`，您可以覆盖这些默认设置。

*   `MaxDegreeOfParallelism`：此属性获取或设置 `ParallelOptions` 实例启用的最大并发任务数。它允许您限制 `Parallel` 方法运行的并发操作数量，这对于防止系统因任务过多而过载非常有用。

*   `CancellationToken`：此属性获取或设置与此 `ParallelOptions` 实例关联的 `CancellationToken`。`CancellationToken` 允许并行操作的协作取消。它可以用来请求取消操作，尽管由操作本身来检查取消令牌并做出适当响应。

由于 .NET 提供了一个默认的 `TaskScheduler` 实例，通常您无需担心它。让我们关注其他两个参数。我将从 `MaxDegreeOfParallelism` 开始讨论。

在我的计算机上执行以下代码：

```
using static System.Console;
var repeatedTask2 = Task.Run(() =>
{
Parallel.For(
1,
10,
i =>
{
WriteLine($"Processed:{i} with the task
ID:[{Task.CurrentId}]");
});
});
repeatedTask2.Wait();
```

我看到以下示例输出：

```
Processed:5 with the task ID:[4]
Processed:6 with the task ID:[4]
Processed:8 with the task ID:[4]
Processed:9 with the task ID:[4]
Processed:2 with the task ID:[4]
Processed:4 with the task ID:[4]
Processed:7 with the task ID:[5]
Processed:1 with the task ID:[2]
Processed:3 with the task ID:[3]
```

看到不同的任务 ID 并不奇怪。在此输出中，四个任务 ID 代表四个不同的任务。有趣的是，您可以控制任务的数量。怎么做？让我们看看下面的演示。

#### 演示 5

在下面的程序中，我创建了一个 `ParallelOptions` 实例，将最大并发任务数限制为 2，并将其传递给并行 `for` 循环，如下所示：

## 管理取消操作

在并发环境中，管理任务是一项重要的活动。由于任何任务都可以执行并行循环，你可能想知道如何取消一个并行循环。

### 沿用之前的方法

利用你在第 2 章学到的知识，你可能会尝试按如下方式取消执行并行循环的任务：

```csharp
using static System.Console;
CancellationTokenSource cts = new();
CancellationToken token = cts.Token;
#region 你在第 2 章学到的之前的方法
var repeatedTask = Task.Run(() =>
{
Parallel.For(
1,
50,
(i) =>
{
token.ThrowIfCancellationRequested();
WriteLine($"已处理: {i}");
Thread.Sleep(1000);
});
}, token);
#endregion
// 其他代码（例如，你可以发起取消操作或等待任务完成执行）
```

### 推荐方法

尽管上述代码可以工作，但值得注意的是也存在其他替代方法。要取消并行循环，官方文档推荐如下做法（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-cancel-a-parallel-for-or-foreach-loop?redirectedfrom=MSDN`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-cancel-a-parallel-for-or-foreach-loop%253Fredirectedfrom%253DMSDN)）：

> *在并行循环中，你将 `CancellationToken` 提供给 `ParallelOptions` 参数中的方法，然后将并行调用封装在 try-catch 块中。*

按照微软的建议，我在下一个演示中创建了一个 `ParallelOptions` 实例，并将该实例传递给 `repeatedTask`。我还在此程序中显示了相应的任务 ID。

#### 演示 6

以下是完整的程序，重要更改以粗体显示：

```csharp
using static System.Console;
CancellationTokenSource cts = new();
CancellationToken token = cts.Token;
#region 推荐方法
ParallelOptions parallelOptions = new()
{
CancellationToken = token
};
var repeatedTask = Task.Run(() =>
{
Parallel.For
(
1,
50,
parallelOptions,
i =>
{
WriteLine($"已处理 ={i}  ID:{Task.CurrentId}");
Thread.Sleep(1000);
}
);
});
#endregion
try
{
WriteLine("按 c 取消");
var input = ReadKey().KeyChar;
if (input.Equals('c'))
cts.Cancel();
repeatedTask.Wait(token);
}
catch (OperationCanceledException oce)
{
WriteLine($"\n 因取消操作捕获到错误: {oce.Message} ");
}
catch (AggregateException ae)
{
ae.Handle(e =>
{
WriteLine($"\n 捕获到错误:  {e.Message}");
return true;
});
}
finally
{
cts.Dispose();
}
WriteLine("应用程序现在结束。");
```

#### 输出

以下是应用程序运行时触发取消操作的一些示例输出：

```
按 c 取消
已处理: 25  ID:5
已处理: 1  ID:3
已处理: 37  ID:4
已处理: 13  ID:2
已处理: 49  ID:6
已处理: 14  ID:2
已处理: 2  ID:9
已处理: 38  ID:8
已处理: 26  ID:10
c
因取消操作捕获到错误: 操作已取消。
应用程序现在结束。
```

#### 问答环节

**问 4.5 在这个演示中，你使用了** `Wait(token)` **而不是** `Wait()`。这个设计背后有什么特别的考虑吗？**

在这个演示中，使用 `Wait(token)` 方法对我来说更有意义。如果你不遵循推荐方法（用于取消并行循环），它也会显示出类似的输出模式。

然而，如果你将此方法替换为 `Wait` 方法并且**不遵循推荐方法**，你可能会看到如下输出：

```
按 c 取消
已处理: 1
已处理: 13
已处理: 37
已处理: 25
已处理: 49c
捕获到错误:  发生一个或多个错误。(操作已取消。) (操作已取消。) (操作已取消。) (操作已取消。) (操作已取消。)
应用程序现在结束。
```

你可以在这个输出中看到大量的取消信息。这看起来好吗？对我来说，答案是否定的，因为只需要一条消息就足以理解在执行过程中有东西被取消了。

> **注意**
> 我在 `Chapter4` 文件夹中放置了一个名为 `Demo_RepeatingSameError` 的示例项目，让你了解这种输出。你可以从 Apress 网站下载此项目。你可能还会注意到，输出可能因你的计算机而异。

## 处理异常

```csharp
using static System.Console;
ParallelOptions parallelOptions = new()
{
MaxDegreeOfParallelism = 2
};
var repeatedTask2 = Task.Run(() =>
{
Parallel.For(
1,
10,
parallelOptions,
i =>
{
WriteLine($"Processed:{i} with the task ID: [{Task.CurrentId}]");
});
});
repeatedTask2.Wait();
```

### 输出

以下是我执行此程序得到的一些示例输出：

```
Processed:5 with the task ID:[2]
Processed:1 with the task ID:[3]
Processed:6 with the task ID:[2]
Processed:7 with the task ID:[2]
Processed:8 with the task ID:[2]
Processed:2 with the task ID:[3]
Processed:3 with the task ID:[3]
Processed:4 with the task ID:[3]
Processed:9 with the task ID:[2]
```

### 分析

这次输出中只出现了两个不同的任务 ID。官方文档说明如下（参见 [`https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.paralleloptions.maxdegreeofparallelism?view=net-8.0#system-threading-tasks-paralleloptions-maxdegreeofparallelism`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.paralleloptions.maxdegreeofparallelism%253Fview%253Dnet-8.0%2523system-threading-tasks-paralleloptions-maxdegreeofparallelism)）：

> *正属性值会将并发操作的数量限制为设定值。如果值为 -1，则对并发运行的操作数量没有限制（但 `ForEachAsync` 方法除外，该方法中 -1 表示 `ProcessorCount`）。*

现在你明白了，可以将值设置为 -1，但不能设置为 -2、-3 等。这是一个设计决策。

你已经看到了 `ParallelOptions` 类的实用性，我在其中使用了 `MaxDegreeOfParallelism`。.NET 中的 `MaxDegreeOfParallelism` 属性可以设置为 -1，表示对并发任务没有限制，系统会根据可用资源进行优化。任何其他负数值都是无效的，会导致抛出 `System.ArgumentOutOfRangeException`。你可以使用 `CancellationToken` 属性来管理取消操作。接下来将介绍这一点。

## 文档说明

文档说明如下（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-handle-exceptions-in-parallel-loops`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-handle-exceptions-in-parallel-loops)）：

> *`Parallel.For` 和 `Parallel.ForEach` 重载没有任何特殊机制来处理可能抛出的异常。在这方面，它们类似于常规的 `for` 和 `foreach` 循环（Visual Basic 中的 `For` 和 `For Each`）；未处理的异常会导致循环在所有当前正在运行的迭代完成后立即终止。*

这就是为什么在执行并行循环时，你必须处理可能的异常。

在第 2 章中，你学习了如何处理异常。你了解到可以将可能的异常包装在 `System.AggregateException` 中。同样的思路也适用于此。我现在将在之前的演示中添加几行代码，向你展示一个修改后的程序。

### 演示 7

这里我将应用一些虚拟逻辑来生成异常。逻辑如下：

*   如果处理数字大于 45，我会生成一个随机数。如果这个随机数是偶数，我就生成一个异常。

**注意要点**

在此示例场景中，我基于随机值抛出异常。这使讨论变得简单。我经常在不同程序中使用类似逻辑来演示各种概念。然而，由于 `Random` 类不是线程安全的，在典型应用程序中，你可能需要使用 `lock` 语句来包围随机值。但这种方法会限制并发性。因此，更好的方法是使用 `ThreadLocal<T>` 类为每个线程生成独立的 `Random` 实例。稍后你将看到一个使用 `ThreadLocal<T>` 的示例程序。

以下是完整程序：

```csharp
using static System.Console;
CancellationTokenSource cts = new();
CancellationToken token = cts.Token;
ParallelOptions parallelOptions = new()
{
    CancellationToken = token
};
var repeatedTask = Task.Run(() =>
{
    Parallel.For(
        1,
        50,
        parallelOptions,
        i =>
        {
            WriteLine($"Processed: {i}  ID:{Task.CurrentId}");
            Thread.Sleep(1000);
            // 用于随机生成异常的虚拟逻辑
            if (i > 45)
            {
                int random = new Random().Next(1, 11);
                if (random % 2 == 0)
                {
                    throw new Exception($" While processing the number {i}, the random value was: {random}");
                }
            }
        });
});
try
{
    // 让循环执行一段时间
    Thread.Sleep(1000);
    WriteLine("Press c to cancel");
    var input = ReadKey().KeyChar;
    if (input.Equals('c'))
        cts.Cancel();
    repeatedTask.Wait(token);
}
catch (AggregateException ae)
{
    ae.Handle(e =>
    {
        WriteLine($"\nCaught error:  {e.Message}");
        return true;
    });
}
catch (OperationCanceledException oce)
{
    WriteLine($"\nCaught error due to cancellation: {oce.Message} ");
}
finally
{
    cts.Dispose();
}
WriteLine("\nThe application ends now.");
```

### 输出

同样，你的计算机上可能会看到不同的输出。不过，我提供了一些示例输出供你参考。

```
The application ends now.
Processed: 1  ID:14
Processed: 37  ID:16
Processed: 25  ID:15
Processed: 13  ID:13
Processed: 49  ID:17
Press c to cancel
Processed: 38  ID:20
Processed: 26  ID:19
Processed: 14  ID:13
Processed: 2  ID:21
Processed: 4  ID:18
Caught error: One or more errors occurred. ( While processing the  number 49, the random value was: 8)
The application ends now.
```

你可能注意到，我在运行应用程序时*并未*触发取消请求。我是在程序停止在控制台窗口打印消息后才按下了回车键。

## 微调

你可以使用一些内置结构来微调并行循环。让我们利用并行 `for` 循环的概念来计算 10 的阶乘。分析输出后，你将看到它的微调版本。

**注意要点**

你可能想知道为什么我们需要使用并行循环来计算这个小型计算。这是因为在某些场景下，选择并行循环是有益的，例如当你处理大量数据（比如一百万条）或处理一些耗时操作时。但是，考虑到我向你展示每个演示的输出，打印这些大量数据不仅枯燥，而且也很耗时。因此，我选择这个简单的例子来向你展示一种可能的实现，稍后我会对其进行微调。

要理解代码，请阅读以下几点：

*   在此程序中，变量 `factorial` 在多个线程/任务之间共享。
*   由于我使用了并行循环，我需要提供一种同步机制来访问此变量。为了确保这一点，我在更新此变量之前使用了 `lock` 语句。

现在你应该能毫无困难地理解以下代码：

```csharp
using System.Diagnostics;
using static System.Console;
int n = 10;
object lockObject = new();
var stopWatch1 = Stopwatch.StartNew();
int factorial = 1;
Parallel.For(
    1,
    n + 1,
    (x) =>
    {
        lock (lockObject)
        {
            factorial *= x;
        }
    }
);
stopWatch1.Stop();
WriteLine($"The factorial of {n} is {factorial}");
WriteLine($"The elapsed time (Ticks): {stopWatch1.ElapsedTicks}");
WriteLine("____________");
```

执行此程序后，我的计算机显示以下输出：

```
The factorial of 10 is 3628800
The elapsed time (Ticks): 334679
```

### 使用线程局部变量

让我们来优化这个程序。请注意，在之前的演示中，我需要使用 `lock` 语句来提供同步机制，确保在特定时刻只有一个线程可以更新 `factorial` 变量。然而，当每个线程多次尝试访问共享变量时，这种方法会遇到一个典型问题。

如何限制对该变量的访问？你可以在每个线程上计算部分乘积，然后在 `lock` 语句内部处理这些部分乘积。这种方法有助于避免因同步大量对共享变量的访问而产生的开销。最终，你将提升应用程序的整体性能。

为了实现这个想法，我在下面的程序中使用了线程局部数据。让我们看看微软对此是如何说明的。文档中写道（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-write-a-parallel-for-loop-with-thread-local-variables`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-write-a-parallel-for-loop-with-thread-local-variables)）：

> *通过使用线程局部数据，可以避免同步大量对共享状态的访问所带来的开销。你无需在每次迭代时都写入共享资源，而是计算并存储该值，直到任务的所有迭代完成。然后，你可以将最终结果一次性写入共享资源，或将其传递给另一个方法。*

现在，我使用 `Parallel.For` 循环的另一个重载，该重载可以使用线程局部变量。其签名如下：

```
public static ParallelLoopResult For(
    int fromInclusive,
    int toExclusive,
    Func localInit,
    Func body,
    Action localFinally
)
```

让我们来理解这些参数：

和往常一样，**前两个参数**指定了迭代值的起始点和结束点。

**第三个参数**代表一个函数委托，该委托返回每个任务的局部数据的初始状态。请注意，`localInit` 是一个 `Func<TResult>` 类型，其中 `TResult` 是用于存储线程局部状态的变量的类型。其类型由调用此 `For` 循环的泛型版本时提供的泛型类型参数定义。你明白在我们的示例中，它是 `Int32`。类型参数告诉编译器用于存储线程局部状态的临时变量的类型。在此示例中，表达式 `() => 1` 将线程局部变量初始化为 1。

**第四个参数**定义了此循环的逻辑。由于其签名是 `(Func<int, ParallelLoopState, TLocal, TLocal>)`，我可以使用如下 lambda 表达式：

```
(int num, ParallelLoopState state, int subFact) =>
{
    return num * subFact;
}
```

这里，第一个参数 (`num`) 是该次循环迭代的循环计数器值。第二个参数是一个 `ParallelLoopState` 对象 (`state`)，可用于跳出循环。为了简化示例，我在本例中没有使用 `state` 变量。第三个参数是线程局部变量。请注意，这里的返回类型也是 `int`。

此 lambda 迭代的返回值用于在循环的每个后续迭代中初始化 `subFact`。你可以将最后一个参数视为一个值，它被传递给每次迭代，并在最后一次迭代完成后传递给 `localFinally` 委托。

**第五个参数**定义了在特定线程上的所有迭代完成后被调用一次的方法。你会看到我在这里使用了 `lock` 语句。因此，我可以避免在循环的每次迭代中多次写入 `factorial` 变量。

### 演示 8

让我们看看完整的程序，并测量这个优化后程序的运行时间：

```
using System.Diagnostics;
using static System.Console;
int n = 10;
object lockObject = new();
WriteLine($"计算一个数的阶乘。");
var stopWatch2 = Stopwatch.StartNew();
int factorial2 = 1;
Parallel.For(
    1,
    n + 1,
    () => 1,
    (int num, ParallelLoopState state, int subFact) =>
    {
        return num * subFact;
    },
    subFact =>
    {
        lock (lockObject)
        {
            factorial2 *= subFact;
        }
    }
);
stopWatch2.Stop();
WriteLine($"使用线程局部数据，{n} 的阶乘是 {factorial2}");
WriteLine($"优化后，运行时间为 {stopWatch2.ElapsedTicks} 个计时周期。");
```

#### 输出

以下是示例输出：

```
使用线程局部数据，10 的阶乘是 3628800
优化后，运行时间为 41516 个计时周期。
```

你可以看到，**这个优化后的版本比之前的程序快了将近七倍**。尽管输出可能有所不同，但在并行 `for` 循环中使用线程局部数据可以帮助你提升应用程序的性能。

### 使用分区局部变量

当我在讨论 `Parallel.For` 时，你看到了术语**线程局部变量**。如果你使用 `Parallel.ForEach`，你可能会看到术语**分区局部变量**。文档中写道（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-write-a-parallel-foreach-loop-with-partition-local-variables`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-write-a-parallel-foreach-loop-with-partition-local-variables)）：

> *当 ForEach 循环执行时，它会将源集合划分为多个分区。每个分区都有自己的分区局部变量副本。分区局部变量类似于线程局部变量，不同之处在于多个分区可以在单个线程上运行。*

运用你在演示 8 中学到的概念，在 `Parallel.ForEach` 方法中使用分区局部变量应该不会遇到困难。我把这个练习留给你。

请注意，我在解决练习 E4.6 时使用了这个概念。如果需要，你可以参考那个程序，或者点击前面提到的链接以更清晰地了解该主题。

### 补充说明

演示 8 中的场景也可以由并行 LINQ (PLINQ) 处理。一旦你在第 5 章中学习了它，就可以编写以下等效代码：

```
int n = 10;
#region 使用 PLINQ
var stopWatch3 = Stopwatch.StartNew();
int factorial3 = ParallelEnumerable
    .Range(1, 10)
    .AsParallel()
    .Aggregate(1, (subFact, nxtNumber) => subFact * nxtNumber);
stopWatch3.Stop();
WriteLine($"使用 PLINQ，{n} 的阶乘是 {factorial3}");
WriteLine($"现在运行时间为 {stopWatch3.ElapsedTicks} 个计时周期。");
#endregion
```

以下是我运行此代码得到的一些示例输出：

```
使用 PLINQ，10 的阶乘是 3628800
现在运行时间为 26709 个计时周期。
```

请注意，这段代码既简单又高效。事实上，它产生了迄今为止最好的性能。然而，很明显，性能在你的计算机上可能会有所不同。

PLINQ 拥有丰富的功能集，可以帮助你执行所有必要的步骤，以实现工作的并行化。例如，PLINQ 可以将工作划分为任务，在不同的线程上执行这些任务，并将结果收集到单个输出序列中。因此，使用 PLINQ，你可以避免划分工作和从不同线程整理输出的负担。

**注意**

当你下载项目 `Demo8_UsingThreadLocalData` 时，你会看到我保留了所有代码段：第一个未使用线程局部数据，第二个使用了线程局部数据，最后一个使用了 PLINQ。因此，你可以立即在你的计算机上比较结果。

### 问答环节

#### Q4.6 如果能用一个简单的例子解释线程本地存储，会对我的理解很有帮助。

回顾一下演示 7 和演示 8，你会明白，为了限制对共享变量的访问，我需要微调应用程序。我是怎么做到的呢？在每个线程进行计算时，我希望保持数据的隔离性。简单来说，当一个线程在进行计算时，我需要防止其他线程干扰它。这就是为什么我需要考虑线程本地存储/变量。

值得注意的是，你可以通过多种方式实现线程本地存储。在此上下文中，一些常见的方法包括：使用 `ThreadStaticAttribute` 标记静态字段、使用 `ThreadLocal<T>` 类以及使用 `AsyncLocal<T>`（适用于异步编程）。

我建议你参考 [`https://learn.microsoft.com/en-us/dotnet/standard/threading/thread-local-storage-thread-relative-static-fields-and-data-slots`](https://learn.microsoft.com/en-us/dotnet/standard/threading/thread-local-storage-thread-relative-static-fields-and-data-slots) 来了解更多信息。该文档还建议如下：

> *你可以使用 System.Threading.ThreadLocal<T> 类来创建线程本地对象，这些对象在首次使用时会被延迟初始化。*

为了说明一个简单的例子，让我展示一个使用 `ThreadLocal<T>` 类的示例。请看下面的程序，我创建了两个不同的任务，每个任务在对其值进行修改之前都接收相同的初始值（请注意，在关闭应用程序之前，我也等待这些任务完成执行）：

**注意要点**
```

如果你是第一次阅读关于 `ThreadLocal<T>` 类的内容，我建议你访问 [`https://learn.microsoft.com/en-us/dotnet/api/system.threading.threadlocal-1?view=net-8.0`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.threadlocal-1%253Fview%253Dnet-8.0) 来查看该类中可用的不同构造函数和参数。在这个程序中，我使用了接受 `Func<T>` 参数的构造函数。此外，我还使用了 `Value` 属性来获取和设置当前线程实例的值。

```csharp
using static System.Console;
WriteLine("Understanding the ThreadLocal class.");
var flag = new ThreadLocal(() => 50);
var task1 = Task.Run(
    () =>
    {
        WriteLine($" Task1 received the value:{flag.Value}");
        flag.Value += 25;
        WriteLine($" Task1 changed the value to {flag.Value}");
    }
);
var task2 = Task.Run(
    () =>
    {
        WriteLine($"\tTask2 received the value:{flag.Value}");
        flag.Value += 50;
        WriteLine($"\tTask2 changed the value to {flag.Value}");
    }
);
Task.WaitAll(task1, task2);
WriteLine($"Before closing the application, the main thread contains the value: {flag.Value}");
```

现在运行这个程序。以下是示例输出：

```
Understanding the ThreadLocal class.
Task1 received the value: 50
Task1 changed the value to 75
Task2 received the value: 50
Task2 changed the value to 100
Before closing the application, the main thread contains the value: 50
```

你可以看到，每个任务都接收了 50 作为初始值，随后它们在内部修改了这个值。然而，这些修改并没有影响到主线程中的这个值。

**注意**

`Q&A_UnderstandingThreadLocal` 项目包含这个程序。你可以从 Apress 网站下载。

**Q4.7 在演示 8 中，你使用表达式 `() => 1` 将线程本地变量初始化为 1。因为你处理的是 `int` 类型，所以没问题。我很好奇，当你处理引用类型或用户定义的值类型时，该如何初始化？**

方法是类似的。你可以写成类似 `() => UserDefinedClass` 的形式。

## 回顾不同的编码风格

恭喜你！你即将完成另一个有用的章节。在进入下一章之前，我想提请你注意几种编码风格。我加入这一节是为了避免你将来看到类似代码时产生混淆。

在本书中，为了生成数字，我使用了 `Enumerable` 类。例如，为了生成从 1 到 10 的数字，我使用了以下语法：

```csharp
List<int> numbers = Enumerable.Range(1, 10).ToList();
```

或者这样：

```csharp
var numbers = Enumerable.Range(1, 10).ToList();
```

在第一种情况下，我显式地指定了类型（`List<int>`）。在第二种情况下，我让编译器推断类型。两者都可以。但是，随着你对这个主题的深入学习并了解 PLINQ（或使用 LINQ），你会明白 LINQ 或 PLINQ 遵循函数式编程，而这本质上就是声明式编程。因此，如果你倾向于函数式/声明式编程，你可能更喜欢使用 `var` 而不是显式地指定类型。我把这个偏好留给你自己决定。

**在此上下文中，请注意，C# 12（随 .NET 8 提供）于 2023 年 11 月发布，其中包含一些令人兴奋的特性，集合表达式就是其中之一**。利用这个新特性，我在第 1 章中也向你展示了一些替代代码（你可以参考该章中的演示 4 和练习 1.​6）。

让我们快速看一下展示等效代码的不同方法。

**方法 1：**

```csharp
List<int> numbers = Enumerable.Range(1, 10).ToList();
```

**方法 2：**

```csharp
var numbers = Enumerable.Range(1, 10).ToList();
```

**方法 3：**

```csharp
List<int> numbers = [.. Enumerable.Range(1, 10)];
```

**但下面这行代码会导致编译时错误：**

```csharp
var numbers4 = [.. Enumerable.Range(1, 10).ToList()];
```

我通常遵循方法 1 和方法 2 以支持向后兼容性。但为了让你熟悉新语法，在某些情况下，我也使用了方法 3。

### 介绍 ParallelEnumerable 类

有一个名为 `ParallelEnumerable` 的类，它是 `Enumerable` 类的并行版本。因此，你也可以编写如下代码：

**方法 4：**

```csharp
List<int> numbers = ParallelEnumerable.Range(1, 10).ToList();
```

有趣的是，如果你使用上面这行代码，Visual Studio 会建议你优先使用方法 3，并编写如下代码：

**方法 5：**

```csharp
List<int> numbers = [.. ParallelEnumerable.Range(1, 10)];
```

你会在该类中看到许多用于查询实现 `ParallelQuery<TSource>` 的对象的有用方法。当我在第 5 章讨论并行 LINQ (PLINQ) 查询时，你会看到我使用这个类。

**注意要点**

`Enumerable` 类提供了用于查询实现 `IEnumerable<T>` 的对象的方法。`ParallelEnumerable` 类提供了用于查询实现 `ParallelQuery<TSource>` 的对象的方法。

如果你感兴趣，可以通过参考文档了解更多关于这个类的信息：[`https://learn.microsoft.com/en-us/dotnet/api/system.linq.parallelenumerable?view=net-8.0`](https://learn.microsoft.com/en-us/dotnet/api/system.linq.parallelenumerable%253Fview%253Dnet-8.0)。

## 练习题

请尝试完成以下练习来检验你的理解：

**提醒**

如前所述，在所有代码示例中，Visual Studio 已启用隐式全局引用设置。这就是为什么你不会看到我提及一些默认可用的其他命名空间。你可以放心地假设，本练习中这些代码片段所需的所有其他命名空间都是可用的。同样的说明也适用于本书中的所有练习。

**E4.1** 判断题

1.  并行循环总是比相应的顺序循环更快。

2.  `Parallel` 类的方法可以改善 CPU 密集型任务，但不能改善 I/O 密集型任务。

3.  线程局部变量可用于微调并行循环。

4.  在实例化 `ParallelOptions` 类时，可以将 `MaxDegreeOfParallelism` 设置为 -1。

**E4.2** 以下程序打印字符串 `"abcde"` 中每个字符的位置：

```csharp
using static System.Console;
string input = "abcde";
int position = 0;
foreach (char c in input)
{
    WriteLine($"{c} is in position:{position++}");
}
```

你能使用 `Parallel.ForEach` 编写一个等效的程序吗？

（**提示：** 你可以使用 `ForEach` 方法的以下重载：`public static ParallelLoopResult ForEach<TSource>(IEnumerable<TSource> source, Action<TSource, ParallelLoopState, long> body);`）

**E4.3** 你能给出一个需要使用 `Stop` 或 `Break` 方法的例子吗？这两个方法非常相似。你能给出一个优先选择其中一个的例子吗？

**E4.4** 你能预测以下程序的输出吗？

```
using static System.Console;
try
{
Action greet = new(() =>
{
WriteLine($"Hello reader! Started: {Task.CurrentId}");
Thread.Sleep(500);
WriteLine($"Have a nice day! Finished: {Task.CurrentId}");
}
);
Action printMsg = new(() =>
{
WriteLine($"Trying to print a message. Started: {Task.CurrentId}");
throw new InvalidOperationException("invalid operation");
});
Action sayBusy= new(() =>
{
WriteLine($"I'm performing a lengthy operation.
Started: {Task.CurrentId}");
Thread.Sleep(1500);
WriteLine($"I am free now! Finished: {Task.CurrentId}");
});
Parallel.Invoke(greet, printMsg,sayBusy);
}
catch(AggregateException ae)
{
foreach(Exception e in ae.InnerExceptions)
{
WriteLine($"Error: {e.Message}");
}
}
```

**E4.5** 你能预测以下程序的输出吗？

```
using static System.Console;
try
{
ParallelOptions parallelOptions = new()
{
MaxDegreeOfParallelism = 0
};
List numbers = [.. ParallelEnumerable.Range(1, 10)];
var repeatedTask = Task.Run(() =>
{
Parallel.ForEach(
numbers,
parallelOptions,
i =>
{
WriteLine($"Processed the number: {i}");
});
});
repeatedTask.Wait();
}
catch (AggregateException ae)
{
foreach (Exception e in ae.InnerExceptions)
{
WriteLine($"Error: {e.Message}");
}
}
catch (ArgumentOutOfRangeException e)
{
WriteLine($"Caught error: {e.Message}");
}
```

**E4.6** 在本章中，你看到我使用并行 `for` 循环计算了 10 的阶乘。这次，我希望你计算从 1 到 1000 的数字之和。不过，我希望你使用并行 `foreach` 循环来完成这个练习。如果可能，完成此练习后，请微调你的应用程序并比较输出结果。

## 总结

本章首先快速回顾了顺序循环，然后重点介绍了它们的并行版本。本章还分析了一些案例研究，以评估并行循环是否比其对应物（即顺序循环）更有优势。简而言之，本章回答了以下问题：

*   如何在 C# 中执行并行循环？

*   如何在应用程序中使用 `Parallel.ForEach`、`Parallel.For` 和 `Parallel.Invoke`？

*   如何使用 `ParallelLoopState` 和 `ParallelOptions` 参数管理并行循环？

*   在执行并行循环时，如何处理异常和管理取消？

*   如何使用线程局部数据微调并行循环？

## 练习题答案

以下是本章练习题的答案。

### E4.1

答案如下：

1.  并行循环总是比相应的顺序循环更快。（**错误**）

2.  `Parallel` 类的方法可以改善 CPU 密集型任务，但不能改善 I/O 密集型任务。（**正确**）

3.  线程局部变量可用于微调并行循环。（**正确**）

4.  在实例化 `ParallelOptions` 类时，可以将 `MaxDegreeOfParallelism` 设置为 -1。（**正确**）

### E4.2

以下程序展示了顺序版本和并行版本：

```
using static System.Console;
#region The sequential version
string input = "abcde";
int position = 0;
foreach (char c in input)
{
WriteLine($"{c} is in position:{position++}");
}
#endregion
WriteLine("========");
#region The parallel version
Parallel.ForEach
(
input,
(char c, ParallelLoopState state, long position) =>
{
WriteLine($"{c} is in position:{position++}");
}
);
#endregion
```

以下是一些供你参考的示例输出：

```
a is in position:0
b is in position:1
c is in position:2
d is in position:3
e is in position:4
========
b is in position:1
c is in position:2
d is in position:3
a is in position:0
e is in position:4
```

### E4.3

你经常会在基于搜索的算法中看到它们的身影。

是的，它们确实非常相似。让我们看看官方文档是如何描述它们的。对于 `Stop` 方法，微软声明如下（参见 [`https://learn.microsoft.com/zh-cn/dotnet/api/system.threading.tasks.parallelloopstate.stop?view=net-8.0`](https://learn.microsoft.com/zh-cn/dotnet/api/system.threading.tasks.parallelloopstate.stop%253Fview%253Dnet-8.0)）：

> *通知* [`Parallel`](https://learn.microsoft.com/zh-cn/dotnet/api/system.threading.tasks.parallel%253Fview%253Dnet-8.0) *循环应在系统方便时尽早停止执行。*

然而，对于 `Break` 方法，微软声明如下（参见 [`https://learn.microsoft.com/zh-cn/dotnet/api/system.threading.tasks.parallelloopstate.break?view=net-8.0#system-threading-tasks-parallelloopstate-break`](https://learn.microsoft.com/zh-cn/dotnet/api/system.threading.tasks.parallelloopstate.break%253Fview%253Dnet-8.0%2523system-threading-tasks-parallelloopstate-break)）：

> *通知* [`Parallel`](https://learn.microsoft.com/zh-cn/dotnet/api/system.threading.tasks.parallel%253Fview%253Dnet-8.0) *循环应在系统方便时尽早停止执行* ***当前迭代之后的迭代***。

现在考虑这样一种情况：你使用并行 `for` 循环在数据结构中搜索特定元素。通常，你可以使用 `Stop` 方法或 `Break` 方法。然而，在基于搜索的算法中，如果你找到了所需的元素，你可以立即停止搜索操作。

再考虑另一种情况：你发现了一个典型故障，因此继续运行应用程序没有意义。所以，在这种情况下，我倾向于使用 `Stop` 方法。

### E4.4

以下是一些示例输出：

```
Trying to print a message. Started: 1
I'm performing a lengthy operation. Started: 2
Hello reader! Started: 3
Have a nice day! Finished: 3
I am free now! Finished: 2
Error: invalid operation
```

**解释：** 请注意，你在输出末尾看到了异常。文档证实了以下内容（参见 [`https://learn.microsoft.com/zh-cn/previous-versions/msp-n-p/ff963549(v=pandp.10)?redirectedfrom=MSDN`](https://learn.microsoft.com/zh-cn/previous-versions/msp-n-p/ff963549(v=pandp.10)%253Fredirectedfrom%253DMSDN)）：

> 在`Parallel.Invoke`执行期间发生的任何异常都会被延迟，并在所有任务完成后重新抛出。所有异常都会作为`AggregateException`实例的内部异常重新抛出。

### E4.5

您应该会看到以下输出：

```
Caught error: MaxDegreeOfParallelism ('0') must be a non-zero value. (Parameter 'MaxDegreeOfParallelism')
Actual value was 0.
```

**附加说明：** 不允许将`MaxDegreeOfParallelism`属性的值设置为零或小于 -1 的值；否则会看到`ArgumentOutOfRangeException`。但是，您可以将其设置为 -1。文档说明如下（参见 [`https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.paralleloptions.maxdegreeofparallelism?view=net-8.0#system-threading-tasks-paralleloptions-maxdegreeofparallelism`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.paralleloptions.maxdegreeofparallelism%253Fview%253Dnet-8.0%2523system-threading-tasks-paralleloptions-maxdegreeofparallelism)）：

> 正属性值将并发操作数限制为设定值。如果为 -1，则对并发运行的操作数没有限制（`ForEachAsync`方法除外，其中 -1 表示`ProcessorCount`）。

### E4.6

以下是一个示例实现及其优化版本：

```csharp
using System.Diagnostics;
using static System.Console;
List numbers = [.. ParallelEnumerable.Range(1, 1000)];
WriteLine($"Calculating the sum of 1 to 1000.");
#region Without using thread local variable
var stopWatch = Stopwatch.StartNew();
int total = 0;
Parallel.ForEach(
numbers,
(x) =>
{
Interlocked.Add(ref total, x);
}
);
stopWatch.Stop();
WriteLine($"The sum is: {total}");
WriteLine($"The elapsed time is {stopWatch.ElapsedTicks} timer ticks.");
WriteLine("____________");
#endregion
WriteLine($"Fine-tuning the application now.");
#region Using thread local variable
stopWatch = Stopwatch.StartNew();
total = 0;
Parallel.ForEach(
numbers,
() =>0,
(int num, ParallelLoopState state, int subTotal) =>
{
return num + subTotal;
},
subTotal =>
{
Interlocked.Add(ref total, subTotal);
}
);
stopWatch.Stop();
WriteLine($"The sum is: {total}");
WriteLine($"Now the elapsed time is {stopWatch.ElapsedTicks} timer ticks.");
#endregion
```

以下是示例输出：

```
Calculating the sum of 1 to 1000.
The sum is:  500500
The elapsed time is 258695 timer ticks.
____________
Fine-tuning the application now.
The sum is:  500500
Now the elapsed time is 31290 timer ticks.
```