# 多线程、并行与异步编程

使用`keywords`，你可以轻松处理多线程任务，无需过多繁琐操作。

在深入探讨`System.Threading`命名空间、TPL（任务并行库）以及 C#的`async`和`await`关键字之前，我们首先来研究一下如何利用.NET Core 委托类型以异步方式调用方法。虽然自.NET 4.6 起，新的 C# `async`和`await`关键字为异步委托提供了更简洁的替代方案，但掌握如何通过这种方式与代码交互仍然至关重要（相信我，生产环境中仍有大量代码使用异步委托）。

## System.Threading 命名空间

在.NET 和.NET Core 平台下，`System.Threading`命名空间提供了支持直接构建多线程应用程序的类型。除了提供允许与.NET Core 运行时线程交互的类型外，该命名空间还定义了用于访问.NET Core 运行时维护的线程池的类型、一个简单的（非 GUI）`Timer`类，以及多种用于提供共享资源同步访问的类型。表 15-1 列出了该命名空间的一些重要成员。（详细信息请参阅.NET Core SDK 文档。）

**表 15-1.** `System.Threading`命名空间的核心类型

| **类型** | **作用说明** |
| --- | --- |
| `Interlocked` | 该类型为多个线程共享的变量提供原子操作。 |
| `Monitor` | 该类型通过锁和等待/信号机制提供线程对象的同步。C#的`lock`关键字底层使用的就是`Monitor`对象。 |
| `Mutex` | 此同步基元可用于应用程序域边界之间的同步。 |
| `ParameterizedThreadStart` | 该委托允许线程调用可接受任意数量参数的方法。 |
| `Semaphore` | 该类型允许你限制可同时访问资源的线程数量。 |
| `Thread` | 该类型表示在.NET Core 运行时内执行的线程。使用此类型，你可以在原始`AppDomain`中生成额外的线程。 |
| `ThreadPool` | 该类型允许你在给定进程中与.NET Core 运行时维护的线程池进行交互。 |
| `ThreadPriority` | 此枚举表示线程的优先级级别（`Highest`、`Normal`等）。 |
| `ThreadStart` | 该委托用于指定给定线程要调用的方法。与`ParameterizedThreadStart`委托不同，`ThreadStart`的目标方法必须始终具有相同的原型。 |
| `ThreadState` | 此枚举指定线程可能处于的有效状态（`Running`、`Aborted`等）。 |
| `Timer` | 该类型提供了一种按指定时间间隔执行方法的机制。 |
| `TimerCallback` | 此委托类型与`Timer`类型结合使用。 |

## System.Threading.Thread 类

`System.Threading`命名空间中最基本的类型是`Thread`。该类表示对`AppDomain`内某个执行路径的面向对象封装。此类型还定义了多种方法（包括静态和实例级别），允许你在当前`AppDomain`内创建新线程，以及挂起、停止和销毁线程。请参考表 15-2 中列出的关键静态成员。

**表 15-2.** `Thread`类型的关键静态成员

| **静态成员** | **作用说明** |
| --- | --- |
| `ExecutionContext` | 此只读属性返回与逻辑执行线程相关的信息，包括安全、调用、同步、本地化和事务上下文。 |
| `CurrentThread` | 此只读属性返回对当前正在运行的线程的引用。 |
| `Sleep()` | 此方法将当前线程挂起指定的时间。 |

`Thread`类还支持多个实例级别成员，其中部分成员如表 15-3 所示。

**表 15-3.** `Thread`类型的部分实例级别成员

| **实例级别成员** | **作用说明** |
| --- | --- |
| `IsAlive` | |



