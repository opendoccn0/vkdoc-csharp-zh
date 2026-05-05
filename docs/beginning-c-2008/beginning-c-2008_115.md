# 生产者/消费者架构

简而言之，生产者/消费者实现无非是将信息从一个线程传递到另一个线程。这种传递之所以有效，是因为生产者和消费者相互独立，各自管理自己的事务。生产者和消费者之间唯一的共同信息是一个同步的队列（或列表），其中包含双方都关心的信息。

## 实现通用生产者/消费者架构

`Windows.Forms` 实现的架构优雅且自包含。你可以按照 `Invoke()` 模型实现一个通用的生产者/消费者架构，如下方源代码所示：

```
interface IProducerConsumer {
    void Invoke(Delegate @delegate);
    void Invoke(Delegate @delegate, Object[] arguments);
}

class ThreadPoolProducerConsumer : IProducerConsumer {
    class Executor {
        public readonly Delegate _delegate;
        public readonly Object[] _arguments;

        public Executor(Delegate @delegate, Object[] arguments) {
            _delegate = @delegate;
            _arguments = arguments;
        }
    }

    private Queue<Executor> _queue = new Queue<Executor>();

    private void QueueProcessor(Object obj) {
        Monitor.Enter(_queue);
        while(_queue.Count == 0) {
            Monitor.Wait(_queue, -1);
        }
        Executor exec = _queue.Dequeue();
        Monitor.Exit(_queue);
        ThreadPool.QueueUserWorkItem(new WaitCallback(QueueProcessor));
        exec._delegate.DynamicInvoke(exec._arguments);
    }

    public SingleThreaderProducerConsumer() {
        ThreadPool.QueueUserWorkItem(new WaitCallback(QueueProcessor));
    }

    public void Invoke(Delegate @delegate, Object[] arguments) {
        Monitor.Enter(_queue);
        _queue.Enqueue(new Executor(@delegate, arguments));
        Monitor.Pulse(_queue);
        Monitor.Exit(_queue);
    }
}
```

`ThreadPoolProducerConsumer` 有一个公共方法 `Invoke()`，其使用方式与 `Windows.Forms` 的 `Invoke()` 方法相同。通用生产者/消费者架构之所以能工作，关键在于它使用了 `Monitor` 同步类。

要理解 `Monitor` 在生产者/消费者上下文中的工作原理，请先考虑整个生产者/消费者的实现。消费者线程（`QueueProcessor()`）持续执行，等待队列（`_queue`）中的项目。为了检查队列，我们调用 `Monitor.Enter()` 方法，这相当于声明：“我要独占控制一个代码块，该代码块以 `Monitor.Exit()` 方法调用结束。”为了检查队列，我们启动一个 `while` 循环，等待队列中有内容。线程会持续执行，等待有内容被添加，但在线程循环期间，它持有锁的控制权。这意味着生产者线程无法向队列添加任何内容。

消费者需要释放锁，但同时还需要检查队列中是否有可用内容。解决方案是调用 `Monitor.Wait()`，这会使消费者线程释放锁并声明：“嘿，我暂时放弃锁，直到有人给我信号让我继续处理。”当消费者线程暂时释放锁时，它会进入休眠状态，等待脉冲信号。

生产者线程（`Invoke()`）也通过 `Monitor.Enter()` 方法进入受保护代码块。在受保护代码块内，使用 `Enqueue()` 方法将项目添加到队列中。

由于项目已添加到队列，生产者线程通过 `Monitor.Pulse()` 方法发送信号，指示有可用项目。这将唤醒暂时放弃锁的线程（即消费者线程）。然而，消费者线程会在生产者线程调用 `Monitor.Exit()` 时执行。在此之前，消费者线程处于就绪执行状态。

在这种实现的最简单情况下，单个线程会持续执行 `QueueProcessor()`。我们可以通过创建和使用*线程池*来优化代码。线程池是一组就绪执行的线程。当任务到达时，从池中取出线程来执行任务。线程执行完成后，它会以就绪执行状态返回线程池。在 `ThreadPoolProducerConsumer` 的构造函数中，`ThreadPool.QueueUserWorkItem()` 方法使用线程池来执行 `QueueProcessor()` 方法。在 `QueueProcessor()` 的实现中，在调用委托之前再次调用了 `ThreadPool.QueueUserWorkItem()` 方法。结果是，始终有一个线程在等待队列中的项目，但可能有多个线程并发执行，处理队列中的项目。

通用生产者/消费者的使用方式与 `Windows.Forms` 的 `Invoke()` 方法几乎相同。以下是一个示例实现：

```
public class TestProducerConsumer {
    delegate void TestMethod();

    void Method() {
        Console.WriteLine("Processed in thread id (" +
            Thread.CurrentThread.ManagedThreadId + ")");
    }

    public void TestSimple() {
        IProducerConsumer producer = new ThreadPoolProducerConsumer();
        Console.WriteLine("Sent in thread id (" +
            Thread.CurrentThread.ManagedThreadId + ")");
        producer.Invoke(new TestMethod(Method));
    }
}
```

`TestSimple()` 方法实例化了 `ThreadPoolProducerConsumer` 类型。然后使用委托 `TestMethod` 调用 `Invoke()` 方法，该方法会执行 `Method()` 方法。

对于 `Windows.Forms`，实例化的是不同的类型，但使用了相同的 `Invoke()` 方法。实现上也有所不同：消费者不是单个线程，而是根据需要创建任意数量的线程。

