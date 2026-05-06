# 排版后的内容

`private BlockingCollection<Task> taskQueue;`

`private Thread[] threads;`

169

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 4 章 ■ 协调任务

`public Deadlocked_Task_Scheduler(int concurrency) {`

```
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
```

`protected override void QueueTask(Task task) {`

```
if (task.CreationOptions.HasFlag(TaskCreationOptions.LongRunning)) {
    // 创建一个专用线程来执行此任务
    new Thread(() => {
        TryExecuteTask(task);
    }).Start();
} else {
    // 将任务添加到队列
    taskQueue.Add(task);
}
```

`protected override bool TryExecuteTaskInline(Task task, bool taskWasPreviouslyQueued) {`

```
// 禁止所有内联执行
return false;
```

`public override int MaximumConcurrencyLevel {`

```
get {
    return threads.Length;
}
```

`protected override IEnumerable<Task> GetScheduledTasks() {`

```
return taskQueue.ToArray();
```

170

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 4 章 ■ 协调任务

`public void Dispose() {`

```
// 将集合标记为完成
taskQueue.CompleteAdding();

// 等待每个线程结束
foreach (Thread t in threads) {
    t.Join();
}
```

`}`

`class Test_Deadlocked_Task_Scheduler {`

```
static void Main(string[] args) {

    // 创建调度器
    Deadlocked_Task_Scheduler scheduler = new Deadlocked_Task_Scheduler(5);

    // 创建令牌源
    CancellationTokenSource tokenSource = new CancellationTokenSource();

    Task[] tasks = new Task[6];

    for (int i = 0; i < tasks.Length; i++) {
        tasks[i] = Task.Factory.StartNew((object stateObj) => {
            int index = (int)stateObj;
            if (index < tasks.Length - 1) {
                Console.WriteLine("任务 {0} 正在等待 {1}", index, index + 1);
                tasks[index + 1].Wait();
            }
            Console.WriteLine("任务 {0} 完成", index);
        }, i, tokenSource.Token, TaskCreationOptions.None, scheduler);
    }

    Task.WaitAll(tasks);
    Console.WriteLine("所有任务完成");

    // 等待输入后再退出
    Console.WriteLine("按回车键结束");
    Console.ReadLine();
}
```

`}`

`}`

171

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 4 章 ■ 协调任务

## 总结

在本章中，我们了解了如何利用 TPL 的基本构建块来创建复杂的并行程序。延续和子任务允许你将仅在满足条件时才执行的工作片段连接在一起。我们还探讨了一些更高级的同步技术。这些工具将反复使用，以确保代码的可预测执行。

本章还介绍了并行生产者/消费者模式，这是并行编程中最有用、最灵活的技术之一。掌握其用法将帮助你构建更可靠、性能更佳的应用程序。理解这种模式可能需要一些时间，但这是值得投入的。

最后，我们探讨了如何编写自定义调度器。我之所以包含这部分内容，是因为它很好地展示了 TPL 是如何构建在传统线程支持之上的。如果你不理解调度器的工作原理，或者对此不感兴趣，也不必担心。在大多数项目中，你极不可能需要编写自己的调度器。


