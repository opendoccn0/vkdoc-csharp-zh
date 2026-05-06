# 通过 `System.Threading.Tasks` 命名空间公开

任务并行库（TPL）通过 `System.Threading.Tasks` 命名空间公开，极大地简化了 .NET 4 开发者的线程和资源管理。这一新增功能的强大之处通过任务调度器得以实现，该调度器处理了之前需要通过线程手动解决的底层细节。

`清单 3–4` 演示了如何创建两个简单的任务来执行一个工作单元。`StartNew()` 方法接受一个指向方法的 `Action` 委托，并立即调用该特定方法。

**清单 3–4.** 创建新任务以执行工作

```
using System;
using System.Threading.Tasks;

namespace Chapter3
{
    class Program
    {
        static void Main(string[] args)
        {
            Task foo = Task.Factory.StartNew(() => DoFooWork());
            Task bar = Task.Factory.StartNew(() => DoBarWork());
            Console.ReadLine();
        }

        static void DoFooWork()
        {
            Console.WriteLine("Inside the DoFooWork task");
        }
```

![图片 30](img/index-66_1.jpg)

第 3 章 ■ 并行化

```
        static void DoBarWork()
        {
            Console.WriteLine("Inside the DoBarWork task");
        }
    }
}
```

图 3–8 中这段代码的输出表明任务已按预期执行。

**图 3–8.** 生成任务的输出

#### `Task.Wait()`

在本章前面，我们讨论了同步相关的问题；具体来说，我们看到了生成线程来执行工作单元并发现结果不一致的示例。有时线程一在线程二之前完成，有时则相反，有时线程根本没有完成。

TPL 提供了 `Task.Wait()` 方法作为确保顺序和同步的一种方式。我们可以轻松地将清单 3–1 中的代码修改为清单 3–5 中的形式，使用 `Wait()` 方法来同步任务，而无需对任何特定资源加锁。

**注意** 考虑到线程饥饿的问题，我们有理由询问调度器是否每次迭代都会创建新线程。在某些情况下会，在其他情况下则不会。调度器在分配资源和线程方面非常灵活，并会尝试根据当前条件选择最佳方法。

**清单 3–5.** 通过 `Wait()` 同步输出

```
using System;
using System.Threading.Tasks;

namespace Chapter3
{
    class Program
    {
        static void Main(string[] args)
        {
            第 3 章 ■ 并行化
            for (int i = 0; i < 1000; i++)
            {
                Deadlock d = new Deadlock();
                d.Begin();
            }
            Console.ReadLine();
        }
    }

    class Deadlock
    {
        string foo = "foo";
        string bar = "bar";

        public void Begin()
        {
            Task a = new Task(() => LockFoo());
            Task b = new Task(() => LockBar());
            a.Start();
            a.Wait();
            b.Start();
            b.Wait();
        }

        public void LockFoo()
        {
            bar = bar.ToUpper();
            Console.WriteLine(foo + bar);
        }

        public void LockBar()
        {
            foo = foo.ToUpper();
            Console.WriteLine(foo + bar);
        }
    }
}
```

**提示** 你也可以使用 `Task.WaitAll(task1…taskN)` 和 `Task.WaitAny(task1…taskN)` 来实现不同的效果。`WaitAll()` 方法确保每个任务在退出前都已完成，而 `WaitAny()` 确保至少有一个任务已完成。

图 3–9 显示了这段代码的输出；请注意，文本输出顺序正确，随着每个单独任务的执行，在“fooBAR”和“FOOBAR”之间交替。调度器已根据 `Wait()` 调用适当地同步了任务。

![图片 31](img/index-68_1.jpg)

第 3 章 ■ 并行化

**图 3–9.** 生成任务的输出

## `Parallel.For()` 和 `Parallel.ForEach()`

.NET 4 还引入了两种可以并行运行的新型循环：`Parallel.For()` 和 `Parallel.ForEach()`。每种循环的操作方式与其传统的顺序对应版本类似，但语法略有不同，如清单 3–6 所示。

**清单 3–6.** 使用 `Parallel.For()` 和 `ForEach()`

```
Parallel.For(0, myItems.Count, i =>
{
    PerformOperationOnIndex(myItems[i]);
});

Parallel.ForEach(set, itemInSet =>
{
    PerformOperation(itemInSet);
});
```

### 并行 LINQ（即 PLINQ）

PLINQ 是 .NET 4 中一个强大的数据并行性增强功能。实现 `IParallelEnumerable<T>` 接口的对象可以调用并行执行引擎，从而允许跨多个内核进行数据处理分发。尽管性能可能因环境条件、正在处理的数据等而异，但 PLINQ 易于使用，并且可以极大地提高对象集合上的查询性能。

第 3 章 ■ 并行化

**提示** `IParallelEnumerable<T>` 继承自 `IEnumerable<T>`，这意味着 PLINQ 充当了典型 LINQ 查询的额外控制层。

#### `.AsParallel()`

PLINQ 通过使用 `AsParallel()` 方法，使得并行执行查询变得非常简单。例如，考虑清单 3–7，它对一组 100,000 个整数进行操作；此处理当前是顺序执行的。

