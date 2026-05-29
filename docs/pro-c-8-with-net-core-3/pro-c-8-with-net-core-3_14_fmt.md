# 9. 理解对象生命周期

在本书的这一部分，你已经学习了大量关于如何使用 C# 构建自定义类类型的知识。现在，你将了解 CoreCLR 如何通过*垃圾回收*（*GC*）来管理已分配的类实例（即对象）。C# 程序员从不直接从内存中释放托管对象（回想一下，C# 语言中没有 `delete` 关键字）。相反，.NET Core 对象被分配到称为*托管堆*的内存区域，垃圾回收器将在“未来的某个时间”自动销毁它们。

在了解了回收过程的核心细节之后，你将学习如何使用 `System.GC` 类类型以编程方式与垃圾回收器交互（对于大多数项目来说，通常不需要这样做）。接下来，你将研究如何使用虚拟的 `System.Object.Finalize()` 方法和 `IDisposable` 接口来构建能够以可预测且及时的方式释放内部*非托管资源*的类。

你还将深入探讨 .NET 4.0 中引入的垃圾回收器的一些功能，包括后台垃圾回收和使用泛型 `System.Lazy<>` 类进行延迟实例化。完成本章后，你将扎实理解 CoreCLR 如何管理 .NET Core 对象。

## 对象生命周期基础

在构建 C# 应用程序时，你可以放心地假设 .NET Core 运行时环境会在无需你直接干预的情况下管理托管堆。事实上，.NET Core 内存管理的黄金法则很简单。

**规则**

使用 `new` 关键字将类实例分配到托管堆上，然后忘记它。

一旦实例化，垃圾回收器将在对象不再需要时销毁它。当然，下一个显而易见的问题是：“垃圾回收器如何确定对象何时不再需要？”简短（即不完整）的答案是，垃圾回收器仅当对象被代码库的任何部分*不可达*时，才会将其从堆中移除。假设你的 `Program` 类中有一个方法，它分配了一个本地的 `Car` 对象，如下所示：

```
static void MakeACar()
{
// 如果 myCar 是 Car 对象的唯一引用，则当此方法返回时，它*可能*会被销毁。
Car myCar = new Car();
}
```

请注意，这个 `Car` 引用（`myCar`）是在 `MakeACar()` 方法内部直接创建的，并且没有传递到定义作用域之外（通过返回值或 `ref`/`out` 参数）。因此，一旦此方法调用完成，`myCar` 引用就不再可达，关联的 `Car` 对象就成为垃圾回收的候选对象。但请理解，你不能保证在 `MakeACar()` 完成后该对象会立即从内存中回收。此时你只能假设，当 CoreCLR 执行下一次垃圾回收时，`myCar` 对象可以被安全地销毁。

正如你一定会发现的那样，在垃圾回收环境中编程极大地简化了应用程序开发。与此形成鲜明对比的是，C++ 程序员痛苦地意识到，如果他们未能手动删除堆分配的对象，内存泄漏就离他们不远了。事实上，追踪内存泄漏是非托管环境编程中最耗时（也最乏味）的方面之一。通过让垃圾回收器负责销毁对象，内存管理的负担已从你的肩上卸下，转移到了 CoreCLR 身上。

### `new` 的 CIL 指令

当 C# 编译器遇到 `new` 关键字时，它会在方法实现中发出一个 CIL `newobj` 指令。如果你编译当前的示例代码，并使用 `ildasm.exe` 检查生成的程序集，你会在 `MakeACar()` 方法中找到以下 CIL 语句：

```
method private hidebysig static void  MakeACar() cil managed
{
// Code size       8 (0x8)
.maxstack  1
.locals init (class SimpleGC.Car V_0)
IL_0000: nop
IL_0001: newobj instance void SimpleGC.Car::.ctor()
IL_0006: stloc.0
IL_0007: ret
} // end of method Program::MakeACar
```

在探讨决定对象何时从托管堆中移除的确切规则之前，让我们更详细地了解一下 CIL `newobj` 指令的作用。首先，要明白托管堆不仅仅是 CoreCLR 访问的一块随机内存。.NET Core 垃圾回收器是堆的相当整洁的管家，因为它会（在必要时）压缩空的内存块以进行优化。

为了协助这一工作，托管堆维护了一个指针（通常称为*下一个对象指针*或*新对象指针*），用于精确标识下一个对象将位于何处。也就是说，`newobj` 指令告诉 CoreCLR 执行以下核心操作：

1.  计算要分配的对象所需的内存总量（包括数据成员和基类所需的内存）。

2.  检查托管堆，确保确实有足够的空间来容纳要分配的对象。如果有，则调用指定的构造函数，并最终向调用者返回一个指向内存中新对象的引用，该引用的地址恰好与下一个对象指针的最后位置相同。

3.  最后，在将引用返回给调用者之前，将下一个对象指针向前移动，指向托管堆上的下一个可用槽位。

图 9-2 说明了基本过程。

![../images/340876_9_En_9_Chapter/340876_9_En_9_Fig2_HTML.jpg](img/340876_9_En_9_Fig2_HTML.jpg)

**图 9-2.** 在托管堆上分配对象的细节

当你的应用程序忙于分配对象时，托管堆上的空间最终可能会变满。在处理 `newobj` 指令时，如果 CoreCLR 确定托管堆没有足够的内存来分配请求的类型，它将执行一次垃圾回收以尝试释放内存。因此，垃圾回收的下一个规则也非常简单。

**规则**

如果托管堆没有足够的内存来分配请求的对象，则将发生一次垃圾回收。

然而，这个垃圾回收*究竟*如何发生，取决于你的应用程序使用的垃圾回收类型。你将在本章稍后部分了解这些差异。

## 确定对象是否存活

现在，回到垃圾回收器如何确定对象不再需要的话题。垃圾回收器使用以下信息来确定对象是否存活：

*   *栈根*：由编译器和栈遍历器提供的栈变量

*   *垃圾回收句柄*：指向可从代码或运行时引用的托管对象的句柄

*   *静态数据*：应用程序域中可以引用其他对象的静态对象

在垃圾回收过程中，运行时将检查托管堆上的对象，以确定它们是否仍然可以被应用程序访问。为此，CoreCLR 将构建一个*对象图*，它表示堆上每个可访问的对象。在第二十章讨论对象序列化时会详细解释对象图。现在，只需理解对象图用于记录所有可访问的对象。同时，请注意垃圾回收器永远不会对同一个对象进行两次图构建，从而避免了 COM 编程中讨厌的循环引用计数问题。

