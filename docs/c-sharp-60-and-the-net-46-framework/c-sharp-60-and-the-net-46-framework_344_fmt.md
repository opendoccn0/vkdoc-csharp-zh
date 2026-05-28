# .NET 4.0 及更高版本下的后台垃圾回收

从 .NET 4.0 开始，垃圾回收器能够在清理托管堆上的对象时处理线程挂起，这使用了*后台垃圾回收*。尽管名称如此，但这并不意味着所有垃圾回收现在都在额外的后台执行线程上进行。相反，如果对非短暂代中的对象进行后台垃圾回收，.NET 运行时现在能够使用专用后台线程回收短暂代中的对象。

与此相关的是，.NET 4.0 及更高版本的垃圾回收已得到改进，以进一步减少参与垃圾回收细节的给定线程必须被挂起的时间。这些更改的最终结果是，清理第 0 代或第 1 代中未使用对象的过程得到了优化，并可以带来更好的程序运行时性能（这对于需要较小且可预测的`GC`停止时间的实时系统来说非常重要）。

但请理解，这种新垃圾回收模型的引入对你构建 .NET 应用程序的方式没有影响。出于所有实际目的，你可以简单地让 .NET 垃圾回收器在没有你直接干预的情况下执行其工作（并且很高兴微软的人员正在以透明的方式改进回收过程）。

## `System.GC` 类型

`mscorlib.dll` 程序集提供了一个名为 `System.GC` 的类类型，允许你通过一组静态成员以编程方式与垃圾回收器交互。请注意，你很少（如果有的话）需要在代码中直接使用这个类。通常，你唯一需要使用 `System.GC` 成员的情况是，当你创建内部使用*非托管资源*的类时。例如，当你使用 .NET 平台调用协议构建一个调用基于 Windows 的 C 语言 API 的类，或者因为某些非常底层且复杂的 COM 互操作逻辑时，可能会用到它。表 13-1 提供了一些更有趣的成员的概要（有关完整详细信息，请查阅 .NET Framework SDK 文档）。

表 13-1. `System.GC` 类型的选择性成员

| `System.GC` 成员 | 描述 |
| --- | --- |
| `AddMemoryPressure()` `RemoveMemoryPressure()` | 允许你指定一个数值，该数值表示调用对象关于垃圾回收过程的“紧急程度”。请注意，这些方法应*同步*改变压力，因此，移除的压力绝不能超过你添加的总量。 |
| `Collect()` | 强制 GC 执行垃圾回收。此方法已被重载，以指定要回收的代，以及回收模式（通过 `GCCollectionMode` 枚举）。 |
| `CollectionCount()` | 返回一个数值，表示给定代已被回收的次数。 |
| `GetGeneration()` | 返回对象当前所属的代。 |
| `GetTotalMemory()` | 返回当前托管堆上估计已分配的内存量（以字节为单位）。一个布尔参数指定调用是否应在返回前等待垃圾回收发生。 |
| `MaxGeneration` | 返回目标系统支持的最大代数。在 Microsoft .NET 4.0 下，有三个可能的代：0、1 和 2。 |
| `SuppressFinalize()` | 设置一个标志，指示不应调用指定对象的 `Finalize()` 方法。 |
| `WaitForPendingFinalizers()` | 挂起当前线程，直到所有可终结对象都已完成终结。此方法通常在调用 `GC.Collect()` 后直接调用。 |

