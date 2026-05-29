# 第 3 章 ■ 共享数据

## 使用 `ConcurrentQueue`

```csharp
using System.Threading;
using System.Threading.Tasks;

namespace Listing_18 {
    class Listing_18 {
        static void Main(string[] args) {
            // 创建一个共享集合
            ConcurrentQueue<int> sharedQueue = new ConcurrentQueue<int>();

            // 向集合中添加待处理项
            for (int i = 0; i < 1000; i++) {
                sharedQueue.Enqueue(i);
            }

            // 定义已处理项的计数器
            int itemCount = 0;

            // 创建任务来处理列表
            Task[] tasks = new Task[10];
            for (int i = 0; i < tasks.Length; i++) {
                // 创建新任务
                tasks[i] = new Task(() => {
                    while (sharedQueue.Count > 0) {
                        // 定义出队请求的变量
                        int queueElement;
                        // 从队列中取出一个项
                        bool gotElement = sharedQueue.TryDequeue(out queueElement);
                        // 增加已处理项的计数
                        if (gotElement) {
                            Interlocked.Increment(ref itemCount);
                        }
                    }
                });
                // 启动新任务
                tasks[i].Start();
            }

            // 等待所有任务完成
            Task.WaitAll(tasks);

            // 报告已处理项的数量
            Console.WriteLine("已处理项数: {0}", itemCount);

            // 等待输入后退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

`TryDequeue()`和`TryPeek()`方法强制你为可能的失败编写代码，即当没有数据项可用时的情况。清单 3-18 通过读取`Count`属性来检查队列中是否有项。然而，我们不能假设在执行`TryDequeue()`调用时仍然有项，因此我们必须检查`TryDequeue()`返回的`bool`结果，以确定是否收到了要处理的数据。表 3-6 描述了`ConcurrentQueue`类的关键成员。

**表 3-6. `System.Collections.Concurrent.ConcurrentQueue`的关键成员**

| 成员 | 描述 |
|------|------|
| `Enqueue(T)` | 将类型为`T`的项添加到队列。 |
| `TryPeek(out T)` | 尝试从队列头部返回一个元素而不移除它。如果返回了数据项则返回`true`。元素被设置为`out`参数。 |
| `TryDequeue(out T)` | 尝试从队列头部移除并返回一个元素。如果返回了数据项则返回`true`。元素被设置为`out`参数。 |

## `ConcurrentStack`

`System.Collections.Concurrent.ConcurrentStack`类实现了后进先出（LIFO）队列——从队列中取出项会返回最近添加的项。使用`Push()`和`PushRange()`方法向栈中添加项，使用`TryPeek()`、`TryPop()`和`TryPopRange()`方法检查并检索项。清单 3-19 演示了`ConcurrentStack`集合的使用。

**清单 3-19. 使用`ConcurrentStack`类**

```csharp
using System;
using System.Collections.Concurrent;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_19 {
    class Listing_19 {
        static void Main(string[] args) {
            // 创建一个共享集合
            ConcurrentStack<int> sharedStack = new ConcurrentStack<int>();

            // 向集合中添加待处理项
            for (int i = 0; i < 1000; i++) {
                sharedStack.Push(i);
            }

            // 定义已处理项的计数器
            int itemCount = 0;

            // 创建任务来处理列表
            Task[] tasks = new Task[10];
            for (int i = 0; i < tasks.Length; i++) {
                // 创建新任务
                tasks[i] = new Task(() => {
                    while (sharedStack.Count > 0) {
                        // 定义出队请求的变量
                        int queueElement;
                        // 从队列中取出一个项
                        bool gotElement = sharedStack.TryPop(out queueElement);
                        // 增加已处理项的计数
                        if (gotElement) {
                            Interlocked.Increment(ref itemCount);
                        }
                    }
                });
                // 启动新任务
                tasks[i].Start();
            }

            // 等待所有任务完成
            Task.WaitAll(tasks);

            // 报告已处理的项目数量
            Console.WriteLine("已处理项目数: {0}", itemCount);

            // 等待输入后再退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

表 3-7 描述了 `ConcurrentStack` 类的关键成员。

**表 3-7. `System.Collections.Concurrent.ConcurrentStack`的关键成员**

| 成员 | 描述 |
| --- | --- |
| `Push(T)` | 在栈顶插入一个元素。 |
| `PushRange(T[])` | 在栈顶插入多个元素。 |
| `PushRange(T[], int, int)` | |
| `TryPeek(out T)` | 尝试从栈顶返回一个元素，但不移除它。如果返回了数据项，则返回 `true`。 |
| `TryPop(out T)` | 尝试从栈顶移除并返回一个元素。如果返回了数据项，则返回 `true`。 |
| `TryPopRange(out T[])` | 尝试从栈顶移除并返回多个元素。返回已返回的数据项数量。 |
| `TryPopRange(out T[], int, int)` | |

## `ConcurrentBag`

`ConcurrentBag` 类实现了一个无序集合，即添加项目的顺序不保证返回项目的顺序。项目通过 `Add()` 方法添加，通过 `TryTake()` 方法从集合中返回并移除，通过 `TryPeek()` 方法返回但不移除。清单 3-20 演示了 `ConcurrentBag` 集合的使用。

**清单 3-20. 使用 `ConcurrentBag` 类**

```csharp
using System;
using System.Collections.Concurrent;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_20 {
    class Listing_20 {
        static void Main(string[] args) {

            // 创建一个共享集合
            ConcurrentBag<int> sharedBag = new ConcurrentBag<int>();

            // 用待处理项目填充集合
            for (int i = 0; i < 1000; i++) {
                sharedBag.Add(i);
            }

            // 定义一个已处理项目数量的计数器
            int itemCount = 0;

            // 创建任务来处理列表
            Task[] tasks = new Task[10];
            for (int i = 0; i < tasks.Length; i++) {
                // 创建新任务
                tasks[i] = new Task(() => {
                    while (sharedBag.Count > 0) {
                        // 定义出队请求的变量
                        int queueElement;
                        // 从队列中取出一个项目
                        bool gotElement = sharedBag.TryTake(out queueElement);
                        // 增加已处理项目的计数
                        if (gotElement) {
                            Interlocked.Increment(ref itemCount);
                        }
                    }
                });
                // 启动新任务
                tasks[i].Start();
            }

            // 等待所有任务完成
            Task.WaitAll(tasks);

            // 报告已处理的项目数量
            Console.WriteLine("已处理项目数: {0}", itemCount);

            // 等待输入后再退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

表 3-8 描述了 `ConcurrentBag` 类的关键成员。

*表 3-8. `System.Collections.Concurrent.ConcurrentBag` 的关键成员*

| 成员 | 描述 |
| --- | --- |
| `Add(T)` | 向集合中添加一个元素。 |
| `TryPeek(out T)` | 尝试从集合中返回一个元素，但不移除它。如果返回了数据项，则返回 `true`。 |
| `TryTake(out T)` | 尝试从集合中移除并返回一个元素。如果返回了数据项，则返回 `true`。 |

### ConcurrentDictionary

`ConcurrentDictionary` 类实现了一个键值对集合。与 `System.Collections.Concurrent` 命名空间中的其他集合类一样，`ConcurrentDictionary` 提供了名称以 `Try` 开头的方法，如果操作成功，则返回 `bool` 结果。表 3-9 描述了 `ConcurrentDictionary` 类的关键成员。

[www.it-ebooks.info](http://www.it-ebooks.info/)