假设托管堆包含一组名为 A、B、C、D、E、F 和 G 的对象。在垃圾回收期间，这些对象（以及它们可能包含的任何内部对象引用）都会被检查。在构建完图之后，不可访问的对象（你可以假设是对象 C 和 F）会被标记为垃圾。图 9-3 展示了刚才描述场景的一个可能的对象图（你可以使用短语*依赖于*或*需要*来理解方向箭头；例如，E 依赖于 G 和 B，A 不依赖于任何对象，等等）。

![../images/340876_9_En_9_Chapter/340876_9_En_9_Fig3_HTML.jpg](img/340876_9_En_9_Fig3_HTML.jpg)

**图 9-3.** 构建对象图以确定哪些对象可被应用程序根访问

在对象被标记为终止后（本例中是 C 和 F——因为它们不在对象图中），它们会从内存中被清除。此时，堆上剩余的空间会被压缩，这反过来导致 CoreCLR 修改底层指针集以指向正确的内存位置（这是自动且透明地完成的）。最后但同样重要的是，下一个对象指针会被重新调整以指向下一个可用槽位。图 9-4 说明了最终的重新调整。

![../images/340876_9_En_9_Chapter/340876_9_En_9_Fig4_HTML.jpg](img/340876_9_En_9_Fig4_HTML.jpg)

**图 9-4.** 一个干净且压缩过的堆

**注意**

严格来说，垃圾回收器使用两个不同的堆，其中一个专门用于存储大型对象。由于移动大型对象可能带来性能损失，因此在回收周期中，这个堆被查询的频率较低。在 .NET Core 中，大型堆可以按需压缩，或者在达到绝对或百分比内存使用量的可选硬限制时进行压缩。

## 理解对象代龄

当 `CoreCLR` 尝试定位不可达对象时，它并不会逐字检查托管堆上的每一个对象。显然，这样做会耗费大量时间，尤其是在较大型（即实际应用）的应用程序中。

为了优化这一过程，堆上的每个对象都被分配了一个特定的“代龄”。代龄背后的理念很简单：对象在堆上存在的时间越长，它就越有可能留在那里。例如，定义桌面应用程序主窗口的类将一直存在于内存中，直到程序终止。相反，那些刚刚被分配到堆上的对象（例如在方法作用域内分配的对象）很可能很快就会变得不可达。基于这些假设，堆上的每个对象都属于以下某个代龄的集合：

- **第 0 代**：标识一个从未被标记为回收的新分配对象（大型对象除外，它们最初被放置在第 2 代集合中）。大多数对象在第 0 代被垃圾回收回收，不会存活到第 1 代。

- **第 1 代**：标识一个在垃圾回收中幸存下来的对象。这一代也充当了短生命周期对象和长生命周期对象之间的缓冲区。

- **第 2 代**：标识一个在垃圾回收器的多次扫描中幸存下来的对象，或者一个从第 2 代集合开始的大型对象。

> **注意**
> 第 0 代和第 1 代被称为*短期代*。正如下一节所述，你会看到垃圾回收过程确实会以不同方式处理短期代。

垃圾回收器会首先检查所有第 0 代对象。如果标记和清除（或者更直白地说，移除）这些对象能产生所需的内存量，那么任何幸存的对象都会被提升到第 1 代。要了解对象的代龄如何影响回收过程，请思考图 9-5，该图展示了一组幸存的第 0 代对象（A、B 和 E）在回收所需内存后是如何被提升的。

![../images/340876_9_En_9_Chapter/340876_9_En_9_Fig5_HTML.jpg](img/340876_9_En_9_Fig5_HTML.jpg)

**图 9-5.** 在垃圾回收中幸存下来的第 0 代对象被提升到第 1 代

如果所有第 0 代对象都已被评估，但仍需要更多内存，那么就会检查第 1 代对象的可达性并进行相应回收。幸存下来的第 1 代对象随后被提升到第 2 代。如果垃圾回收器*仍然*需要更多内存，则会评估第 2 代对象。此时，如果第 2 代对象在垃圾回收中幸存下来，它将保持为第 2 代对象，因为对象代龄有预定义的上限。

归根结底，通过为堆上的对象分配代龄值，较新的对象（如局部变量）会被快速移除，而较老的对象（如程序的主窗口）则不会那么频繁地被“打扰”。

当系统物理内存不足、托管堆上分配的内存超过可接受的阈值，或者在应用程序代码中调用了 `GC.Collect` 时，就会触发垃圾回收。

如果这一切看起来有点神奇，并且比自己管理内存更好，请记住垃圾回收过程并非没有代价。垃圾回收的时机以及回收哪些内容通常不受开发人员控制，尽管肯定可以对其产生或好或坏的影响。而且，当垃圾回收执行时，会占用 CPU 周期，并可能影响应用程序的性能。接下来的几节将探讨不同类型的垃圾回收。

### 短期代与段

如前所述，第 0 代和第 1 代是短生命周期的，被称为短期代。这些代被分配在一个称为短期段的内存段中。随着垃圾回收的发生，垃圾回收获取的新段会成为新的短期段，而包含在第 1 代中幸存下来的对象的段则成为新的第 2 代段。

短期段的大小取决于多种因素，例如垃圾回收类型（将在下一节介绍）和系统的位数。表 9-1 显示了短期段的不同大小。

**表 9-1.** 短期段大小

| 垃圾回收类型 | 32 位 | 64 位 |
|-------------------------|--------|--------|
| 工作站             | 16 MB  | 256 MB |
| 服务器                  | 64 MB  | 4 GB   |
| 逻辑 CPU 数 > 4 的服务器 | 32 MB | 2 GB |
| 逻辑 CPU 数 > 8 的服务器 | 16 MB | 1 GB |

## 垃圾回收类型

运行时提供了两种垃圾回收类型：

- **工作站垃圾回收**：专为客户端应用程序设计，是独立应用程序的默认选项。工作站 GC 可以是后台的（将在下一节介绍）或非并发的。

- **服务器垃圾回收**：专为需要高吞吐量和可扩展性的服务器应用程序设计。与工作站 GC 一样，服务器 GC 也可以是后台的或非并发的。

> **注意**
> 这些名称指示了工作站和服务器应用程序的默认设置，但垃圾回收的方法可以通过机器的 `runtimeconfig.json` 或系统环境变量进行配置。除非计算机只有一个处理器，否则它将始终使用工作站垃圾回收。

工作站 GC 发生在触发垃圾回收的同一线程上，并保持与触发时相同的优先级。这可能会导致与应用程序中的其他线程产生竞争。

