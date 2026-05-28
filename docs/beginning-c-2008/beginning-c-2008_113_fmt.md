# 多线程编程中的锁与死锁

## 通用线程规则

作为通用线程规则，尽可能少用锁，但在必要时一定要使用。如果使用锁，应尽量让锁保护的代码尽可能少。锁用于同步对资源的访问，因此对于被锁定的代码段，同一时间只能有一个线程执行。

代码被锁定的时间越短，代码运行速度就越快。

## 如何防止代码死锁

*死锁*会导致代码停止执行，当一段代码持有锁并等待某些信息变得可用时，就会发生死锁。然而，信息永远不会变得可用，因为另一个本可以提供该信息的线程正在等待锁释放。

前面提到，如果使用锁定的代码，应尽可能少用。这是因为使用锁可能导致死锁。死锁是非常令人头疼的问题。

考虑以下双线程集合示例：

```csharp
List<int> elements = new List<int>();

elements.Add(10);
elements.Add(20);

Thread thread1 = new Thread(
    () => {
        Thread.Sleep(1000);
        int[] items;
        lock (elements) {
            while(elements.Count < 3) {
                Thread.Sleep(1000);
            }
            items = elements.ToArray();
        }
        foreach (int item in items) {
            Console.WriteLine("Item (" + item + ")"); Thread.Sleep(1000);
        }
    });

Thread thread2 = new Thread(
    () => {
        Thread.Sleep(1500);
        lock (elements) {
            elements.Add(30);
        }
    });

thread1.Start();
thread2.Start();
```

迭代代码等待集合计数达到 3。然而，这种情况永远不会发生，因为本可以使集合计数达到 3 的线程正在等待锁释放。加粗的代码是等待代码，它查询集合计数是否为 3。如果不是，线程等待 1 秒后再次询问。但在整个等待过程中，锁从未被释放，因此第二个本可以添加元素的线程一直在等待。代码发生了死锁。

在不修改锁的情况下，我们提供一个可以避免死锁的调整方案：

```csharp
List<int> elements = new List<int>();

elements.Add(10);
elements.Add(20);

Thread thread1 = new Thread(
    () => {
        Thread.Sleep(1000);
        int[] items;
        lock (elements) {
            while(elements.Count < 3) {
                Thread.Sleep(1000);
            }
            items = elements.ToArray();
        }
        foreach (int item in items) {
            Console.WriteLine("Item (" + item + ")"); Thread.Sleep(1000);
        }
    });

Thread thread2 = new Thread(
    () => {
        Thread.Sleep(500);
        lock (elements) {
            elements.Add(30);
        }
    });

thread1.Start();
thread2.Start();
```

这一处修改（以粗体显示）使代码正常工作。在第一个版本中，代码的时序是读取线程先执行。在这个版本中，写入线程先执行。这个解决方案说明死锁通常与时序相关。

死锁令人烦恼的地方在于代码的行为不是确定性的。确定性行为是指一个动作导致单一结果，就像大多数源代码的情况一样。

通常，当我们遇到 bug 时，是因为我们没有考虑得足够长远，因此需要系统地检查代码直到找到错误。然而，对于线程，代码不再是确定性的，因为时序会改变行为。时序可以影响许多计算方面：资源交换、调试器、CPU 速度以及许多其他问题。

要使代码具有确定性，需要修复代码中本不该持有锁却一直持有锁的部分。记住这条基本原则：尽可能短地持有锁。

在我们的案例中，需要使用更高级的锁构造，允许我们等待数据变得可用。.NET 有许多与线程和同步相关的构造，每种构造都针对我们试图解决的问题类型。对于死锁的情况，我们希望使用`Monitor`类型，这是一种高级同步类型，允许对等待的线程进行锁定和触发信号脉冲。

让我们回到"厨房里的多个厨师"的类比。假设你需要一个特定的鱼锅，而它正被你的伴侣使用。你是站在伴侣旁边跺脚等待，还是伴侣会做其他事情，让你使用锅，即使她正在做别的事情？很可能，你会尝试用你的食谱做其他事情，并等待锅空闲时被通知。

这种协同工作并能通知其他锁使用者的概念是`Monitor`类型中编程实现的一个强大功能。`Monitor`能够获取锁、释放锁以便其他人可以获取锁，然后再次获取锁。

使用`Monitor`类型时，不需要声明受保护的代码块，因为`Monitor`比这灵活得多。例如，可以定义一个具有实例级锁机制的类，如下所示：

```csharp
class DoSomething {
    public void GetLock() {
        Monitor.Enter(elements);
    }
    public void ReleaseLock() {
        Monitor.Exit(this);
    }
}
```

任何使用`Monitor`的代码都不受其在程序中位置的限制，但`Monitor`绑定到一个线程。因此，如果一个线程获取了`Monitor`，它将一直控制直到线程终止或放弃控制。这种方法还有一个额外的好处：一旦获取了锁，`Monitor`可以重复获取它。但是，如果同一个线程锁定了`Monitor`五次，同一个线程需要释放五次，然后另一个线程才能被授予锁的访问权限。

以下是使用`Monitor`重写的双线程源代码：

