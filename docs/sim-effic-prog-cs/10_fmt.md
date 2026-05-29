# 十、内存管理

内存管理是开发人员非常关心的问题，这是一个非常大的话题。本章旨在以简单的方式触及要点，并帮助您理解它们在编程中的重要性。

在创建应用时，仅仅遵循一些设计准则是不够的；这只是等式的一部分。当没有内存泄漏时，应用才是真正高效的。如果一个计算机程序运行了很长时间，但未能释放不再需要的内存资源，您可以猜测任何内存泄漏的影响。以下是一些常见症状:

*   随着时间的推移，机器变慢了。
*   应用中的特定操作需要更长时间来执行。
*   最坏的情况是，应用/系统会崩溃。

初学 C# 的程序员通常认为垃圾收集器(GC)可以在任何可能的情况下负责内存管理。但事实并非如此，不幸的是，这是一个常见的错误。这一章就是为这一讨论而编写的，它建议您防止内存泄漏，以创建更好、更高效的应用。

## 概观

考虑一个简单的例子。假设您有一个在线应用，用户需要填写一些数据，然后单击提交按钮。现在假设应用的开发人员错误地忘记了在用户按下提交按钮后释放一些不再需要的内存。假设由于这种判断失误，应用每次点击泄漏了 512 字节。在最初的点击过程中，您可能不会注意到任何性能下降。但是，如果成千上万的在线用户同时使用该应用，会发生什么呢？如果 100，000 个用户按下提交按钮，我们最终将损失 48.8 MB 的内存，1000 万(10，000，000)次点击导致 4.76 GB 的损失，等等。

简而言之，即使一个程序为一个普通操作泄漏了非常少量的数据，很明显，随着时间的推移，您将会看到某种类型的故障，例如您的设备因`System.OutOfMemoryException`而崩溃，或者设备中的操作变得非常慢，以至于您需要经常重启应用。***多快引起你的注意取决于应用***的泄露率。

在像 C++这样的非托管语言中，一旦预期的任务完成，就释放内存以避免内存泄漏。酪 NET 总是试图让你的编程生活变得更容易。它负责清除特定点之后无用的对象。在编程中，我们称之为脏对象或未引用对象。

它是如何清除脏东西的？英寸 NET 中，堆内存是托管的。这意味着公共语言运行库(CLR)会负责这项工作。在托管代码中，CLR 的垃圾回收器会为您完成这项工作，您不必释放托管内存。它移除堆中不用的东西，并重新收集内存以备将来使用。垃圾收集器程序作为低优先级线程在后台运行。它会为您跟踪脏对象。那个。NET 运行时可以定期调用此程序，从内存中移除未引用或脏的对象。在给定的时间点，如果一个对象没有引用，垃圾收集器会标记这个对象，并回收该对象占用的内存，假设不再需要它。

> **Note**
>
> 理论上，一旦一个局部变量引用了一个对象，这个对象就可以在最早不再需要它的时候进行垃圾收集。但是如果在调试模式下禁用优化，对象的生存期会延长到块的末尾。但是 GC 可能不会立即回收内存。有各种因素，如可用内存和自上次收集以来的时间。这意味着孤立对象可以立即释放，或者可能会有一些延迟。

然而，有一个问题。一些对象需要特殊的代码来释放它们的资源。下面是一些常见的例子:你打开了一个文件，执行了一些读或写操作，但是忘记关闭文件。当您处理非托管对象、锁定机制、程序中的操作系统(OS)句柄等时，也需要类似的关注。程序员需要显式释放这些资源，以防止内存泄漏。***一般来说，程序员自己清理(或者释放)内存的时候，你说他们把对象处理掉了，但是 CLR 自动释放资源的时候，你说垃圾收集器执行了它的工作。垃圾收集器使用类实例的终结器(或析构器)来执行最后的清理。你很快就会看到关于他们的讨论***。

**POINTS TO REMEMBER**

程序员可以通过显式释放对象来释放资源，或者 CLR 可以通过垃圾收集机制自动释放资源。我们经常将它们分别称为处置和终结技术。

## 堆栈内存与堆内存

为了理解接下来的讨论，理解堆栈内存和堆内存之间的区别是很重要的。如果你知道区别，你可以跳过这一节。否则，继续阅读。

为了执行一个程序，操作系统给你一堆内存。该计划分为几个部分，为各种用途。有两大部分:一个是栈，一个是堆。

堆栈用于局部变量并跟踪程序的当前状态。堆栈遵循后进先出(LIFO)机制。它就像一堆框架，一个框架放在另一个框架的上面。你也可以把它想象成一组盒子，一个盒子放在另一个盒子上面。特定方法的所有局部变量都可以放在一个框架中。在特定的时刻，你可以访问栈顶的帧，但是你不能访问栈底的帧。一旦控件从某个方法返回，顶部的框架就会从堆栈中移除并被丢弃。当最下面的框架成为顶部框架时，可以访问它。这个过程可以继续，直到堆栈为空。为了演示这一点，让我们考虑下面的代码:

```cs
using System;

class SampleStackDemo
{
  static void GetAnotherInt()
  {
    int c=3;
  }

static void Main()
  {
    int a=1;
    double b=2.5;
    GetAnotherInt();
  }
}
```

见下图(图 10-1 )。我在一张快照中向您展示了四个不同的阶段。该图显示了各种堆栈状态，如下所示:

![img/513659_1_En_10_Fig1_HTML.jpg](img/513659_1_En_10_Fig1_HTML.jpg)

图 10-1

程序运行时堆栈存储器的不同状态

