# 第 4 章 ■ 协调任务

```csharp
using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

namespace Reusing_Objects_in_Producers {

    class DataItem {
        public int Counter {
            get;
            set;
        }
    }

    class Reusing_Objects_in_Producers {
        static void Main(string[] args) {

            // 创建一个阻塞集合
            BlockingCollection<DataItem> blockingCollection
                = new BlockingCollection<DataItem>();

            // 创建并启动一个消费者
            Task consumer = Task.Factory.StartNew(() => {
                // 定义一个在循环中使用的数据项
                DataItem item;
                while (!blockingCollection.IsCompleted) {
                    if (blockingCollection.TryTake(out item)) {
                        Console.WriteLine("Item counter {0}", item.Counter);
                    }
                }
            });

            // 创建并启动一个生产者
            Task.Factory.StartNew(() => {
                // 创建一个在循环中使用的数据项
                DataItem item = new DataItem();
                for (int i = 0; i < 100; i++) {
                    // 设置数值
                    item.Counter = i;
                    // 将数据项添加到集合中
                    blockingCollection.Add(item);
                }
                // 标记集合已完成
                blockingCollection.CompleteAdding();
            });

            // 等待消费者完成
            consumer.Wait();

            // 等待输入后再退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 4 章 ■ 协调任务

### 将 `BlockingCollection` 用作 `IEnumerable`

`BlockingCollection` 类可与 `foreach` 循环配合使用，让消费者能够安全地从集合中取出数据项。不过，循环的输入必须是 `BlockingCollection.GetConsumingEnumerable` 方法的返回结果，而不是集合本身。

如果直接使用集合，那么当 `foreach` 循环在生产者向集合添加第一个数据项之前执行时，它会立即退出。`BlockingCollection` 类实现了 `IEnumerable<>` 接口，因此编译器不会对此问题报错。

#### 解决方案

要么使用 `IsComplete` 和 `TryTake()` 成员，要么确保 `foreach` 循环的枚举始终来自 `GetConsumingEnumerable()` 方法。

#### 示例

以下示例将数据项的生产延迟了 500 毫秒，以确保消费者在第一个数据项被添加到集合之前调用 `foreach`。消费者 `Task` 主体中的循环会直接返回，导致消费者不会处理后续添加到集合中的任何数据项。

```csharp
using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

namespace Using_BlockingCollection_as_IEnum {
    class Using_BlockingCollection_as_IEnum {
        static void Main(string[] args) {

            // 创建一个阻塞集合
            BlockingCollection<int> blockingCollection
                = new BlockingCollection<int>();

            // 创建并启动一个生产者
            Task.Factory.StartNew(() => {
                // 让生产者休眠
                System.Threading.Thread.Sleep(500);
                for (int i = 0; i < 100; i++) {
                    // 将数据项添加到集合中
                    blockingCollection.Add(i);
                }
                // 标记集合已完成
                blockingCollection.CompleteAdding();
            });

            // 创建并启动一个消费者
            Task consumer = Task.Factory.StartNew(() => {
                // 使用 foreach 循环消费阻塞集合
                foreach (int i in blockingCollection) {
                    Console.WriteLine("数据项 {0}", i);
                }
                Console.WriteLine("集合已完全消费");
            });

            // 等待消费者完成
            consumer.Wait();

            // 等待输入后再退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();

        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 4 章 ■ 协调任务

### 死锁的任务调度器

自定义任务调度器通常被设计为无法扩展可用线程数量。当 `Task` 依赖项的数量超过空闲线程数时，就会导致死锁。

#### 解决方案

任务调度器应允许内联执行，或者能够增加常规执行线程的数量，以应对复杂的等待关系。

#### 示例

以下示例展示了一个自定义任务调度器，它维护固定数量的线程，并且不允许内联执行。测试该调度器的代码会导致死锁，因为等待的 `Task` 数量超过了工作线程的数量。

```csharp
using System;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

namespace Deadlocked_Task_Scheduler {

    class Deadlocked_Task_Scheduler: TaskScheduler, IDisposable {
```