服务器 GC 发生在多个专用线程上，这些线程被设置为 `THREAD_PRIORITY_HIGHEST` 优先级级别（线程相关内容将在第 15 章介绍）。每个 CPU 都有一个专用的堆和专用线程来执行垃圾回收。这可能导致服务器垃圾回收变得非常消耗资源。

### 后台垃圾回收

从 .NET 4.0 开始（并延续到 .NET Core），垃圾回收器能够使用*后台垃圾回收*来处理清理托管堆上对象时的线程挂起问题。尽管名称如此，但这并不意味着所有垃圾回收现在都在额外的后台执行线程上进行。相反，如果对非短期代中的对象进行后台垃圾回收，.NET Core 运行时现在能够使用专用后台线程来回收短期代上的对象。

与此相关的是，.NET 4.0 及更高版本的垃圾回收已得到改进，进一步减少了参与垃圾回收细节的给定线程必须挂起的时间。这些更改的最终结果是，清理第 0 代或第 1 代中未使用对象的过程得到了优化，并可以带来更好的程序运行时性能（这对于需要小而可预测的 GC 停止时间的实时系统来说非常重要）。

但请理解，这种新垃圾回收模型的引入不会影响你构建 .NET Core 应用程序的方式。实际上，你完全可以允许垃圾回收器在没有你直接干预的情况下执行其工作（并且很高兴微软的人员正在以透明的方式改进回收过程）。

## `System.GC` 类型

`mscorlib.dll` 程序集提供了一个名为 `System.GC` 的类类型，允许你通过一组静态成员以编程方式与垃圾回收器交互。请注意，你很少（甚至几乎不会）需要在代码中直接使用此类。通常，只有在创建内部使用*非托管资源*的类时，才会用到 `System.GC` 的成员。例如，当你构建一个使用 .NET Core 平台调用协议调用基于 Windows 的 C 语言 API 的类，或者处理某些非常底层且复杂的 COM 互操作逻辑时，就可能出现这种情况。表 9-2 列出了一些比较有趣的成员（完整细节请参阅 .NET Framework SDK 文档）。

**表 9-2.** `System.GC` 类型的部分成员

| `System.GC` 成员 | 描述 |
| --- | --- |
| `AddMemoryPressure()` `RemoveMemoryPressure()` | 允许你指定一个数值，该数值表示调用对象在垃圾回收过程中的“紧急程度”。请注意，这两个方法应*同步*调整压力，因此，移除的压力绝不能超过你添加的总压力。 |
| `Collect()` | 强制 GC 执行一次垃圾回收。此方法已被重载，可以指定要回收的代以及回收模式（通过 `GCCollectionMode` 枚举）。 |
| `CollectionCount()` | 返回一个数值，表示指定代已被清理的次数。 |
| `GetGeneration()` | 返回对象当前所属的代。 |
| `GetTotalMemory()` | 返回当前托管堆上已分配内存的估计字节数。一个布尔参数指定调用是否应在返回前等待垃圾回收发生。 |
| `MaxGeneration` | 返回目标系统支持的最大代数。在 Microsoft .NET 4.0 下，共有三代：0、1 和 2。 |
| `SuppressFinalize()` | 设置一个标志，指示不应调用指定对象的 `Finalize()` 方法。 |
| `WaitForPendingFinalizers()` | 挂起当前线程，直到所有可终结对象都已终结。此方法通常在调用 `GC.Collect()` 后直接调用。 |

为了说明如何使用 `System.GC` 类型获取各种与垃圾回收相关的详细信息，请将 SimpleGC 项目的 `Main` 方法更新为以下代码，该代码使用了 `GC` 的几个成员：

```
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with System.GC *****");
    // 打印堆上估计的字节数。
    Console.WriteLine("Estimated bytes on heap: {0}",
        GC.GetTotalMemory(false));
    // MaxGeneration 是基于零的，因此为显示目的加 1。
    Console.WriteLine("This OS has {0} object generations.\n",
        (GC.MaxGeneration + 1));
    Car refToMyCar = new Car("Zippy", 100);
    Console.WriteLine(refToMyCar.ToString());
    // 打印 refToMyCar 对象的代。
    Console.WriteLine("Generation of refToMyCar is: {0}",
        GC.GetGeneration(refToMyCar));
    Console.ReadLine();
}
```

运行后，你应该会看到类似如下的输出：

```
***** Fun with System.GC *****
Estimated bytes on heap: 75760
This OS has 3 object generations.
Zippy is going 100 MPH
Generation of refToMyCar is: 0
```

你将在下一节中进一步探索表 9-2 中的更多方法。

### 强制垃圾回收

# 垃圾回收器的使用与对象生命周期

再次强调，垃圾回收器的全部目的是为你管理内存。然而，在极少数情况下，使用 `GC.Collect()` 以编程方式强制进行垃圾回收可能是有益的。以下是两种你可能考虑与回收过程交互的常见情况：

*   你的应用程序即将进入一段你不希望被可能的垃圾回收中断的代码块。
*   你的应用程序刚刚完成了大量对象的分配，并且你希望尽快释放尽可能多的已获取内存。

如果你确定让垃圾回收器检查不可达对象可能是有益的，你可以显式触发一次垃圾回收，如下所示：

```
static void Main(string[] args)
{
...
// 强制进行垃圾回收并等待
// 每个对象被终结。
GC.Collect();
GC.WaitForPendingFinalizers();
...
}
```

当你手动强制进行垃圾回收时，应始终调用 `GC.WaitForPendingFinalizers()`。通过这种方法，你可以确保所有`可终结对象`（将在下一节中描述）在程序继续执行之前都有机会执行任何必要的清理工作。在底层，`GC.WaitForPendingFinalizers()` 会在回收过程中挂起调用线程。这是一件好事，因为它确保你的代码不会在当前正在被销毁的对象上调用方法！

`GC.Collect()` 方法还可以提供一个数值参数，该参数标识将执行垃圾回收的最老代。例如，要指示 CoreCLR 仅检查第 0 代对象，你可以编写以下代码：

```
static void Main(string[] args)
{
...
// 仅检查第 0 代对象。
GC.Collect(0);
GC.WaitForPendingFinalizers();
...
}
```

此外，`Collect()` 方法还可以将 `GCCollectionMode` 枚举的一个值作为第二个参数传入，以微调运行时强制垃圾回收的具体方式。此 `enum` 定义了以下值：

```
public enum GCCollectionMode
{
Default,  // Forced 是当前的默认值。
Forced,   // 告诉运行时立即回收！
Optimized // 允许运行时确定当前时间是否最适合回收对象。
}
```

与任何垃圾回收一样，调用 `GC.Collect()` 会提升幸存的代。为了说明这一点，假设你的 `Main()` 方法已更新如下：

