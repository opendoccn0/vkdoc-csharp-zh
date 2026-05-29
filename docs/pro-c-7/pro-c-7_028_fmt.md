# 13. 理解对象生命周期

在本书的这个阶段，你已经学习了大量关于如何使用 C# 构建自定义类类型的知识。现在，你将了解 CLR 如何通过垃圾回收来管理已分配的类实例（即对象）。C# 程序员永远不会直接从内存中释放托管对象（回想一下，C# 语言中没有 `delete` 关键字）。相反，.NET 对象被分配到一个称为托管堆的内存区域，它们将在“未来的某个时间”被垃圾回收器自动销毁。

在了解了回收过程的核心细节之后，你将学习如何使用 `System.GC` 类类型以编程方式与垃圾回收器交互（在大多数 .NET 项目中，通常不需要这样做）。接下来，你将研究如何使用虚拟的 `System.Object.Finalize()` 方法和 `IDisposable` 接口来构建能够以可预测且及时的方式释放内部非托管资源的类。

你还将深入探讨 .NET 4.0 中引入的垃圾回收器的一些功能，包括后台垃圾回收和使用泛型 `System.Lazy<>` 类实现的延迟实例化。完成本章后，你将扎实理解 CLR 如何管理 .NET 对象。

## 对象生命周期基础

在构建 C# 应用程序时，你可以放心地假设 .NET 运行时环境（即 CLR）会在无需你直接干预的情况下管理托管堆。事实上，.NET 内存管理的黄金法则很简单。

规则：使用 `new` 关键字将类实例分配到托管堆上，然后就不用管了。

一旦实例化，垃圾回收器会在对象不再需要时将其销毁。当然，下一个显而易见的问题是：“垃圾回收器如何确定对象何时不再需要？”简短（即不完整）的答案是：垃圾回收器仅当对象无法被代码库的任何部分访问时，才会将其从堆中移除。假设你的 `Program` 类中有一个方法，它分配了一个本地的 `Car` 对象，如下所示：

```csharp
static void MakeACar()
{
    // 如果 myCar 是 Car 对象的唯一引用，则当此方法返回时，它*可能*会被销毁。
    Car myCar = new Car();
}
```

请注意，这个 `Car` 引用（`myCar`）是直接在 `MakeACar()` 方法中创建的，并且没有传递到定义作用域之外（通过返回值或 `ref`/`out` 参数）。因此，一旦此方法调用完成，`myCar` 引用将不再可访问，关联的 `Car` 对象就成为垃圾回收的候选对象。但请理解，你无法保证该对象会在 `MakeACar()` 完成后立即从内存中回收。此时你只能假设，当 CLR 执行下一次垃圾回收时，`myCar` 对象可以被安全地销毁。

正如你一定会发现的那样，在垃圾回收环境中编程极大地简化了应用程序开发。与此形成鲜明对比的是，C++ 程序员痛苦地意识到，如果他们未能手动删除堆分配的对象，内存泄漏就离他们不远了。事实上，追踪内存泄漏是非托管环境编程中最耗时（也最乏味）的方面之一。通过让垃圾回收器负责销毁对象，内存管理的负担已从你的肩上转移到了 CLR 身上。

### new 的 CIL 指令

当 C# 编译器遇到 `new` 关键字时，它会在方法实现中发出 CIL `newobj` 指令。如果你编译当前示例代码并使用 `ildasm.exe` 检查生成的程序集，你会在 `MakeACar()` 方法中找到以下 CIL 语句：

```cil
.method private hidebysig static void MakeACar() cil managed
{
    // 代码大小 8 (0x8)
    .maxstack 1
    .locals init ([0] class SimpleGC.Car myCar)
    IL_0000: nop
    IL_0001: newobj instance void SimpleGC.Car::.ctor()
    IL_0006: stloc.0
    IL_0007: ret
} // end of method Program::MakeACar
```

在详细研究决定对象何时从托管堆中移除的确切规则之前，让我们先更深入地了解一下 CIL `newobj` 指令的作用。首先，要理解托管堆不仅仅是 CLR 访问的一块随机内存。.NET 垃圾回收器是堆的整洁管家，因为它会（在必要时）压缩空的内存块以进行优化。

为了协助这一工作，托管堆维护着一个指针（通常称为下一个对象指针或新对象指针），该指针精确标识下一个对象将位于何处。也就是说，`newobj` 指令告诉 CLR 执行以下核心操作：

1. 计算要分配的对象所需的总内存量（包括数据成员和基类所需的内存）。
2. 检查托管堆，确保确实有足够的空间来容纳要分配的对象。如果有，则调用指定的构造函数，并最终向调用者返回内存中新对象的引用，该引用的地址恰好与下一个对象指针的最后位置相同。
3. 最后，在将引用返回给调用者之前，将下一个对象指针向前移动到托管堆上的下一个可用位置。

图 13-2 说明了基本过程。

![A340876_8_En_13_Fig2_HTML.jpg](img/A340876_8_En_13_Fig2_HTML.jpg)

**图 13-2.** 在托管堆上分配对象的细节

当你的应用程序忙于分配对象时，托管堆上的空间最终可能会变满。在处理 `newobj` 指令时，如果 CLR 确定托管堆没有足够的内存来分配请求的类型，它将执行垃圾回收以尝试释放内存。因此，垃圾回收的下一个规则也非常简单。

规则：如果托管堆没有足够的内存来分配请求的对象，则将发生垃圾回收。

然而，垃圾回收具体如何发生，取决于你的应用程序运行在哪个版本的 .NET 平台下。你将在本章稍后部分了解这些差异。

## 应用程序根的作用