**清单 3–7.** LINQ 查询的顺序处理

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Diagnostics;

namespace Ch3_PLINQ
{
    class Program
    {
        static void Main(string[] args)
        {
            List<int> set = CreateSet();
            Stopwatch sw = Stopwatch.StartNew();

            var query = from element in set
                        let result = element % 2
                        select result;

            Console.WriteLine("{0} seconds elapsed", sw.Elapsed.TotalSeconds);
            Console.ReadLine();
        }

        static List<int> CreateSet()
        {
            List<int> set = new List<int>();
            Random r = new Random();
            for (int i = 0; i < 100000; i++)
            {
                set.Add(r.Next());
            }
            return set;
        }
    }
}
```

![图片 32](img/index-70_1.jpg)

![图片 33](img/index-70_2.jpg)

第 3 章 ■ 并行化

图 3–10 显示了顺序查询的输出；在此次运行中，完成大约需要 0.007 秒。

**图 3–10.** 顺序查询处理的输出

现在，可以像清单 3–8 那样修改查询以使用 `AsParallel()`，它会自动调用并行处理引擎。

**清单 3–8.** 修改查询以使用 `AsParallel()`

```
var query = from element in set.AsParallel()
            let result = element % 2
            select result;
```

图 3–11 显示了此调整的输出。该查询完成大约需要 0.003 秒，处理时间减少了 0.004 秒。

**图 3–11.** 使用 `AsParallel()` 显著提高了查询性能。

**提示** 这并不是 .NET 4 在多线程和并行处理方面带来的所有新功能的全面概述。如需深入讨论许多其他更改，请参考 Alex Mackey 所著的 *Introducing .NET 4 with Visual Studio 2010*（Apress，2010 年）。

## CMS 并行化机会

在 CMS 中实现并行处理方法是一个棘手的问题，很大程度上是因为最终生成的数据集大小未知。例如，如果我们盲目地将 `AsParallel()` 附加到检索站点树中特定页面的查询上，由此产生的性能变化可能会因系统中的数据量、是否在具有多个内核的机器上执行等因素而发生巨大变化。CMS 的用户可能不会欣赏仅仅因为不存在某个数据阈值而人为造成的开销延迟。

因此，CMS 核心本身并未实现任何特定的并行处理方法。另一个考虑因素是，CMS 旨在允许可嵌入控件处理其自身的数据管理；在可嵌入级别实现并行处理是一个合乎逻辑的扩展，因为在该级别可以获得更多底层信息。

### 创建数据挖掘可嵌入控件

鉴于 CMS 可嵌入控件只是实现了 `IEmbeddable` 的 Web 服务器控件，创建一个通过数据挖掘演示某些并行处理技术的控件是一件相当简单的事情。



**注意** 数据挖掘是指处理数据以寻找信息中模式的行为。例如，人们可能希望处理天气数据以发现随时间变化的温度趋势，或处理购买信息以找出哪些市场对特定类型的产品或服务反应良好。

数据挖掘是一个丰富多样的数学和统计学领域；虽然我们不会在本章中深入探讨这些概念，但我们仍然可以看看作为开发者可能面临的一些真实场景。

这条道路的第一步是生成一组足够重要的数据，以代表我们在“现实世界”中可能遇到的信息类型。小数据集缺乏充分展示并行化技术所需的容量，并且从统计角度来看，也无法提取任何有意义的模式信息。

在 `http://generatedata.com` 有一个很棒的网站，如图 3-12 所示，该网站（免费）可以组装各种数据集，这些数据集在内容和输出方面都可以自定义。

![图 34](img/index-72_1.jpg)

**图 3-12.** 使用 `generatedata.com` 网站创建一些示例数据

我创建了一个包含 5000 条记录的 XML 文件，这是该网站允许的最大数量。然后我获取其中的数据并重复它，以生成一个稍大的文件。生成的数据结构包含一个名字和一个美国州的缩写形式；清单 3-9 展示了几行数据。

**清单 3-9.** 网站生成的一些示例数据

```
<names>
<name>
<Name>Mira</Name>
<State>WA</State>
</name>
<name>
<Name>Ima</Name>
<State>OR</State>
</name>
<name>
<Name>Keefe</Name>
<State>OR</State>
</name>
<name>
<Name>Wade</Name>
<State>VA</State>
</name>
<name>
<Name>Beatrice</Name>
<State>NJ</State>
</name>
...等等
</names>
```

可嵌入控件的具体实现将在第 4 章中详细介绍（同时涵盖 MEF，插件功能基于此构建）。现在，我们可以专注于可嵌入控件的 `Render()` 方法；清单 3-10 演示了使用顺序 LINQ 处理加载示例 XML 文件。

**提示** 通常我们不会将这种类型的处理直接放在 `Render()` 方法中；这仅仅是为了简短演示。

**清单 3-10.** 数据挖掘可嵌入控件的 `Render()` 方法