```csharp
static void Main(string[] args)
{
Console.WriteLine("***** Fun with System.GC *****");
// 打印堆上估算的字节数。
Console.WriteLine("Estimated bytes on heap: {0}",
GC.GetTotalMemory(false));
// MaxGeneration 从零开始计数。
Console.WriteLine("This OS has {0} object generations.\n",
(GC.MaxGeneration + 1));
Car refToMyCar = new Car("Zippy", 100);
Console.WriteLine(refToMyCar.ToString());
// 打印 refToMyCar 的代数。
Console.WriteLine("\nGeneration of refToMyCar is: {0}",
GC.GetGeneration(refToMyCar));
// 创建大量对象用于测试。
object[] tonsOfObjects = new object[50000];
for (int i = 0; i < 50000; i++)
{
tonsOfObjects[i] = new object();
}
// 仅回收第 0 代对象。
Console.WriteLine("Force Garbage Collection");
GC.Collect(0, GCCollectionMode.Forced);
GC.WaitForPendingFinalizers();
// 打印 refToMyCar 的代数。
Console.WriteLine("Generation of refToMyCar is: {0}",
GC.GetGeneration(refToMyCar));
// 检查 tonsOfObjects[9000] 是否仍存活。
if (tonsOfObjects[9000] != null)
{
Console.WriteLine("Generation of tonsOfObjects[9000] is: {0}", GC.GetGeneration(tonsOfObjects[9000]));
}
else
{
Console.WriteLine("tonsOfObjects[9000] is no longer alive.");
}
// 打印各代被回收的次数。
Console.WriteLine("\nGen 0 has been swept {0} times",
GC.CollectionCount(0));
Console.WriteLine("Gen 1 has been swept {0} times",
GC.CollectionCount(1));
Console.WriteLine("Gen 2 has been swept {0} times",
GC.CollectionCount(2));
Console.ReadLine();
}
```

这里，我特意创建了一个大型的 `object` 类型数组（准确来说是 50,000 个）用于测试。以下是程序的输出：

```
***** Fun with System.GC *****
Estimated bytes on heap: 75760
This OS has 3 object generations.
Zippy is going 100 MPH
Generation of refToMyCar is: 0
Forcing Garbage Collection
Generation of refToMyCar is: 1
Generation of tonsOfObjects[9000] is: 1
Gen 0 has been swept 1 times
Gen 1 has been swept 0 times
Gen 2 has been swept 0 times
```

至此，我希望你对对象生命周期的细节有了更清晰的理解。在下一节中，你将通过探讨如何构建`可终结对象`以及`可释放对象`，进一步深入了解垃圾回收过程。请注意，通常只有在构建包含内部非托管资源的 C# 类时，才需要使用以下技术。

## 构建可终结对象

在第 6 章中，你了解到 .NET Core 的顶级基类 `System.Object` 定义了一个名为 `Finalize()` 的虚方法。该方法的默认实现不执行任何操作。

```csharp
// System.Object
public class Object
{
...
protected virtual void Finalize() {}
}
```

当你为自定义类重写 `Finalize()` 时，就为你的类型建立了一个执行必要清理逻辑的特定位置。由于该成员被定义为 protected，因此无法通过点运算符从类实例直接调用对象的 `Finalize()` 方法。相反，`垃圾回收器`会在从内存中移除对象之前调用对象的 `Finalize()` 方法（如果支持的话）。

**注意**

在结构体类型上重写 `Finalize()` 是非法的。这完全合理，因为结构体是值类型，从一开始就不会在堆上分配，因此也不会被垃圾回收！但是，如果你创建了一个包含需要清理的非托管资源的结构体，可以实现 `IDisposable` 接口（稍后介绍）。请记住，第 4 章提到，`ref struct` 和 `readonly ref struct` 不能实现接口，但可以实现 `Dispose` 方法。

当然，对 `Finalize()` 的调用将（最终）在“自然”垃圾回收期间发生，或者在你通过 `GC.Collect()` 以编程方式强制回收时发生。在 .NET 的早期版本（非 .NET Core）中，每个对象的终结器会在应用程序关闭时被调用。在 .NET Core 中，即使应用程序关闭，也无法强制终结器执行。

现在，尽管你的开发者直觉可能告诉你相反的情况，但绝大多数 C# 类都不需要任何显式的清理逻辑或自定义终结器。原因很简单：如果你的类只是使用其他托管对象，那么一切最终都会被垃圾回收。唯一需要设计一个能够自行清理的类的情况是，当你使用*非托管*资源时（例如原始操作系统文件句柄、原始非托管数据库连接、非托管内存块或其他非托管资源）。在 .NET Core 平台下，非托管资源是通过使用平台调用服务（PInvoke）直接调用操作系统 API，或通过一些复杂的 COM 互操作场景获得的。鉴于此，请考虑下一条垃圾回收规则。

**规则**

重写 `Finalize()` 的唯一令人信服的理由是，如果你的 C# 类通过 PInvoke 或复杂的 COM 互操作任务（通常通过 `System.Runtime.InteropServices.Marshal` 类型定义的各种成员）使用非托管资源。原因在于，在这些场景下，你操作的是 CoreCLR 无法管理的内存。

### 重写 `System.Object.Finalize()`

在极少数情况下，如果你确实构建了一个使用非托管资源的 C# 类，你显然希望确保底层内存能够以可预测的方式释放。假设你创建了一个名为 `SimpleFinalize` 的新 C# 控制台应用程序项目，并插入了一个名为 `MyResourceWrapper` 的类，该类使用了非托管资源（无论是什么），并且你想要重写 `Finalize()` 方法。在 C# 中这样做的一个奇怪之处在于，你不能使用预期的 `override` 关键字来实现。

```
class MyResourceWrapper
{
// 编译时错误！
protected override void Finalize(){ }
}
```

相反，当你想要配置自定义的 C# 类类型以重写 `Finalize()` 方法时，你需要使用一种（类似 C++ 的）析构函数语法来达到同样的效果。这种替代形式的虚方法重写的原因是，当 C# 编译器处理终结器语法时，它会自动在隐式重写的 `Finalize()` 方法中添加大量必要的基础结构（稍后会展示）。

C# 终结器看起来类似于构造函数，因为它们与其所在类的名称相同。此外，终结器以波浪号（`~`）为前缀。然而，与构造函数不同，终结器从不使用访问修饰符（它们隐式为 `protected`），从不接受参数，并且不能被重载（每个类只能有一个终结器）。