现在，回到垃圾回收器如何判断对象不再需要的话题。要理解细节，你需要了解应用程序根的概念。简单来说，根是一个存储位置，其中包含对托管堆上某个对象的引用。严格来说，根可以属于以下任何类别：

-   对全局对象的引用（尽管 C# 中不允许这样做，但 CIL 代码确实允许分配全局对象）
-   对任何静态对象/静态字段的引用
-   对应用程序代码库中局部对象的引用
-   对传递给方法的对象参数的引用
-   对等待终结的对象的引用（本章稍后介绍）
-   任何引用对象的 CPU 寄存器

在垃圾回收过程中，运行时将检查托管堆上的对象，以确定它们是否仍可被应用程序访问（即已根化）。为此，CLR 将构建一个对象图，该图表示堆上每个可访问的对象。在第 20 章讨论对象序列化时，会详细解释对象图。现在，只需理解对象图用于记录所有可访问的对象。此外，请注意垃圾回收器永远不会对同一个对象进行两次图形化，从而避免了 COM 编程中出现的令人头疼的循环引用计数问题。

假设托管堆包含一组名为 `A`、`B`、`C`、`D`、`E`、`F` 和 `G` 的对象。在垃圾回收期间，将检查这些对象（以及它们可能包含的任何内部对象引用）的活动根。构建完对象图后，不可访问的对象（你可以假设是对象 `C` 和 `F`）会被标记为垃圾。图 13-3 描绘了刚才所述场景的可能对象图（你可以使用“依赖于”或“需要”来理解方向箭头；例如，`E` 依赖于 `G` 和 `B`，`A` 不依赖于任何对象，依此类推）。

![A340876_8_En_13_Fig3_HTML.jpg](img/A340876_8_En_13_Fig3_HTML.jpg)

图 13-3. 构建对象图以确定哪些对象可被应用程序根访问

在对象被标记为终止后（本例中的 `C` 和 `F`——因为它们未在对象图中被记录），它们将从内存中被清除。此时，堆上的剩余空间会被压缩，这反过来导致 CLR 修改活动应用程序根集（以及底层指针），使其指向正确的内存位置（这是自动且透明地完成的）。最后但同样重要的是，下一个对象指针会被重新调整，以指向下一个可用槽位。图 13-4 说明了由此产生的重新调整。

![A340876_8_En_13_Fig4_HTML.jpg](img/A340876_8_En_13_Fig4_HTML.jpg)

图 13-4. 一个干净且压缩后的堆

> **注意**
> 严格来说，垃圾回收器使用两个不同的堆，其中一个专门用于存储大型对象。由于移动大型对象可能带来性能损失，因此在回收周期中，这个堆被检查的频率较低。无论如何，将托管堆视为单个内存区域是安全的。

### 理解对象代

当 CLR 尝试定位不可访问的对象时，它并不会真的检查托管堆上的每一个对象。显然，这样做会耗费大量时间，尤其是在较大型（即实际应用）的应用程序中。

为了帮助优化此过程，堆上的每个对象都被分配到一个特定的“代”。代背后的思想很简单：对象在堆上存在的时间越长，它就越有可能留在那里。例如，定义桌面应用程序主窗口的类将一直存在于内存中，直到程序终止。相反，刚刚被分配到堆上的对象（例如在方法作用域内分配的对象）很可能很快变得不可访问。基于这些假设，堆上的每个对象都属于以下代之一：

-   **第 0 代**：标识一个从未被标记为回收的新分配对象。
-   **第 1 代**：标识一个在垃圾回收中幸存下来的对象（即它曾被标记为回收，但由于获得了足够的堆空间而未被移除）。
-   **第 2 代**：标识一个在多次垃圾回收扫描中幸存下来的对象。

> **注意**

> 第 0 代和第 1 代被称为短期代。如下一节所述，你会看到垃圾回收过程确实会区别对待短期代。

垃圾回收器会首先检查所有第 0 代对象。如果标记和清除（或者更直白地说，移除）这些对象能产生所需数量的空闲内存，那么任何幸存的对象都会被提升到第 1 代。要了解对象的代如何影响回收过程，请思考图 13-5，该图描绘了一组幸存的第 0 代对象（`A`、`B` 和 `E`）在回收了所需内存后是如何被提升的。

![A340876_8_En_13_Fig5_HTML.jpg](img/A340876_8_En_13_Fig5_HTML.jpg)

图 13-5. 在垃圾回收中幸存下来的第 0 代对象被提升到第 1 代

如果所有第 0 代对象都已被评估，但仍需要更多内存，则会接着检查第 1 代对象的可访问性并进行相应回收。幸存的第 1 代对象随后被提升到第 2 代。如果垃圾回收器仍然需要更多内存，则会评估第 2 代对象。此时，如果第 2 代对象在垃圾回收中幸存下来，它将保持为第 2 代对象，因为对象代有预定义的上限。

总而言之，通过为堆上的对象分配代价值，较新的对象（如局部变量）将被快速移除，而较旧的对象（如程序的主窗口）则不会那么频繁地被“打扰”。

### .NET 4.0 之前的并发垃圾回收

在 .NET 4.0 之前，运行时使用一种称为并发垃圾回收的技术来清理未使用的对象。在这种模型下，当对任何第 0 代或第 1 代对象（回想一下，这些是短期代）进行回收时，垃圾回收器会暂时挂起当前进程中的所有活动线程，以确保应用程序在回收过程中不会访问托管堆。

你将在第 19 章中学习线程的主题；目前，只需将线程视为正在运行的可执行文件中的一条执行路径。垃圾回收周期完成后，被挂起的线程被允许继续它们的工作。值得庆幸的是，.NET 3.5（及更早版本）的垃圾回收器经过了高度优化；我很少（如果有的话）注意到应用程序中这种短暂的停顿。

