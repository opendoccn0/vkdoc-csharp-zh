# 第 4 章 ■ 协调任务

```csharp
// 将转账放入集合中
blockingCollection.Add(deposit);
```

```csharp
// 创建一个多对一的延续任务，用于向消费者
// 发出生产结束的信号
Task.Factory.ContinueWhenAll(producers, antecedents => {
    // 发出生产结束的信号
    Console.WriteLine("正在发出生产结束信号");
    blockingCollection.CompleteAdding();
});
```

```csharp
// 创建一个银行账户
BankAccount account = new BankAccount();

// 创建消费者任务，该任务将根据存款
// 更新余额
Task consumer = Task.Factory.StartNew(() => {
    while (!blockingCollection.IsCompleted) {
        Deposit deposit;
        // 尝试获取下一个项目
        if (blockingCollection.TryTake(out deposit)) {
            // 用转账金额更新余额
            account.Balance += deposit.Amount;
        }
    }
    // 打印最终余额
    Console.WriteLine("最终余额: {0}", account.Balance);
});

// 等待消费者任务完成
consumer.Wait();

// 等待输入后退出
Console.WriteLine("按回车键结束");
Console.ReadLine();
```

### 创建 `BlockingCollection` 实例

清单中的第一步是创建 `BlockingCollection`，这里我使用了默认构造函数。该类是强类型的，因此我必须声明集合中要包含的类型，在本例中为 `Deposit`。

```csharp
// 创建阻塞集合
BlockingCollection<Deposit> blockingCollection = new BlockingCollection<Deposit>();
```

默认构造函数会创建*无界*集合，这意味着集合中待处理工作项的数量没有限制。生产者向集合中添加项目的速度可能远快于消费者取出项目的速度，但集合会继续接受新项目，并让积压的工作不断增长。

通过使用接受 `int` 参数的构造函数版本，可以创建*有界*集合，如下所示：

```csharp
BlockingCollection<Deposit> blockingCollection = new BlockingCollection<Deposit>(5);
```

这将创建一个 `BlockingCollection` 实例，该实例在任何给定时间最多允许集合中包含五个项目。如果生产者尝试在已有超过五个项目时添加新项目，`Add()` 方法将会阻塞，直到消费者使用 `Take()` 方法移除了一个项目。

## 选择集合类型

`BlockingCollection` 充当上一章描述的并发集合类之一的包装器。默认构造函数会使 `BlockingCollection` 使用 `ConcurrentQueue` 类，但你可以使用 `ConcurrentBag`、`ConcurrentStack` 或任何实现 `System.Collections.Concurrent.IProducerConsumerCollection` 接口的类。

更改 `BlockingCollection` 使用的底层集合类型会改变消费者接收项目的顺序。例如，使用队列实现意味着消费者按照生产者添加项目的顺序取出项目，而使用栈则确保最近添加的项目最先被消费。以下代码片段创建了一个基于栈的 `BlockingCollection`，其有界容量为五个项目。

```csharp
ConcurrentStack<Deposit> stack = new ConcurrentStack<Deposit>();
BlockingCollection<Deposit> blockingCollection = new BlockingCollection<Deposit>(stack, 5);
```

## 创建生产者

下一步是创建生产者。在本例中，我们创建三个 `Task` 来生成 `Deposit` 实例并将其添加到集合中：

```csharp
// 创建并启动生产者，它们将生成
// 存款并将其放入集合中
Task[] producers = new Task[3];
for (int i = 0; i < 3; i++) {
    producers[i] = Task.Factory.StartNew(() => {
        // 创建一系列存款
        for (int j = 0; j < 20; j++) {
```



```csharp
// 创建转账
Deposit deposit = new Deposit { Amount = 100 };

// 将转账放入集合
blockingCollection.Add(deposit);
```

生产者非常直接。三个生产者`Task`各自创建二十笔存款，并调用`Add()`方法将它们添加到`BlockingCollection`中。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 4 章 ■ 协调任务

`Add()`方法会阻塞，直到`BlockingCollection`接受新的数据项。如果另一个`Task`正在尝试从集合中添加或取出项，你对`Add()`的调用将阻塞，直到其他操作完成，因为`BlockingCollection`上的所有操作都是同步的。如果你创建了一个有界集合，这可能意味着你的生产者`Task`将无法添加新项，直到消费者清除了积压。

`BlockingCollection`类有多种向集合添加项的方法，包括那些会阻塞直到集合接受项或`CancellationToken`被取消的方法。所有方法均在表 4-11 中描述。

*表 4-11. 向 BlockingCollection 添加项的成员*