## 使用异步方法

异步技术用于执行任务（例如读取文件或数据库结果），然后让其他代码处理结果，而不是等待结果。异步交互是生产者/消费者架构的一个示例，不同之处在于生产者的细节被隐藏了。作为开发者，你需要启动生产者并提供消费者。

.NET API 中使用的异步技术是一致的，并且可以通过异步读取文件轻松演示。在第 10 章中，你学习了如何使用同步技术读取文件或控制台流。你也可以异步读取该文件或流。

当你不想等待任务完成时，可以使用异步技术。例如，假设需要等待 15 秒来加载一个文件。这听起来很快，但从 UI 角度来看，这是一段相当长的时间。如果应用程序在这 15 秒内冻结，用户体验会相当糟糕。

要异步读取文件，我们使用以下源代码：

```
FileStream fs = new FileStream(filename,FileMode.Open);
Byte[] data = new byte[200000];
IAsyncResult asyncResult = fs.BeginRead(data, 0, data.Length, (lambdaAsync) => {
    FileStream localFS = (FileStream)lambdaAsync.AsyncState;
    int bytesRead = localFS.EndRead(lambdaAsync);
    string buffer = System.Text.ASCIIEncoding.ASCII.GetString(data);
    Console.WriteLine("Buffer bytes read (" + bytesRead + ")");
    localFS.Close();
},fs);
asyncResult.AsyncWaitHandle.WaitOne();
```

第一个代码段启动文件读取，第二个代码段处理读取的信息。

文件读取部分如下：

```
FileStream fs = new FileStream(filename,FileMode.Open);
Byte[] data = new byte[200000];
IAsyncResult asyncResult = fs.BeginRead(data, 0, data.Length, (lambdaAsync) => {
},fs);
asyncResult.AsyncWaitHandle.WaitOne();
```

要读取文件，我们需要打开一个文件流，就像第 10 章的示例一样。然而，这里不是直接读取数据，而是调用 `BeginRead()` 方法，该方法会启动一个读取操作。异步操作的特点在于 `BeginRead()` 会立即返回。

可以将其视为启动生产者。



当我们调用`BeginRead()`时，前三个参数表示包含已读取字节的变量。第一个参数是用于写入数据的字节数组。第二个和第三个参数是字节数组中写入操作的起始和结束位置。

`BeginRead()`的第四个参数是当数据准备好被处理时将调用的委托。最后一个参数类似于线程参数，并赋值给`IAsyncResult.AsyncState`数据成员。`IAsyncResult`位于`System`命名空间中，因此是.NET API 的一部分。

当我们调用`BeginRead()`时，本质上是在说：“请尽可能多地填充字节数组中的字节。当读取完字节后，调用我的消费者代码（该代码定义为 lambda 表达式）。”数组的填充和消费者代码的调用发生在单独的线程中。

为了便于说明，我们调用`AsyncWaitHandle.WaitOne()`方法，以便主调用线程仅在数据被读取和处理后才继续执行。但这实际上是一个多余的方法调用，因为这样做会使文件读取行为类似于同步操作。

**380**

第 13 章 ■ 关于多线程的一切

代码的第二部分处理读取的信息。

```
FileStream localFS = (FileStream)lambdaAsync.AsyncState;
int bytesRead = localFS.EndRead(lambdaAsync);
string buffer = System.Text.ASCIIEncoding.ASCII.GetString(data);
Console.WriteLine("Buffer bytes read (" + bytesRead + ")");
localFS.Close();
```

消费者代码由另一个线程执行，负责读取所有字节。该代码将`AsyncState`数据成员转换为`FileStream`，并从流中读取剩余字节。然后，字节流被转换为字符串缓冲区。当所有数据读取完毕后，文件流被关闭。

使用这种异步方法时，实际上是在编写生产者/消费者代码。

`IAsyncResult`、`BeginRead()`和`EndRead()`的使用非常普遍。异步接口的目的是将同步操作转换为异步操作。

**需要记住的重要内容**

在本章中，您学习了使用线程以及编写多线程代码的基本知识。需要记住的主要内容如下：

- 随着多核 CPU 的出现，编写能够多任务处理的应用程序变得极其重要。
- 操作系统是一个将您的应用程序视为组件并为您的应用程序分配时间片的程序。
- 时间片是预定义的一段时间，在此期间您的程序可以执行并完全控制 CPU。
- 要实现任务，您需要使用线程。
- 每个启动的程序都是一个任务，并拥有一个主线程，您可以从中启动其他线程。
- 线程的实现很容易。更困难的是线程之间的同步。
- 同步不是关于数据本身，而是关于同步对修改共享数据的代码的访问。如果您的数据不是共享的，则不需要同步。
- 在单个应用程序的上下文中，您将使用独占锁或`Monitor`进行同步。
- 锁定代码会降低代码速度。您应尽可能缩短锁的持有时间。
- 为了提高吞吐量，您可以对数据进行快照。
- 更高级别的同步抽象是读取器/写入器和生产者/消费者架构。

第 13 章 ■ 关于多线程的一切

**381**

- 读取器/写入器锁是独占锁，但它们将读取代码与写入代码分开。为了提高代码效率，读取器/写入器锁允许多个读取器，但只允许一个写入器。只有当大部分时间都在读取数据时，读取器/写入器锁才有效。
- 生产者/消费者锁将生产和消费数据的任务分为两个步骤。.NET API 广泛使用了生产者/消费者概念；例如`Windows.Forms`和`IAsyncResult`。