作为一种优化，并发垃圾回收允许在专用线程上清理不在短期代中的对象。这减少了（但并未消除）.NET 运行时挂起活动线程的需要。此外，并发垃圾回收允许程序在回收非短期代期间继续在堆上分配对象。

### .NET 4.0 及更高版本中的后台垃圾回收

从 .NET 4.0 开始，垃圾回收器能够通过后台垃圾回收来处理线程挂起问题，从而清理托管堆上的对象。尽管名称如此，但这并不意味着所有垃圾回收现在都在额外的后台执行线程上进行。更准确地说，如果正在对非短期代中的对象进行后台垃圾回收，.NET 运行时现在能够使用专用后台线程来收集短期代中的对象。

与此相关的是，.NET 4.0 及更高版本的垃圾回收已得到改进，进一步减少了参与垃圾回收的给定线程必须挂起的时间。这些改进的最终结果是，清理第 0 代或第 1 代中未使用对象的过程得到了优化，从而可以提升程序的运行时性能（这对于需要**小且可预测**的 GC 暂停时间的实时系统来说尤为重要）。

但请理解，这种新垃圾回收模型的引入不会影响你构建 .NET 应用程序的方式。实际上，你完全可以允许 .NET 垃圾回收器自行工作，无需直接干预（并且可以庆幸微软的人员正在以透明的方式改进回收过程）。

### `System.GC` 类型

`mscorlib.dll` 程序集提供了一个名为 `System.GC` 的类类型，它允许你通过一组静态成员以编程方式与垃圾回收器交互。请注意，你很少（甚至从未）需要在代码中直接使用此类。通常，你只有在创建内部使用非托管资源的类时，才会使用 `System.GC` 的成员。例如，当你构建一个使用 .NET 平台调用协议调用基于 Windows C 的 API 的类，或者由于某些非常底层且复杂的 COM 互操作逻辑时，可能会用到。表 13-1 列出了一些比较有趣的成员（完整详情请参阅 .NET Framework SDK 文档）。

**表 13-1.** `System.GC` 类型的部分成员

| `System.GC` 成员 | 描述 |
| --- | --- |
| `AddMemoryPressure()` `RemoveMemoryPressure()` | 允许你指定一个数值，表示调用对象在垃圾回收过程中的“紧急程度”。请注意，这两个方法应同步改变压力值，因此，切勿移除超过你已添加总量的压力。 |
| `Collect()` | 强制 GC 执行垃圾回收。此方法已被重载，可以指定要回收的代以及回收模式（通过 `GCCollectionMode` 枚举）。 |
| `CollectionCount()` | 返回一个数值，表示给定代已被清理的次数。 |
| `GetGeneration()` | 返回对象当前所属的代。 |
| `GetTotalMemory()` | 返回托管堆上当前已分配内存的估计量（以字节为单位）。一个布尔参数指定调用是否应在返回前等待垃圾回收发生。 |
| `MaxGeneration` | 返回目标系统支持的最大代数。在微软的 .NET 4.0 下，共有三个可能的代：0、1 和 2。 |
| `SuppressFinalize()` | 设置一个标志，指示不应调用指定对象的 `Finalize()` 方法。 |
| `WaitForPendingFinalizers()` | 挂起当前线程，直到所有可终结的对象都已完成终结。此方法通常在调用 `GC.Collect()` 后直接调用。 |

为了说明如何使用 `System.GC` 类型获取各种以垃圾回收为中心的详细信息，请考虑以下 `Main()` 方法，它使用了 `GC` 的几个成员：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 玩转 System.GC *****");
    // 打印堆上估计的字节数。
    Console.WriteLine("堆上估计字节数: {0}", GC.GetTotalMemory(false));
    // MaxGeneration 是从零开始的，因此为显示目的加 1。
    Console.WriteLine("此操作系统有 {0} 个对象代。\n", (GC.MaxGeneration + 1));
    Car refToMyCar = new Car("Zippy", 100);
    Console.WriteLine(refToMyCar.ToString());
    // 打印 refToMyCar 对象的代。
    Console.WriteLine("refToMyCar 的代是: {0}", GC.GetGeneration(refToMyCar));
    Console.ReadLine();
}
```

#### 强制垃圾回收

再次强调，.NET 垃圾回收器的全部目的是为你管理内存。然而，在极少数情况下，使用 `GC.Collect()` 以编程方式强制进行垃圾回收可能是有益的。以下是两种你可能考虑与回收过程交互的常见情况：

*   你的应用程序即将进入一段你不希望被可能的垃圾回收中断的代码块。
*   你的应用程序刚刚分配了极其大量的对象，并且你想尽快释放尽可能多的已获取内存。

如果你确定让垃圾回收器检查不可达对象可能是有益的，你可以显式触发垃圾回收，如下所示：

```csharp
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

当你手动强制进行垃圾回收时，应始终调用 `GC.WaitForPendingFinalizers()`。通过这种方法，你可以确信所有可终结的对象（将在下一节中描述）都有机会在程序继续执行之前执行任何必要的清理。在底层，`GC.WaitForPendingFinalizers()` 会在回收过程中挂起调用线程。这是一件好事，因为它确保你的代码不会在当前正在被销毁的对象上调用方法！

`GC.Collect()` 方法还可以提供一个数值，用于标识将对其执行垃圾回收的最老代。例如，要指示 CLR 仅调查第 0 代对象，你可以编写以下代码：

```csharp
static void Main(string[] args)
{
    ...
    // 仅调查第 0 代对象。
    GC.Collect(0);
    GC.WaitForPendingFinalizers();
    ...
}
```