| 成员 | 描述 |
|--------|-------------|
| `Add(T)` | 添加类型为`T`的项，阻塞直到项被添加或`CancellationToken`被取消。如果已调用`CompleteAdding()`则抛出异常。 |
| `Add(T, CancellationToken)` | （同上，支持取消） |
| `TryAdd(T)` | 尝试添加类型为`T`的项，阻塞直到项被添加、指定时间已过或`CancellationToken`被取消。如果项被添加则返回`true`；如果超时、令牌被取消或已调用`CompleteAdding()`则返回`false`。 |
| `TryAdd(T, int)` | （同上，超时时间以毫秒为单位） |
| `TryAdd(T, TimeSpan)` | （同上，超时时间以`TimeSpan`表示） |
| `TryAdd(T, int, CancellationToken)` | （同上，支持超时和取消） |

### 创建消费者

生产者/消费者模型允许生产者和消费者的数量不对称。例如，如果创建项和消费项所需时间不同，这会很有用。清单 4-19 创建了一个消费者，如下所示：

```csharp
Task consumer = Task.Factory.StartNew(() => {
    while (!blockingCollection.IsCompleted) {
        Deposit deposit;
        // 尝试取出下一个项
        if (blockingCollection.TryTake(out deposit)) {
            // 用转账金额更新余额
            account.Balance += deposit.Amount;
        }
    }
    // 打印最终余额
    Console.WriteLine("Final Balance: {0}", account.Balance);
});
```

消费者`Task`进入一个循环，只要`BlockingCollection.IsCompleted`属性返回`false`。

你会注意到，我在清单 4-19 中为生产者创建了一个延续`Task`。该延续包含一条代码语句，如下所示：

