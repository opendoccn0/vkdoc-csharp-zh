# 工作站 GC 与服务器 GC

工作站 GC 发生在触发垃圾回收的同一线程上，并保持与触发时相同的优先级。这可能会与应用程序中的其他线程产生竞争。

服务器 GC 发生在多个专用线程上，这些线程被设置为 `THREAD_PRIORITY_HIGHEST` 优先级级别（线程相关内容在[第 15 章](https://doi.org/10.1007/978-1-4842-7869-7_15)中介绍）。每个 CPU 都有一个专用的堆和专用线程来执行垃圾回收。这可能导致服务器垃圾回收变得非常消耗资源。

## 后台垃圾回收

从 .NET 4.0 开始（并延续到 .NET Core），垃圾回收器能够通过*后台垃圾回收*来处理清理托管堆上的对象时的线程挂起问题。尽管名称如此，但这并不意味着所有垃圾回收现在都在额外的后台执行线程上进行。相反，如果后台垃圾回收正在针对非短期代中的对象进行，.NET Core 运行时现在能够使用专用后台线程收集短期代中的对象。

与此相关的是，.NET 4.0 及更高版本的垃圾回收已得到改进，以进一步减少参与垃圾回收细节的给定线程必须挂起的时间。这些更改的最终结果是，清理第 0 代或第 1 代中未使用对象的过程已得到优化，并可以带来更好的程序运行时性能（这对于需要较小且可预测的 GC 停止时间的实时系统来说非常重要）。

但请理解，这种新垃圾回收模型的引入不会影响你构建 .NET Core 应用程序的方式。出于所有实际目的，你可以简单地让垃圾回收器执行其工作，而无需直接干预（并且很高兴微软的人员正在以透明的方式改进回收过程）。

## System.GC 类型

`mscorlib.dll` 程序集提供了一个名为 `System.GC` 的类类型，允许你使用一组静态成员以编程方式与垃圾回收器交互。现在请注意，你很少（如果有的话）需要在代码中直接使用此类。通常，你使用 `System.GC` 成员的唯一时机是创建内部使用*非托管资源*的类时。如果你正在构建一个使用 .NET Core 平台调用协议调用基于 Windows 的 C 语言 API 的类，或者由于某些非常底层且复杂的 COM 互操作逻辑，就可能出现这种情况。表 9-2 提供了一些更有趣的成员的概要（有关完整详细信息，请查阅 .NET Framework SDK 文档）。

**表 9-2.** `System.GC` 类型的选定成员

| `System.GC` 成员 | 描述 |
|---|---|
| `AddMemoryPressure()` / `RemoveMemoryPressure()` | 允许你指定一个数值，该数值表示调用对象关于垃圾回收过程的“紧急程度”。请注意，这些方法应*同步*更改压力，因此，切勿移除超过你已添加总量的压力。 |
| `Collect()` | 强制 GC 执行垃圾回收。此方法已被重载，以指定要回收的代以及回收模式（通过 `GCCollectionMode` 枚举）。 |
| `CollectionCount()` | 返回一个数值，表示给定代已被清理的次数。 |
| `GetGeneration()` | 返回对象当前所属的代。 |
| `GetTotalMemory()` | 返回当前托管堆上已分配内存的估计量（以字节为单位）。一个布尔参数指定调用在返回之前是否应等待垃圾回收发生。 |
| `MaxGeneration` | 返回目标系统支持的最大代数。 |



`System` 在微软的 .NET 4.0 下，存在三个可能的代：0、1 和 2。

`SuppressFinalize()` 设置一个标志，指示不应调用指定对象的 `Finalize()` 方法。

`WaitForPendingFinalizers()` 挂起当前线程，直到所有可终结的对象都已完成终结。此方法通常在调用 `GC.Collect()` 之后直接调用。

为了说明如何使用 `System.GC` 类型来获取各种与垃圾回收相关的详细信息，请将 `SimpleGC` 项目的顶级语句更新为以下内容，其中使用了 `GC` 的几个成员：

```csharp
Console.WriteLine("***** Fun with System.GC *****");

// 打印堆上估计的字节数。
Console.WriteLine("Estimated bytes on heap: {0}",
    GC.GetTotalMemory(false));

// MaxGeneration 是从零开始的，因此为显示目的加 1。
Console.WriteLine("This OS has {0} object generations.\n",
    (GC.MaxGeneration + 1));

Car refToMyCar = new Car("Zippy", 100);
Console.WriteLine(refToMyCar.ToString());

// 打印 refToMyCar 对象的代。
Console.WriteLine("Generation of refToMyCar is: {0}",
    GC.GetGeneration(refToMyCar));

Console.ReadLine();
```

运行后，您应该会看到类似以下的输出：

```
***** Fun with System.GC *****
Estimated bytes on heap: 75760
This OS has 3 object generations.
Zippy is going 100 MPH
Generation of refToMyCar is: 0
```

您将在下一节中探索表 9-2 中的更多方法。

## 强制垃圾回收

再次强调，垃圾回收器的全部目的是为您管理内存。然而，在少数罕见的情况下，使用 `GC.Collect()` 以编程方式强制进行垃圾回收可能是有益的。以下是您可能考虑与回收过程交互的两种常见情况：

- 您的应用程序即将进入一个您不希望被可能的垃圾回收中断的代码块。
- 您的应用程序刚刚完成了大量对象的分配，并且您希望尽快移除尽可能多的已获取内存。

如果您确定让垃圾回收器检查不可达对象可能是有益的，您可以显式触发垃圾回收，如下所示：

```csharp
// 强制进行垃圾回收并等待每个对象被终结。
GC.Collect();
GC.WaitForPendingFinalizers();
```

当您手动强制进行垃圾回收时，您应该始终调用 `GC.WaitForPendingFinalizers()`。通过这种方法，您可以确信所有*可终结对象*（在下一节中描述）在程序继续之前都有机会执行任何必要的清理。在底层，`GC.WaitForPendingFinalizers()` 会在回收过程中挂起调用线程。这是一件好事，因为它确保您的代码不会在当前正在被销毁的对象上调用方法！

`GC.Collect()` 方法也可以提供一个数值，该数值标识将执行垃圾回收的最老代。例如，要指示运行时仅调查第 0 代对象，您可以编写以下代码：

```csharp
// 仅调查第 0 代对象。
GC.Collect(0);
GC.WaitForPendingFinalizers();
```

此外，`Collect()` 方法可以传入一个 `GCCollectionMode` 枚举值作为第二个参数，以微调运行时应如何强制进行垃圾回收。此枚举定义了以下值：

```csharp
public enum GCCollectionMode
{
    Default,   // Forced 是当前的默认值。
    Forced,    // 告诉运行时立即回收！
    Optimized  // 允许运行时确定当前时间是否适合回收对象。
}
```

与任何垃圾回收一样，调用 `GC.Collect()` 会提升存活的代。为了说明这一点，假设您的顶级语句已更新如下：

```csharp
Console.WriteLine("***** Fun with System.GC *****");

// 打印堆上估计的字节数。
Console.WriteLine("Estimated bytes on heap: {0}",
    GC.GetTotalMemory(false));

// MaxGeneration 是从零开始的。
Console.WriteLine("This OS has {0} object generations.\n",
    (GC.MaxGeneration + 1));

Car refToMyCar = new Car("Zippy", 100);
Console.WriteLine(refToMyCar.ToString());

// 打印 refToMyCar 的代。
Console.WriteLine("\nGeneration of refToMyCar is: {0}",
    GC.GetGeneration(refToMyCar));

// 为测试目的创建大量对象。
object[] tonsOfObjects = new object[50000];
for (int i = 0; i < 50000; i++)
{
    tonsOfObjects[i] = new object();
}

// 仅回收第 0 代对象。
Console.WriteLine("Force Garbage Collection");
GC.Collect(0, GCCollectionMode.Forced);
GC.WaitForPendingFinalizers();

// 打印 refToMyCar 的代。
Console.WriteLine("Generation of refToMyCar is: {0}",
    GC.GetGeneration(refToMyCar));

// 检查 tonsOfObjects[9000] 是否仍然存活。
if (tonsOfObjects[9000] != null)
{
    Console.WriteLine("Generation of tonsOfObjects[9000] is: {0}", GC.GetGeneration(
        tonsOfObjects[9000]));
}
else
{
    Console.WriteLine("tonsOfObjects[9000] is no longer alive.");
}

// 打印每个代被清理的次数。
Console.WriteLine("\nGen 0 has been swept {0} times",
    GC.CollectionCount(0));
Console.WriteLine("Gen 1 has been swept {0} times",
    GC.CollectionCount(1));
Console.WriteLine("Gen 2 has been swept {0} times",
    GC.CollectionCount(2));

Console.ReadLine();
```

在这里，我特意创建了一个大型的 `object` 类型数组（确切地说是 50,000 个）用于测试目的。以下是程序的输出：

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

至此，我希望您对对象生命周期的细节感到更加熟悉。在下一节中，您将通过探讨如何构建*可终结对象*以及*可释放对象*来进一步研究垃圾回收过程。请注意，以下技术通常仅在您构建维护内部非托管资源的 C# 类时才需要。

## 构建可终结对象

在[第 6 章](https://doi.org/10.1007/978-1-4842-7869-7_6)中，您了解到 .NET Core 的最高基类 `System.Object` 定义了一个名为 `Finalize()` 的虚方法。此方法的默认实现什么也不做。

```csharp
// System.Object
public class Object
{
    ...
    protected virtual void Finalize() {}
}
```

当您为自定义类重写 `Finalize()` 时，您就为您的类型建立了一个执行任何必要清理逻辑的特定位置。鉴于此成员被定义为 `protected`，无法通过点运算符从类实例直接调用对象的 `Finalize()` 方法。相反，*垃圾回收器*会在从内存中移除对象之前调用对象的 `Finalize()` 方法（如果支持的话）。

> **注意**：在结构类型上重写 `Finalize()` 是非法的。这完全合理，因为结构是值类型，它们一开始就不会在堆上分配，因此不会被垃圾回收！但是，如果您创建了一个包含需要清理的非托管资源的结构，您可以实现 `IDisposable` 接口（稍后描述）。请记住，从[第 4 章](https://doi.org/10.1007/978-1-4842-7869-7_4)可知，`ref struct` 和只读 `ref struct` 不能实现接口，但可以实现 `Dispose()` 方法。



当然，请参考以下排版后的 Markdown 文档：

当然，对 `Finalize()` 的调用会（最终）在“自然”的垃圾回收过程中发生，或者在你通过 `GC.Collect()` 以编程方式强制回收时发生。在 .NET 的早期版本（非 .NET Core）中，每个对象的终结器会在应用程序关闭时被调用。而在 .NET Core 中，即使应用程序关闭，也无法强制终结器执行。

现在，尽管你的开发者直觉可能告诉你相反的情况，但绝大多数 C# 类并不需要任何显式的清理逻辑或自定义终结器。原因很简单：如果你的类仅仅使用其他托管对象，那么一切最终都会被垃圾回收。唯一需要设计一个能够自我清理的类的情况是当你使用*非托管*资源时（例如原始操作系统文件句柄、原始非托管数据库连接、非托管内存块或其他非托管资源）。在 .NET Core 平台下，非托管资源是通过使用平台调用服务（PInvoke）直接调用操作系统 API，或作为某些复杂的 COM 互操作场景的结果而获得的。鉴于此，请考虑下一条垃圾回收规则。

**规则** 重写 `Finalize()` 的唯一令人信服的理由是你的 C# 类通过 PInvoke 或复杂的 COM 互操作任务（通常通过 `System.Runtime.InteropServices.Marshal` 类型定义的各种成员）使用了非托管资源。原因在于，在这些场景下，你操作的是运行时无法管理的内存。

## 重写 `System.Object.Finalize()`

在极少数情况下，如果你确实构建了一个使用非托管资源的 C# 类，你显然希望确保底层内存能够以可预测的方式释放。假设你创建了一个名为 `SimpleFinalize` 的新 C# 控制台应用程序项目，并插入了一个名为 `MyResourceWrapper` 的类，该类使用了一个非托管资源（无论它是什么），并且你想要重写 `Finalize()`。在 C# 中这样做的一个奇怪之处在于，你不能使用预期的 `override` 关键字来实现。

```csharp
namespace SimpleFinalize;

class MyResourceWrapper
{
    // 编译时错误！
    protected override void Finalize(){ }
}
```

相反，当你想要配置自定义的 C# 类类型以重写 `Finalize()` 方法时，你可以使用（类似 C++ 的）析构函数语法来达到同样的效果。这种重写虚方法的替代形式的原因是，当 C# 编译器处理终结器语法时，它会自动在隐式重写的 `Finalize()` 方法中添加大量必要的基础结构（稍后会展示）。

C# 终结器看起来类似于构造函数，因为它们与其所属的类同名。此外，终结器以波浪号（`~`）为前缀。然而，与构造函数不同，终结器从不使用访问修饰符（它们是隐式 `protected` 的），从不接受参数，并且不能被重载（每个类只能有一个终结器）。

以下是为 `MyResourceWrapper` 自定义的终结器，它在被调用时会发出系统蜂鸣声。显然，此示例仅用于教学目的。一个真实的终结器除了释放任何非托管资源外，不会做其他任何事情，并且*不会*与其他托管对象交互，即使是当前对象引用的对象也不行，因为你不能假设在垃圾回收器调用你的 `Finalize()` 方法时它们仍然存活。

```csharp
// 通过终结器语法重写 System.Object.Finalize()。
class MyResourceWrapper
{
    // 在此处清理非托管资源。
    // 销毁时发出蜂鸣声（仅用于测试目的！）
    ~MyResourceWrapper() => Console.Beep();
}
```

如果你使用 `ildasm.exe` 检查这个 C# 析构函数，你会看到编译器插入了一些必要的错误检查代码。首先，`Finalize()` 方法作用域内的代码语句被放置在一个 `try` 块中（参见第 [7](https://doi.org/10.1007/978-1-4842-7869-7_7) 章）。相关的 `finally` 块确保无论 `try` 作用域内遇到任何异常，基类的 `Finalize()` 方法都将始终执行。

```cil
.method family hidebysig virtual instance void
    Finalize() cil managed
{
    .override [System.Runtime]System.Object::Finalize
    // 代码大小 17 (0x11)
    .maxstack 1
    .try
    {
        IL_0000: call void [System.Console]System.Console::Beep()
        IL_0005: nop
        IL_0006: leave.s IL_0010
    }  // 结束 .try
    finally
    {
        IL_0008: ldarg.0
        IL_0009: call instance void [System.Runtime]System.Object::Finalize()
        IL_000e: nop
        IL_000f: endfinally
    }  // 结束处理程序
    IL_0010: ret
} // 结束方法 MyResourceWrapper::Finalize
```

如果你随后测试 `MyResourceWrapper` 类型，你会发现当终结器执行时会发出系统蜂鸣声。

```csharp
using SimpleFinalize;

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

static void CreateObjects(int count)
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

**注意** 确保这个小型控制台应用程序在 .NET Core 中强制进行垃圾回收的唯一方法是在内存中创建大量对象，然后将它们设置为 `null`。如果你运行此示例应用程序，请确保按下 `Ctrl+C` 组合键来停止程序执行和所有蜂鸣声！

## 详细说明终结过程

始终要记住，`Finalize()` 方法的作用是确保 .NET Core 对象在被垃圾回收时能够清理非托管资源。因此，如果你正在构建一个不使用非托管内存的类（这是迄今为止最常见的情况），终结化几乎没什么用。事实上，如果可能的话，你应该设计你的类型以避免支持 `Finalize()` 方法，原因很简单：终结化需要时间。

当你将对象分配到托管堆上时，运行时会自动确定你的对象是否支持自定义的 `Finalize()` 方法。如果是，该对象会被标记为*可终结*，并且指向该对象的指针会存储在一个名为*终结队列*的内部队列中。终结队列是垃圾回收器维护的一个表，它指向每个在从堆中移除之前必须被终结的对象。

当垃圾回收器确定是时候从内存中释放一个对象时，它会检查终结队列中的每个条目，并将该对象从堆中复制到另一个称为*终结可达表*（通常缩写为 *freachable*，发音为“eff-reachable”）的托管结构中。此时，会生成一个单独的线程，用于在*下一次垃圾回收*时为 freachable 表上的每个对象调用 `Finalize()` 方法。鉴于此，真正终结一个对象至少需要两次垃圾回收。

底线是，虽然对象的终结化确实能确保对象清理非托管资源，但它在本质上仍然是不确定的，并且由于额外的幕后处理，速度会慢得多。

## 构建可释放对象

正如你所见，终结器可用于在垃圾回收器



```csharp
kicks in. However, given that many unmanaged objects are “precious items” (such as raw database or file handles), it could be valuable to release them as soon as possible instead of relying on a garbage collection to occur. As an alternative to overriding `Finalize()`, your class could implement the `IDisposable` interface, which defines a single method named `Dispose()` as follows:

public interface IDisposable
{
    void Dispose();
}
```

当你实现 `IDisposable` 接口时，其假设是：当*对象使用者*用完该对象后，对象使用者会在允许对象引用超出作用域之前手动调用 `Dispose()`。通过这种方式，对象可以执行任何必要的非托管资源清理，而无需承受被放入终结队列的开销，也无需等待垃圾回收器触发类的终结逻辑。

> **注意：** 非只读结构类型和类类型都可以实现 `IDisposable`（这与重写 `Finalize()` 不同，后者仅保留给类类型），因为调用 `Dispose()` 方法的是对象使用者（而非垃圾回收器）。可释放的只读结构已在[第 4 章](https://doi.org/10.1007/978-1-4842-7869-7_4)中介绍过。

为了说明此接口的用法，创建一个名为 `SimpleDispose` 的新 C# 控制台应用程序项目。下面是一个更新后的 `MyResourceWrapper` 类，它现在实现了 `IDisposable`，而不是重写 `System.Object.Finalize()`：

```csharp
namespace SimpleDispose;

// 实现 IDisposable。
class MyResourceWrapper : IDisposable
{
    // 对象使用者应在用完对象后调用此方法。
    public void Dispose()
    {
        // 清理非托管资源...
        // 释放其他包含的可释放对象...
        // 仅用于测试。
        Console.WriteLine("***** In Dispose! *****");
    }
}
```

请注意，`Dispose()` 方法不仅负责释放类型的非托管资源，还可以对任何其他包含的可释放方法调用 `Dispose()`。与 `Finalize()` 不同，在 `Dispose()` 方法内与其他托管对象通信是完全安全的。原因很简单：垃圾回收器对 `IDisposable` 接口一无所知，也永远不会调用 `Dispose()`。因此，当对象使用者调用此方法时，该对象仍在托管堆上活跃地存在，并且可以访问所有其他堆分配的对象。如下所示的调用逻辑非常直接：

```csharp
using SimpleDispose;

Console.WriteLine("***** Fun with Dispose *****\n");

// 创建一个可释放对象并调用 Dispose()
// 以释放任何内部资源。
MyResourceWrapper rw = new MyResourceWrapper();
rw.Dispose();

Console.ReadLine();
```

当然，在尝试对对象调用 `Dispose()` 之前，你需要确保该类型支持 `IDisposable` 接口。虽然你通常可以通过查阅文档来了解哪些基类库类型实现了 `IDisposable`，但也可以使用[第 6 章](https://doi.org/10.1007/978-1-4842-7869-7_6)中讨论的 `is` 或 `as` 关键字进行编程检查。

```csharp
Console.WriteLine("***** Fun with Dispose *****\n");

MyResourceWrapper rw = new MyResourceWrapper();
if (rw is IDisposable)
{
    rw.Dispose();
}

Console.ReadLine();
```

这个例子揭示了关于内存管理的另一条规则。

> **规则：** 对于你直接创建的任何对象，如果该对象支持 `IDisposable`，那么调用其 `Dispose()` 方法是一个好习惯。你应该假设：如果类设计者选择支持 `Dispose()` 方法，那么该类型有一些清理工作要执行。如果你忘记了，内存最终会被清理（所以不必恐慌），但这可能会花费比必要更长的时间。

上述规则有一个注意事项。基类库中有许多实现了 `IDisposable` 接口的类型，为 `Dispose()` 方法提供了一个（有些令人困惑的）别名，试图让这个以释放为中心的方法对于定义它的类型听起来更自然。例如，虽然 `System.IO.FileStream` 类实现了 `IDisposable`（因此支持 `Dispose()` 方法），但它也定义了以下用于相同目的的 `Close()` 方法：

```csharp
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

## 重用 C# `using` 关键字

当处理一个实现了 `IDisposable` 的托管对象时，通常使用结构化异常处理来确保在发生运行时异常时调用该类型的 `Dispose()` 方法，如下所示：

```csharp
Console.WriteLine("***** Fun with Dispose *****\n");

MyResourceWrapper rw = new MyResourceWrapper();
try
{
    // 使用 rw 的成员。
}
finally
{
    // 始终调用 Dispose()，无论是否有错误。
    rw.Dispose();
}
```

虽然这是一个防御性编程的好例子，但事实是，很少有开发者会热衷于为了确保调用 `Dispose()` 方法而将每个可释放类型都包装在 `try/finally` 块中。为了以更不突兀的方式实现相同的结果，C# 支持一种特殊的语法，如下所示：

```csharp
Console.WriteLine("***** Fun with Dispose *****\n");

// 当 using 作用域退出时，Dispose() 会被自动调用。
using(MyResourceWrapper rw = new MyResourceWrapper())
{
    // 使用 rw 对象。
}
```

如果你使用 `ildasm.exe` 查看顶级语句的以下 CIL 代码，你会发现 `using` 语法确实扩展为 `try/finally` 逻辑，并包含对 `Dispose()` 的预期调用：

```cil
.method private hidebysig static void
    '<Main>$'(string[] args) cil managed
{
    ...
    .try
    {
    } // end .try
    finally
    {
        IL_0019: callvirt instance void [System.Runtime]System.IDisposable::Dispose()
    } // end handler
} // end of method '<Program>$'::'<Main>$'
```

> **注意：** 如果你尝试“使用”一个未实现 `IDisposable` 的对象，将会收到编译器错误。

虽然这种语法消除了手动将可释放对象包装在 `try/finally` 逻辑中的需要，但不幸的是，C# 的 `using` 关键字现在有了双重含义（导入命名空间和调用 `Dispose()` 方法）。尽管如此，当你处理支持 `IDisposable` 接口的类型时，这种语法结构将确保一旦 `using` 块退出，“正在使用”的对象会自动调用其 `Dispose()` 方法。

另外，请注意，可以在一个 `using` 作用域内声明多个*相同类型*的对象。正如你所料，编译器会注入代码来对每个声明的对象调用 `Dispose()`。

```csharp
// 使用逗号分隔的列表来声明多个要释放的对象。
using(MyResourceWrapper rw = new MyResourceWrapper(), rw2 = new MyResourceWrapper())
{
    // 使用 rw 和 rw2 对象。
}
```

## 使用声明（C# 8.0 新特性）

C# 8.0 的新增功能是引入了 *using 声明*。using 声明是一个前面带有 `using` 关键字的变量声明。这在功能上与上一节介绍的语法相同，只是没有用花括号（`{}`）标记的显式代码块。

将以下方法添加到你的类中：

```csharp
private static void UsingDeclaration()
{
    //此变量将在方法结束前保持作用域
    using var rw = new MyResourceWrapper();
    //在此处执行某些操作
    Console.WriteLine("About to dispose.");
    //变量在此处被释放。
}
```



接下来，在顶级语句中添加以下调用：

`Console.WriteLine("***** Fun with Dispose *****\n");`

## 第 9 章 ■ 理解对象生命周期

...

`Console.WriteLine("Demonstrate using declarations");`

`UsingDeclaration();`

`Console.ReadLine();`

如果你用`ILDASM`检查这个新方法，你会发现（正如你所料）与之前相同的代码。

```
.method private hidebysig static
void UsingDeclaration() cil managed
{
...
.try
{
...
} // end .try
finally
{
IL_0018: callvirt instance void
[System.Runtime]System.IDisposable::Dispose()
...
} // end handler
IL_001f: ret
} // end of method Program::UsingDeclaration
```

这个新特性本质上是编译器的魔法，节省了几次按键。使用时需谨慎，因为新语法不如之前的语法明确。

## 构建可终结和可释放的类型

到目前为止，你已经看到了两种不同的方法来构造一个清理内部非托管资源的类。一方面，你可以使用终结器。使用这种技术，你可以放心地知道对象在垃圾回收时（无论何时）会自动清理自己，无需用户交互。另一方面，你可以实现`IDisposable`，为对象用户提供一种在对象使用完毕后立即清理它的方式。但是，如果调用者忘记调用`Dispose()`，非托管资源可能会无限期地保留在内存中。

正如你可能猜到的，可以将这两种技术融合到一个类定义中。通过这样做，你获得了两种模型的最佳效果。如果对象用户记得调用`Dispose()`，你可以通过调用`GC.SuppressFinalize()`通知垃圾回收器跳过终结过程。如果对象用户忘记调用`Dispose()`，对象最终会被终结，并有机会释放内部资源。好消息是，对象的内部非托管资源无论如何都会被释放。

以下是`MyResourceWrapper`的下一个迭代版本，它现在既可终结又可释放，定义在一个名为`FinalizableDisposableClass`的 C#控制台应用程序项目中：

```csharp
namespace FinalizableDisposableClass;

// 一个复杂的资源包装器。
public class MyResourceWrapper : IDisposable
{
    // 如果对象用户忘记调用 Dispose()，垃圾回收器将调用此方法。
    ~MyResourceWrapper()
    {
        // 清理任何内部非托管资源。
        // **不要**对任何托管对象调用 Dispose()。
    }

    // 对象用户将调用此方法以尽快清理资源。
    public void Dispose()
    {
        // 在此处清理非托管资源。
        // 对其他包含的可释放对象调用 Dispose()。
        // 如果用户调用了 Dispose()，则无需终结，因此抑制终结。
        GC.SuppressFinalize(this);
    }
}
```

请注意，这个`Dispose()`方法已更新为调用`GC.SuppressFinalize()`，它通知运行时，当此对象被垃圾回收时不再需要调用析构函数，因为非托管资源已通过`Dispose()`逻辑释放。

## 正式的释放模式

`MyResourceWrapper`的当前实现确实工作得相当好；然而，它还存在一些小的缺点。首先，`Finalize()`和`Dispose()`方法都需要清理相同的非托管资源。这可能导致重复代码，从而很容易成为维护的噩梦。理想情况下，你应该定义一个由任一方法调用的私有辅助函数。

其次，你需要确保`Finalize()`方法不会尝试释放任何托管对象，而`Dispose()`方法应该这样做。最后，你还需要确保对象用户可以安全地多次调用`Dispose()`而不会出错。目前，`Dispose()`方法没有这样的安全措施。

为了解决这些设计问题，微软定义了一个正式的、严谨的释放模式。



##### 排版后的内容

在健壮性、可维护性和性能之间取得了平衡。以下是采用此官方模式的 `MyResourceWrapper` 最终（含注释）版本：

```
class MyResourceWrapper : IDisposable
{
    // 用于判断 Dispose() 是否已被调用。
    private bool disposed = false;

    public void Dispose()
    {
        // 调用辅助方法。
        // 指定 "true" 表示对象使用者触发了清理。
        CleanUp(true);
        // 现在抑制终结操作。
        GC.SuppressFinalize(this);
    }

    private void CleanUp(bool disposing)
    {
        // 确保尚未被释放！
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
        // 调用辅助方法。
        // 指定 "false" 表示 GC 触发了清理。
        CleanUp(false);
    }
}
```

请注意，`MyResourceWrapper` 现在定义了一个名为 `CleanUp()` 的私有辅助方法。通过指定 `true` 作为参数，表示对象使用者已发起清理，因此应清理所有托管*和*非托管资源。然而，当垃圾回收器发起清理时，在调用 `CleanUp()` 时指定 `false`，以确保内部的可释放对象*不会*被释放（因为你无法假定它们仍在内存中！）。最后但同样重要的是，在退出 `CleanUp()` 之前，将 `bool` 成员变量（`disposed`）设置为 `true`，以确保可以多次调用 `Dispose()` 而不会出错。

**注意：** 对象被“释放”后，客户端仍可能调用其成员，因为它仍在内存中。因此，一个健壮的资源包装类还需要通过额外的编码逻辑更新类的每个成员，实际上相当于说：“如果我已经被释放，则不执行任何操作并从成员返回。”

要测试 `MyResourceWrapper` 的最终迭代，请将 `Program.cs` 文件更新为以下内容：

```
using FinalizableDisposableClass;

Console.WriteLine("***** Dispose() / 析构函数组合套餐 *****");

// 手动调用 Dispose()。这不会调用终结器。
MyResourceWrapper rw = new MyResourceWrapper();
rw.Dispose();

// 不调用 Dispose()。这将在对象被 GC 回收时触发终结器。
MyResourceWrapper rw2 = new MyResourceWrapper();
```

请注意，你显式调用了 `rw` 对象的 `Dispose()`，因此析构函数调用被抑制。然而，你“忘记”调用 `rw2` 对象的 `Dispose()`；无需担心——当对象被垃圾回收时，终结器仍会执行。

至此，你已完成了对运行时如何通过垃圾回收管理对象的探究。虽然关于回收过程还有一些（较为深奥的）细节我未在此处涉及（例如弱引用和对象复活），但你现在已具备了进一步自主探索的绝佳基础。作为本章的收尾，你将了解一种名为*对象延迟实例化*的编程特性。

## 理解延迟对象实例化

在创建类时，有时可能需要考虑代码中的某个特定成员变量，该变量可能实际上永远不需要，因为对象使用者可能不会调用使用它的方法（或属性）。这倒没什么问题。然而，如果所涉及的成员变量需要大量内存才能实例化，这就可能成为问题。

例如，假设你正在编写一个封装数字音乐播放器操作的类。除了预期的方法（如 `Play()`、`Pause()` 和 `Stop()`）之外，你还希望提供返回 `Song` 对象集合（通过名为 `AllTracks` 的类实现）的功能，该集合代表设备上的每一个数字音乐文件。

如果你想跟着操作，请创建一个名为 `LazyObjectInstantiation` 的新控制台应用程序项目，并定义以下类类型：

**//Song.cs**


```csharp
namespace LazyObjectInstantiation;

// 表示单首歌曲。
class Song
{
    public string Artist { get; set; }
    public string TrackName { get; set; }
    public double TrackLength { get; set; }
}

// AllTracks.cs
namespace LazyObjectInstantiation;

// 表示播放器上的所有歌曲。
class AllTracks
{
    // 我们的媒体播放器最多可容纳 10,000 首歌曲。
    private Song[] _allSongs = new Song[10000];

    public AllTracks()
    {
        // 假设我们在这里填充 Song 对象数组。
        Console.WriteLine("正在填充歌曲！");
    }
}

// MediaPlayer.cs
namespace LazyObjectInstantiation;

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

`MediaPlayer` 的当前实现假设对象用户会希望通过 `GetAllTracks()` 方法获取歌曲列表。那么，如果对象用户*不*需要获取这个列表呢？在当前实现中，`AllTracks` 成员变量仍然会被分配，从而在内存中创建 10,000 个 `Song` 对象，如下所示：

```csharp
using LazyObjectInstantiation;

Console.WriteLine("***** 懒加载实例化的乐趣 *****\n");

// 这个调用者不关心获取所有歌曲，
// 但却间接创建了 10,000 个对象！
MediaPlayer myPlayer = new MediaPlayer();
myPlayer.Play();

Console.ReadLine();
```

显然，你宁愿不创建 10,000 个没人会用的对象，因为这会大大增加 .NET Core 垃圾回收器的压力。虽然你可以手动添加一些代码来确保 `_allSongs` 对象仅在需要时创建（也许使用工厂方法设计模式），但有一种更简单的方法。

基类库提供了一个有用的泛型类 `Lazy<>`，定义在 `mscorlib.dll` 的 `System` 命名空间中。这个类允许你定义那些*不会*被创建的数据，除非你的代码库实际使用了它。由于这是一个泛型类，你必须指定首次使用时创建的项目类型，它可以是 .NET Core 基类库中的任何类型，或者是你自己编写的自定义类型。要启用 `AllTracks` 成员变量的懒加载实例化，你可以简单地将 `MediaPlayer` 代码更新为：

```csharp
// MediaPlayer 拥有一个 Lazy<AllTracks> 对象。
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

通过这个简单的更新，请注意以下更新后的代码将仅在确实调用 `GetAllTracks()` 时才会间接分配 `Song` 对象：

```csharp
Console.WriteLine("***** 懒加载实例化的乐趣 *****\n");

// 这里不会分配 AllTracks 对象！
MediaPlayer myPlayer = new MediaPlayer();
myPlayer.Play();

// 当你调用 GetAllTracks() 时才会分配 AllTracks 对象。
MediaPlayer yourPlayer = new MediaPlayer();
AllTracks yourMusic = yourPlayer.GetAllTracks();

Console.ReadLine();
```

> **注意：** 懒加载对象实例化不仅有助于减少不必要对象的分配。如果某个成员具有昂贵的创建代码（例如调用远程方法、与关系数据库通信等），你也可以使用此技术。

## 自定义懒加载数据的创建

当你声明一个 `Lazy<>` 变量时，实际的内部数据类型是使用默认构造函数创建的，如下所示：

```csharp
// 当使用 Lazy<> 变量时，会调用 AllTracks 的默认构造函数。
private Lazy<AllTracks> _allSongs = new Lazy<AllTracks>();
```

虽然这在某些情况下可能没问题，但如果 `AllTracks` 类有其他构造函数，并且你想确保调用正确的构造函数呢？此外，如果在创建 `Lazy<>` 变量时你还有一些额外的工作要做（不仅仅是创建 `AllTracks` 对象）呢？幸运的是，`Lazy<>` 类允许你指定一个泛型委托作为可选参数，该委托将指定在创建包装类型时要调用的方法。

所涉及的泛型委托是 `System.Func<>` 类型，它可以指向一个方法，该方法返回与相关 `Lazy<>` 变量创建的相同数据类型，并且最多可以接受 16 个参数（这些参数使用泛型类型参数进行类型化）。在大多数情况下，你不需要指定任何参数传递给 `Func<>` 指向的方法。此外，为了大大简化所需 `Func<>` 的使用，我建议使用 lambda 表达式（请参阅[第 12 章](https://doi.org/10.1007/978-1-4842-7869-7_12)以了解或复习委托/lambda 关系）。

考虑到这一点，以下是 `MediaPlayer` 的最终版本，它在创建包装的 `AllTracks` 对象时添加了一些自定义代码。请记住，此方法必须在退出前返回由 `Lazy<>` 包装的类型的新实例，并且你可以使用你选择的任何构造函数（这里，你仍然在调用 `AllTracks` 的默认构造函数）。

```csharp
class MediaPlayer
{
    ...
    // 使用 lambda 表达式在创建 AllTracks 对象时添加额外代码。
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

太棒了！我希望你能看到 `Lazy<>` 类的实用性。本质上，这个泛型类允许你确保昂贵的对象仅在对象用户需要时才被分配。

#### 总结

本章的重点是揭开垃圾回收过程的神秘面纱。正如你所见，垃圾回收器仅在无法从托管堆获取所需内存时（或者当开发人员调用 `GC.Collect()` 时）才会运行。当回收发生时，你可以放心，微软的回收算法已经通过使用对象代、用于对象终结的辅助线程以及专用于托管大对象的托管堆进行了优化。

本章还说明了如何使用 `System.GC` 类类型以编程方式与垃圾回收器交互。如前所述，你真正需要这样做的唯一情况是当你构建对非托管资源进行操作的、可终结或可释放的类类型时。

回想一下，可终结类型是那些提供了析构函数（有效地重写了 `Finalize()` 方法）以在垃圾回收时清理非托管资源的类。另一方面，可释放对象是实现了 `IDisposable` 接口的类（或非引用结构），对象用户应在使用完这些对象后调用该接口。最后，你学习了一种结合了这两种方法的官方“释放”模式。

本章以对名为 `Lazy<>` 的泛型类的介绍结束。正如你所见，你可以使用这个类来延迟创建昂贵的（就内存消耗而言）对象，直到调用者实际需要它为止。通过这样做，你可以帮助减少存储在托管堆上的对象数量，并确保昂贵的对象仅在调用者实际需要时才被创建。

**第 10 章**

**集合与泛型**