此外，`Collect()` 方法还可以将 `GCCollectionMode` 枚举的一个值作为第二个参数传入，以微调运行时强制垃圾回收的具体方式。此 `enum` 定义了以下值：

```csharp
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
Console.WriteLine("Estimated bytes on heap: {0}", GC.GetTotalMemory(false));
// MaxGeneration 从零开始计数。
Console.WriteLine("This OS has {0} object generations.\n", (GC.MaxGeneration + 1));
Car refToMyCar = new Car("Zippy", 100);
Console.WriteLine(refToMyCar.ToString());
// 打印 refToMyCar 的代龄。
Console.WriteLine("\nGeneration of refToMyCar is: {0}", GC.GetGeneration(refToMyCar));
// 创建大量对象用于测试目的。
object[] tonsOfObjects = new object[50000];
for (int i = 0; i < 50000; i++)
tonsOfObjects[i] = new object();
// 仅回收第 0 代对象。
GC.Collect(0, GCCollectionMode.Forced);
GC.WaitForPendingFinalizers();
// 打印 refToMyCar 的代龄。
Console.WriteLine("Generation of refToMyCar is: {0}",
GC.GetGeneration(refToMyCar));
// 检查 tonsOfObjects[9000] 是否仍然存活。
if (tonsOfObjects[9000] != null)
{
Console.WriteLine("Generation of tonsOfObjects[9000] is: {0}", GC.GetGeneration(tonsOfObjects[9000]));
}
else
Console.WriteLine("tonsOfObjects[9000] is no longer alive.");
// 打印每一代被回收的次数。
Console.WriteLine("\nGen 0 has been swept {0} times", GC.CollectionCount(0));
Console.WriteLine("Gen 1 has been swept {0} times", GC.CollectionCount(1));
Console.WriteLine("Gen 2 has been swept {0} times", GC.CollectionCount(2));
Console.ReadLine();
}
```

这里，我特意创建了一个大型的 `object` 类型数组（准确来说是 50,000 个）用于测试目的。从下面的输出可以看出，尽管这个 `Main()` 方法只显式请求了一次垃圾回收（通过 `GC.Collect()` 方法），但 CLR 在后台执行了多次回收。

```
***** Fun with System.GC *****
Estimated bytes on heap: 70240
This OS has 3 object generations.
Zippy is going 100 MPH
Generation of refToMyCar is: 0
Generation of refToMyCar is: 1
Generation of tonsOfObjects[9000] is: 1
Gen 0 has been swept 1 times
Gen 1 has been swept 0 times
Gen 2 has been swept 0 times
```

至此，我希望你对对象生命周期的细节有了更清晰的理解。在下一节中，你将通过探讨如何构建可终结对象以及可释放对象，进一步深入了解垃圾回收过程。请注意，通常只有在构建包含内部非托管资源的 C# 类时，才需要使用以下技术。

### 源代码

你可以在 `Chapter` `13` 子目录中找到 `SimpleGC` 项目。

### 构建可终结对象

在第 6 章中，你了解到 .NET 的顶级基类 `System.Object` 定义了一个名为 `Finalize()` 的虚方法。该方法的默认实现不执行任何操作。

```
// System.Object
public class Object
{
...
protected virtual void Finalize() {}
}
```

当你为自定义类重写 `Finalize()` 时，就为你的类型建立了一个执行必要清理逻辑的特定位置。由于该成员被定义为 `protected`，因此无法通过点运算符从类实例直接调用对象的 `Finalize()` 方法。相反，垃圾回收器会在从内存中移除对象之前调用对象的 `Finalize()` 方法（如果支持的话）。

**注意**

在结构体类型上重写 `Finalize()` 是非法的。这完全合理，因为结构体是值类型，它们一开始就不会在堆上分配，因此也不会被垃圾回收！但是，如果你创建了一个包含需要清理的非托管资源的结构体，你可以实现 `IDisposable` 接口（稍后介绍）。

当然，对 `Finalize()` 的调用最终会在“自然”垃圾回收期间发生，或者在你通过 `GC.Collect()` 以编程方式强制回收时发生。此外，当承载应用程序的应用程序域从内存中卸载时，类型的终结器方法会自动被调用。根据你在 .NET 方面的背景，你可能知道应用程序域（或简称为 `AppDomains`）用于承载可执行程序集以及任何必要的外部代码库。如果你不熟悉这个 .NET 概念，在读完第 17 章后你就会了解了。现在请注意，当你的 `AppDomain` 从内存中卸载时，CLR 会自动调用在其生命周期内创建的每个可终结对象的终结器。

现在，尽管你的开发者直觉可能告诉你相反的情况，但绝大多数 C# 类都不需要任何显式的清理逻辑或自定义终结器。原因很简单：如果你的类只是使用其他托管对象，那么一切最终都会被垃圾回收。唯一需要设计一个能够自我清理的类的情况是当你使用非托管资源时（例如原始操作系统文件句柄、原始非托管数据库连接、非托管内存块或其他非托管资源）。在 .NET 平台下，非托管资源是通过使用平台调用服务（`PInvoke`）直接调用操作系统 API，或者作为某些复杂的 COM 互操作场景的结果而获得的。鉴于此，请考虑以下垃圾回收规则。

**规则**

重写 `Finalize()` 的唯一令人信服的理由是，如果你的 C# 类通过 `PInvoke` 或复杂的 COM 互操作任务（通常通过 `System.Runtime.InteropServices.Marshal` 类型定义的各种成员）使用非托管资源。原因在于，在这些场景下，你操作的是 CLR 无法管理的内存。

#### 重写 `System.Object.Finalize()`