*   `Main()`方法中的前两行已经执行完毕，`Main()`方法中的第三行(`GetAnotherInt();`)开始执行。假设控件进入了实际的方法体，并通过了`this method,`内的行`int c=3;`，但它没有到达方法体的末尾。您可以看到堆栈在这个阶段不断增长。
*   下图显示控制来自于`GetAnotherInt().`，因此`c=3`不再在堆栈上。
*   下图显示正在清理堆栈。当控制离开`Main()`时，`a`和`b`变量都被删除。但是遵循 LIFO(后进先出)结构，我将向您逐一展示中间删除。

简而言之，对于堆栈分配，您知道一旦从一个方法返回，顶部的框架就会被丢弃，您可以立即使用该空间。

另一方面，堆内存用于对象/引用类型。在这里，程序状态的跟踪并不重要。相反，它专注于存储数据。程序可以很容易地在堆中分配一些空间，并开始使用这些空间来存储信息。

> **Note**
>
> 一旦你学会了多线程编程，你会发现每个线程都有自己的堆栈，但是它们共享同一个堆空间。

对于堆，可以以任何顺序添加或移除分配的空间。下面是一个示例图，便于您理解(图 10-2 )。

![img/513659_1_En_10_Fig2_HTML.jpg](img/513659_1_En_10_Fig2_HTML.jpg)

图 10-2

代表具有不同分配的堆内存的示例图

在这种情况下，您需要记住分配，并且在您重用空间之前，需要有人清除旧的分配。但是，如果忘记删除之前分配的内存，或者使用已经创建的引用指向堆中的另一个对象，或者将它设置为空，会发生什么情况呢？这些分配的内存空间将不断增加(变成垃圾)，您将看到内存泄漏的影响。这就是 C# 中的垃圾收集器(GC)帮助你的地方。GC 会定期检查状态，并试图通过释放未使用的空间来帮助您。

每次创建对象时，CLR 都会在托管堆中分配内存。它可以一直分配内存，直到托管堆中的地址空间可用。GC 有一个优化引擎来决定何时回收未使用的内存。

### 问答环节

我想到了一个解决办法。我可以**在堆上分配内存**，**一旦我的工作完成，我会立即删除它。这样我可以防止垃圾生长。这种理解正确吗？**

回答:

是的，建议的解决方案可以工作，并帮助您防止泄漏。但这并不容易。有些情况下，对象需要保持活动一段时间。考虑一个例子:使用一台高级打印机，你同时发送多封电子邮件和传真给不同的收件人。同时，你开始打印一些大文件。这是非常不可能的，所有的收件人同时收到数据，或一个文件有大量的页面被立即打印。因此，在这些情况下，立即删除不是明智的解决方案。

让我们假设有一个叫做 Test 的类。我理解为下面这一行，`Test Test obj = new Test()`；，对象的空间将在堆内存中分配。但是参考变量呢？

回答:

参考变量将留在堆栈存储器中。图 10-3 描述了该场景。

![img/513659_1_En_10_Fig3_HTML.jpg](img/513659_1_En_10_Fig3_HTML.jpg)

图 10-3

堆栈上的对象引用指向堆中的实际内存

有时我会对这些推荐信感到疑惑？它们与 C/C++中的指针相似吗？

回答:

概念相似，但不相同。在我回答你的问题之前，让我进一步解释一些事情以便更好地理解。我已经提到过 GC 为您管理堆内存。它是如何管理这些东西的？简单来说:

*   它为您释放垃圾/未使用的空间，以便您可以重用这些空间。
*   其次，它可以应用压缩技术，这意味着它可以将所有分配的空间移至内存的一端，并将所有空闲空间移至内存的另一端。这将产生连续的空闲空间，帮助您分配大块内存。

第一点很重要，也是本章的主题。第二点也很重要，因为堆中可能包含分散的对象(见图 10-2 )。在许多情况下，您可能需要一大块连续的内存，虽然从技术上来说堆中有足够的空间，但在特定时间可能不可用。在这些场景中，压缩有助于获得足够的连续空间。这些引用是由垃圾收集器维护的，当这种洗牌完成时，你并没有意识到。

> **Note**

实际上，你有两种不同类型的堆：一种是大对象堆（`LOH`），另一种是小对象堆（`SOH`）。大小为 85，000 字节及以上的对象放在大对象堆中。通常，这些是数组对象。为了便于讨论，我只是简单地提到“堆”这个词，而不是对它进行分类。`SOH` 用于三个不同的代，您将在下一节中读到。

为了用简单的数字详细说明这些，让我们假设这是我们的堆（图 10-4）。在垃圾收集器的清理操作之后，它可能如下所示（白色块表示为空闲/可用块）。

![img/513659_1_En_10_Fig4_HTML.jpg](img/513659_1_En_10_Fig4_HTML.jpg)

图 10-4

压缩前内存中的分散分配

您可以看到，如果您需要在我们的堆中分配五个连续的内存块，您现在不能分配它们，尽管总的来说有足够的空间。为了处理这种情况，垃圾收集器可以应用压缩技术，将所有剩余的对象（活动对象）移到一端，形成一个连续的内存块。因此，在压缩后，它可能看起来像图 10-5。

![img/513659_1_En_10_Fig5_HTML.jpg](img/513659_1_En_10_Fig5_HTML.jpg)

图 10-5

压缩后修改内存中的分配

现在，您可以轻松地在堆中分配五个连续的内存块。这样，托管堆不同于非托管堆。在这里，我们不需要遍历一个地址链表来为新数据寻找空间，您可以简单地使用堆指针。.NET 更快。在线链接 [`https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals`](https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals) 也声明如下：

