# 第 5 章：并行循环

在下一章中，我们将把注意力转向并行循环，继续探讨如何利用基本构建块来构建复杂功能。这些循环通过你在本章及之前章节中见过的类和技术实现，并且非常实用。

## 并行循环

*代码清单 5-1：并行 For 循环*

```csharp
using System;
using System.Threading.Tasks;

namespace Listing_01 {
    class Listing_01 {
        static void Main(string[] args) {
            // 创建用于存放数据和结果的数组
            int[] dataItems = new int[100];
            double[] resultItems = new double[100];

            // 创建数据项
            for (int i = 0; i < dataItems.Length; i++) {
                dataItems[i] = i;
            }

            // 在并行 for 循环中处理数据
            Parallel.For(0, dataItems.Length, (index) => {
                resultItems[index] = Math.Pow(dataItems[index],2);
            });

            // 等待输入后退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

### 并行循环与顺序循环

`For`和`foreach`循环是 C#开发的基石，新手程序员很快就会发现它们成为频繁使用（有时甚至被滥用！）的工具。`for`和`foreach`关键字创建的是*顺序循环*，之所以这样称呼，是因为每次迭代必须等前一次迭代完成后才能开始。

TPL 支持*并行循环*；也就是说，循环中的迭代会以某种程度的并发方式执行。你可以在代码清单 5-1 中看到一个简单示例，该示例计算了 100 个整数值的平方。由于这是一个并行循环，部分计算将并行执行。

在本章中，我将向你展示如何创建和使用并行循环，从代码清单 5-1 中的基本循环开始，逐步深入到更复杂的变体。这个主题有些特别，因为并行循环是一种便利的抽象，它基于我们在前几章中探讨的功能构建而成。一旦掌握了它们，你会发现并行循环对于某些类型的编程问题来说，比`Task`更方便、更易用，也往往更简单。但为了达到这种简洁性，需要掌握大量信息。表 5-1 总结了本章的关键内容。

*表 5-1：并行循环与操作*

| 问题 | 解决方案 | 代码清单 |
|---------|----------|---------|
| 并发执行操作。 | 使用`Parallel.Invoke()`方法。 | 5-2 |
| 并发遍历一系列整数值。 | 使用`Parallel.For()`方法。 | 5-1 和 5-3 |
| 并发处理数组或集合中的一系列项。 | 使用`Parallel.ForEach()`方法。 | 5-4 |
| 遍历一系列步进整数值。 | 使用`yield`关键字创建自定义的`IEnumerable<>`，生成步进整数结果。与`Parallel.ForEach()`方法配合使用。 | 5-5 |
| 限制并行循环的并发度或指定自定义任务调度器。 | 创建`ParallelOptions`实例，设置相应属性，并将其作为参数传递给`Parallel.For()`或`Parallel.ForEach()`。 | 5-6 |
| 跳出并行循环。 | 创建`ParallelLoopState`实例，将其作为参数传递给`Parallel.For()`或`Parallel.ForEach()`，并调用`Break()`或`Stop()`方法。 | 5-7 和 5-8 |
| 检查循环状态。 | 检查`Parallel.For()`和`Parallel.ForEach()`方法返回的`ParallelLoopResult`实例的属性。 | 5-9 |
| 取消并行循环。 | 创建`ParallelOptions`实例，并设置`CancellationToken`属性。将该选项作为参数传递给`Parallel.For()`或`Parallel.ForEach()`，然后取消令牌。 | 5-10 |
| 在并行循环中使用线程本地存储。 | 使用带有线程本地数据的`Parallel.For()`或`Parallel.ForEach()`版本。 | 5-11 和 5-12 |

`Parallel.ForEach()` 方法允许为循环的每次迭代初始化和处理一个线程局部变量。

执行具有链式依赖关系的循环。使用顺序循环和并行循环的组合。

将数据分区成块。使用静态的 `Partition.Create()` 方法。

使用自定义策略对数据进行分区。从 `Partition` 或 `OrderablePartition` 类派生。

## Parallel 类

并行循环是通过 `System.Threading.Tasks.Parallel` 类实现的，这将是本章大部分内容的重点。由于没有与 `for` 和 `foreach` 关键字对应的并行版本，因此并行循环是使用 `Parallel` 类的方法来执行的。

并行循环会代表你创建和管理 `Task`。如果你已经掌握了如何创建和协调 `Task`，那么你可以创建自己的并行循环来处理数据。但你没有必要这样做；`System.Threading.Tasks.Parallel` 类提供了一些非常方便的实用方法，为你处理了这些细节。在本节中，我将带你了解如何使用这个类来实现有用且高效的并行循环。

### 调用操作

`Parallel` 类最基本的功能是通过 `Invoke()` 方法并发执行操作；这个功能构成了我们在“使用并行循环”一节中介绍的并行 `for` 和 `foreach` 循环的基础。清单 5-2 演示了 `Invoke()` 方法的使用，该方法接收一个 `System.Action` 数组来执行。该清单演示了内联匿名定义以及在数组中显式定义的 `Action`；它还演示了使用 `Task` 类显式实现的等效语句。

*清单 5-2. 使用 `Parallel.Invoke()` 方法执行操作*

```
using System;
using System.Threading.Tasks;