在极少数情况下，如果你构建了一个使用非托管资源的 C# 类，你显然希望确保底层内存能够以可预测的方式释放。假设你创建了一个名为 `SimpleFinalize` 的新 C# 控制台应用程序项目，并插入了一个名为 `MyResourceWrapper` 的类，该类使用了非托管资源（无论是什么），并且你想要重写 `Finalize()` 方法。在 C# 中这样做的一个奇怪之处在于，你不能使用预期的 `override` 关键字来实现。

```
class MyResourceWrapper
{
// 编译时错误！
protected override void Finalize(){ }
}
```

相反，当你想要配置自定义的 C# 类类型以重写 `Finalize()` 方法时，你需要使用一种（类似 C++ 的）析构函数语法来达到同样的效果。这种替代形式的虚方法重写的原因是，当 C# 编译器处理终结器语法时，它会自动在隐式重写的 `Finalize()` 方法中添加大量必要的基础结构（稍后会展示）。

C# 终结器看起来类似于构造函数，因为它们与其所属的类同名。此外，终结器以波浪号（`∼`）为前缀。然而，与构造函数不同，终结器从不使用访问修饰符（它们是隐式 `protected` 的），从不接受参数，并且不能被重载（每个类只能有一个终结器）。

以下是为 `MyResourceWrapper` 自定义的终结器，它在被调用时会发出系统蜂鸣声。显然，这个例子仅用于教学目的。一个真实的终结器除了释放任何非托管资源外，不应做其他任何事情，并且不应与其他托管对象交互，即使是当前对象引用的对象也不行，因为你无法假设在垃圾回收器调用你的 `Finalize()` 方法时它们仍然存活。

# 详细说明终结过程

不要老调重弹，但请始终记住，`Finalize()` 方法的作用是确保 .NET 对象在被垃圾回收时能够清理非托管资源。因此，如果你正在构建一个不使用非托管内存的类（这是迄今为止最常见的情况），终结化几乎没什么用。事实上，如果可能的话，你应该设计你的类型以避免支持 `Finalize()` 方法，原因很简单：终结化需要时间。

当你将一个对象分配到托管堆上时，运行时自动确定你的对象是否支持自定义的 `Finalize()` 方法。如果是，该对象被标记为可终结，并且指向该对象的指针被存储在一个名为终结队列的内部队列中。终结队列是垃圾回收器维护的一个表，它指向每个在从堆中移除之前必须被终结的对象。

当垃圾回收器确定是时候从内存中释放一个对象时，它会检查终结队列中的每个条目，并将该对象从堆中复制到另一个托管结构，称为可到达终结表（通常缩写为 `freachable`，发音为“eff-reachable”）。此时，会生成一个单独的线程，用于在下次垃圾回收时调用 `freachable` 表上每个对象的 `Finalize()` 方法。鉴于此，真正终结一个对象至少需要两次垃圾回收。

归根结底，虽然对象的终结化确实能确保对象清理非托管资源，但它在本质上仍然是不确定的，并且由于额外的幕后处理，速度会慢得多。

## 构建可释放对象

如你所见，终结器可用于在垃圾回收器启动时释放非托管资源。然而，鉴于许多非托管对象是“宝贵资源”（例如原始数据库或文件句柄），尽快释放它们可能比依赖垃圾回收更有价值。作为重写 `Finalize()` 的替代方案，你的类可以实现 `IDisposable` 接口，该接口定义了一个名为 `Dispose()` 的单一方法，如下所示：

```csharp
public interface IDisposable
{
    void Dispose();
}
```

当你实现 `IDisposable` 接口时，假设对象使用者在使用完对象后，会在允许对象引用超出作用域之前手动调用 `Dispose()`。通过这种方式，对象可以执行任何必要的非托管资源清理，而无需承受被放入终结队列的开销，也无需等待垃圾回收器触发类的终结逻辑。

**注意：** 结构体和类类型都可以实现 `IDisposable`（这与重写 `Finalize()` 不同，后者仅适用于类类型），因为调用 `Dispose()` 方法的是对象使用者（而非垃圾回收器）。

为了说明此接口的用法，创建一个名为 `SimpleDispose` 的新 C# 控制台应用程序项目。以下是更新后的 `MyResourceWrapper` 类，它现在实现了 `IDisposable`，而不是重写 `System.Object.Finalize()`：

```csharp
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

当然，在尝试对对象调用 `Dispose()` 之前，你需要确保该类型支持 `IDisposable` 接口。虽然你通常可以通过查阅 .NET Framework 4.7 SDK 文档来了解哪些基类库类型实现了 `IDisposable`，但也可以使用第 6 章讨论的 `is` 或 `as` 关键字进行编程检查。

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 使用 Dispose 的乐趣 *****\n");
        MyResourceWrapper rw = new MyResourceWrapper();
        if (rw is IDisposable)
            rw.Dispose();
        Console.ReadLine();
    }
}
```

这个示例揭示了关于内存管理的另一条规则。

**规则：** 对于你直接创建的任何对象，如果该对象支持 `IDisposable`，最好调用其 `Dispose()` 方法。你应该假设，如果类设计者选择支持 `Dispose()` 方法，那么该类型需要执行一些清理工作。如果你忘记了，内存最终仍会被清理（所以不必惊慌），但所需时间可能会比必要的时间更长。

上述规则有一个注意事项。基类库中有许多实现了 `IDisposable` 接口的类型，它们为 `Dispose()` 方法提供了一个（有些令人困惑的）别名，试图让这个以释放为中心的方法听起来对定义类型更自然。例如，虽然 `System.IO.FileStream` 类实现了 `IDisposable`（因此支持 `Dispose()` 方法），但它也定义了以下用于相同目的的 `Close()` 方法：

```
// 通过终结器语法重写 System.Object.Finalize()。
class MyResourceWrapper
{
    // 在此处清理非托管资源。
    // 销毁时发出蜂鸣声（仅用于测试目的！）
    ~MyResourceWrapper() => Console.Beep();
}
```