> *从托管堆分配内存比非托管内存分配快。因为运行库通过向指针添加值来为对象分配内存，所以它几乎与从堆栈分配内存一样快。此外，因为连续分配的新对象连续存储在托管堆中，所以应用可以快速访问这些对象。*

**要点回顾**

我说的非托管堆是什么意思？考虑这样一种情况，您亲自管理堆，并负责分配和释放空间。当在托管堆中分配一个对象时，不是获得实际的指针，而是获得一个“句柄”来表示指向内存地址的方向。这很有帮助，因为实际的内存位置可以在 GC 压缩后更改。但是对于一个本机代码（比如当你在 C/C++ 代码中使用 `malloc()` 函数来分配一个空间时），你得到的是指针，而不是句柄。

压缩后，对象通常停留在同一区域，因此访问它们也变得更容易和更快（因为页面交换更少）。压缩技术成本很高，但总体收益是值得的。[微软文档](https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals) 这样写道：

> *只有当一个集合发现大量不可达对象时，内存才会被压缩。如果托管堆中的所有对象在一次收集后仍然存在，那么就不需要进行内存压缩。*

> *为了提高性能，运行时在单独的堆中为大对象分配内存。垃圾收集器自动为大对象释放内存。但是，为了避免移动内存中的大对象，通常不会压缩内存。*

**注意**