以下是为 `MyResourceWrapper` 自定义的终结器，它在被调用时会发出系统蜂鸣声。显然，此示例仅用于教学目的。一个真实的终结器除了释放任何非托管资源外，不会做其他任何事情，并且不会与其他托管对象交互，即使是当前对象引用的对象也不行，因为你无法假设在垃圾回收器调用你的 `Finalize()` 方法时它们仍然存活。

```
// 通过终结器语法重写 System.Object.Finalize()。
using System;
...
class MyResourceWrapper
{
// 在此处清理非托管资源。
// 销毁时发出蜂鸣声（仅用于测试目的！）
~MyResourceWrapper() => Console.Beep();
}
```

如果你使用 `ildasm.exe` 检查这个 C# 析构函数，你会看到编译器插入了一些必要的错误检查代码。首先，`Finalize()` 方法范围内的代码语句被放置在一个 `try` 块内（参见第 7 章）。相关的 `finally` 块确保无论 `try` 范围内遇到任何异常，你的基类的 `Finalize()` 方法都将始终执行。

```
.method family hidebysig virtual instance void
Finalize() cil managed
{
.override [System.Runtime]System.Object::Finalize
// 代码大小       17 (0x11)
.maxstack  1
.try
{
IL_0000: call void [System.Console]System.Console::Beep()
IL_0005: nop
IL_0006: leave.s IL_0010
}  // end .try
finally
{
IL_0008: ldarg.0
IL_0009: call instance void
[System.Runtime]System.Object::Finalize()
IL_000e: nop
IL_000f: endfinally
}  // end handler
IL_0010: ret
} // end of method MyResourceWrapper::Finalize
```

如果你随后测试 `MyResourceWrapper` 类型，你会发现当终结器执行时会发出系统蜂鸣声。

```
static void Main(string[] args)
{
Console.WriteLine("***** 终结器趣谈 *****\n");
Console.WriteLine("按回车键创建对象 ");
Console.WriteLine("然后强制 GC 调用 Finalize()");
//根据你系统的性能，
//你可能需要增加这些值
CreateObjects(1_000_000);
//人为增加内存压力
GC.AddMemoryPressure(2147483647);
GC.Collect(0, GCCollectionMode.Forced);
GC.WaitForPendingFinalizers();
Console.ReadLine();
}
private static void CreateObjects(int count)
{
MyResourceWrapper[] tonsOfObjects =
new MyResourceWrapper[count];
for (int i = 0; i < count; i++)
{
tonsOfObjects[i] = new MyResourceWrapper();
}
tonsOfObjects = null;
}
```

**注意**

要确保这个小型控制台应用程序在 .NET Core 中强制进行垃圾回收的唯一方法是在内存中创建大量对象，然后将它们设置为 `null`。如果你运行这个示例应用程序，请务必按下 `Ctrl+C` 组合键来停止程序执行和所有蜂鸣声！

### 详细说明终结过程

并非老调重弹，但请始终记住，`Finalize()` 方法的作用是确保 .NET Core 对象在被垃圾回收时能够清理非托管资源。因此，如果你正在构建一个不使用非托管内存的类（这是迄今为止最常见的情况），终结化几乎没什么用。事实上，如果可能的话，你应该设计你的类型以避免支持 `Finalize()` 方法，原因很简单：终结化需要时间。

当你将一个对象分配到托管堆上时，运行时会自动确定你的对象是否支持自定义的 `Finalize()` 方法。如果是，该对象会被标记为*可终结*，并且指向该对象的指针会存储在一个名为*终结队列*的内部队列中。终结队列是垃圾回收器维护的一个表，它指向每个在从堆中移除之前必须被终结的对象。

当垃圾回收器确定是时候从内存中释放一个对象时，它会检查终结队列中的每个条目，并将该对象从堆中复制到另一个名为*终结可达表*（通常缩写为 *freachable*，发音为“eff-reachable”）的托管结构中。此时，会生成一个单独的线程，用于在*下一次垃圾回收*时为 freachable 表上的每个对象调用 `Finalize()` 方法。鉴于此，要真正终结一个对象，至少需要两次垃圾回收。

归根结底，虽然对象的终结化确实能确保对象清理非托管资源，但它在本质上仍然是不确定的，并且由于额外的幕后处理，速度会慢得多。

### 构建可释放对象

如你所见，终结器可用于在垃圾回收器启动时释放非托管资源。然而，鉴于许多非托管对象是“宝贵资源”（例如原始数据库或文件句柄），尽快释放它们而非依赖垃圾回收可能更有价值。作为重写 `Finalize()` 的替代方案，你的类可以实现 `IDisposable` 接口，该接口定义了一个名为 `Dispose()` 的单一方法，如下所示：

```
public interface IDisposable
{
void Dispose();
}
```

当你实现 `IDisposable` 接口时，其假设是：当*对象使用者*使用完对象后，对象使用者会在允许对象引用超出作用域之前手动调用 `Dispose()`。通过这种方式，对象可以执行任何必要的非托管资源清理，而无需承受被放入终结队列的开销，也无需等待垃圾回收器触发类的终结逻辑。

**注意**

非结构体类型和类类型都可以实现 `IDisposable`（这与重写 `Finalize()` 不同，后者仅适用于类类型），因为调用 `Dispose()` 方法的是对象使用者（而非垃圾回收器）。可释放的结构体在第 4 章中已介绍。

为了说明此接口的用法，创建一个名为 `SimpleDispose` 的新 C# 控制台应用程序项目。下面是一个更新后的 `MyResourceWrapper` 类，它现在实现了 `IDisposable`，而不是重写 `System.Object.Finalize()`：

```
// 实现 IDisposable。
class MyResourceWrapper : IDisposable
{
// 对象使用者应在使用完对象后调用此方法。
public void Dispose()
{
// 清理非托管资源...
// 释放其他包含的可释放对象...
// 仅用于测试。
Console.WriteLine("***** 在 Dispose 中！ *****");
}
}
```

# Dispose 模式与 `IDisposable` 接口

请注意，`Dispose()` 方法不仅负责释放类型的非托管资源，还可以对任何其他包含的可释放方法调用 `Dispose()`。与 `Finalize()` 不同，在 `Dispose()` 方法中与其他托管对象通信是完全安全的。原因很简单：垃圾回收器对 `IDisposable` 接口一无所知，也永远不会调用 `Dispose()`。因此，当对象使用者调用此方法时，该对象仍在托管堆上活跃地存在，并且可以访问所有其他堆分配的对象。如下所示的调用逻辑非常直接：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 使用 Dispose 的乐趣 *****\n");
        // 创建一个可释放对象并调用 Dispose()
        // 以释放任何内部资源。
        MyResourceWrapper rw = new MyResourceWrapper();
        rw.Dispose();
        Console.ReadLine();
    }
}
```

## 检查 `IDisposable` 接口

当然，在尝试对对象调用 `Dispose()` 之前，你需要确保该类型支持 `IDisposable` 接口。虽然你通常可以通过查阅文档来了解哪些基类库类型实现了 `IDisposable`，但也可以使用第 6 章讨论的 `is` 或 `as` 关键字进行编程检查。

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 使用 Dispose 的乐趣 *****\n");
        MyResourceWrapper rw = new MyResourceWrapper();
        if (rw is IDisposable)
        {
            rw.Dispose();
        }
        Console.ReadLine();
    }
}
```