如果你使用 `ildasm.exe` 检查这个 C# 析构函数，你会看到编译器插入了一些必要的错误检查代码。首先，你的 `Finalize()` 方法范围内的代码语句被放置在一个 `try` 块中（参见第 7 章）。相关的 `finally` 块确保无论 `try` 范围内遇到任何异常，你的基类的 `Finalize()` 方法都将始终执行。

```
.method family hidebysig virtual instance void
    Finalize() cil managed
{
    // 代码大小       13 (0xd)
    .maxstack  1
    .try
    {
        IL_0000:  ldc.i4     0x4e20
        IL_0005:  ldc.i4     0x3e8
        IL_000a:  call       void [mscorlib]System.Console::Beep(int32, int32)
        IL_000f:  nop
        IL_0010:  nop
        IL_0011:  leave.s    IL_001b
    }  // end .try
    finally
    {
        IL_0013:  ldarg.0
        IL_0014:  call       instance void [mscorlib]System.Object::Finalize()
        IL_0019:  nop
        IL_001a:  endfinally
    } // end handler
    IL_001b:  nop
    IL_001c:  ret
} // end of method MyResourceWrapper::Finalize
```

如果你随后测试 `MyResourceWrapper` 类型，你会发现当应用程序终止时会发出系统蜂鸣声，因为 CLR 会在 `AppDomain` 关闭时自动调用终结器。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 终结器趣谈 *****\n");
    Console.WriteLine("按回车键关闭此应用程序");
    Console.WriteLine("并强制 GC 调用 Finalize()");
    Console.WriteLine("为此 AppDomain 中创建的可终结对象。");
    Console.ReadLine();
    MyResourceWrapper rw = new MyResourceWrapper();
}
```

**源代码**

你可以在第 `13` 章的子目录中找到 `SimpleFinalize` 项目。

```
// 假设你已导入
// System.IO 命名空间...
static void DisposeFileStream()
{
FileStream fs = new FileStream("myFile.txt", FileMode.OpenOrCreate);
// 至少可以说，这很令人困惑！
// 这些方法调用做的是同一件事！
fs.Close();
fs.Dispose();
}
```

虽然“关闭”文件比“释放”文件感觉更自然，但这种清理方法的重复可能会令人困惑。对于少数提供别名的类型，只需记住：如果一个类型实现了 `IDisposable`，调用 `Dispose()` 始终是安全的做法。

## 重用 C# using 关键字

当处理实现了 `IDisposable` 的托管对象时，通常使用结构化异常处理来确保在发生运行时异常时调用该类型的 `Dispose()` 方法，如下所示：

```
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

虽然这是一个防御性编程的好例子，但事实上，很少有开发者会热衷于将每个可释放类型都包装在 `try`/`finally` 块中，仅仅为了确保调用 `Dispose()` 方法。为了以更不显眼的方式达到相同效果，C# 支持一种特殊的语法，如下所示：

```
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

```
.method private hidebysig static void Main(string[] args) cil managed
{
...
.try
{
...
} // end .try
finally
{
...
IL_0012: callvirt instance void
SimpleFinalize.MyResourceWrapper::Dispose()
} // end handler
...
} // end of method Program::Main
```

**注意：** 如果你尝试“使用”一个未实现 `IDisposable` 的对象，将会收到编译器错误。

虽然这种语法消除了手动将可释放对象包装在 `try`/`finally` 逻辑中的需要，但不幸的是，C# 的 `using` 关键字现在有了双重含义（导入命名空间和调用 `Dispose()` 方法）。尽管如此，当你使用支持 `IDisposable` 接口的 .NET 类型时，这种语法结构将确保一旦 `using` 块退出，“正在使用”的对象会自动调用其 `Dispose()` 方法。

另外，请注意，可以在一个 `using` 作用域内声明同一类型的多个对象。正如你所料，编译器会注入代码来对每个声明的对象调用 `Dispose()`。

```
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

**源代码：** 你可以在第 13 章的子目录中找到 `SimpleDispose` 项目。

### 构建可终结与可释放类型

至此，你已经了解了两种构建类以清理内部非托管资源的方法。一方面，可以使用终结器。采用这种技术，你可以高枕无忧，因为对象会在垃圾回收时（无论何时发生）自行清理，无需用户干预。另一方面，可以实现 `IDisposable` 接口，为对象使用者提供一种在对象使用完毕后立即清理的方式。然而，如果调用者忘记调用 `Dispose()`，非托管资源可能会无限期地驻留在内存中。

正如你可能猜到的，可以将这两种技术融合到单个类定义中。这样做，你将兼得两种模式的优势。如果对象使用者确实记得调用 `Dispose()`，你可以通过调用 `GC.SuppressFinalize()` 通知垃圾回收器跳过终结过程。如果对象使用者忘记调用 `Dispose()`，对象最终仍会被终结，并有机会释放内部资源。好消息是，对象的内部非托管资源无论如何都会被释放。