```csharp
blockingCollection.CompleteAdding();
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 4 章 ■ 协调任务

`CompleteAdding()`方法告诉`BlockingCollection`我们不会再添加任何项。

清单 4-19 中的生产者创建了有限数量的项，本例中是 60 个`Deposit`实例。当所有项都已创建并添加到`BlockingCollection`后，生产者`Task`完成，延续`Task`被调度。

当`CompleteAdding()`已被调用且集合中没有项时，`IsCompleted`属性返回`true`，这意味着生产和消费都已完成。这种机制是一种有用的方式，允许模式的生产端在生产结束时向消费端发出信号，而无需直接将`Task`耦合在一起。表 4-12 总结了可用于此方式发信号的三个成员。

*表 4-12. 向 BlockingCollection 发出生产结束信号的成员*

| 成员 | 描述 |
|--------|-------------|
| `CompleteAdding()` | 发出生产已结束的信号。 |
| `IsAddingComplete` | 如果已调用`CompleteAdding()`方法，则返回`true`。 |
| `IsCompleted` | 当`CompleteAdding()`已被调用且集合为空时，返回`true`。 |



如果已调用 `CompleteAdding()` 且集合中没有元素，则返回 `true`。

在循环中，消费者调用 `TryTake()` 从集合中检索元素。如果成功取出元素，该方法返回 `true`，并将该元素赋值给 `out` 参数。

我们本可以使用 `Take()` 方法，该方法会阻塞，直到集合中有可供消费的元素。然而，如果在 `BlockingCollection` 上调用 `Take()` 时使用了 `CompleteAdding()` 方法来标记生产结束，则会出现竞态条件。有关示例，请参见本章末尾的“常见问题及其原因”部分。

**注意** 一旦调用了 `CompleteAdding()`，后续对 `Add()` 或 `TryAdd()` 的调用将抛出异常。

同样，一旦 `IsCompleted` 返回 `true`，对 `Take()` 或 `TryTake()` 的调用也会抛出异常。

`BlockingCollection<T>.GetConsumingEnumerable()` 方法返回一个 `IEnumerable<T>` 实例，该实例会阻塞直到有元素可用，并允许将 `BlockingCollection` 实例用作 `foreach` 循环中的源。你可以在下一节的清单 4-21 中看到相关示例。

表 4-13 总结了从 `BlockingCollection` 中取出元素可用的方法。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 4 章 ■ 协调任务

### 表 4-13. 从 BlockingCollection 中取出元素的成员

| 成员 | 描述 |
| --- | --- |
| `Take()` | 从集合中取出一个元素，阻塞直到有元素可用或 `CancellationToken` 被取消。如果已调用 `CompleteAdding()` 且集合中没有元素，则抛出异常。 |
| `Take(CancellationToken)` | 从集合中取出一个元素，阻塞直到有元素可用或 `CancellationToken` 被取消。如果已调用 `CompleteAdding()` 且集合中没有元素，则抛出异常。 |
| `TryTake(out T)` | 尝试从集合中取出一个元素；将其赋值给 `out` 参数，并阻塞直到有元素可用、指定时间已过或 `CancellationToken` 被取消。如果成功取出元素则返回 `true`；如果时间已过、令牌被取消，或已调用 `CompleteAdding()` 且集合中没有元素，则返回 `false`。 |
| `TryTake(out T, int)` | 尝试从集合中取出一个元素；将其赋值给 `out` 参数，并阻塞直到有元素可用、指定时间已过或 `CancellationToken` 被取消。如果成功取出元素则返回 `true`；如果时间已过、令牌被取消，或已调用 `CompleteAdding()` 且集合中没有元素，则返回 `false`。 |
| `TryTake(out T, TimeSpan)` | 尝试从集合中取出一个元素；将其赋值给 `out` 参数，并阻塞直到有元素可用、指定时间已过或 `CancellationToken` 被取消。如果成功取出元素则返回 `true`；如果时间已过、令牌被取消，或已调用 `CompleteAdding()` 且集合中没有元素，则返回 `false`。 |
| `TryTake(out T, int, CancellationToken)` | 尝试从集合中取出一个元素；将其赋值给 `out` 参数，并阻塞直到有元素可用、指定时间已过或 `CancellationToken` 被取消。如果成功取出元素则返回 `true`；如果时间已过、令牌被取消，或已调用 `CompleteAdding()` 且集合中没有元素，则返回 `false`。 |
| `GetConsumingEnumerable()` | 返回集合中元素的 `IEnumerable<T>`，该枚举器会阻塞直到有元素可供取出、集合已完成（即已调用 `CompleteAdding()` 且集合中没有元素），或令牌已被取消。 |
| `GetConsumingEnumerable(CancellationToken)` | 返回集合中元素的 `IEnumerable<T>`，该枚举器会阻塞直到有元素可供取出、集合已完成（即已调用 `CompleteAdding()` 且集合中没有元素），或令牌已被取消。 |

### 组合多个集合

清单 4-19 使用了单个 `BlockingCollection` 实例来协调生产者和消费者 `Task`，但 `BlockingCollection` 也包含允许将多个实例无缝地作为一个整体使用的成员。表 4-14 描述了 `BlockingCollection<T>` 中用于组合集合的成员。

### 表 4-14. 用于组合 BlockingCollection 的成员

| 成员 | 描述 |
| --- | --- |
| `AddToAny(BlockingCollection<T>[], T)` | 将类型为 `T` 的元素添加到指定的任意一个 `BlockingCollection<T>` 实例中，阻塞直到元素被添加到某个集合或 `CancellationToken` 被取消。返回一个 `int`，表示元素被添加到的 `BlockingCollection` 在数组中的索引。如果元素无法添加到任何集合，则抛出异常。 |
| `AddToAny(BlockingCollection<T>[], T, CancellationToken)` | 将类型为 `T` 的元素添加到指定的任意一个 `BlockingCollection<T>` 实例中，阻塞直到元素被添加到某个集合或 `CancellationToken` 被取消。返回一个 `int`，表示元素被添加到的 `BlockingCollection` 在数组中的索引。如果元素无法添加到任何集合，则抛出异常。 |
| `TryAddToAny(BlockingCollection<T>[], T)` | 将类型为 `T` 的元素添加到指定的任意一个 `BlockingCollection<T>` 实例中，阻塞直到元素被添加到某个集合、指定时间已过或 `CancellationToken` 被取消。 |
| `TryAddToAny(BlockingCollection<T>[], T, int)` | 将类型为 `T` 的元素添加到指定的任意一个 `BlockingCollection<T>` 实例中，阻塞直到元素被添加到某个集合、指定时间已过或 `CancellationToken` 被取消。 |
| `TryAddToAny(BlockingCollection<T>[], T, TimeSpan)` | 将类型为 `T` 的元素添加到指定的任意一个 `BlockingCollection<T>` 实例中，阻塞直到元素被添加到某个集合、指定时间已过或 `CancellationToken` 被取消。 |
| `TryAddToAny(BlockingCollection<T>[], T, int, CancellationToken)` | 将类型为 `T` 的元素添加到指定的任意一个 `BlockingCollection<T>` 实例中，阻塞直到元素被添加到某个集合、指定时间已过或 `CancellationToken` 被取消。 |

[www.it-ebooks.info](http://www.it-ebooks.info/)



`cancelled`。返回一个 `int`，表示添加了该项的 `BlockingCollection` 的数组索引；如果无法将该项添加到任何集合，则返回 `-1`。

`TakeFromAny(BlockingCollection<T>[], out T)`  
从指定的任意一个 `BlockingCollection<T>` 实例中取出一个项，并将其分配给 `out` 参数。阻塞，直到取出并分配该项，或令牌被取消。返回一个 `int`，表示从中取出该项的 `BlockingCollection` 的数组索引。如果无法从任何集合中取出项，则抛出异常。

`TryTakeFromAny(BlockingCollection<T>[], out T)`  
从指定的任意一个 `BlockingCollection<T>` 实例中尝试取出一个项，并将其分配给 `out` 参数。阻塞，直到取出并分配该项、时间间隔已过，或令牌被取消。返回一个 `int`，表示从中取出该项的 `BlockingCollection` 的数组索引；如果无法取出项，则返回 `-1`。

`TryTakeFromAny(BlockingCollection<T>[], out T, int)`  
`TryTakeFromAny(BlockingCollection<T>[], out T, Timespan)`  
`TryTakeFromAny(BlockingCollection<T>[], out T, CancellationToken)`

以这种方式组合集合有两种常见用途。第一种是当你有大量 `Task` 或项目生成率很高时。向集合添加和从集合取出涉及同步，如果对 `Add()` 或 `Take()` 的调用次数过多，可能会出现性能问题。第二种用途是当你希望将来自不同生产者的项目分开，但由同一组消费者进行处理时。清单 4-20 演示了这两种方法。

*清单 4-20. 使用多个 BlockingCollection 实例*

```
using System;
using System.Collections.Concurrent;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_20 {
    class Listing_20 {
        static void Main(string[] args) {

            // 创建一对阻塞集合
            // 用于传递字符串
            BlockingCollection<string> bc1 = new BlockingCollection<string>();
            BlockingCollection<string> bc2 = new BlockingCollection<string>();

            // 创建另一个阻塞集合
            // 用于传递整数
            BlockingCollection<string> bc3 = new BlockingCollection<string>();

            // 创建两个阻塞集合数组
            BlockingCollection<string>[] bc1and2 = {bc1, bc2};
            BlockingCollection<string>[] bcAll = {bc1, bc2, bc3};

            // 创建一个取消令牌源
            CancellationTokenSource tokenSource = new CancellationTokenSource();

            // 创建第一组生产者
            for (int i = 0; i < 5; i++) {
                Task.Factory.StartNew(() => {
                    while (!tokenSource.IsCancellationRequested) {
                        // 编写消息
                        string message
                            = String.Format("来自任务 {0} 的消息", Task.CurrentId);
                        // 将消息添加到任一集合
                        BlockingCollection<string>.AddToAny(bc1and2,
                            message, tokenSource.Token);
                        // 使任务休眠
                        tokenSource.Token.WaitHandle.WaitOne(1000);
                    }
                }, tokenSource.Token);
            }

            // 创建第二组生产者
            for (int i = 0; i < 3; i++) {
                Task.Factory.StartNew(() => {
                    while (!tokenSource.IsCancellationRequested) {
                        // 编写警告
                        string warning
                            = String.Format("来自任务 {0} 的警告", Task.CurrentId);
                        // 将警告添加到 bc3 集合
                        bc3.Add(warning, tokenSource.Token);
                        // 使任务休眠 500 毫秒
                        tokenSource.Token.WaitHandle.WaitOne(500);
                    }
                }, tokenSource.Token);
            }

            // 创建消费者
            for (int i = 0; i < 2; i++) {
                Task consumer = Task.Factory.StartNew(() => {
                    string item;
                    while (!tokenSource.IsCancellationRequested) {
```


## 使用自定义任务调度器

*任务调度器*是任务与线程交汇的关键点，它负责分配线程来执行你的`Task`，并决定有多少`Task`可以并行执行以及它们的执行顺序。

如第 1 章所述，TPL 是建立在经典线程特性基础之上的，要构建自定义调度器，你必须理解这些特性。本书不会详细解释经典特性，但我会展示如何利用它们创建自定义调度器。

这是一个高级主题，如果你不了解经典线程用法或无法理解本节内容，也无需担心。你可以跳过本节，仍然能够编写出高效的并行程序，因为 .NET Framework 的默认调度器非常精良。事实上，我的建议是使用默认调度器，而不是实现自定义替代方案。虽然自定义调度器可能为你的程序带来微小的性能提升，但默认调度器已经足够强大，任何性能增益都可能是边际性的，并且需要针对应用程序部署的每个平台进行测试和维护，这可能会抵消其优势。

## 创建自定义调度器

自定义任务调度器派生自 `System.Threading.Tasks.TaskScheduler` 类。表 4-15 描述了 `TaskScheduler` 类的关键成员，其中最重要的成员是 `QueueTask()` 和 `TryExecuteTask()` 方法。

*表 4-15. TaskScheduler 类的关键成员*

| 成员 | 描述 |
|--------|-------------|
| `QueueTask()` | 当创建了一个需要执行的 `Task` 时，TPL 会调用此方法。 |
| `TryExecuteTask()` | 调度器调用此方法以（同步）执行先前通过 `QueueTask()` 方法传递给调度器的 `Task`。如果该 `Task` 正在执行或已执行完毕，则不会执行。如果任务被执行，则返回 `true`。 |
| `TryExecuteTaskInLine()` | TPL 调用此方法请求内联执行一个 `Task`，如果调度器执行了该 `Task` 则返回 `true`，否则返回 `false`。 |
| `GetScheduledTasks()` | 此方法返回等待执行的 `Task` 枚举。 |
| `TryDequeue()` | 尝试从队列中移除一个 `Task`，如果移除成功则返回 `true`。 |
| `Current` | 静态属性，返回当前 `Task` 的 `TaskScheduler`。如果在 `Task` 外部调用，则返回 `Default` 属性的值。 |
| `Default` | 此静态属性返回默认的 TPL `TaskScheduler`。 |
| `MaximumConcurrencyLevel` | 此方法返回调度器可并行执行的最大 `Task` 数量。 |
| `Id` | 返回调度器的唯一 `int` 标识符。 |
| `UnobservedTaskException` | 此静态事件可用于创建自定义异常升级策略；详见第 1 章。 |

当创建了一个新的 `Task` 并准备执行时，TPL 会调用 `QueueTask()` 方法。当你的自定义调度器准备好执行一个 `Task` 时，你需要调用 `TryExecuteTask()` 方法。

任务调度器的目的是实现某种策略，该策略决定了从 `Task` 通过 `QueueTask()` 到达，到通过 `TryExecuteTask()` 执行之间的处理逻辑。

任务调度器使用一个集合来存储通过 `QueueTask()` 方法从 TPL 到达的 `Task`。一个或多个 `System.Threading.Thread` 会轮询该集合以查找 `Task`，如果发现有等待的任务，线程会从集合中取出该 `Task`，并使用 `TryExecuteTask()` 方法执行它。

任务调度器的实现设计决定了有多少线程可用于执行排队的 `Task`，而集合的类型则决定了 `Task` 的执行顺序。

例如，使用队列意味着任务按到达顺序执行，而使用栈则意味着最近到达的 `Task` 将优先执行。

你无需担心执行 `Task`、处理异常或取消、查找延续任务或子 `Task` 等细节——所有这些都由 `TryExecuteTask()` 方法处理。你只需编写将 `Task` 映射到将调用 `TryExecuteTask()` 的 `Thread` 的代码。

清单 4-21 展示了一个简单的自定义任务调度器，我们将其命名为 `CustomScheduler`。一个 `BlockingCollection` 用于存储排队的 `Task`，默认构造函数被调用，它会创建一个无界的 `BlockingCollection` 实例，该实例使用 `ConcurrentQueue` 来存储项。`CustomScheduler` 构造函数接受一个 `int` 参数，该参数定义了任务调度器一次可以执行多少个 `Task`——即我们调度器的*最大并发度*。

我们创建与最大并发度相等数量的 `Thread`。这些 `Thread` 调用 `BlockingCollection` 的 `GetConsumingEnumerable()` 方法，并将生成的 `IEnumerable` 作为 `foreach` 循环的基础。`GetConsumingEnumerable()` 方法返回一个 `IEnumerable`，它会阻塞，直到有项可从 `BlockingCollection` 中取出，或者集合完成（调用了 `CompleteAdding()` 方法且集合中无项）。当从 `BlockingCollection` 中取出一个 `Task` 时，`Thread` 会调用 `TryExecuteTask()` 方法。

```
// 从任意集合中取出一个项
int bcid = BlockingCollection<string>.TakeFromAny(bcAll, out item, tokenSource.Token);

// 将项输出到控制台
Console.WriteLine("来自集合 {0}: {1}", bcid, item);

}, tokenSource.Token);

// 提示用户按回车键
Console.WriteLine("按回车键取消任务");
Console.ReadLine();

// 取消令牌
tokenSource.Cancel();

// 等待输入后退出
Console.WriteLine("按回车键结束");
Console.ReadLine();
```

此示例中使用了三个 `BlockingCollection`：其中两个被一组生产者使用（模拟发送消息），第三个被另一组生产者使用（模拟发送警告）。

前两个 `BlockingCollection` 被消息生产者视为一个整体。项通过静态方法 `BlockingCollection<string>.AddToAny()` 添加。此方法接受一个 `BlockingCollection` 数组，并依次检查哪个集合可以立即接受项。请注意，`AddToAny()` 方法仅适用于强类型实例的 `BlockingCollection`。因此，你必须调用 `BlockingCollection<T>.AddToAny()` 而不是 `BlockingCollection.AddToAny()`，*并且*不能将不同类型的 `BlockingCollection` 实例视为一个整体。

消费者通过调用静态方法 `BlockingCollection<string>.TakeFromAny()` 将三个 `BlockingCollection` 视为一个整体，该方法从第一个有可用项的集合中返回一个项。通过这种方式，消费者能够从两组生产者那里接收可用的项。

> **注意** 当 `BlockingCollection` 被当作一个整体处理时，无法保证从中取出项的顺序。



由于 `TryExecuteTask()` 在 `Task` 执行期间会阻塞，因此 `Thread` 的数量限制了可同时执行的 `Task` 数量。每个 `Thread` 要么处于空闲状态（等待队列中出现新的 `Task`），要么处于忙碌状态（正在执行某个 `Task`）。当所有 `Thread` 都忙碌时，新的 `Task` 会留在 `BlockingCollection` 中，直到某个 `Thread` 再次变为空闲。`Thread` 在 `CustomScheduler` 实例创建时被创建并启动，但在使用 `QueueTask()` 方法调度 `Task` 之前，它们不会执行任何操作。

我们的 `QueueTask()` 实现会检查传入的 `Task`，因为该方法的参数是通过 `TaskCreationOptions.LongRunning` 枚举值创建的。你可能还记得第 2 章中提到，该值表示一个预期需要长时间运行才能完成（或者可能永远无法完成）的 `Task`。使用创建值是可选的，但它能让任务调度器的工作更简单。

一个长时间运行的 `Task` 会占用我的一个执行 `Thread`，从而有效降低我们调度器的最大并发度。如果我们精心计算出需要，比如说，四个 `Thread` 来为程序获得最佳性能，但最终却因为一个 `Thread` 被长时间运行的 `Task` 占用而只剩下三个 `Thread`，那么我们将无法获得预期的行为。

为了避免这个问题，我们会检查 `LongRunning` 值，如果使用了该值，我们会创建一个专用的 `Thread` 来执行该 `Task`。如果未使用 `LongRunning` 值，我们会将该 `Task` 添加到 `BlockingCollection` 中，以便它能够被我们的一个常规 `Thread` 拾取并处理。

> **注意** 清单 4-21 中的代码不能独立执行。有关如何使用清单 4-21 中的自定义调度器的示例，请参见清单 4-22。

*清单 4-21\. 自定义任务调度器*

```
using System;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_21 {
    public class CustomScheduler: TaskScheduler, IDisposable {
        private BlockingCollection<Task> taskQueue;
        private Thread[] threads;

        public CustomScheduler(int concurrency) {
            // 初始化集合和线程数组
            taskQueue = new BlockingCollection<Task>();
            threads = new Thread[concurrency];
            // 创建并启动线程
            for (int i = 0; i < threads.Length; i++) {
                (threads[i] = new Thread(() => {
                    // 当阻塞集合未完成时循环，并尝试执行下一个任务
                    foreach (Task t in taskQueue.GetConsumingEnumerable()) {
                        TryExecuteTask(t);
                    }
                })).Start();
            }
        }

        protected override void QueueTask(Task task) {
            if (task.CreationOptions.HasFlag(TaskCreationOptions.LongRunning)) {
                // 创建一个专用线程来执行此任务
                new Thread(() => {
                    TryExecuteTask(task);
                }).Start();
            } else {
                // 将任务添加到队列
                taskQueue.Add(task);
            }
        }

        protected override bool TryExecuteTaskInline(Task task,
            bool taskWasPreviouslyQueued) {
            // 仅当执行线程属于此调度器时才允许内联执行
            if (threads.Contains(Thread.CurrentThread)) {
                return TryExecuteTask(task);
            } else {
                return false;
            }
        }

        public override int MaximumConcurrencyLevel {
            get {
                return threads.Length;
            }
        }

        protected override IEnumerable<Task> GetScheduledTasks() {
            return taskQueue.ToArray();
        }

        public void Dispose() {
            // 将集合标记为完成
            taskQueue.CompleteAdding();
            // 等待每个线程完成
            foreach (Thread t in threads) {
                t.Join();
            }
        }
    }
}
```

`CustomScheduler` 构造函数和 `QueueTask()` 方法处理了大部分调度工作，但它们并非实现 `TaskScheduler` 所需的唯一成员。

当一个正在执行的 `Task` 对另一个 `Task` 调用 `Wait()` 时，TPL 会调用 `TryExecuteTaskInline()` 方法。与其等待第二个 `Task` 到达队列头部再执行（这可能需要一段时间），TPL 会询问调度器是否允许第二个 `Task` 插队并立即执行。这被称为*内联执行*，以这种方式执行的 `Task` 被称为*隐式内联*。如果一个 `Task` 对另一个 `Task` 调用 `RunSynchronously()`，也会调用 `TryExecuteTaskInline()`。第二个任务被称为*显式内联*。

`TryExecuteTaskInline()` 的参数是 TPL 想要插队的 `Task`，以及一个 `bool` 值，指示该 `Task` 是否已经传递给 `QueueTask()` 方法。对于隐式内联的 `Task`，该布尔值为 `true`；对于显式内联的 `Task`，该值为 `false`。调度器并非必须执行该 `Task`，但通过改变 `Task` 的执行顺序，使其按照需要的顺序而非创建的顺序执行，可以提高性能。

在清单 4-21 中，当请求来自我们的某个调度器 `Thread` 时，我们允许内联执行，否则不允许。例如，当主应用程序线程调用 `Task.Wait()` 时，该 `Task` 不会被内联；相反，它会被放入队列并按常规顺序处理。

如果一个 `Task` 已经传递给 `QueueTask()` 方法，之后又被请求内联执行，你不需要将其从调度器队列中移除。`TryExecuteTask()` 方法仅会在 `Task` 尚未运行或尚未运行过时执行它，因此该 `Task` 只会被执行一次。

> **提示** 除了提高性能，内联执行还可用于避免任务调度器的一个常见问题。详情请参见本章末尾的“常见问题及其原因”部分。

`MaximumConcurrencyLevel` 属性报告将并行执行的最大 `Task` 数量。在我们的示例中，这是创建的 `Thread` 数量。`GetScheduledTasks()` 方法返回队列中待处理 `Task` 的列表，我们在清单 4-21 中通过调用 `BlockingCollection.ToArray()` 方法来处理它。

清单 4-21 中的最后一个方法是 `Dispose()`。它通过调用 `CompleteAdding()` 来完成集合，这会导致当队列中的所有 `Task` 都执行完毕后，`Thread` 结束。我们使用 `Join()` 方法等待每个 `Thread`。

清单 4-21 中的调度器对于演示如何编写自定义调度器很有用，但除此之外作用不大。你当然不应该将其用于你的并行程序。虽然 `CustomScheduler` 可用，但它不具备获得最佳性能所需的任何高级特性；特别是，它不关注 `Task` 之间的关系，并且当所有 `Thread` 都忙碌时，它不会改变有效并发度。

## 使用自定义调度器

当你调度一个 `Task` 时，无论是通过显式调用 `Start()` 方法，还是隐式调用 `Task.Factory.StartNew()`，TPL 都会将该 `Task` 传递给由静态属性 `TaskScheduler.Current` 返回的调度器。



`TaskScheduler.Current`返回默认的 TPL 调度器（如果在`Task`外部调用）。如果该属性在`Task`内部调用，则返回调用所在`Task`的调度器。这意味着一旦你使用自定义调度器调度了一个`Task`，你在该任务主体中创建的任何新`Task`都将使用同一个自定义调度器进行调度。

你可以指定 TPL 应为某个`Task`使用的调度器。所有允许你调度`Task`的方法（`Task.Start()`、`Task.Factory.StartNew()`、`Task.ContinueWith()`、`Task.Factory.ContinueWhenAll()`等）都有一个允许你指定调度器的版本，该调度器可以是自定义调度器或 TPL 默认调度器。清单 4-22 演示了如何控制其中一些方法所使用的调度器。

*清单 4-22. 使用自定义调度器*

```
using System;
using System.Threading;
using System.Threading.Tasks;
using Listing_21;
```

```
namespace Listing_22 {
    class Listing_22 {
        static void Main(string[] args) {
            // 获取系统的处理器数量
            int procCount = System.Environment.ProcessorCount;

            // 创建一个自定义调度器
            CustomScheduler scheduler = new CustomScheduler(procCount);

            Console.WriteLine("自定义调度器 ID: {0}", scheduler.Id);
            Console.WriteLine("默认调度器 ID: {0}", TaskScheduler.Default.Id);

            // 创建一个取消令牌源
            CancellationTokenSource tokenSource = new CancellationTokenSource();

            // 创建一个任务
            Task task1 = new Task(() => {
                Console.WriteLine("任务 {0} 由调度器 {1} 执行",
                    Task.CurrentId, TaskScheduler.Current.Id);

                // 创建一个子任务 - 这将使用与其父任务相同的调度器
                Task.Factory.StartNew(() => {
                    Console.WriteLine("任务 {0} 由调度器 {1} 执行",
                        Task.CurrentId, TaskScheduler.Current.Id);
                });

                // 创建一个子任务并指定默认调度器
                Task.Factory.StartNew(() => {
                    Console.WriteLine("任务 {0} 由调度器 {1} 执行",
                        Task.CurrentId, TaskScheduler.Current.Id);
                }, tokenSource.Token, TaskCreationOptions.None, TaskScheduler.Default);
            });

            // 使用自定义调度器启动任务
            task1.Start(scheduler);

            // 创建一个延续任务 - 这将使用默认调度器
            task1.ContinueWith(antecedent => {
                Console.WriteLine("任务 {0} 由调度器 {1} 执行",
                    Task.CurrentId, TaskScheduler.Current.Id);
            });

            // 使用自定义调度器创建一个延续任务
            task1.ContinueWith(antecedent => {
                Console.WriteLine("任务 {0} 由调度器 {1} 执行",
                    Task.CurrentId, TaskScheduler.Current.Id);
            }, scheduler);
        }
    }
}
```

## 常见问题及其原因

成功协调`Task`需要深思熟虑和细心，错误是常见的。本节描述并演示了一些最常见的问题，希望你能更快速地确定问题出现时的原因。

### 不一致/未检查的取消

取消令牌用于创建前驱`Task`，但未用于延续任务。延续任务仍然被调度，这会导致意外结果，并通常导致未处理的异常。

#### 解决方案

要么使用`Task.Status`属性检查前驱任务的状态，要么使用与前驱任务相同的`CancellationTokenSource`的令牌创建前驱任务（在这种情况下，延续任务不会被执行）。

#### 示例

以下示例创建了一个`Task`，该任务会等待其创建时使用的`CancellationToken`被取消。创建了三个延续任务。第一个延续任务指出了不使用取消令牌且不检查前驱任务状态的问题；读取了前驱任务的`Result`属性，这导致延续`Task`抛出一个未处理的异常。第二个延续任务使用了与其前驱任务相同的取消令牌源，因此当前驱任务被取消时它不会被执行。第三个延续任务检查了前驱任务的状态，并且仅当前驱任务未被取消时才读取`Result`属性。

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Inconsistent_Cancellation {
    class Inconsistent_Cancellation {
        static void Main(string[] args) {
            // 创建一个令牌源
            CancellationTokenSource tokenSource
                = new CancellationTokenSource();

            // 创建前驱任务
            Task<int> task1 = new Task<int>(() => {
                // 等待令牌被取消
                tokenSource.Token.WaitHandle.WaitOne();

                // 抛出取消异常
                tokenSource.Token.ThrowIfCancellationRequested();

                // 返回结果 - 这段代码永远不会执行，
                // 但为了满足编译器要求而存在
                return 100;
            }, tokenSource.Token);

            // 创建一个延续任务
            // *** 错误代码 ***
            Task task2 = task1.ContinueWith((Task<int> antecedent) => {
                // 未检查任务状态就直接读取前驱任务结果
                Console.WriteLine("前驱任务结果: {0}", antecedent.Result);
            });

            // 创建一个延续任务，但使用令牌
            Task task3 = task1.ContinueWith((Task<int> antecedent) => {
                // 此任务永远不会被执行
            }, tokenSource.Token);

            // 创建一个检查前驱任务状态的延续任务
            Task task4 = task1.ContinueWith((Task<int> antecedent) => {
                if (antecedent.Status == TaskStatus.Canceled) {
                    Console.WriteLine("前驱任务已取消");
                } else {
                    Console.WriteLine("前驱任务结果: {0}", antecedent.Result);
                }
            });

            // 提示用户并取消令牌
            Console.WriteLine("按回车键取消令牌");
            Console.ReadLine();
            tokenSource.Cancel();

            // 等待输入后退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

### 假设任意对一延续任务的状态

`Task.WaitAny()`方法会在其中一个前驱任务完成时触发延续`Task`，但完成可能包括取消或抛出异常。一个常见问题是延续`Task`没有检查前驱任务的状态。

#### 解决方案

这个问题是前一个问题的变体，解决方案类似。检查触发延续任务的前驱任务是否已正常完成，并使用共同的取消令牌源。

#### 示例

以下示例确保一个已取消的`Task`是一个多对一延续任务的前驱任务，该延续任务在未检查前驱任务状态的情况下读取了`Result`属性。这导致了一个未处理的异常。

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Assuming_WaitAny_Status {
    class Assuming_WaitAny_Status {
        static void Main(string[] args) {
            // 创建一个取消令牌源
            CancellationTokenSource tokenSource
                = new CancellationTokenSource();

            Task<int>[] tasks = new Task<int>[2];

            tasks[0] = new Task<int>(() => {
                while (true) {
                    // 休眠
                    Thread.Sleep(100000);
                }
            });

            tasks[1] = new Task<int>(() => {
                // 等待令牌被取消
                tokenSource.Token.WaitHandle.WaitOne();

                // 抛出取消异常
                tokenSource.Token.ThrowIfCancellationRequested();
```



