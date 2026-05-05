# 介绍 .NET Micro Framework 基类库

**本**章为您概述了 .NET Micro Framework 的基本功能和类。.NET Micro Framework 是完整 .NET Framework 的一个子集，但它也提供了新的命名空间和类。本章将探讨完整 .NET 与 .NET Micro Framework 之间的差异，因此您将了解 .NET Micro Framework 支持哪些功能，以及哪些功能不受支持。我们将研究如何输出诊断文本、暂停程序执行以及使用计时器。此外，您还将学习如何有效使用字符串、数字、数组和列表。最后，本章将向您展示如何处理异常。

### 诊断文本输出

由于 .NET Micro Framework 将在许多没有显示屏的设备上运行，因此能够输出文本以进行调试和跟踪就显得极为重要。最常用的方法可能是通过 `Microsoft.SPOT` 命名空间中 `Debug` 类的 `Print` 方法来输出文本。

**提示** 如果您没有 .NET 经验，可以编写 `Microsoft.SPOT.Debug.Print("Hello world")`（其中 `Microsoft.SPOT` 是命名空间，`Debug` 是类名，`Print` 是方法），或者直接编写 `Print("Hello world")`。如果在文件开头使用 `using Microsoft.SPOT;` 语句将命名空间告知编译器，则无需在命令开头放置命名空间。

`Debug` 类的 `Print` 方法被声明为 `static`；因此，无需事先创建 `Debug` 类的实例即可调用该方法。

使用 Visual Studio，可以将一个项目分别编译为调试版本和发布版本。编译器不会对调试版本进行优化。例如，不会移除对局部变量的不必要赋值；否则，这些变量的值在调试器中将不可见。

在完整的 .NET Framework 和 .NET Compact Framework 中，由于定义了 `DEBUG` 编译器常量，条件编译会将所有调试代码包含到调试版本中。

**47**

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 40](img/index-72_1.png)

Kuhner_973-XC04.fm Page 48 Monday, March 24, 2008 3:15 PM

**48**

第 4 章 ■ 介绍 .NET Micro Framework 基类库

在完整 .NET 和 .NET Compact Framework 中用于输出调试消息的 `System.Diagnostics.Debug.WriteLine` 方法在 .NET Micro Framework 中不可用。在这里，我们在应用程序的调试版本和发布版本中都会输出调试消息，这也是 `Debug` 类在 .NET Micro Framework 中被放置在不同命名空间中的一个原因。



`Microsoft.SPOT.Trace.Print`方法为 Visual Studio 中的诊断目的提供了类似的文本输出功能。该方法默认处于停用状态，仅当定义了编译器常量`TINYCLR_TRACE`时才会被编译到程序中。该常量在调试版或发布版中均不会自动设置，因此必须在项目属性的“生成”页面中手动声明（见图 4-1）。`Trace`类没有其他属性，在 .NET Micro Framework 中仅包含另一个方法——`Print`方法（见清单 4-1）。

**图 4-1.** *通过项目属性中的编译器常量启用跟踪输出* **清单 4-1.** *`Microsoft.SPOT.Trace`类*

```
public static class Trace
{
    [Conditional("TINYCLR_TRACE")]
    public static void Print(string text);
}
```

清单 4-2 中提供的`Debug`类提供了一些额外的方法。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC04.fm Page 49 Monday, March 24, 2008 3:15 PM

**第 4 章 ■ 介绍 .NET Micro Framework 基类库**

**49**

**清单 4-2.** *`Microsoft.SPOT.Debug`类*

```
public static class Debug
{
    [Conditional("DEBUG")]
    public static void Assert(bool condition);
    [Conditional("DEBUG")]
    public static void Assert(bool condition, string message);
    [Conditional("DEBUG")]
    public static void Assert(bool condition, string message,
        string detailedMessage);
    public static extern uint GC(bool force);
    public static extern void Print(string text);
    public static extern void DumpBuffer(byte[] buf, bool fCRC, bool fOffset);
    public static extern void DumpHeap();
    public static extern void DumpPerfCounters();
    public static extern void DumpStack();
}
```

有三个重载的`Assert`方法用于保证某些断言。例如，指令`Debug.Assert(myVar != null);`验证`myVar`变量不为`null`。如果情况并非如此，调试器将在该处停止。`Assert`方法仅编译到调试版本中。

`DumpXXX`方法供 Microsoft 内部使用。它们显示有关托管堆和堆栈的信息。这些方法仅在设备和模拟器的 .NET Micro Framework 运行时环境的特殊调试版本中可用。在运行时环境的官方发布版本中，你可以调用这些方法，但不会有任何输出。

■**注意** `Microsoft.SPOT.Debug`和`Microsoft.SPOT.Trace`这两个类位于程序集`Microsoft.SPOT.Native.dll`中。如果你创建了一个新的 .NET Micro Framework 项目，对该程序集的引用会自动添加到项目中。

**暂停程序执行**

即使程序在微处理器上执行速度相对较慢，与在 PC 上运行的程序相比，你可能仍然需要让程序执行暂停一段时间。你可以通过调用`System.Threading`命名空间中`Thread`类的静态方法`Sleep`来实现这一点（见清单 4-3）。该方法期望将暂停的毫秒数作为参数。

**清单 4-3.** *暂停程序执行一秒*

```
using System;
using System.Threading;
using Microsoft.SPOT;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC04.fm Page 50 Monday, March 24, 2008 3:15 PM

**50**

**第 4 章 ■ 介绍 .NET Micro Framework 基类库**

```
namespace SleepSample
{
    public class Program
    {
        public static void Main()
        {
            while (true)
            {
                Debug.Print("Hello World!");
                Thread.Sleep(1000); //1000 milliseconds = wait 1 second
            }
        }
    }
}
```

要无限期地暂停程序（在这种情况下直到电池耗尽），你可以通过传递常量`System.Threading.Timeout.Infinite`（其值为 -1）来调用`Sleep`方法。

该程序需要对文本输出方法进行一些小的修改，才能作为控制台应用程序在 PC 上的完整 .NET Framework 以及 Pocket PC 或智能手机上的 .NET Compact Framework 中运行。