如果您对进一步的细节感兴趣，我鼓励您阅读以下内容。网志文章：[`https://devblogs.microsoft.com/dotnet/large-object-heap-uncovered-from-an-old-msdn-article/`](https://devblogs.microsoft.com/dotnet/large-object-heap-uncovered-from-an-old-msdn-article/)

现在我回到原来的问题。如何解释“指针”这个词很重要。在 C/C++ 中，使用指针指向一个地址，这个地址只是内存中的一个数字槽。但问题是，如果你指向一个无效的地址，你会遇到惊喜！因此，“不安全”上下文中的指针很棘手。

另一方面，C# 中的引用指向托管堆中的有效地址，或者为空。你从 C# 得到的保证。此外，指针非常有用，因为当数据在内存中移动时，您仍然可以使用这些引用来访问这些数据。

## 运行中的垃圾收集器

分代式垃圾收集器（`GC`）用于比长期对象更频繁地收集短期对象。我们这里有三代：0，1，2。短期对象存储在第 0 代中。生命周期较长的对象被推送到更高的层代—1 或 2。垃圾收集器在低代中比在高代中工作得更频繁。

一旦创建了对象，它就驻留在第 0 代中。当第 0 代填满时，垃圾收集器被调用。在第 0 代垃圾收集中幸存下来的对象被转移到下一个更高的第 1 代。在第 1 代垃圾收集中幸存下来的对象进入最高的第 2 代。在第 2 代垃圾收集中幸存下来的对象仍属于同一代。当垃圾收集器检测到某一代的存活率太高时，它会提高该代的分配阈值。最后，如果它无法分配更多的内存，您将看到内存泄漏的影响，这一点您将在本章中很快了解到。

**注意**

有时你会创建一个非常大的对象。这种对象直接进入大对象堆（`LOH`）。它通常被称为第三代。第 3 代是一个物理代，逻辑上作为第 2 代的一部分收集。在这种情况下，我鼓励你在 [`https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals`](https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals) 阅读在线微软文档。

我建议您记住 3–3 规则，记住垃圾收集的不同阶段和调用 `GC` 的不同方式。

### 垃圾收集的不同阶段

以下是垃圾收集的三个不同阶段：

*   阶段 1：是*标记阶段*，对活体进行标记或识别。
*   阶段 2：这是*扩展阶段*，在这个阶段中，它更新将在阶段 3 中被压缩的对象的引用。
*   阶段 3：是*压缩阶段*，从死的（或未引用的）对象中回收内存；压缩操作在活动对象上执行。它将活动对象（在此之前一直存在）移动到分段的旧末端。

### 调用垃圾收集器的不同情况

下面是调用垃圾收集器的三种不同情况：

*   案例 1：你记忆力差。
*   情况 2：分配的对象（在托管堆中）超过了定义的阈值限制。
*   案例 3：您调用了 `System.GC()` 方法。`GC.Collect()` 有很多重载版本。`GC` 是一个静态类，在系统名称空间中定义。

下面的程序演示了一个简单的案例研究。我在这个例子中使用了 `GetTotalMemory()` 方法。我从 Visual Studio 中挑选了摘要，供您立即参考。解释很清楚：

```cs
// Summary:
// Retrieves the number of bytes currently thought to be allocated.
// A parameter indicates whether this method can wait for
// a short interval before returning, to allow the system
// to collect garbage and finalize objects.
//
// Parameters:
//   forceFullCollection:
//     true to indicate that this method can wait for garbage collection to
//     occur before returning; otherwise, false.
//
// Returns:
//     A number that is the best available
// approximation of the number of bytes currently
// allocated in managed memory.
```

同样，您可以从 Visual Studio 中看到任何方法的描述。以下是一些附加方法的简要描述。我在接下来的例子中使用它们：

*   `GC.Collect(Int32)` 强制从第 `0` 代到指定代立即进行垃圾收集。这意味着当你调用 `GC.Collect(0)` 时，垃圾收集将发生在第 `0` 代，如果你调用 `GC.Collect(1)`，垃圾收集将同时发生在第 `0` 代和第 1 代，以此类推。
*   `CollectionCount` 方法返回指定代对象的垃圾收集次数。
*   在我调用 `GC` 之后，我调用了 `WaitForPendingFinalizers()` 方法。Visual Studio 中的方法定义说，这个方法“*挂起当前线程，直到正在处理终结器队列的线程清空了该队列。*
*   C# 9.0 允许你访问一个对象是否不为空。因此，下面的代码块不会产生编译时错误：

    ```cs
    if (sample is not null)
    {
        // some code
    }
    ```

*   在撰写本文时，`Collect()` 有五个重载方法：

```cs
public static void Collect();
public static void Collect(int generation);
public static void Collect(int generation, GCCollectionMode mode);
public static void Collect(int generation, GCCollectionMode mode, bool blocking);
public static void Collect(int generation, GCCollectionMode mode, bool blocking, bool compacting);
```

在 Visual Studio 中可以很容易地看到它们的定义。为了便于您立即参考，我在此提供了参数说明:

**代:**是被垃圾回收的最老的代的编号。

**模式:**指定垃圾收集是强制(`System.GCCollectionMode.Default`或`System.GCCollectionMode.Forced`)还是优化的枚举值(`System.GCCollectionMode.Optimized`)。

**blocking:** 你把它设置为 true 来执行阻塞式垃圾收集；如果为 false，则尽可能执行后台垃圾收集。

**压缩:**你设置为 true 来压缩小对象堆；false 表示仅扫描。

**本次演示的目的是:**

*   向你展示不同代的垃圾收集

*   演示如果垃圾没有被收集，对象可以从一代进入下一代。

### 演示 1

运行以下程序，并检查输出和分析:

```cs
using System;

namespace GCDemo
{
    class Sample
    {
        public Sample()
        {
            // Some code
        }
    }

    class Program
    {
        public static void Main(string[] args)
        {
            Console.WriteLine("*** Exploring Garbage Collections.***");
            try
            {
                Console.WriteLine($"Maximum GC Generation is {GC.MaxGeneration}");
                Sample sample = new Sample();
                CheckObjectStatus(sample);

                for (int i = 0; i < 3; i++)
                {
                    Console.WriteLine($"\n After GC.Collect({i})");
                    GC.Collect(i, GCCollectionMode.Forced, false, true);
                    System.Threading.Thread.Sleep(5000);
                    GC.WaitForPendingFinalizers();
                    ShowAllocationStatus();
                    CheckObjectStatus(sample);
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine("Error:" + ex.Message);
            }

            Console.ReadKey();
        }

        private static void CheckObjectStatus(Sample sample)
        {
            if (sample is not null) //C# 9.0 onwards
            {
                Console.WriteLine($" The {sample} object is in Generation:{GC.GetGeneration(sample)}");
            }
        }

        private static void ShowAllocationStatus()
        {
            Console.WriteLine("---------");
            Console.WriteLine($"Gen-0 collection count:{GC.CollectionCount(0)}");
            Console.WriteLine($"Gen-1 collection count:{GC.CollectionCount(1)}");
            Console.WriteLine($"Gen-2 collection count:{GC.CollectionCount(2)}");
            Console.WriteLine($"Total Memory allocation:{GC.GetTotalMemory(false)}");
            Console.WriteLine("---------");
        }
    }
}
```

### 输出

这是一个可能的输出。我用粗体突出了一些重要的行。在您的计算机上，您可能会看到不同的输出。查看分析部分，了解更多关于这种差异的信息。

```cs
Maximum GC Generation is 2
The GCDemo.Sample object is in Generation: 0

 After GC.Collect(0)
---------
Gen-0 collection count:1
Gen-1 collection count:0
Gen-2 collection count:0
Total Memory allocation:347360
---------
 The GCDemo.Sample object is in Generation: 1

 After GC.Collect(1)
---------
Gen-0 collection count:2
Gen-1 collection count:1
Gen-2 collection count:0
Total Memory allocation:178984
---------
 The GCDemo.Sample object is in Generation: 2

 After GC.Collect(2)
---------
Gen-0 collection count:3
Gen-1 collection count:2
Gen-2 collection count:1
Total Memory allocation:178824
---------
 The GCDemo.Sample object is in Generation: 2
```

### 分析

如果在这些调用之间发生了额外的垃圾收集，就有可能看到不同的计数器。在这个可能的输出中，您可以看到示例实例没有在任何 GC 调用中收集。于是，它幸存了下来，并逐渐转移到第 2 代。

这个输出中的总内存分配似乎是合理的，因为在每次 GC 调用之后，您会看到总分配在减少。**它可能不会发生在每一个可能的输出**。这是因为在显示内存状态之前，您可能不允许 GC 完成它的工作。因此，为了获得更一致的结果，我还在调用 GC 之后引入了一个睡眠时间，并且我还调用了`WaitForPendingFinalizers()`。这给了 GC 更多的时间来完成它的工作。是的，它会导致一些性能损失，但是在我的系统中，它会产生更一致的结果。根据您的系统配置，您可能需要相应地改变睡眠时间。

注意，我使用了下面的重载版本:`GC.Collect(i, GCCollectionMode.Forced, false, true)`。如果可能的话，我将第三个参数设为 false 来执行后台垃圾收集。

请注意，在垃圾收集开始之前，除了调用 GC 的线程之外，所有托管线程都被挂起。因此，一旦 GC 完成了它的任务，其他线程就可以再次开始分配空间。如果你知道多线程的概念，理解前面一行对你来说很容易。

最后一点:这些代是 GC 堆的逻辑视图。在物理上，这些对象驻留在托管堆上，托管堆是一块内存。GC 通过调用`VirtualAlloc`向操作系统保留这个。然而，我们在这里并不深入讨论这个问题。

### 分析

***这只是一个样本输出；它可以在每次运行*** 时发生变化。如果需要，您可以再次回顾前面章节中的理论，然后尝试理解垃圾收集是如何发生的。以下是一些重要的观察结果:

*   你可以看到不同代的 GC。

*   您可以看到，一旦您调用了`GC.Collect(2)`，其他代也被调用——注意，计数器增加了。同样，当你调用`GC.Collect(1)`时，1 代和 0 代都被调用。

*   您还可以看到，我创建的对象最初放在第 0 代中。

## 处理一个对象

通常，程序员需要显式地释放一些资源。一些常见的例子包括当您处理事件、锁定机制、文件处理操作或非托管对象时。也有这样的情况，当你知道你已经使用了一个非常大的内存块，而这个内存块在某个执行点之后是不必要的。下面是一些您希望释放内存或资源来提高系统性能的例子。

> **Note**
> 非托管对象不受. NET 控制。一个常见的例子是当您包装 OS 资源(如数据库连接或网络连接)时。

在 .NET 中，你有一个带有`Dispose()`方法的`IDisposable`接口。当程序员想要释放资源时，他可以覆盖这个`Dispose()`方法。这是一个推荐的做法，因为您非常清楚何时要释放内存。图 10-6 显示了一个来自 Visual Studio 的快照，显示你可以使用这个方法释放非托管资源。

![img/513659_1_En_10_Fig6_HTML.jpg](img/513659_1_En_10_Fig6_HTML.jpg)

图 10-6 中的`IDisposable`接口。

## 最终确定与处置

每个类只能有一个终结器(通常称为析构函数)，不能重载或继承。它没有修饰符，也没有任何参数。您不能直接调用终结器。它是自动调用的。

下面是一个显示终结器或析构器的示例:

```cs
class Sample
 {
   ~Sample() // finalizer
   {
     // Cleanup statements...
   }
 }
```

如果您编译这段代码，然后打开 IL 代码，您会注意到如下内容:

```cs
.method family hidebysig virtual instance void
        Finalize() cil managed
{
  .override [mscorlib]System.Object::Finalize
  // Code size       13 (0xd)
  .maxstack  1
  IL_0000:  nop
  .try
  {

    IL_0001:  nop
    IL_0002:  leave.s    IL_000c
  }  // end .try
  finally
  {
    IL_0004:  ldarg.0
    IL_0005:  call       instance void [mscorlib]System.Object::Finalize()
    IL_000a:  nop
    IL_000b:  endfinally
  }  // end handler
  IL_000c:  ret
} // end of method Sample::Finalize
```

> **Note**
> 您可以使用 IL 反汇编程序来查看 IL 代码。我经常使用`ildasm.exe`，它在 Visual Studio 中是自动可用的。要使用此工具，您可以按照以下步骤操作:打开 Visual Studio ➤类型`ildasm`的开发人员命令提示符(您将看到一个新窗口弹出)➤拖动一个`.dll`或一个`.exe`到这个窗口➤现在展开/点击代码元素。你可以通过这个在线链接了解这个工具的更多信息: [`https://docs.microsoft.com/en-us/dotnet/framework/tools/ildasm-exe-il-disassembler`](https://docs.microsoft.com/en-us/dotnet/framework/tools/ildasm-exe-il-disassembler)

这是因为终结器调用隐式转换为:

```cs
protected override void Finalize()
{
    try
    {
        // Cleanup statements...
    }
    finally
    {
        base.Finalize();
    }
}
```

对继承链中的所有实例递归调用该方法，调用的方向是从最特殊到最不特殊。

> **Note**
> Microsoft 建议不要使用空的终结器，因为在终结队列中会为每个终结器创建一个条目。当调用终结器时，GC 开始处理这个队列。因此，如果终结器为空，就会引入不必要的性能损失。

让我们来看一个程序，在这个程序中，你可以看到一个终结器和一个`Dispose()`方法同时存在。在你运行这个程序之前，让我告诉你一些事情:

*   静态类`GC`在`System`名称空间中定义。

*   这个类有一个方法，叫做`SuppressFinalize()`。如果在`GC.SuppressFinalize()`方法中传递当前对象，则当前对象的`finalize`方法不会被调用。

*   我想给你看一个析构函数调用。.NET 5 或 .NET 6。**在 .NET 框架，非常容易。一旦你退出程序，它会被自动调用**。但是在 .NET 核心平台(或 .NET 5 或 .NET 6)。这就是为什么我引入了另一个名为`A`的类，并在构造函数中初始化了一个`Sample`对象。在我调用`GC`之前，我也没有在`Main()`中使用任何`Sample`引用。这有助于 GC 分析是否不再需要`Sample`对象，然后收集垃圾。可以实现类似的逻辑来模拟 .NET 5/.NET 6/.NET 核心平台。

> **POINT TO REMEMBER**
> 理想情况下，除非非常需要，否则不要在终结器中编写代码。相反，您可能更喜欢使用`Dispose()`方法来释放非托管资源并避免内存泄漏。

### 演示 2

现在运行下面的程序，并遵循输出。然后通过分析。您需要了解 .NET 平台。

```cs
using System;

namespace DisposeExample
{
    class Sample : IDisposable
    {
        public void SomeMethod()
        {
            Console.WriteLine("Sample's SomeMethod is invoked.");
        }
        public void Dispose()
        {
            // GC.SuppressFinalize(this);
            Console.WriteLine("Sample's Dispose() is called");
            // Release unmanaged resource(s) if any
        }
        ~Sample()
        {
            Console.WriteLine("Sample's Destructor is called.");
        }
    }
    class A : IDisposable
    {
        public A()
        {
            Console.WriteLine("Inside A's constructor.");
            // C#8 onwards it works.
            // using Sample sample = new Sample();
            // sample.SomeMethod();

            using (Sample sample = new Sample())
            {
                sample.SomeMethod();
            }
        }
        public void Dispose()
        {
            // GC.SuppressFinalize(this);
            Console.WriteLine("A's Dispose() is called.");
            // Release any other resource(s)
        }
        ~A()
        {
            Console.WriteLine("A's Destructor is Called.");
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("*** Exploring the Dispose() method.***");
            A obA = new A();
            obA = null;
            Console.WriteLine("GC is about to start.");
            GC.Collect();
            GC.WaitForPendingFinalizers();
            Console.WriteLine("GC is completed.");
            Console.ReadKey();
        }
    }
}
```

### 输出

下面是我使用 .NET 5 时的输出。.NET 6，或者 .NET Core 3.1:

```cs
*** Exploring the Dispose() method.***
Inside A's constructor.
Sample's SomeMethod is invoked.
Sample's Dispose() is called.
GC is about to start.
Sample's Destructor is called.
GC is completed.
```

### 分析

从这个输出中，您可以注意到以下几点:

*   `Sample`类对象的`Dispose()`和`finalizer`方法都被调用。

*   声明`GC.SuppressFinalize(this);`是在`Sample`类的`Dispose()`方法中注释的。这就是为什么也调用了`Sample`实例的析构函数。如果启用/取消注释该语句，将不会调用`Sample`实例的终结器。

*   尚未调用`A`对象的终结器方法。

当我在 .NET Framework 4.7.2 中，我可以看到靠近末尾的一行额外的内容，说明在这种情况下还调用了一个类对象的析构函数。以下是输出:

```cs
*** Exploring the Dispose() method.***
Inside A's constructor.
Sample's SomeMethod is invoked.
Sample's Dispose() is called.
GC is about to start.
Sample's Destructor is called.
A's Destructor is Called.
GC is completed.
```

**Note**

我向微软提出了一个关于 .NET Framework 和 .NET Core 的问题。如果你有兴趣了解这个讨论，可以参考链接: [`https://github.com/dotnet/docs/issues/24440`](https://github.com/dotnet/docs/issues/24440) 微软认为这是一个预期的行为 in .NET Core / .NET 5 / .NET 6 应用。也有不同的意见。

在这方面，我参考了微软的文档( [`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/destructors`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/destructors) )说:

程序员无法控制何时调用终结器；垃圾收集器决定何时调用它。垃圾收集器检查应用不再使用的对象。如果它认为某个对象适合终结，它将调用终结器(如果有)并回收用于存储该对象的内存。

在 .NET Framework 应用(但不是在 .NET Core 应用)，当程序退出时也会调用终结器。我得到的解释是:*终结器可能会产生死锁，阻止程序退出。因此，在退出时运行终结器的代码被进一步放宽。可以参考前面链接我们的讨论。本网上链接* [`https://github.com/dotnet/docs/issues/17463`](https://github.com/dotnet/docs/issues/17463) *深入描述了这个问题。*

在详细讨论内存泄漏之前，让我们回顾一下下面的问答环节。

#### 问答环节

我们如何调用析构函数？

回答:

您不能调用析构函数。垃圾收集器负责这项工作。

**10.5 什么是托管堆？如何释放资源呢？**

回答:

当 CLR 初始化垃圾回收器时，它会分配一段内存来存储和管理对象。这种内存称为托管堆。

一般情况下，调用`Finalize()`(或者对象的析构函数)来清理内存。因此，您可以提供析构函数来释放我们的对象所拥有的未引用的资源。在这种情况下，您需要覆盖对象类的`Finalize()`方法。通常，程序员会尝试使用`Dispose()`方法来释放非托管资源。为了优化性能，如果需要，他可以取消对对象的终结器调用。在这种情况下，您可能会看到类似如下的 dispose 模式:

```cs
class Sample : IDisposable
{
    protected virtual void Dispose(bool disposing)
    {
        if (disposing)
        {
            // Some code to release managed resources.
        }
    }

    public void Dispose()
    {
        Dispose(true);
        GC.SuppressFinalize(this);
    }

    ~Sample()
    {
        Dispose(false);
    }
    // Some code
}
```

**Note**

注意，从终结器调用时，`disposing`参数是`false`。但当你从[`IDisposable.Dispose`](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable.dispose)方法中调用它时，它就是`true`。换句话说，当它被确定性调用时是`true`，当它被非确定性调用时是`false`。这遵循了微软的编程准则。

## 10.6 垃圾收集器什么时候调用`Finalize()`方法？

回答:

我们永远不知道。当发现没有引用的对象时，或者稍后当 CLR 需要回收一些内存时，它可能会立即调用它。但是您可以通过调用有许多重载版本的`GC.Collect()`来强制垃圾收集器在给定的点运行。当我在之前的演示中使用`GC.Collect(Int32)`和`GC.Collect()`时，你已经看到了两种不同的用法。

## 10.7 当程序在.NET 框架中运行时，终结器的行为是确定的。但在 .NET Core、.NET 5 或 .NET 6 中情况并非如此。这背后的原因是什么？

回答:

对于我在[`https://github.com/dotnet/docs/issues/24440`](https://github.com/dotnet/docs/issues/24440)的票，答案总结为：*终结器会产生死锁，阻止程序退出。因此，在退出时运行终结器的代码被进一步放宽。微软认为这是意料之中的行为。.NET Core、.NET 5 以及 .NET 6 应用。*

## 10.8 我们应该何时调用`GC.Collect()`？

回答:

我已经提到过，调用 GC 通常是一个开销很大的操作。但是在一些特殊的场景中，您可能会确信如果您调用 GC，您将获得一些显著的好处。在代码中取消对大量对象的引用后，可能会出现这样的例子。

另一个常见的例子是当您试图通过一些常见的操作来查找内存泄漏时，例如重复执行一个测试来查找系统中的泄漏。在每个操作之后，您可以尝试收集不同的计数器来分析内存增长并获得正确的计数器。我将很快讨论内存泄漏分析。

### 要点回顾

当我们看到`IDisposable`接口的使用时，我们假设程序员会正确调用`Dispose()`方法。一些专家建议你有一个析构器作为预防措施。当错过了一个打给`Dispose()`的调用时，它会有所帮助。记住微软的理念（参见[`https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose`](https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose)）：为了帮助确保资源总是被适当地清理，[`Dispose`](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable.dispose)方法应该是幂等的，这样它可以被多次调用而不会抛出异常。此外，后续的[`Dispose`](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable.dispose)调用应该什么也不做。

## 10.9 在之前的演示（演示 2）中，您为什么要使用`using`语句？

回答:

C# 在这种情况下提供了特殊的支持。您可以使用`using`语句来减少代码大小，使其更具可读性。它是 `try/finally` 块的语法捷径。为了验证这一点，您可以看到我在演示 2 中使用的 A 的构造函数的 IL 代码。我在这里提出这一点，并做一些大胆的供大家参考:

```cs
.method public hidebysig specialname rtspecialname
        instance void  .ctor() cil managed
{
  // Code size       48 (0x30)
  .maxstack  1
  .locals init (class DisposeExample.Sample V_0)
  IL_0000:  ldarg.0
  IL_0001:  call       instance void [System.Runtime]System.Object::.ctor()
  IL_0006:  nop
  IL_0007:  nop
  IL_0008:  ldstr      "Inside A's constructor."
  IL_000d:  call       void [System.Console]System.Console::WriteLine(string)
  IL_0012:  nop

  IL_0013:  newobj     instance void DisposeExample.Sample::.ctor()
  IL_0018:  stloc.0
  .try
  {
    IL_0019:  nop
    IL_001a:  ldloc.0
    IL_001b:  callvirt   instance void DisposeExample.Sample::SomeMethod()
    IL_0020:  nop
    IL_0021:  nop
    IL_0022:  leave.s    IL_002f
  }  // end .try
  finally
  {
    IL_0024:  ldloc.0
    IL_0025:  brfalse.s  IL_002e
    IL_0027:  ldloc.0
    IL_0028:  callvirt   instance void [System.Runtime]System.IDisposable::Dispose()
    IL_002d:  nop
    IL_002e:  endfinally
  }  // end handler
  IL_002f:  ret
} // end of method A::.ctor
```

## 10.10 我可以直接在 1 代或者 2 代分配空间吗？

回答:

不可以。用户代码只能在第 0 代或 LOH 中分配空间。将对象从第 0 代提升到第 1 代（或第 2 代）是 GC 的责任。

## 内存泄漏分析

你如何检测泄漏？有许多工具可以实现这一目的。例如，`windbg.exe` 是大型应用中查找内存泄漏的常用工具。除此之外，您可以使用其他图形工具，如微软的 CLR Profiler、SciTech 的 Memory Profiler、Red Gate 的 ANTS Memory Profiler 等来查找系统中的漏洞。许多组织都有特定于公司的内存泄漏工具来检测和分析泄漏。在我之前的组织中，我们的专家开发了这样一个工具。这是一个很好的工具。我很幸运，因为我可以使用它，并了解到许多关于内存泄漏的有趣事情。

在 Visual Studio 的最新版本中，有一个诊断工具可以检测和分析内存泄漏。这是非常用户友好的，你可以采取各种内存快照。工具中的标记表示垃圾收集器活动。这个工具非常有用和有效：您可以在调试会话处于活动状态时实时分析数据。图表中的尖峰会立即吸引你的注意力。以下程序向您展示了一个示例演示。

> **注意**
>
> 我假设您知道如何在应用中使用事件。对事件和代表的详细讨论超出了本书的范围。我在我的其他书籍中详细讨论了代表、事件和其他主题，这些书籍是由 Apress 出版的 *Interactive C#* 和 *Getting Started with Advanced C#*。第一本书展示了如何使用诊断工具以及微软的 CLR Profiler 来分析内存泄漏。第二篇深入讨论了代表和事件。所以，如果你有兴趣，可以看看这些书。在这里，我添加了一些支持性的注释，以帮助您更好地理解代码。我承认在这个程序中很容易发现问题。但是我的核心意图是向您展示如何使用诊断工具来分析泄漏。

在运行该应用之前，确保您启用了启动诊断工具的选项，如图 10-7 所示。在 Visual Studio IDE 中，您可以在工具 > 选项 > 调试 > 常规中看到此选项。

![img/513659_1_En_10_Fig7_HTML.jpg](img/513659_1_En_10_Fig7_HTML.jpg)

图 10-7

在 Visual Studio 中启用“调试时诊断工具”选项

### 演示 3

这是完整的演示。在`Main()`中，您可以看到两个方法：一个注册事件，一个取消注册事件。您可以看到，由于错误，我注册了太多的事件，而我只注册了其中的一个。这些剩余的未注册事件导致了该应用的泄漏。

```cs
using System;

namespace MemoryLeakDemo1
{
    delegate void IdChangedHandler(object sender, IdChangedEventArgs eventArgs);

    class IdChangedEventArgs : EventArgs
    {
        public int IdNumber { get; set; }
    }
    class Sender
    {
        public event IdChangedHandler IdChanged;

        private int Id;
        public int ID
        {
            get
            {
                return Id;
            }
            set
            {
                Id = value;
                // Raise the event
                OnMyIntChanged(Id);
            }
        }

        protected void OnMyIntChanged(int id)
        {
            if (IdChanged != null)
            {
                // As suggested by compiler:
                // It is the simplified form of the following lines:
                // IdChangedEventArgs idChangedEventArgs = new
                // IdChangedEventArgs();
                // idChangedEventArgs.IdNumber = id;

               IdChangedEventArgs idChangedEventArgs =
                new IdChangedEventArgs
                {
                    IdNumber = id
                };

                IdChanged(this, idChangedEventArgs);
            }
        }
    }
    class Receiver
    {
        public void GetNotification(object sender, IdChangedEventArgs e)
        {
            Console.WriteLine($"Sender changed the id to:{e.IdNumber}");
        }
    }
    class Program
    {

        static void Main()
        {
            Console.WriteLine("***Creating custom events and analyzing memory leaks.***");
            Sender sender = new Sender();
            Receiver receiver = new Receiver();
            RegisterNotifications(sender, receiver);
            UnRegisterNotification(sender, receiver);
            Console.ReadKey();
        }

        private static void RegisterNotifications(Sender sender, Receiver receiver)
        {
            for (int count = 0; count < 10000; count++)
            {
                // Registering too many events.
                sender.IdChanged += receiver.GetNotification;
                sender.ID = count;
            }
        }
        private static void UnRegisterNotification(Sender sender, Receiver receiver)
        {
            // Unregistering only one event.
            sender.IdChanged -= receiver.GetNotification;
        }
    }
}
```

我运行这个程序并拍摄不同的快照。在这里，我给大家呈现一个诊断工具窗口的截图（图 10-8）；它包括五个不同的快照，用于分析给定时间点的内存使用情况。这是一个很大的快照，所以移到下一页。

### 来自诊断工具的快照

![img/513659_1_En_10_Fig8_HTML.jpg](img/513659_1_En_10_Fig8_HTML.jpg)

图 10-8

使用 Visual Studio 中的诊断工具拍摄不同的快照

我们来分析一下区别（`Objects (Diff)`）。例如，第四行显示与前一个快照相比，对象数增加了 171。如果您将鼠标悬停在此处，它会告诉您可以打开按对象计数排序的所选快照的堆比较视图。让我们点击这个链接。我可以看到图 10-9 中显示的内容。

![img/513659_1_En_10_Fig9_HTML.jpg](img/513659_1_En_10_Fig9_HTML.jpg)

图 10-9

特定快照中的对象计数差异

我们可以看到堆的大小是如何随着时间的推移而增长的。请注意，由于错误，我在这段代码的`for`循环中重复注册了一个事件：

```cs
sender.IdChanged += receiver.GetNotification;
```

同样，我可以使用微软的 CLR Profiler 向您展示泄漏。但是展示不同工具的用法并不是本章的目的。相反，您可以使用任何您喜欢的工具来防止内存泄漏。由于 Visual Studio 的最新版本中已经提供了诊断工具，所以我不想错过向您展示其用法的机会。

捕捉内存泄漏需要专业知识，因为这并不容易。在前面的演示中，我们的程序有几个方法，这就是为什么很容易捕捉到泄漏。但是想想一些典型的场景：

*   你使用第三方代码，漏洞就在那里。但是您无法立即找到它，因为您无法访问该代码。

*   当遵循某些特定的代码路径时，泄漏就会暴露出来。如果测试团队错过了路径，就很难找到漏洞。

*   一个专门的内存泄漏套件维护可能需要一个单独的测试团队。此外，您不能在内存泄漏套件中包含所有的回归测试。多次运行测试并收集这些计数器是既耗时又消耗资源的活动。因此，建议您经常调整测试用例，并运行您的内存泄漏测试套件。

*   当一个新的 bug 修复发生时，测试团队使用测试用例来验证这个修复。现在您需要询问他们这些测试是否已经包含在内存泄漏测试套件中。如果没有，您需要将它们包含在内。但是，如果在一天之内出现了多个修复（比如 10 个或更多），由于各种原因（例如，您可能有资源限制），可能无法立即将所有测试包含在您的内存泄漏套件中。此外，由于您很晚才能看到结果，而且是在新的修复程序进入主代码库之间，因此很难发现早期的漏洞。

## 摘要

内存管理是一个重要的话题。这一章给你一个快速的概述，但仍然是一个很大的章节！在讨论了内存泄漏的重要性之后，我们来看看在 C# 中如何管理内存。

我从 C# 中的两种不同类型的内存开始讨论：堆栈内存和堆内存。然后我讨论了 C# 中的垃圾收集器（GC）。您看到了垃圾收集的不同阶段，并了解了 GC 可以启动其操作的不同情况。

稍后，您学习了如何以编程方式处置对象。您看到了关于`dispose`方法与*最终确定*方法的讨论。在这种情况下，你看到了。NET Framework 显示了一种不同的行为。网芯，。NET 5，或者。NET 6。我提了一张票和微软的专家讨论这个区别，大家可以在 [`https://github.com/dotnet/docs/issues/24440`](https://github.com/dotnet/docs/issues/24440) 看到讨论。

在最后一部分，我向您展示了 Visual Studio 中诊断工具的用法，并使用 C# 中的事件分析了内存泄漏。

简而言之，本章回答了以下问题：

*   堆内存和栈内存有什么不同？
*   什么是垃圾收集（GC）？在 C# 中是如何工作的？
*   有哪些不同的 GC 代？
*   调用垃圾收集器有哪些不同的方法？
*   怎样才能强制 GC 调用？
*   在 C# 中，处置和终结有什么不同？
*   什么是内存泄漏？
*   内存泄漏的可能原因是什么？
*   怎样才能有效的使用`Dispose()`的方法来收集内存？
*   我们如何在 Visual Studio 的诊断工具中使用内存泄漏分析？