以下是 `MyResourceWrapper` 的下一个迭代版本，它现在既可终结又可释放，定义在名为 `FinalizableDisposableClass` 的 C# 控制台应用程序项目中：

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
        // 如果用户已调用 Dispose()，则无需终结，因此抑制终结。
        GC.SuppressFinalize(this);
    }
}
```

请注意，此 `Dispose()` 方法已更新为调用 `GC.SuppressFinalize()`，这会通知 CLR 当此对象被垃圾回收时不再需要调用析构函数，因为非托管资源已通过 `Dispose()` 逻辑释放。

#### 规范化的释放模式

当前 `MyResourceWrapper` 的实现运行得相当不错；然而，仍存在一些小的缺陷。首先，`Finalize()` 和 `Dispose()` 方法各自需要清理相同的非托管资源。这可能导致重复代码，从而很容易成为维护的噩梦。理想情况下，你应该定义一个由这两种方法调用的私有辅助函数。

其次，你需要确保 `Finalize()` 方法不会尝试释放任何托管对象，而 `Dispose()` 方法则应该这样做。最后，你还需要确保对象使用者可以安全地多次调用 `Dispose()` 而不会出错。目前，`Dispose()` 方法没有此类安全措施。

为了解决这些设计问题，微软定义了一种正式且严谨的释放模式，在健壮性、可维护性和性能之间取得了平衡。以下是 `MyResourceWrapper` 的最终（带注释的）版本，它采用了这种官方模式：

# 资源管理与延迟实例化

## 实现 `IDisposable` 模式

```csharp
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

请注意，`MyResourceWrapper` 现在定义了一个名为 `CleanUp()` 的私有辅助方法。通过指定 `true` 作为参数，表示对象使用者发起了清理，因此你应该清理所有托管和非托管资源。然而，当垃圾回收器发起清理时，你在调用 `CleanUp()` 时指定 `false`，以确保内部的 disposable 对象不会被释放（因为你不能假设它们仍在内存中！）。最后但同样重要的是，在退出 `CleanUp()` 之前，布尔成员变量（`disposed`）被设置为 `true`，以确保 `Dispose()` 可以被多次调用而不会出错。

**注意**

在对象被“释放”后，客户端仍然可以调用其成员，因为它仍在内存中。因此，一个健壮的资源包装器类还需要为每个成员添加额外的编码逻辑，其效果是：“如果我已经被释放，则不执行任何操作并从成员返回。”

## 测试最终版本

为了测试 `MyResourceWrapper` 的最终迭代版本，在终结器的作用域内添加对 `Console.Beep()` 的调用，如下所示：

```csharp
~MyResourceWrapper()
{
    Console.Beep();
    // 调用我们的辅助方法。
    // 指定 "false" 表示 GC 触发了清理。
    CleanUp(false);
}
```

接下来，按如下方式更新 `Main()`：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Dispose() / 析构函数组合套餐 *****");
    // 手动调用 Dispose()。这不会调用终结器。
    MyResourceWrapper rw = new MyResourceWrapper();
    rw.Dispose();
    // 不调用 Dispose()。这将触发终结器并发出哔声。
    MyResourceWrapper rw2 = new MyResourceWrapper();
}
```

请注意，你显式调用了 `rw` 对象的 `Dispose()`，因此析构函数调用被抑制了。然而，你“忘记”调用 `rw2` 对象的 `Dispose()`；因此，当应用程序终止时，你会听到一声哔声。如果你注释掉对 `rw` 对象的 `Dispose()` 调用，则会听到两声哔声。

**源代码**

你可以在第 `13` 章的 `FinalizableDisposableClass` 子目录中找到该项目。

至此，我们结束了关于 CLR 如何通过垃圾回收管理对象的探讨。虽然关于回收过程还有一些（较为深奥的）细节我未在此处涉及（例如弱引用和对象复活），但你现在已经具备了进一步自行探索的绝佳基础。为了结束本章，你将学习一种称为对象延迟实例化的编程特性。

## 理解延迟对象实例化

在创建类时，你可能偶尔需要在代码中考虑某个特定的成员变量，而这个变量可能实际上永远不会被用到，因为对象使用者可能不会调用使用它的方法（或属性）。这倒没什么问题。然而，如果这个成员变量需要占用大量内存才能实例化，那就会带来麻烦。

例如，假设你正在编写一个封装数字音乐播放器操作的类。除了预期的方法，如 `Play()`、`Pause()` 和 `Stop()`，你还希望提供返回 `Song` 对象集合（通过名为 `AllTracks` 的类）的功能，该集合代表设备上的每一个数字音乐文件。

如果你想跟着做，请创建一个名为 `LazyObjectInstantiation` 的新控制台应用程序项目，并定义以下类类型：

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
    private Song[] allSongs = new Song[10000];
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
    // 假设这些方法做了一些有用的事情。
    public void Play() { /* 播放一首歌 */ }
    public void Pause() { /* 暂停歌曲 */ }
    public void Stop() { /* 停止播放 */ }
    private AllTracks allSongs = new AllTracks();
    public AllTracks GetAllTracks()
    {
        // 返回所有歌曲。
        return allSongs;
    }
}
```