这个示例揭示了关于内存管理的另一条规则。

**规则**

对于你直接创建的任何对象，如果该对象支持 `IDisposable`，那么调用其 `Dispose()` 方法是一个好习惯。你应该假设：如果类设计者选择支持 `Dispose()` 方法，那么该类型有一些清理工作要执行。如果你忘记了，内存最终会被清理（所以不必恐慌），但这可能会花费比必要更长的时间。

## `Dispose()` 的别名

上述规则有一个注意事项。基类库中有许多实现了 `IDisposable` 接口的类型，它们为 `Dispose()` 方法提供了一个（有些令人困惑的）别名，试图让这个以释放为中心的方法对于定义类型来说听起来更自然。例如，虽然 `System.IO.FileStream` 类实现了 `IDisposable`（因此支持 `Dispose()` 方法），但它也定义了以下用于相同目的的 `Close()` 方法：

```csharp
// 假设你已导入
// System.IO 命名空间...
static void DisposeFileStream()
{
    FileStream fs = new FileStream("myFile.txt", FileMode.OpenOrCreate);
    // 至少可以说，这令人困惑！
    // 这些方法调用做的是同一件事！
    fs.Close();
    fs.Dispose();
}
```

虽然“关闭”文件比“释放”文件感觉更自然，但这种清理方法的重复可能会令人困惑。对于少数提供别名的类型，只需记住：如果一个类型实现了 `IDisposable`，调用 `Dispose()` 始终是安全的做法。

## 使用 `using` 关键字

当你处理一个实现了 `IDisposable` 的托管对象时，通常使用结构化异常处理来确保在发生运行时异常时调用该类型的 `Dispose()` 方法，如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 使用 Dispose 的乐趣 *****\n");
    MyResourceWrapper rw = new MyResourceWrapper ();
    try
    {
        // 使用 rw 的成员。
    }
    finally
    {
        // 始终调用 Dispose()，无论是否有错误。
        rw.Dispose();
    }
}
```

虽然这是一个防御性编程的好例子，但事实上，很少有开发者会热衷于将每个可释放类型都包装在 `try`/`finally` 块中，仅仅为了确保调用 `Dispose()` 方法。为了以更不突兀的方式实现相同的结果，C# 支持一种特殊的语法，如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 使用 Dispose 的乐趣 *****\n");
    // 当 using 作用域退出时，会自动调用 Dispose()。
    using(MyResourceWrapper rw = new MyResourceWrapper())
    {
        // 使用 rw 对象。
    }
}
```

如果你使用 `ildasm.exe` 查看 `Main()` 方法的 CIL 代码，你会发现 `using` 语法确实扩展为 `try`/`finally` 逻辑，并包含对 `Dispose()` 的预期调用：

```cil
.method private hidebysig static void
    Main(string[] args) cil managed
{
    ...
    .try
    {
        ...
    }  // end .try
    finally
    {
        ...
        IL_001a: callvirt instance void
            [System.Runtime]System.IDisposable::Dispose()
        ...
    }  // end handler
    ...
} // end of method Program::Main
```

**注意**

如果你尝试“使用”一个未实现 `IDisposable` 的对象，将会收到编译器错误。

虽然这种语法消除了手动将可释放对象包装在 `try`/`finally` 逻辑中的需要，但不幸的是，C# 的 `using` 关键字现在有了双重含义（导入命名空间和调用 `Dispose()` 方法）。尽管如此，当你处理支持 `IDisposable` 接口的类型时，这种语法结构将确保一旦 `using` 块退出，“正在使用”的对象会自动调用其 `Dispose()` 方法。

另外，请注意，可以在一个 `using` 作用域内声明多个相同类型的对象。正如你所料，编译器会注入代码来对每个声明的对象调用 `Dispose()`。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 使用 Dispose 的乐趣 *****\n");
    // 使用逗号分隔的列表来声明多个要释放的对象。
    using(MyResourceWrapper rw = new MyResourceWrapper(), rw2 = new MyResourceWrapper())
    {
        // 使用 rw 和 rw2 对象。
    }
}
```

### 使用声明（C# 8.0 新增）

C# 8.0 新增了 using 声明。using 声明是在变量声明前加上 `using` 关键字。这在功能上与上一问题中介绍的语法相同，区别在于它没有用花括号（`{}`）标记的显式代码块。

在你的类中添加以下方法：

```csharp
private static void UsingDeclaration()
{
    // 此变量将在方法结束前保持有效
    using var rw = new MyResourceWrapper();
    // 在此处执行某些操作
    Console.WriteLine("即将释放资源。");
    // 变量在此处被释放。
}
```

接下来，在 `Main` 方法中添加以下调用：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 使用 Dispose 的乐趣 *****\n");
    ...
    Console.WriteLine("演示 using 声明");
    UsingDeclaration();
    Console.ReadLine();
}
```

如果你用 `ILDASM` 检查这个新方法，你会发现（正如你所料）与之前相同的代码。

```
.method private hidebysig static
void  UsingDeclaration() cil managed
{
    ...
    .try
    {
        ...
    }  // end .try
    finally
    {
        IL_0018: callvirt instance void
        [System.Runtime]System.IDisposable::Dispose()
        ...
    }  // end handler
    IL_001f: ret
} // end of method Program::UsingDeclaration
```

这个新特性本质上是编译器的魔法，可以节省几次按键。使用时需谨慎，因为新语法不如之前的语法明确。

## 构建可终结和可释放的类型

至此，你已经了解了两种构建清理内部非托管资源的类的方法。一方面，你可以使用终结器。使用这种技术，你可以放心地知道对象在垃圾回收时（无论何时）会自动清理，无需用户交互。另一方面，你可以实现 `IDisposable`，为对象使用者提供一种在对象使用完毕后立即清理的方式。但是，如果调用者忘记调用 `Dispose()`，非托管资源可能会无限期地保留在内存中。