namespace Listing_02 {
    class Listing_02 {
        static void Main(string[] args) {

            // 调用由 lambda 表达式描述的操作
            Parallel.Invoke(
                () => Console.WriteLine("Action 1"),
                () => Console.WriteLine("Action 2"),
                () => Console.WriteLine("Action 3"));

            // 显式创建一个操作数组
            Action[] actions = new Action[3];
            actions[0] = new Action(() => Console.WriteLine("Action 4"));
            actions[1] = new Action(() => Console.WriteLine("Action 5"));
            actions[2] = new Action(() => Console.WriteLine("Action 6"));

            // 调用操作数组
            Parallel.Invoke(actions);

            // 使用显式任务创建相同的效果
            Task parent = Task.Factory.StartNew(() => {
                foreach (Action action in actions) {
                    Task.Factory.StartNew(action, TaskCreationOptions.AttachedToParent);
                }
            });

            // 等待任务完成
            parent.Wait();

            // 退出前等待输入
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

`Invoke()` 方法会阻塞，直到所有 `Action` 都执行完毕，这相当于创建附加的子 `Task`。任何由 `Action` 抛出的异常都会被封装到一个 `System.AggregateException` 中，并由 `Invoke()` 方法抛出（有关如何处理 `AggregateException` 的详细信息，请参见第 2 章）。鉴于你已经在之前的章节中掌握了 `Task` 的使用，你不会经常使用 `Parallel.Invoke()`——甚至可能根本不会用到——但是，这个方法确实为 `Parallel` 类更有用的特性（即并行循环）提供了基础。

**提示** 你可以使用 `ParallelOptions` 类指定选项来控制 `Action` 的执行；详情请参见本章的“设置并行循环选项”一节。

### 使用并行循环

如果你做过任何编程，你都会遇到过 `for` 和 `foreach` 循环，例如下面的代码。

```
for (int i = 0; i < 100; i++) {
    // ... 循环体...
    // 执行第 i 项工作
}

int[] dataItems = new int[100];
foreach (int i in dataItems) {
    // ... 循环体...
    // 处理第 i 个数据项
}
```

`for` 循环将一组代码语句（循环体）执行指定的次数；循环体可以通过使用循环计数器（在代码片段中是变量 `i`）来确定当前执行的是哪一次迭代。

`foreach` 循环为实现了 `System.Collection.IEnumerable` 或 `System.Collections.Generic.IEnumerable<T>` 接口的类型中的每个项执行循环体中的语句。有很多类型实现了这些接口，包括集合类和数组。在代码片段中，循环体将为 `int` 数组中的每个元素执行，并且循环体通过变量 `i` 依次接收数组中的每个项。

这两个循环都是*顺序*的，也就是说，一次循环体的执行完成之后，下一次才会开始。`Parallel` 类提供了让我们创建*并行循环*的特性，在并行循环中，循环体被并发执行，因此可以同时处理不同的值。

#### 创建基本的并行 *For* 循环

创建一个基本的并行 `for` 循环只需调用 `Parallel.For()` 方法，并提供三个参数。第一个参数是起始索引，第二个参数是结束索引，第三个参数是 `System.Action<int>`，表示应该为每个索引值执行的循环体。传递给 `Action` 的 `int` 是当前迭代的索引值。清单 5-3 演示了一个基本的并行 `for` 循环。

*清单 5-3. 一个基本的并行 for 循环*

```
using System;
using System.Threading.Tasks;

namespace Listing_03 {
    class Listing_03 {
        static void Main(string[] args) {

            Parallel.For(0, 10, index => {
                Console.WriteLine("Task ID {0} processing index: {1}",
                    Task.CurrentId, index);
            });

            // 退出前等待输入
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

循环体打印出执行 `Action` 的 `Task` 的 ID 以及当前迭代的索引。运行清单 5-3 会产生以下输出，尽管你可能会看到细微的差异：

```
Task ID 1 processing index: 0
Task ID 4 processing index: 6
Task ID 3 processing index: 4
Task ID 3 processing index: 5
Task ID 3 processing index: 9
Task ID 3 processing index: 3
Task ID 1 processing index: 1
Task ID 5 processing index: 8
Task ID 2 processing index: 2
Task ID 4 processing index: 7
Press any key to continue . . .
```

有几点需要注意。起始索引值是*包含*的，这意味着你为此参数指定的值将使用循环体进行处理。结束索引是*排除*的，这意味着你为此参数指定的值将*不会*使用循环体进行处理。这意味着清单中使用的起始和结束索引（分别为 `0` 和 `10`）等效于如下的顺序循环：

```
for (int i = 0; i < 10; i++) {
    //...循环体...
}
```

从结果中你可以看到，`Task` 被用来处理多个索引值。例如，ID 为 3 的 `Task` 处理了索引值 4、5、9 和 3。你还会看到索引值不是按顺序处理的。与 TPL 的许多情况一样，你不能依赖特定的处理顺序。

#### 创建基本的并行 *ForEach* 循环

### 并行循环

并行 `for` 循环可能很有用，但它们受到一个限制：循环体只能从 `Parallel` 类接收索引。如果你需要对实际的数值进行操作，这非常棒；但除此之外，你需要读取一些外部数据，其中索引值是键，正如本章开头的清单 5-1 所示——索引值用于从一个数组中获取源数据，并将处理后的值放入另一个数组中。

并行 `foreach` 循环更加灵活。它可以处理通过 `IEnumerable` 提供的任何项目集。你可以使用 `Parallel.ForEach()` 方法创建并行 `foreach` 循环，其基本形式接受一个 `IEnumerable<T>` 实现和一个用于处理每个项目的 `Action<T>`。此功能的一个明显应用是并行处理集合中的元素，如清单 5-4 所示。

*清单 5-4. 使用 `Parallel.ForEach()` 处理集合*

```
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

namespace Listing_04 {
    class Listing_04 {
        static void Main(string[] args) {
            // 创建一个字符串集合
            List<string> dataList = new List<string> {
                "the", "quick", "brown", "fox", "jumps", "etc"
            };

            // 使用并行 foreach 循环处理集合中的元素
            Parallel.ForEach(dataList, item => {
                Console.WriteLine("项目 {0} 有 {1} 个字符", item, item.Length);
            });

            // 等待输入后再退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## `Parallel.For` 的局限性

`Parallel.For` 的局限性之一是所有索引值都会被处理，这使得无法创建与顺序循环等效的并行版本，例如以下循环，它每次迭代将循环计数器递增 2 以创建步进索引：

```
for (int i = 0; i < 10; i +=2) {
    //...循环体...
}
```

幸运的是，我们可以通过使用 `Parallel.ForEach()` 并创建一个仅包含步进值的 `IEnumerable` 来实现相同的效果，如清单 5-5 所示。

*清单 5-5. 创建步进循环*

```
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

namespace Listing_05 {
    class Listing_05 {
        static IEnumerable<int> SteppedIterator(int startIndex,
            int endEndex, int stepSize) {
            for (int i = startIndex; i < endEndex; i += stepSize) {
                yield return i;
            }
        }

        static void Main(string[] args) {
            Parallel.ForEach(SteppedIterator(0, 10, 2), index => {
                Console.WriteLine("索引值: {0}", index);
            });

            // 等待输入后再退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

静态 `SteppedIterator()` 方法创建一个 `IEnumerable<int>`，其中包含 `startIndex` 和 `endIndex` 之间步长为 `stepSize` 的值。然后将其用作 `Parallel.ForEach()` 方法的输入，该方法对枚举中的每个值执行 `Action`。运行清单 5-5 会产生以下结果：

[www.it-ebooks.info](http://www.it-ebooks.info/)

```
索引值: 0
索引值: 4
索引值: 8
索引值: 2
索引值: 6
按回车键结束
```

## 设置并行循环选项

你可以通过将 `ParallelOptions` 类的实例作为参数传递给 `Parallel.For()` 或 `Parallel.ForEach()` 来影响并行循环的行为。`ParallelOptions` 中有三个属性，如表 5-2 所述。

*表 5-2. `System.Threading.Tasks.ParallelOptions` 类的属性*

| 属性 | 描述 |
|----------|-------------|
| `CancellationToken` | 获取或设置一个 `CancellationToken`（请参阅本章后面的“取消并行循环”部分）。 |
| `MaxDegreeOfParallelism` | 获取或设置并行循环的最大并发数。将此属性设置为 `-1` 表示不设置并发限制。 |
| `TaskScheduler` | 获取或设置将用于并行循环中创建的 `Task` 的调度程序。将此属性设置为 null 将使用默认调度程序。 |

表 5-2 中的三个属性是 `ParallelOptions` 类的唯一成员。`CancellationToken` 属性将在本章后面讨论。`TaskScheduler` 属性允许你指定一个自定义任务调度程序，该调度程序将应用于并行循环创建的 `Task`；我们在上一章中介绍了创建和使用自定义调度程序的方法。

剩下的属性 `MaxDegreeOfParallelism` 允许你限制执行并行循环时并发执行的 `Task` 数量。设置一个较高的限制并不会提高并行度；你只能通过此属性设置一个并发上限。指定值为 `0`（即完全不允许并发）将导致 `Parallel.For()` 和 `Parallel.ForEach()` 抛出异常。

`Parallel.For` 和 `Parallel.ForEach` 都有接受 `ParallelOptions` 实例作为参数的重载版本。清单 5-6 展示了这两个方法如何与一个将并发限制为一个 `Task`（即实际上为顺序执行）的 `ParallelOptions` 实例一起使用。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 并行循环

### 清单 5-6. 为并行循环设置选项

```
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_06 {
    class Listing_06 {
        static void Main(string[] args) {
            // 创建一个 ParallelOptions 实例
            // 并将最大并发数设置为 1
            ParallelOptions options
                = new ParallelOptions() { MaxDegreeOfParallelism = 1 };

            // 执行一个并行 for 循环
            Parallel.For(0, 10, options, index => {
                Console.WriteLine("For 索引 {0} 已启动", index);
                Thread.Sleep(500);
                Console.WriteLine("For 索引 {0} 已完成", index);
            });

            // 创建一个待处理的整数数组
            int[] dataElements = new int[] { 0, 2, 4, 6, 8 };

            // 执行一个并行 foreach 循环
            Parallel.ForEach(dataElements, options, index => {
                Console.WriteLine("ForEach 索引 {0} 已启动", index);
                Thread.Sleep(500);
                Console.WriteLine("ForEach 索引 {0} 已完成", index);
            });

            // 等待输入后再退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

---

182

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 并行循环

## 中断和停止并行循环

顺序循环并不总是会运行到完成，并行循环也是如此。假设我们有一个字符串集合，想要找到其中包含字母 `k` 的那个。我们可以编写一个顺序循环如下：

```csharp
List<string> dataItems
    = new List<string>() { "an", "apple", "a", "day",
        "keeps", "the", "doctor", "away" };

foreach (string item in dataItems) {
    if (item.Contains("k")) {
        Console.WriteLine("命中: {0}", item);
        break;
    } else {
        Console.WriteLine("未命中: {0}", item);
    }
}
```

这个循环逐个遍历集合中的元素，直到遇到单词 `keeps`，此时 `break` 关键字终止循环。你不能在并行循环中使用 `break`，但可以通过 `ParallelLoopState` 类达到相同的效果。

`Parallel.For()` 和 `Parallel.ForEach()` 方法具有重载版本，其中 `Action` 参数为 `Action<int, ParallelLoopState>`（用于 `Parallel.For()`）和 `Action<T, ParallelLoopState>`（其中 `T` 是与 `Parallel.ForEach()` 一起使用的 `IEnumerable` 的类型）。以下代码片段演示了这两种形式：

```csharp
Parallel.For(0, 100, (int index, ParallelLoopState loopState) => {
    // ...循环体...
});
```

```csharp
string[] dataItems = new string[] { "an", "apple", "a" };

Parallel.ForEach(dataItems, (string item, ParallelLoopState loopState) => {

// ...循环体...

});
```

`ParallelLoopState` 的实例由 `Parallel` 类自动创建，并传递给您的 `Action`。我发现更容易在 lambda 表达式中声明变量的类型，以便 Visual Studio IntelliSense 正常工作，因为 Visual Studio 无法确定参数的类型。

`ParallelLoopState` 类包含 `Stop()` 和 `Break()` 方法，可用于停止并行循环的完成。这些方法以及 `ParallelLoopState` 类的其他成员总结在表 5-3 中。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 并行循环

### 表 5-3. `System.Threading.Tasks.ParallelLoopState` 类的成员

| 成员 | 描述 |
|------|------|
| `Stop()` | 请求循环尽快停止执行。 |
| `Break()` | 请求循环尽快停止执行当前迭代之后的迭代。 |
| `IsExceptional` | 如果循环的任何迭代抛出了异常，则返回 `true`。 |
| `IsStopped` | 如果任何迭代调用了 `Stop()`，则返回 `true`。 |
| `LowestBreakIteration` | 返回调用 `Break()` 的最低迭代的索引。 |
| `ShouldExitCurrentIteration` | 如果当前迭代应退出，则返回 `true`。 |

`Stop()` 方法在您寻找特定结果时非常有用，就像在顺序循环中我们寻找包含字母 `k` 的单词一样。当您调用 `Stop()` 时，`Parallel` 类不会启动任何新的迭代。然而，已经运行的迭代可能会继续执行，并且正如您之前所见，`Task` 用于处理多个迭代值，因此即使您调用了 `Stop()`，某些数据项可能仍会被继续处理。

`Break()` 方法略有不同。如果您在第十次迭代中调用 `Break()`，则不会启动进一步的迭代，除了那些需要处理第一到第九项的迭代。其他迭代可能已经在运行（包括处理后续项的迭代），并且会完成，这意味着您至少可以保证处理前十个项，但最终可能会处理更多。

如果 `Stop()` 和 `Break()` 看起来有点模糊，那是因为并行循环中的项不是按顺序处理的。这个说法可能显而易见，但并行循环固有的权衡是，并发性能的提升是以提前终止循环时缺乏精确性为代价的。清单 5-7 演示了一个使用 `Stop()` 的并行循环；这是查找包含字母 `k` 的单词的并行实现。

### 清单 5-7. 在并行循环中使用 `Stop()`

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

namespace Listing_07 {
    class Program {
        static void Main(string[] args) {

            List<string> dataItems
                = new List<string>() { "an", "apple", "a", "day",
                    "keeps", "the", "doctor", "away" };

            Parallel.ForEach(dataItems, (string item, ParallelLoopState state) => {
                if (item.Contains("k")) {
                    Console.WriteLine("Hit: {0}", item);
                    state.Stop();
                } else {
                    Console.WriteLine("Miss: {0}", item);
                }
            });

            // 等待输入后再退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

运行清单 5-7 会产生以下结果：

```
Miss: an
Miss: day
Miss: the
Miss: apple
Miss: doctor
Miss: a
Hit: keeps
Miss: away
Press enter to finish
```

请注意，即使找到了匹配项，集合中的所有项都已被处理。这说明了停止并行循环时略微不可预测的性质。清单 5-8 演示了一个使用`Break()`方法的并行循环，当索引的平方大于 100 时调用该方法。

### 清单 5-8. 在并行循环中使用`Break()`

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

namespace Listing_08 {
    class Listing_08 {
        static void Main(string[] args) {

            ParallelLoopResult res = Parallel.For(0, 100,
                (int index, ParallelLoopState loopState) => {

                    // 计算索引的平方
                    double sqr = Math.Pow(index, 2);

                    // 如果平方值大于 100 则中断
                    if (sqr > 100) {
                        Console.WriteLine("Breaking on index {0}", index);
                        loopState.Break();
                    } else {
                        // 输出值
                        Console.WriteLine("Square value of {0} is {1}", index, sqr);
                    }
                });

            // 等待输入后再退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

运行该清单会产生以下结果。请注意索引值的范围是如何被分解的，以便`Task`可以在不同的点开始处理？索引平方产生的值超过了我们的阈值，因此这些迭代立即终止。

```
Square value of 0 is 0
Breaking on index 25
Square value of 2 is 4
Square value of 3 is 9
Square value of 4 is 16
Square value of 5 is 25
Square value of 6 is 36
Square value of 7 is 49
Square value of 8 is 64
Square value of 9 is 81
Square value of 10 is 100
Breaking on index 11
Breaking on index 75
Square value of 1 is 1
Breaking on index 50
Press enter to finish
```

当在此示例中多次调用`Break()`时，`Parallel`类确保处理所有在调用`Break()`的最低索引之前的项。在清单 5-8 中，`Break()`在索引 11、25、75 和 50 处被调用。在这种情况下，最低的 break 发生在索引 11；因此，所有索引 11 之前的项都将被处理。

三个`ParallelLoopState`属性`IsStopped`、`LowestBreakIteration`和`ShouldExitCurrentIteration`允许您通过从迭代内部检查循环的整体状态来提高并行循环的响应性。检查这些值，特别是在需要很长时间才能完成的迭代中，将减少在调用`Break()`或`Stop()`后不需要的处理量。

> **提示** 有关如何从`Parallel.For()`和`Parallel.ForEach()`方法外部确定是否调用了`Break()`或`Stop()`的详细信息，请参阅“获取循环结果”部分。

## 处理并行循环异常

如果在顺序循环中抛出异常，循环将停止，并且不会执行进一步的迭代。如果在并行循环中抛出异常，则不会启动新的迭代，但允许已在进行中的迭代完成。

您可以通过检查`ParallelLoopState`类的`IsExceptional`属性来检测是否在另一个迭代中抛出了异常（此类在前一节中描述）。

由迭代抛出的异常被收集并打包成一个`System.AggregateException`，由`Parallel.For()`和`Parallel.ForEach()`方法抛出。有关如何处理`AggregateException`的详细信息，请参阅第 2 章。

> **提示** 有关如何确定在`Parallel.For()`和`Parallel.ForEach()`方法内部是否抛出了异常的详细信息，请参阅“获取循环结果”部分。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 并行循环

## 获取循环结果

`Parallel.For()`和`Parallel.ForEach()`方法返回的结果是`System.Threading.Tasks.ParallelLoopResult`结构的一个实例。`ParallelLoopResult`包含两个属性，可用于判断是否调用了`Break()`或`Stop()`。表 5-4 总结了这些属性。

*表 5-4. `System.Threading.Tasks.ParallelLoopResult`结构的属性*

| 成员 | 描述 |
|------|------|
| `IsCompleted` | 如果所有循环迭代均已完成，且未调用`Stop()`和`Break()`，则返回`true`。 |
| `LowestBreakIteration` | 返回调用`Break()`方法的最低迭代索引。 |

清单 5-9 展示了`ParallelLoopResult`的使用，该结果由一个循环产生，其中某个迭代调用了`ParallelLoopState.Stop()`方法。

*清单 5-9. 使用`ParallelLoopResult`结构*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_09 {
    class Listing_09 {
        static void Main(string[] args) {

            // run a parallel loop in which one of
            // the iterations calls Stop()
            ParallelLoopResult loopResult =
                Parallel.For(0, 10, (int index, ParallelLoopState loopState) => {
                    if (index == 2) {
                        loopState.Stop();
                    }
                });

            // get the details from the loop result
            Console.WriteLine("Loop Result");
            Console.WriteLine("IsCompleted: {0}", loopResult.IsCompleted);
            Console.WriteLine("BreakValue: {0}", loopResult.LowestBreakIteration.HasValue);

            // wait for input before exiting
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 并行循环

如果`IsCompleted`返回`false`且`LowestBreakIteration.HasValue()`也返回`false`，则表明已调用`Stop()`方法。表 5-5 总结了属性结果的组合及其含义。

*表 5-5. 使用`ParallelLoopResult`结构判断循环状态*

| `IsCompleted` | `LowestBreakIteration.HasValue()` | 描述 |
|---------------|-----------------------------------|------|
| `true` | `false` | 既未调用`Stop()`也未调用`Break()`。 |
| `false` | `false` | 调用了`Stop()`。 |
| `false` | `true` | 调用了`Break()`。 |

### 取消并行循环

`Parallel.For()`和`Parallel.ForEach()`方法会监视通过`ParallelOptions`类实例提供的`CancellationToken`。有关详细信息，请参阅本章前面的“设置并行循环选项”一节，关于标准化取消机制的更多信息，请参阅第 2 章。

当获取令牌的`CancellationTokenSource`被取消时，`Parallel`类将不会启动任何新的循环迭代，但任何正在运行的迭代将被允许完成。当所有正在运行的迭代完成后，`Parallel.For()`或`Parallel.ForEach()`方法将抛出`OperationCancellationException`。

清单 5-10 演示了如何取消并行循环。请注意，在该示例中，取消操作由`Task`执行，因为`Parallel.For()`方法会阻塞主应用程序线程。因此，并行循环或取消操作需要由单独的`Task`执行。

*清单 5-10. 取消并行循环*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_10 {
    class Listing_10 {
        static void Main(string[] args) {

            // create a cancellation token source
            CancellationTokenSource tokenSource
                = new CancellationTokenSource();

            // start a task that will cancel the token source
            // after a few seconds sleep
            Task.Factory.StartNew(() => {
                // sleep for 5 seconds
                Thread.Sleep(5000);
                // cancel the token source
                tokenSource.Cancel();

                // let the user know
                Console.WriteLine("Token cancelled");
            });

            // create loop options with a token
            ParallelOptions loopOptions =
                new ParallelOptions() {
                    CancellationToken = tokenSource.Token
                };

            try {
                // 执行一个指定选项的并行循环
                // 让这个循环耗时较长
                // 以便用户有时间取消操作
                Parallel.For(0, Int64.MaxValue, loopOptions, index => {
                    // 执行一些操作，仅用于占用 CPU 一小段时间
                    double result = Math.Pow(index, 3);
                    // 输出当前索引
                    Console.WriteLine("索引 {0}，结果 {1}", index, result);
                    // 让线程休眠，仅用于降低执行速度
                    Thread.Sleep(100);
                });
            } catch (OperationCanceledException) {
                Console.WriteLine("已捕获取消异常...");
            }

            // 退出前等待输入
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 并行循环

### 在并行循环中使用线程本地存储

第 3 章介绍了线程本地存储（TLS），其中每个线程拥有自己独立的变量副本。`Parallel.For()` 和 `Parallel.ForEach()` 方法提供了支持 TLS 的重载版本，你可以利用它在并行循环迭代之间高效地共享数据，并从并行循环中获取单一结果值。

以下是一个需要同步的简单并行循环示例。`total` 变量在循环的各个迭代之间共享，由于这些迭代可能并发执行，因此存在数据争用的风险。

```csharp
int total = 0;

Parallel.For(0, 100, index => {
    Interlocked.Add(ref total, index);
});
```

为了避免数据争用，我们使用 `System.Threading.Interlocked` 类来安全地将当前迭代的 `index` 值累加到 `total` 中。由于并行循环包含 100 个步骤，`Interlocked` 类将被调用 100 次，而正如你所知，同步操作存在开销——因此我们需要承担这 100 次开销。

清单 5-11 展示了将上述循环改写为使用循环 TLS 的版本。

*清单 5-11. 使用 TLS 的并行 for 循环*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_11 {
    class Listing_11 {
        static void Main(string[] args) {

            int total = 0;

            Parallel.For(
                0,
                100,
                () => 0,
                (int index, ParallelLoopState loopState, int tlsValue) => {
                    tlsValue += index;
                    return tlsValue;
                },
                value => Interlocked.Add(ref total, value));

            Console.WriteLine("总计: {0}", total);

            // 退出前等待输入
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

在清单 5-11 中，`Parallel.For()` 的第一个和第二个参数分别是起始索引值和结束索引值。

第三个参数是一个委托，用于初始化线程本地类型的实例。在我们的示例中，这是一个值为 `0` 的 `int` 类型。

当你使用并行循环时，数据会被分解成一系列数据块（称为*区块*或*分区*），这些数据块会被并发处理。数据如何分区的细节取决于应用于循环的*分区策略*，我将在本章后面解释如何选择策略。TLS 初始化委托会为每个数据分区调用一次。在我们的示例中，它创建了一个值为 `0` 的 `int` 类型。使用 TLS 时，你无需担心分区的具体细节，只需知道该委托可能会被调用多次即可。

第四个参数是循环体，它是一个包含三个参数的 `Action`：当前迭代索引、循环的 `ParallelLoopState` 以及线程本地变量的当前值。这个 `Action` 会为每个索引值调用一次，并且必须返回与线程本地变量类型相同的结果。

在示例中，我们将当前索引值累加到线程本地变量中，并返回结果。

最后一个参数是一个 `Action`，它接收 TLS 值，并且会为每个数据分区调用一次。

此操作是 TLS 初始化委托的补充。在示例中，我们使用 `Interlocked` 类来安全地更新总计数。

在循环中使用 TLS 的好处是，你无需在循环体内同步对变量的访问。在清单 5-11 中，`Interlocked` 类在每个数据分区中仅使用一次。在我的测试系统上，默认的实践者通常将清单 5-11 中的数据分成四个分区，与原始循环相比，对 `Interlocked` 的调用减少了 96 次。具体的节省量取决于源数据和所使用的分区策略；迭代次数越多，开销节省就越大。

清单 5-12 展示了一个带有 TLS 的 `Parallel.ForEach()` 循环，并说明你可以使用第 3 章中描述的任何同步技术来协调 TLS 值与并行循环外部的变量。

*清单 5-12\. 带有 TLS 的 Parallel.ForEach 循环*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_12 {
    class Listing_12 {
        static void Main(string[] args) {

            // 创建匹配单词的运行总数
            int matchedWords = 0;

            // 创建一个锁对象
            object lockObj = new object();

            // 定义源数据
            string[] dataItems
            = new string[] { "an", "apple", "a", "day",
                "keeps", "the", "doctor", "away" };

            // 执行带有 TLS 的并行 foreach 循环
            Parallel.ForEach(
                dataItems,
                () => 0,
                (string item, ParallelLoopState loopState, int tlsValue) => {
                    // 如果项目包含字母 'a'，则增加 tls 值
                    if (item.Contains("a")) {
                        tlsValue++;
                    }
                    return tlsValue;
                },
                tlsValue => {
                    lock (lockObj) {
                        matchedWords += tlsValue;
                    }
                });

            Console.WriteLine("匹配数: {0}", matchedWords);

            // 退出前等待输入
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

## 执行具有依赖关系的并行循环

本章到目前为止的并行循环都是所谓的*极易并行*问题的示例。这个名称不太恰当，但它意味着所执行的工作非常容易并行化，因为每个数据元素可以独立于其他任何元素进行处理；这使得项目可以按任意顺序和任意并发度进行处理。换句话说，这些问题非常适合演示 .NET 新的并行编程特性，它们处于项目依赖关系谱系的一端。

在谱系的另一端，是数据项之间具有高度依赖关系的问题，例如，生成斐波那契数列，其中每个项是前两个项之和（以 0 和 1 作为种子值），这是一个最好顺序求解的问题。

中间则是某些项之间存在一定程度依赖关系的问题。

通常，最好使用第 3 章和第 4 章中的技术来协调和同步一组 `Task` 来处理此类问题。然而，有一种情况，我们可以混合使用顺序循环和并行循环来处理具有特定类型依赖关系的数据。

我想到的依赖关系是，一个数据区域中的第一个值依赖于前一个区域的最后一个值，如图 5-1 所示。第 *n* 个数据区域必须等到第 (n – 1) 个区域处理完成后才能完成，但区域内的项目可以并行处理。

*图 5-1\. 链式依赖关系*

清单 5-13 演示了这种情况。必须按顺序处理一系列银行账户交易，以确定一年中每个月的最终余额，其中每个月包含 10,000 笔交易。要确定一个月的期末余额，我们需要知道前一个月的余额。除了这种依赖关系之外，我们可以并发处理一个月的交易。

清单 5-13 通过混合使用顺序循环和并行循环来解决依赖关系问题。外部循环是顺序的，依次遍历每个月的区域。内部循环是并行的，对各个交易进行求和。一个月的并行循环结果成为下个月的种子值。

*清单 5-13\. 混合使用同步循环和并行循环*

```
using System;
using System.Threading.Tasks;

namespace Listing_13 {

    class Transaction {
        public int Amount {
            get;
            set;
        }
    }

    class Listing_13 {
        static void Main(string[] args) {

            // 创建一个随机数生成器
            Random rnd = new Random();

            // 设置创建的项目数量
            int itemsPerMonth = 100000;

            // 创建源数据
            Transaction[] sourceData = new Transaction[12 * itemsPerMonth];
            for (int i = 0; i < 12 * itemsPerMonth; i++) {
                sourceData[i] = new Transaction() { Amount = rnd.Next(-400, 500) };
            }

            // 创建结果数组
            int[] monthlyBalances = new int[12];

            for (int currentMonth = 0; currentMonth < 12; currentMonth++) {
                // 对当前月份的数据执行并行循环
                Parallel.For(
                    currentMonth * itemsPerMonth,
                    (currentMonth + 1) * itemsPerMonth,
                    new ParallelOptions(),
                    () => 0,
                    (index, loopstate, tlsBalance) => {
                        return tlsBalance += sourceData[index].Amount;
                    },
                    tlsBalance => monthlyBalances[currentMonth] += tlsBalance);
                // 并行 for 循环结束

                // 加上前一个月的余额
                if (currentMonth > 0) monthlyBalances[currentMonth]
                    += monthlyBalances[currentMonth - 1];
            }

            for (int i = 0; i < monthlyBalances.Length; i++) {
                Console.WriteLine("月份 {0} - 余额: {1}", i, monthlyBalances[i]);
            }

            // 退出前等待输入
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

通过这种方式混合使用顺序循环和并行循环，我们获得了良好的并发度，并且仍然受益于使用 `Parallel.For()` 循环的简单性。你可能会想用同步来替换顺序循环以达到类似的效果；请参阅本章后面的“常见问题及其原因”部分，了解一个经常遇到的陷阱。

## 选择分区策略

当你使用并行循环时，你提供的数据会被分解成*分区*，这些分区被并发处理。分区是一种性能优化——如果执行并行循环的 `Task` 必须从数据源逐个获取每个项目，那么为避免同一项目被多个 `Task` 获取和处理所需的同步开销将超过任何并行性能增益。相反，分区意味着 `Task` 一次性从数据源请求多个项目，从而减少了所需的同步量。

*分区器*将数据源分解成多个分区。有许多不同的分区方法，所使用的技术可能会影响并行循环的性能。TPL 包含了默认的分区器策略，这些策略在广泛的数据源和硬件配置上都能提供良好的性能。然而，你可能会发现，通过使用针对你的数据源定制的分区策略，可以从并行循环中获得更好的性能。

本节将解释默认分区器的工作原理，向你展示如何使用一种称为*分块*的技术来改善小循环体的性能，以及如何创建和使用自定义分区器。

## 分区与分区器

分区会被传递给使用者，使用者从分区中取出数据项并进行处理。在并行循环中，使用者就是`Task`：它们向分区器请求一个分区，然后逐个从分区中取出数据项，并调用循环体来处理这些数据项。

分区器有两种类型：*静态*分区器和*动态*分区器。我们将在第 6 章研究 PLINQ 时探讨静态分区器，因此现在先聚焦于动态分区器——这也是并行循环所使用的类型。动态分区器无法预先知道会被请求多少个分区，因此它需要能够动态地划分数据。处理这个问题的一种常见方法是将数据分解成小的*块*。

当创建一个动态分区时，分区器会先给该分区一个数据块，以便开始为使用者提供服务。当使用者取完第一个块中的所有数据项后，分区器会再给该分区另一个块。这个过程会持续进行，直到所有块都被使用完毕。

如果只有一个使用者，因此也只有一个分区，那么所有块都会被传递给同一个分区，所有数据项也由同一个使用者处理。如果有多个使用者，就会有多个分区，块会在这些分区之间分配，这样每个使用者都能接收并处理一部分数据项。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 并行循环

例如，`Parallel.ForEach()`方法中使用的默认 TPL 分区器，一开始会创建小块，也就是包含相对较少数据项的块。对于数据项数量较少的数据源，小块能提供最佳性能，因为数据项可以分散到可用的核心或 CPU 上，从而提高并发度。例如，如果你有一个包含十个数据项的集合，而分区器创建了大小为十个数据项的块，那么所有数据项都会进入一个块，这个块会被一个`Task`消耗，你的并行循环工作就会绑定到一个 CPU 或核心上。

相比之下，如果每个块只包含两个数据项，那么最多可以有五个核心有效地参与并发处理数据项。

默认的`ForEach()`分区器每次给某个分区分配三个块之后，就会将分配给该分区的块大小翻倍；这意味着块大小会随着数据源中数据项数量的增加而增长，并且在处理最大数据量时达到最大的块大小。对于大型数据源，大块能提供最佳性能。

`Parallel.For()`方法中使用的默认分区器工作方式不同。它会将要迭代的值范围分解成多个区间，这些区间随后可以并行执行。

这种策略与我在下一节中讨论的块状划分（chunking）非常相似。

## 使用块状划分分区策略

通过从小块开始，并随着处理的数据项数量增加而增大块的大小，默认分区器试图无论使用何种大小的数据源，都能提供均衡的性能。作为一种通用方法，默认分区器表现出色，但有时采用不同的方法能获得更好的结果，特别是当性能问题根本不在数据源上时。

当并行`for`循环的循环体非常小，处理一个数据元素所需时间很短时，就会出现问题。在这种情况下，为每个元素调用`System.Action`所需的时间会变成不成比例的开销。考虑清单 5-14 中的第一个并行循环，它的循环体非常小；它只是计算索引值的平方并将结果赋值给一个数组。

*清单 5-14. 具有极小循环体的并行循环*

```
using System;
using System.Threading.Tasks;

namespace Listing_14 {
    class Listing_14 {

        delegate void ProcessValue(int value);

        static double[] resultData = new double[10000000];

        static void Main(string[] args) {

            // 执行并行循环
            Parallel.For(0, resultData.Length, (int index) => {
                // 计算当前索引的结果
                resultData[index] = Math.Pow(index, 2);
            });

            // 再次执行循环，但显式使用委托
            Parallel.For(0, resultData.Length, delegate(int index) {
                resultData[index] = Math.Pow((double)index, 2);
            });

            // 再执行一次循环，但这次使用
            // 声明的委托和动作
            ProcessValue pdel = new ProcessValue(computeResultValue);
            Action<int> paction = new Action<int>(pdel);
            Parallel.For(0, resultData.Length, paction);

            // 退出前等待输入
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }

        static void computeResultValue(int indexValue) {
            resultData[indexValue] = Math.Pow(indexValue, 2);
        }
    }
}
```

使用 lambda 表达式时，很容易忘记编译器正在创建一个匿名`delegate`来包装代码语句，而这个委托必须被调用来处理并行循环中的每个数据项。实际上，清单 5-13 中的第二个循环就是 C#编译器编译第一个循环时产生的代码。

清单 5-13 中的最后一个循环使用显式`delegate`来调用`computeResultValue()`方法。需要注意的一点是，所有三个循环都是相同的，并且`delegate`被调用了 10,000,000 次。运行时调用委托所需的工作量与执行这个微不足道的循环体所需的工作量相比，是巨大的。

我们可以通过一种称为*块状划分*的分区技术来应对这个问题。我们不使用为每个索引值调用委托的`Parallel.For()`循环，而是将索引范围转换为一组`System.Tuple<int, int>`实例，其中每个`Tuple`代表一个索引值的块或区间。然后这些区间由`Parallel.ForEach()`循环处理。清单 5-15 展示了这种技术的实际应用。

*清单 5-15. 使用块状划分分区器*

```
using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

namespace Listing_15 {
    class Listing_15 {
        static void Main(string[] args) {

            // 创建结果数组
            double[] resultData = new double[10000000];

            // 创建一个将对数据进行块状划分的分区器
            OrderedPartitioner<Tuple<int, int>> chunkPart
                = Partitioner.Create(0, resultData.Length, 10000);

            // 以块为单位执行循环
            Parallel.ForEach(chunkPart, chunkRange => {
                // 遍历块区间中的所有值
                for (int i = chunkRange.Item1; i < chunkRange.Item2; i++) {
                    resultData[i] = Math.Pow(i, 2);
                }
            });

            // 退出前等待输入
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

我们可以使用`System.Collections.Concurrent.Partitioner`类的静态`Create()`方法来执行块状划分。该方法接受一个起始索引、一个结束索引，以及可选地指定每个块应代表的索引值范围。表 5-6 总结了不同的方法版本。

*表 5-6. `Partitioner.Create()` 方法版本*

| 方法重载 | 描述 |
|----------------|-------------|
| `Create(int, int)` | 使用默认区间大小对值范围进行块状划分。 |
| `Create(long, long)` | |
| `Create(int, int, int)` | 使用指定的区间大小对值范围进行块状划分。 |
| `Create(long, long, long)` | |

如果你没有指定每个块的大小，则会使用默认值；目前默认值是数据项数量除以可用处理器核心数的三倍。例如，对于 1000 个数据项在四路机器上对索引值进行分区时，每个区块将包含`1000 / (3 × 4)`个值，向下取整后每个区块有 8 个值。默认值的计算方式可能在未来的版本中发生变化，因此你不应基于此值编写代码。

`Partitioner.Create()`方法返回一个`System.Collections.Concurrent.OrderablePartitioner`实例。我将在下一节解释此类的用途，但目前你只需知道，你可以将其作为参数传递给`Parallel.ForEach()`方法，并附带一个处理`Tuple<int, int>`实例的循环体。`Tuple.Item1`值是范围的包含起始索引，`Tuple.Item2`值是范围的排除结束索引。这意味着，循环体不再处理单个项，而是创建一个顺序循环来处理一个范围内的值，如下所示：

```
// perform the loop in chunks
Parallel.ForEach(chunkPart, chunkRange => {
    // iterate through all of the values in the chunk range
    for (int i = chunkRange.Item1; i < chunkRange.Item2; i++) {
        resultData[i] = Math.Pow(i, 2);
    }
});
```

通过将 10,000,000 个索引值分解为 10,000 个区块，我们将委托的调用次数减少到 1,000 次，并改善了开销与索引处理之间的比率。

## 使用默认有序分区策略

当你使用`Parallel.ForEach()`方法时，除非你提供的第一个参数是`System.Collections.Concurrent`命名空间中`Partitioner`或`OrderablePartitioner`类的实例，否则将应用默认分区策略。在前面的示例中，我们通过创建`OrderablePartitioner`实例并将其传递给`Parallel.ForEach()`来应用区块策略。但现在，我必须承认我为了简化示例而稍微做了调整。

`OrderablePartitioner`类扩展了`Partitioner`。在前面的示例中调用`Parallel.ForEach()`时，我使用了该方法的一个版本，该版本隐式地将参数视为基类`Partitioner`的实例。我这样做是因为`OrderablePartitioner`在基类`Partitioner`基础上添加的特性在区块化时没有任何相关性。

任何分区器，无论是通过`Partitioner`还是`OrderablePartitioner`实现的，都可以自由地以任意顺序排列每个分区中的项。当项是自包含的（例如表示索引范围的`Tuple`）时，这没有问题。在这种情况下，你可以直接通过扩展类来使用`Partitioner`，或者像我在前面的示例中那样隐式使用。但是，如果数据项具有某种顺序，并且你需要保留该顺序，则需要改用`OrderablePartitioner`。清单 5-16 演示了其中的区别。

*清单 5-16. 使用有序分区器*

```csharp
using System;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Threading.Tasks;

namespace Listing_15 {
    class Listing_15 {
        static void Main(string[] args) {

            // create the source data
            IList<string> sourceData
                = new List<string>() { "an", "apple", "a", "day",
                    "keeps", "the", "doctor", "away" };

            // create an array to hold the results
            string[] resultData = new string[sourceData.Count];

            // create an orderable partitioner
            OrderablePartitioner<string> op = Partitioner.Create(sourceData);

            // perform the parallel loop
            Parallel.ForEach(op, (string item, ParallelLoopState loopState, long index) => {
                // process the item
                if (item == "apple") item = "apricot";
                // use the index to set the result in the array
                resultData[index] = item;
            });

            // print out the contents of the result array
            for (int i = 0; i < resultData.Length; i++) {
                Console.WriteLine("Item {0} is {1}", i, resultData[i]);
            }

            // 等待输入后再退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

区别在于，循环体额外接收了一个参数，即正在处理项的数值键。如果我们使用的`Parallel.ForEach()`版本将分区器视为`Partitioner`的实例而非`OrderablePartitioner`，就会丢失该信息，并且无法在项处理完毕后重建其顺序。表 5-7 展示了`Partitioner`类的静态方法，这些方法可用于使用默认策略显式创建`OrderablePartitioner`的实例。

*表 5-7. `Partitioner.Create()` 方法版本*

| 方法重载 | 描述 |
| --- | --- |
| `Create(IEnumerable<T>)` | 使用`IEnumerable<T>`作为源创建`OrderablePartitioner`。 |
| `Create(T[], bool)` | 使用数组作为源创建`OrderablePartitioner`。`bool`参数决定分区器是否支持动态分区；在并行循环中使用时，此参数必须始终为`true`。 |
| `Create(IList<T>, bool)` | 使用`IList<T>`作为源创建`OrderablePartitioner`。`bool`参数决定分区器是否支持动态分区；在并行循环中使用时，此参数必须始终为`true`。 |

## 创建自定义分区策略

如果默认或分块策略不满足需求，你可以实现自己的分区策略。具体做法是从`System.Collections.Concurrent`命名空间中的`Partitioner`或`OrderablePartitioner`类派生。

`Partitioner`是基类，子类可以支持动态分区或静态分区。

`OrderablePartitioner`扩展了`Partitioner`。两者的区别在于，`OrderablePartitioner`向使用者提供数据项*以及*它们在数据项序列中的索引。鉴于分区器可以按任意方式重新排列数据项，如果后续需要恢复项的顺序，那么为每个项提供索引号会非常有用。

我将演示如何使用这两个类实现自定义分区策略。

### 编写上下文分区器

默认分区器和分块分区器都适用于任何数据类型。编写自定义分区器的一个优势在于，你可以根据所需处理的数据类型来定制策略。本节将演示如何实现一个*上下文*分区器，并在此过程中解释如何扩展`Partitioner`类以实现自定义技术。

要开始编写分区器，我们需要一个上下文——即某种具有特定特征的数据类型，我们将针对这些特征进行专门化处理。我在清单 5-17 中定义了`WorkItem`类。

> **注意** 清单 5-17 至 5-25 包含的代码片段无法独立编译；它们需要组合在一起。如果你已从 [www.apress.com](http://www.apress.com) 下载了源代码，你会在名为`Listing_17-25`的项目中找到所有已为你组合好的代码片段。

*清单 5-17. `WorkItem` 类*

```csharp
class WorkItem {
    public int WorkDuration {
        get; set;
    }
    public void performWork() {
        // 通过休眠来模拟工作
        Thread.Sleep(WorkDuration);
    }
}
```

`WorkItem`有一个属性，用于报告处理一个实例所需的时间，以及一个通过休眠来模拟处理过程的方法。这是一个方便且简单的示例，但它代表了许多情况：你可以根据某些其他特征（例如，根据字符数加密消息）来估计处理一个实例所需的时间。