```csharp
List<int> elements = new List<int>();

elements.Add(10);
elements.Add(20);

Thread thread1 = new Thread(
    () => {
        Thread.Sleep(1000);
        int[] items;
        Monitor.Enter(elements);
        while (elements.Count < 3) {
            Monitor.Wait(elements, 1000);
        }
        items = elements.ToArray();
        Monitor.Exit(elements);
        foreach (int item in items) {
            Console.WriteLine("Item (" + item + ")"); Thread.Sleep(1000);
        }
    });

Thread thread2 = new Thread(
    () => {
        Thread.Sleep(1500);
        Monitor.Enter(elements);
        elements.Add(30);
        Monitor.Pulse(elements);
        Monitor.Exit(elements);
    });

thread1.Start();
thread2.Start();
```

加粗的代码行是使用`Monitor`类型的新部分。在第一个获取锁的线程定义中，调用了`Monitor.Enter()`方法，参数为`elements`，与之前的`lock`示例一样，它定义了锁引用句柄。

获取锁后，线程检查列表计数是否大于或等于 3。如果计数器小于 3，则调用`Monitor.Wait()`方法。`Monitor.Wait()`的行为类似于`Thread.Sleep()`，不同之处在于`Monitor`锁会被释放。

释放锁是`Monitor`的一个独特功能。锁仅在调用者处于`Monitor.Wait()`期间被释放。当`Monitor.Wait()`方法返回时，锁再次被获取。代码表示线程在 1 秒后重新唤醒。那一秒之后，线程没有锁，需要等待才能获取锁。如果另一个线程长时间持有锁，可能需要一段时间才能重新获取锁。

# 多线程技术详解

`Monitor.Wait()`方法还有另一种唤醒方式：如果另一个线程发送了信号。第二个线程的代码使用了`Enter()`和`Exit()`，还使用了`Pulse()`。`Monitor.Pulse()`方法触发一个信号，唤醒第一个线程，但第一个线程只有在第二个线程释放锁的控制后才会执行。

与使用锁相比，使用`Monitor`的主要优势在于，`Monitor`可以在代码的任何位置使用，并且在等待响应时会释放锁。当你想要控制对某个代码块的访问时，可以使用`lock`。如果访问范围超出了方法边界，那么最好使用`Monitor`。你也可以使用跨越边界的`lock`，但如果你需要添加可能导致死锁的代码，使用`Monitor`更容易控制。

到目前为止，我们已经介绍了多线程的基础知识。本章接下来的部分将重点介绍更高级的线程架构，特别是三种编程技术：`读写器`、`生产者/消费者`和`异步调用`。

## 实现读写器线程架构

读写器线程架构基于这样一个理念：如果一个线程正在读取，而另一个线程也想读取，为什么不允许呢？然而，如果一个线程想要写入，那么只有该线程可以写入。换句话说，允许多个线程同时读取数据，但要写入，线程必须拥有排他锁。

`.NET`实现了`System.Threading.ReaderWriterLock`类，其中包含了读写器功能。然而，这个类类似于`Monitor`，它让你能够控制数据的访问方式，但并不决定你访问的内容。`ReaderWriterLock`类型有许多方法和属性，最重要的列于表 13-1 中。

**表 13-1. 重要的 ReaderWriterLock 方法**

| 方法 | 描述 |
| --- | --- |
| `AcquireReaderLock()` | 获取一个读取器锁。多个线程可以获取读取器锁。 |
| `AcquireWriterLock()` | 获取一个写入器锁。只有一个线程可以获取写入器锁。 |
| `DowngradeFromWriterLock()` | 将写入器锁转换为读取器锁。通过使用此方法，我们避免了调用`ReleaseWriterLock()`和`AcquireReaderLock()`的需要。 |
| `UpgradeToWriterLock()` | 将读取器锁转换为写入器锁。通过使用此方法，我们避免了调用`ReleaseReaderLock()`和`AcquireWriterLock()`的需要。 |
| `ReleaseLock()` | 释放所有锁，无论我们调用获取读取器或写入器锁的次数是多少。 |
| `ReleaseReaderLock()` | 将读取器锁计数减一。要完全释放读取器锁，我们需要确保调用`ReleaseReaderLock()`的次数等于调用`AcquireReaderLock()`的次数。 |
| `ReleaseWriterLock()` | 将写入器锁计数减一。要完全释放写入器锁，我们需要确保调用`ReleaseWriterLock()`的次数等于调用`AcquireWriterLock()`的次数。 |

让我们看一个包含四个线程的集合示例：三个读取器和一个写入器。该示例策略性地使用了`Thread.Sleep()`，以便你可以看到读取器和写入器线程如何相互交互。

```csharp
using System.Threading;
...

ReaderWriterLock rwlock = new ReaderWriterLock();
List<int> elements = new List<int>();
elements.Add(10);
elements.Add(20);

Thread thread1 = new Thread(
    () => {
        Thread.Sleep(1000);
        Console.WriteLine("Thread 1 waiting for read lock");
        rwlock.AcquireReaderLock(-1);
        Console.WriteLine("Thread 1 has read lock");
        foreach (int item in elements) {
            Console.WriteLine("Thread 1 Item (" + item + ")");
            Thread.Sleep(1000);
        }
        Console.WriteLine("Thread 1 releasing read lock");
        rwlock.ReleaseLock();
    });

Thread thread2 = new Thread(
    () => {
        Thread.Sleep(1250);
        Console.WriteLine("Thread 2 waiting for read lock");
        rwlock.AcquireReaderLock(-1);
        Console.WriteLine("Thread 2 has read lock");
        foreach (int item in elements) {
            Console.WriteLine("Thread 2 Item (" + item + ")");
            Thread.Sleep(1000);
        }
        Console.WriteLine("Thread 2 releasing read lock");
        rwlock.ReleaseLock();
    });

Thread thread3 = new Thread(
    () => {
```