`MediaPlayer` 的当前实现假设对象使用者会希望通过 `GetAllTracks()` 方法获取歌曲列表。那么，如果对象使用者不需要获取这个列表呢？在当前实现中，`AllTracks` 成员变量仍然会被分配，从而在内存中创建 10,000 个 `Song` 对象，如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 延迟实例化的乐趣 *****\n");
    // 这个调用者不关心获取所有歌曲，
    // 但却间接创建了 10,000 个对象！
    MediaPlayer myPlayer = new MediaPlayer();
    myPlayer.Play();
    Console.ReadLine();
}
```

显然，你宁愿不创建 10,000 个没人会用的对象，因为这会大大增加 .NET 垃圾回收器的压力。虽然你可以手动添加一些代码来确保 `allSongs` 对象仅在需要时才被创建（也许使用工厂方法设计模式），但有一种更简单的方法。

基类库提供了一个有用的泛型类，名为 `Lazy<>`，定义在 `mscorlib.dll` 的 `System` 命名空间中。这个类允许你定义那些只有在代码库实际使用时才会被创建的数据。由于这是一个泛型类，你必须指定首次使用时创建的项目类型，它可以是 .NET 基类库中的任何类型，也可以是你自己编写的自定义类型。要启用 `AllTracks` 成员变量的延迟实例化，你可以简单地将这段代码：

```csharp
// MediaPlayer 拥有一个 AllTracks 对象。
class MediaPlayer
{
    ...
    private AllTracks allSongs = new AllTracks();
    public AllTracks GetAllTracks()
    {
        // 返回所有歌曲。
        return allSongs;
    }
}
```

替换为这段代码：

```csharp
// MediaPlayer 拥有一个 Lazy 对象。
class MediaPlayer
{
    ...
    private Lazy<AllTracks> allSongs = new Lazy<AllTracks>();
    public AllTracks GetAllTracks()
    {
        // 返回所有歌曲。
        return allSongs.Value;
    }
}
```

除了现在将 `AllTracks` 成员变量表示为 `Lazy<>` 类型之外，请注意之前的 `GetAllTracks()` 方法的实现也已更新。具体来说，你必须使用 `Lazy<>` 类的只读 `Value` 属性来获取实际存储的数据（在本例中，是维护 10,000 个 `Song` 对象的 `AllTracks` 对象）。

通过这个简单的更新，请注意下面更新后的 `Main()` 方法将如何仅在确实调用了 `GetAllTracks()` 时才间接分配 `Song` 对象：

```
static void Main(string[] args)
{
Console.WriteLine("***** 延迟实例化的乐趣 *****\n");
// 这里不会分配 AllTracks 对象！
MediaPlayer myPlayer = new MediaPlayer();
myPlayer.Play();
// 当你调用 GetAllTracks() 时才会分配 AllTracks 对象。
MediaPlayer yourPlayer = new MediaPlayer();
AllTracks yourMusic = yourPlayer.GetAllTracks();
Console.ReadLine();
}
```

**注意**

延迟对象实例化不仅有助于减少不必要对象的分配。如果某个成员具有昂贵的创建代码，例如调用远程方法、与关系数据库通信等，你也可以使用此技术。

## 自定义延迟数据的创建

当你声明一个 `Lazy<>` 变量时，实际的内部数据类型是使用默认构造函数创建的，如下所示：

```
// 当使用 Lazy 变量时，会调用 AllTracks 的默认构造函数。
private Lazy<AllTracks> allSongs = new Lazy<AllTracks>();
```

虽然这在某些情况下可能没问题，但如果 `AllTracks` 类有一些额外的构造函数，并且你想确保调用正确的构造函数呢？此外，如果在创建 `Lazy<>` 变量时你还有一些额外的工作要做（不仅仅是创建 `AllTracks` 对象）呢？幸运的是，`Lazy<>` 类允许你指定一个泛型委托作为可选参数，该委托将指定在创建包装类型时要调用的方法。

这个泛型委托的类型是 `System.Func<>`，它可以指向一个方法，该方法返回由相关 `Lazy<>` 变量创建的相同数据类型，并且最多可以接受 16 个参数（这些参数使用泛型类型参数进行类型化）。在大多数情况下，你不需要指定任何参数传递给 `Func<>` 指向的方法。此外，为了大大简化所需 `Func<>` 的使用，我建议使用 lambda 表达式（请参阅第 10 章以了解委托/lambda 关系）。

考虑到这一点，以下是 `MediaPlayer` 的最终版本，它在创建包装的 `AllTracks` 对象时添加了一些自定义代码。请记住，此方法在退出前必须返回由 `Lazy<>` 包装的类型的新实例，并且你可以使用你选择的任何构造函数（这里，你仍然在调用 `AllTracks` 的默认构造函数）。

```
class MediaPlayer
{
...
// 使用 lambda 表达式在创建 AllTracks 对象时添加额外代码。
private Lazy<AllTracks> allSongs = new Lazy<AllTracks>( () =>
{
Console.WriteLine("正在创建 AllTracks 对象！");
return new AllTracks();
}
);
public AllTracks GetAllTracks()
{
// 返回所有歌曲。
return allSongs.Value;
}
}
```

太棒了！我希望你能看到 `Lazy<>` 类的用处。本质上，这个泛型类允许你确保昂贵的对象仅在对象使用者需要时才被分配。如果你觉得这个主题对你的项目有用，你可能还想在 .NET Framework 4.5 SDK 文档中查找 `System.Lazy<>` 类，以获取更多关于如何为延迟实例化编程的示例。

**源代码**

你可以在第 `13` 章的子目录中找到 `LazyObjectInstantiation` 项目。

## 总结

本章旨在揭开垃圾回收过程的神秘面纱。如你所见，垃圾回收器仅在无法从托管堆获取所需内存时（或当给定的 `AppDomain` 从内存中卸载时）才会运行。当确实发生回收时，你可以放心，微软的回收算法已通过以下方式进行了优化：使用对象代、用于对象终结的辅助线程，以及专门用于托管大对象的托管堆。

本章还演示了如何使用 `System.GC` 类以编程方式与垃圾回收器交互。如前所述，你真正需要这样做的唯一时机是构建操作非托管资源的、可终结或可释放的类类型时。

回顾一下，可终结类型是那些提供了析构函数（实际上就是重写 `Finalize()` 方法）以在垃圾回收时清理非托管资源的类。另一方面，可释放对象是实现了 `IDisposable` 接口的类（或结构），对象使用者应在使用完这些对象后调用该接口。最后，你学习了一种结合了这两种方法的官方“释放”模式。

本章最后介绍了一个名为 `Lazy<>` 的泛型类。如你所见，你可以使用这个类来延迟创建（在内存消耗方面）昂贵的对象，直到调用者实际需要它时才创建。通过这样做，你可以帮助减少存储在托管堆上的对象数量，并确保仅在调用者实际需要时才创建昂贵的对象。