正如你可能猜到的，可以将这两种技术结合到单个类定义中。这样做，你可以兼得两种模式的优势。如果对象使用者确实记得调用 `Dispose()`，你可以通过调用 `GC.SuppressFinalize()` 通知垃圾回收器跳过终结过程。如果对象使用者忘记调用 `Dispose()`，对象最终仍会被终结，并有机会释放内部资源。好消息是，对象的内部非托管资源无论如何都会被释放。

以下是 `MyResourceWrapper` 的下一个迭代版本，它现在既可终结又可释放，定义在一个名为 `FinalizableDisposableClass` 的 C# 控制台应用程序项目中：

```
// 一个复杂的资源包装器。
public class MyResourceWrapper : IDisposable
{
    // 如果对象使用者忘记调用 Dispose()，垃圾回收器将调用此方法。
    ~MyResourceWrapper()
    {
        // 清理任何内部非托管资源。
        // **不要**对任何托管对象调用 Dispose()。
    }
    // 对象使用者将调用此方法以尽快清理资源。
    public void Dispose()
    {
        // 在此处清理非托管资源。
        // 对其他包含的可释放对象调用 Dispose()。
        // 如果用户调用了 Dispose()，则无需终结，因此抑制终结。
        GC.SuppressFinalize(this);
    }
}
```

请注意，此 `Dispose()` 方法已更新为调用 `GC.SuppressFinalize()`，这会通知 CoreCLR，当此对象被垃圾回收时，不再需要调用析构函数，因为非托管资源已通过 `Dispose()` 逻辑释放。

### 正式的释放模式

`MyResourceWrapper` 的当前实现确实工作得相当好；然而，它还存在一些小的缺点。首先，`Finalize()` 和 `Dispose()` 方法都必须清理相同的非托管资源。这可能导致重复代码，很容易成为维护的噩梦。理想情况下，你应该定义一个私有辅助函数，由这两种方法调用。

其次，你需要确保 `Finalize()` 方法不会尝试释放任何托管对象，而 `Dispose()` 方法应该这样做。最后，你还需要确保对象使用者可以安全地多次调用 `Dispose()` 而不会出错。目前，`Dispose()` 方法没有这样的安全措施。

为了解决这些设计问题，微软定义了一种正式、严谨的释放模式，在健壮性、可维护性和性能之间取得了平衡。以下是 `MyResourceWrapper` 的最终（带注释的）版本，它使用了这种官方模式：

```
class MyResourceWrapper : IDisposable
{
    // 用于确定 Dispose() 是否已被调用。
    private bool disposed = false;
    public void Dispose()
    {
        // 调用我们的辅助方法。
        // 指定 "true" 表示对象使用者触发了清理。
        CleanUp(true);
        // 现在抑制终结。
        GC.SuppressFinalize(this);
    }
    private void CleanUp(bool disposing)
    {
        // 确保我们尚未被释放！
        if (!this.disposed)
        {
            // 如果 disposing 等于 true，则释放所有托管资源。
            if (disposing)
            {
                // 释放托管资源。
            }
            // 在此处清理非托管资源。
        }
        disposed = true;
    }
    ~MyResourceWrapper()
    {
        // 调用我们的辅助方法。
        // 指定 "false" 表示 GC 触发了清理。
        CleanUp(false);
    }
}
```

请注意，`MyResourceWrapper` 现在定义了一个名为 `CleanUp()` 的私有辅助方法。通过指定 `true` 作为参数，你表明对象使用者发起了清理，因此你应该清理所有托管*和*非托管资源。然而，当垃圾回收器发起清理时，你在调用 `CleanUp()` 时指定 `false`，以确保内部的 disposable 对象*不被*释放（因为你不能假设它们仍在内存中！）。最后但同样重要的是，在退出 `CleanUp()` 之前，布尔成员变量（`disposed`）被设置为 `true`，以确保 `Dispose()` 可以被多次调用而不会出错。

**注意**

在对象被“释放”后，客户端仍然可以调用其成员，因为它仍在内存中。因此，一个健壮的资源包装器类还需要为每个成员添加额外的编码逻辑，实际上就是说：“如果我已经被释放，则什么也不做，直接返回。”

为了测试 `MyResourceWrapper` 的最终迭代版本，按如下方式更新 `Main()`：

```
static void Main(string[] args)
{
    Console.WriteLine("***** Dispose() / 析构函数组合套餐 *****");
    // 手动调用 Dispose()。这不会调用终结器。
    MyResourceWrapper rw = new MyResourceWrapper();
    rw.Dispose();
    // 不调用 Dispose()。这将在对象被垃圾回收时触发终结器。
    MyResourceWrapper rw2 = new MyResourceWrapper();
}
```

请注意，你显式调用了 `rw` 对象的 `Dispose()`，因此析构函数调用被抑制了。然而，你“忘记”调用 `rw2` 对象的 `Dispose()`；不用担心，当对象被垃圾回收时，终结器仍会执行。

至此，你对 CoreCLR 如何通过垃圾回收管理对象的研究就结束了。虽然关于回收过程还有一些（有些深奥的）细节我没有在这里介绍（例如弱引用和对象复活），但你现在已经具备了进一步自行探索的绝佳条件。为了结束本章，你将研究一个名为*对象延迟实例化*的编程特性。

## 理解延迟对象实例化

在创建类时，有时你可能需要在代码中考虑某个特定的成员变量，而这个变量可能实际上永远不会被用到，因为对象使用者可能不会调用使用它的方法（或属性）。这倒没什么问题。然而，如果这个成员变量在实例化时需要占用大量内存，那就会带来麻烦。

例如，假设你正在编写一个封装数字音乐播放器操作的类。除了预期的 `Play()`、`Pause()` 和 `Stop()` 等方法外，你还希望提供返回 `Song` 对象集合（通过名为 `AllTracks` 的类实现）的功能，该集合代表设备上的每一个数字音乐文件。

如果你想跟着做，请创建一个名为 `LazyObjectInstantiation` 的新控制台应用程序项目，并定义以下类类型：

## 延迟实例化

```csharp
// 代表一首歌。
class Song
{
    public string Artist { get; set; }
    public string TrackName { get; set; }
    public double TrackLength { get; set; }
}
// 代表播放器上的所有歌曲。
class AllTracks
{
    // 我们的媒体播放器最多可以容纳
    // 10,000 首歌。
    private Song[] _allSongs = new Song[10000];
    public AllTracks()
    {
        // 假设我们在这里填充
        // Song 对象数组。
        Console.WriteLine("正在填充歌曲！");
    }
}
// MediaPlayer 拥有一个 AllTracks 对象。
class MediaPlayer
{
    // 假设这些方法执行一些有用的操作。
    public void Play() { /* 播放一首歌 */ }
    public void Pause() { /* 暂停歌曲 */ }
    public void Stop() { /* 停止播放 */ }
    private AllTracks _allSongs = new AllTracks();
    public AllTracks GetAllTracks()
    {
        // 返回所有歌曲。
        return _allSongs;
    }
}
```