```
protected override void Render(HtmlTextWriter writer)
{
    StringBuilder sb = new StringBuilder();
    System.Diagnostics.Stopwatch sw = System.Diagnostics.Stopwatch.StartNew();
    var people = from person in XElement.Load(@"C:\CMS\results.xml").Elements()
                 where person.Element("State").Value == "OR"
                 select person;
    sb.Append("Operation completed in ");
    sb.Append(sw.Elapsed.TotalSeconds.ToString());
    sb.Append(" seconds.<br/>");
    foreach (var p in people)
    {
        sb.Append(p);
        sb.Append("<br/>");
    }
    writer.Write(sb.ToString());
}
```

![图 35](img/index-74_1.jpg)

在页面上使用此可嵌入控件，总执行时间约为 0.03 秒，如图 3-13 所示。

**图 3-13.** 通过顺序 LINQ 执行查询

通过 `AsParallel()` 方法应用 PLINQ，如清单 3-11 所示，会触发自动并行查询执行。

**清单 3-11.** 使用 PLINQ 的 `AsParallel()` 方法

```
var people = from person in XElement.Load(@"C:\CMS\results.xml").Elements().AsParallel()
             where person.Element("State").Value == "OR"
             select person;
```

在页面上使用此修改后的可嵌入控件，执行时间约为 0.02 秒，如图 3-14 所示。

![图 36](img/index-75_1.jpg)

**图 3-14.** 通过 PLINQ 执行查询，速度得到提升

### 扩展数据挖掘任务

并行处理的好处通常随着数据结构或问题域规模的增大而最有效地体现出来。即使在单个任务（查找所有居住在俄勒冈州的用户）上，应用 PLINQ 也将请求处理时间缩短了十分之一秒，这在负载下会迅速累积。我们可以通过扩展可嵌入控件负责的工作量来进一步展示并行化的好处。

清单 3-12 扩展了任务，以便创建一个不重复的州列表，然后对每个州执行一个操作。

**清单 3-12.** 并行执行多个查询

```
protected override void Render(HtmlTextWriter writer)
{
    StringBuilder sb = new StringBuilder();
    System.Diagnostics.Stopwatch sw = System.Diagnostics.Stopwatch.StartNew();
    // 获取不重复的州列表
    var states = from person in XElement.Load(@"C:\CMS\results.xml").Elements().AsParallel()
                 select person.Elements("State").Distinct();
    writer.Write("Distinct states list created in {0} seconds<br/>",sw.Elapsed.TotalSeconds);
    Parallel.ForEach(states, state =>
    {
        var process =
            Task.Factory.StartNew(() => GetAllUsers(state.First<XElement>().ToString()));
        writer.Write("{0} processed in {1} seconds.<br/>",
            state.First<XElement>().ToString(), process.Result);
    });
}

protected string GetAllUsers(string state)
{
    System.Diagnostics.Stopwatch sw = System.Diagnostics.Stopwatch.StartNew();
    var result = from person in XElement.Load(@"C:\CMS\results.xml").Elements().AsParallel()
                 where person.Element("State").Value == state
                 select person;
    return sw.Elapsed.TotalSeconds.ToString();
}
```

图 3-15 显示了此可嵌入控件的输出。

该可嵌入控件的总执行时间约为 1.98 秒。如果我们以顺序方式执行相同的过程，性能影响会如何？清单 3-13 展示了移除并行化概念后的相同过程。

![图 37](img/index-77_1.jpg)

**图 3-15.** 基于 PLINQ 和 TPL 的可嵌入控件的输出结果

**清单 3-13.** 顺序处理的相同过程

```
protected override void Render(HtmlTextWriter writer)
{
    StringBuilder sb = new StringBuilder();
    System.Diagnostics.Stopwatch sw = System.Diagnostics.Stopwatch.StartNew();
    // 获取不重复的州列表
    var states = from person in XElement.Load(@"C:\CMS\results.xml").Elements()
                 select person.Elements("State").Distinct();
    writer.Write("Distinct states list created in {0} seconds.<br/>", sw.Elapsed.TotalSeconds);
    foreach (var state in states)
    {
        writer.Write("{0} processed in {1} seconds.<br/>", state.First<XElement>().ToString(),
            GetAllUsers(state.First<XElement>().ToString()));
    };
    writer.Write("Total execution time: {0} seconds.", swTotal.Elapsed.TotalSeconds);
}

protected string GetAllUsers(string state)
{
    System.Diagnostics.Stopwatch sw = System.Diagnostics.Stopwatch.StartNew();
    var result = from person in XElement.Load(@"C:\CMS\results.xml").Elements()
                 where person.Element("State").Value == state
                 select person;
    return sw.Elapsed.TotalSeconds.ToString();
}
```

如图 3-16 所示的输出说明了问题。相同任务的顺序版本总执行时间约为 4.08 秒，相差 2.1 秒。

**提示** 总而言之，这在性能方面代表了一种“完美风暴”。不仅问题本身有些数据密集，而且对状态集合中的每个元素都执行了一个代价高昂的操作（打开源 XML 文件）。

![图 38](img/index-79_1.jpg)

**图 3-16.** 顺序运行代码后的输出

既然我们已经看到了并行化的好处，那么让我们看看 CMS 中一个并行化的机会。

## 标记