为了说明如何使用 `System.GC` 类型获取各种以垃圾回收为中心的详细信息，请考虑以下 `Main()` 方法，它使用了 `GC` 的几个成员：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with System.GC *****");

  // Print out estimated number of bytes on heap.
  Console.WriteLine("Estimated bytes on heap: {0}",
    GC.GetTotalMemory(false));

  // MaxGeneration is zero based, so add 1 for display purposes.
  Console.WriteLine("This OS has {0} object generations.\n",
    (GC.MaxGeneration + 1));

  Car refToMyCar = new Car("Zippy", 100);
  Console.WriteLine(refToMyCar.ToString());

  // Print out generation of refToMyCar object.
  Console.WriteLine("Generation of refToMyCar is: {0}",
    GC.GetGeneration(refToMyCar));
  Console.ReadLine();
}
```

### 强制垃圾回收

再次强调，.NET 垃圾回收器的全部目的是为你管理内存。然而，在极少数情况下，使用 `GC.Collect()` 以编程方式强制进行垃圾回收可能是有益的。以下是两种你可能考虑与回收过程交互的常见情况：

*   你的应用程序即将进入一个你不希望被可能的垃圾回收中断的代码块。
*   你的应用程序刚刚完成了大量对象的分配，并且你想尽快移除尽可能多的已获取内存。

如果你确定让垃圾回收器检查不可达对象可能是有益的，你可以显式触发一次垃圾回收，如下所示：

```csharp
static void Main(string[] args)
{
  // ...
  // Force a garbage collection and wait for
  // each object to be finalized.
  GC.Collect();
  GC.WaitForPendingFinalizers();
  // ...
}
```

当你手动强制进行垃圾回收时，你应该始终调用 `GC.WaitForPendingFinalizers()`。通过这种方法，你可以确信所有*可终结对象*（将在下一节中描述）在程序继续之前都有机会执行任何必要的清理。在底层，`GC.WaitForPendingFinalizers()` 会在回收过程中挂起调用线程。这是一件好事，因为它确保你的代码不会在当前正在被销毁的对象上调用方法！

`GC.Collect()` 方法也可以提供一个数值，该数值标识将对其执行垃圾回收的最老代。例如，要指示 CLR 仅调查第 0 代对象，你可以编写以下代码：

```csharp
static void Main(string[] args)
{
  // ...
  // Only investigate generation 0 objects.
  GC.Collect(0);
  GC.WaitForPendingFinalizers();
  // ...
}
```

此外，`Collect()` 方法还可以将 `GCCollectionMode` 枚举的一个值作为第二个参数传入，以微调运行时应如何强制进行垃圾回收。此 `enum` 定义了以下值：

```csharp
public enum GCCollectionMode
{
  Default,   // Forced is the current default.
  Forced,    // Tells the runtime to collect immediately!
  Optimized  // Allows the runtime to determine
             // whether the current time is optimal to reclaim objects.
}
```

与任何垃圾回收一样，调用 `GC.Collect()` 会提升幸存的代。为了说明这一点，假设你的 `Main()` 方法已更新如下：

## 使用 `System.GC` 进行垃圾回收示例

以下是一个 C# 控制台应用程序示例，演示了如何与 .NET 的垃圾回收器 (`GC`) 进行交互。

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with System.GC *****");

  // Print out estimated number of bytes on heap.
  Console.WriteLine("Estimated bytes on heap: {0}",
    GC.GetTotalMemory(false));

  // MaxGeneration is zero based.
  Console.WriteLine("This OS has {0} object generations.\n",
    (GC.MaxGeneration + 1));
  Car refToMyCar = new Car("Zippy", 100);
  Console.WriteLine(refToMyCar.ToString());

  // Print out generation of refToMyCar.
  Console.WriteLine("\nGeneration of refToMyCar is: {0}",
    GC.GetGeneration(refToMyCar));

  // Make a ton of objects for testing purposes.
  object[] tonsOfObjects = new object[50000];
  for (int i = 0; i < 50000; i++)
    tonsOfObjects[i] = new object();

  // Collect only gen 0 objects.
  GC.Collect(0, GCCollectionMode.Forced);
  GC.WaitForPendingFinalizers();

  // Print out generation of refToMyCar.
  Console.WriteLine("Generation of refToMyCar is: {0}",
    GC.GetGeneration(refToMyCar));

  // See if tonsOfObjects[9000] is still alive.
  if (tonsOfObjects[9000] != null)
  {
    Console.WriteLine("Generation of tonsOfObjects[9000] is: {0}",
      GC.GetGeneration(tonsOfObjects[9000]));
  }
  else
    Console.WriteLine("tonsOfObjects[9000] is no longer alive.");

  // Print out how many times a generation has been swept.
  Console.WriteLine("\nGen 0 has been swept {0} times",
    GC.CollectionCount(0));
  Console.WriteLine("Gen 1 has been swept {0} times",
    GC.CollectionCount(1));
  Console.WriteLine("Gen 2 has been swept {0} times",
    GC.CollectionCount(2));
  Console.ReadLine();
}
```

### 代码说明

在此示例中，我们特意创建了一个大型的 `object` 类型数组（确切地说是 50,000 个）用于测试目的。从下面的输出可以看出，尽管这个 `Main()` 方法只显式请求了一次垃圾回收（通过 `GC.Collect()` 方法），但 CLR 在后台执行了多次。

### 输出结果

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