`MediaPlayer` 的当前实现假设对象使用者会想要通过 `GetAllTracks()` 方法获取歌曲列表。那么，如果对象使用者*不*需要获取这个列表呢？在当前实现中，`AllTracks` 成员变量仍然会被分配，从而在内存中创建 10,000 个 `Song` 对象，如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 延迟实例化的乐趣 *****\n");
    // 这个调用者并不关心获取所有歌曲，
    // 但却间接创建了 10,000 个对象！
    MediaPlayer myPlayer = new MediaPlayer();
    myPlayer.Play();
    Console.ReadLine();
}
```

显然，你不想创建 10,000 个没人会用的对象，因为这会大大增加 `.NET Core` 垃圾回收器的压力。虽然你可以手动添加一些代码来确保 `_allSongs` 对象仅在需要时才被创建（也许使用工厂方法设计模式），但有一种更简单的方法。

基类库提供了一个有用的泛型类，名为 `Lazy<>`，定义在 `mscorlib.dll` 的 `System` 命名空间中。这个类允许你定义那些*不会*被创建的数据，除非你的代码库实际使用了它。由于这是一个泛型类，你必须指定首次使用时创建的项目类型，可以是 `.NET Core` 基类库中的任何类型，也可以是你自己编写的自定义类型。要启用 `AllTracks` 成员变量的延迟实例化，你可以简单地将 `MediaPlayer` 代码更新为：

```csharp
// MediaPlayer 拥有一个 Lazy 对象。
class MediaPlayer
{
    ...
    private Lazy<AllTracks> _allSongs = new Lazy<AllTracks>();
    public AllTracks GetAllTracks()
    {
        // 返回所有歌曲。
        return _allSongs.Value;
    }
}
```

除了现在将 `AllTracks` 成员变量表示为 `Lazy<>` 类型之外，请注意之前的 `GetAllTracks()` 方法的实现也已更新。具体来说，你必须使用 `Lazy<>` 类的只读 `Value` 属性来获取实际存储的数据（在本例中，是维护 10,000 个 `Song` 对象的 `AllTracks` 对象）。

通过这个简单的更新，请注意以下更新后的 `Main()` 方法将仅在确实调用 `GetAllTracks()` 时才会间接分配 `Song` 对象：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 延迟实例化的乐趣 *****\n");
    // 这里不会分配 AllTracks 对象！
    MediaPlayer myPlayer = new MediaPlayer();
    myPlayer.Play();
    // 当你调用 GetAllTracks() 时才会分配 AllTracks。
    MediaPlayer yourPlayer = new MediaPlayer();
    AllTracks yourMusic = yourPlayer.GetAllTracks();
    Console.ReadLine();
}
```

**注意**

延迟对象实例化不仅有助于减少不必要对象的分配。如果某个成员具有昂贵的创建代码，例如调用远程方法、与关系数据库通信等，你也可以使用此技术。

### 自定义延迟数据的创建

当你声明一个 `Lazy<>` 变量时，实际的内部数据类型是使用默认构造函数创建的，如下所示：

```csharp
// 当使用 Lazy 变量时，会调用 AllTracks 的默认构造函数。
private Lazy<AllTracks> _allSongs = new Lazy<AllTracks>();
```

虽然这在某些情况下可能没问题，但如果 `AllTracks` 类有其他构造函数，并且你想确保调用正确的构造函数呢？此外，如果在创建 `Lazy<>` 变量时你还有一些额外的工作要做（不仅仅是创建 `AllTracks` 对象）呢？幸运的是，`Lazy<>` 类允许你指定一个泛型委托作为可选参数，该委托将指定在创建包装类型时要调用的方法。

这个泛型委托的类型是 `System.Func<>`，它可以指向一个方法，该方法返回与相关 `Lazy<>` 变量创建的相同数据类型，并且最多可以接受 16 个参数（这些参数使用泛型类型参数进行类型化）。在大多数情况下，你不需要指定任何参数传递给 `Func<>` 指向的方法。此外，为了大大简化所需 `Func<>` 的使用，我建议使用 lambda 表达式（请参阅第 12 章以了解或复习委托/lambda 关系）。

考虑到这一点，以下是 `MediaPlayer` 的最终版本，它在创建包装的 `AllTracks` 对象时添加了一些自定义代码。请记住，此方法必须在退出前返回由 `Lazy<>` 包装的类型的新实例，并且你可以使用你选择的任何构造函数（这里，你仍然在调用 `AllTracks` 的默认构造函数）。

```csharp
class MediaPlayer
{
    ...
    // 使用 lambda 表达式在创建 AllTracks 对象时
    // 添加额外的代码。
    private Lazy<AllTracks> _allSongs =
        new Lazy<AllTracks>( () =>
        {
            Console.WriteLine("正在创建 AllTracks 对象！");
            return new AllTracks();
        }
    );
    public AllTracks GetAllTracks()
    {
        // 返回所有歌曲。
        return _allSongs.Value;
    }
}
```

太棒了！我希望你能看到 `Lazy<>` 类的实用性。本质上，这个泛型类允许你确保昂贵的对象仅在对象使用者需要时才被分配。

## 总结

本章旨在揭开垃圾回收过程的神秘面纱。如你所见，垃圾回收器仅在无法从托管堆获取必要内存时（或当开发者调用 `GC.Collect()` 时）才会运行。当回收发生时，你可以放心，微软的回收算法已通过以下方式进行了优化：使用对象代、用于对象终结的辅助线程，以及专门用于托管大对象的托管堆。

本章还演示了如何使用 `System.GC` 类类型以编程方式与垃圾回收器交互。如前所述，你真正需要这样做的唯一时机是构建操作非托管资源的可终结或可释放类类型时。

回顾一下，可终结类型是那些提供了析构函数（实际上重写了 `Finalize()` 方法）的类，用于在垃圾回收时清理非托管资源。另一方面，可释放对象是实现了 `IDisposable` 接口的类（或非引用结构体），对象使用者应在使用完这些对象后调用该接口。最后，你学习了一种结合了这两种方法的官方“释放”模式。

本章最后介绍了一个名为 `Lazy<>` 的泛型类。如你所见，你可以使用这个类将昂贵（就内存消耗而言）对象的创建延迟到调用者实际需要它时。通过这样做，你可以帮助减少存储在托管堆上的对象数量，并确保仅在调用者实际需要时才创建昂贵的对象。