# 第 8 章 ■ 常见并行算法

```csharp
// 启动处理推测的任务
Task.Factory.StartNew(() => {
    Parallel.ForEach(queue.GetConsumingEnumerable(),
        new ParallelOptions { MaxDegreeOfParallelism = 2 },
        key => {
            // 枚举需要推测的键
            foreach (TKey specKey in speculatorFunction(key)) {
                TValue res = dictionary.GetOrAdd(
                    specKey,
                    new Lazy<TValue>(() => factory(specKey))).Value;
            }
        });
});
}

public TValue GetValue(TKey key) {
    return dictionary.GetOrAdd(key,
        new Lazy<TValue>(() => factoryFunction(key))).Value;
}
}
}
```

## 使用代码

在以下代码中，`speculator`函数为给定键生成后续五个连续值。`factory`函数返回键值的平方。创建推测缓存实例，并为前 100 个整数值请求值。

```csharp
using System;
using System.Linq;

namespace Speculative_Cache {
    class Use_Speculative_Cache {
        static void Main(string[] args) {
            // 创建缓存的新实例
            Speculative_Cache<int, double> cache
                = new Speculative_Cache<int, double>(
                    key1 => {
                        Console.WriteLine("已为键 {0} 创建值", key1);
                        return Math.Pow(key1, 2);
                    },
                    key2 => Enumerable.Range(key2 + 1, 5).ToArray());

            // 从缓存请求一些值
            for (int i = 0; i < 100; i++) {
                double value = cache.GetValue(i);
                Console.WriteLine("键 {1} 的结果为 {0}", value, i);
            }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 8 章 ■ 常见并行算法

```csharp
            // 等待输入后退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

## 使用生产者和消费者

本节中的示例涵盖了解耦`Console`类和流水线函数。

### 解耦 Console 类

前一章提到，应避免在并行程序中使用`System.Console`类。`Console`类中的同步会影响应用程序的整体性能，而在尝试修复问题时添加`Console.WriteLine()`调用，实际上可能会改变程序中任务之间的交互，导致无法重现该问题。

话虽如此，每个人仍然在使用`System.Console`——包括我自己。承认并接受这一事实后，最佳折衷方案是使用解耦的控制台类，这是一种简单的生产者/消费者模式，允许`Task`以最小延迟将发往控制台的消息放入队列，并由单个消费者`Task`取出这些消息并写入。

## 代码

以下实现比实际需要更通用一些。队列中的项是向`Console`类写入消息的`System.Action`。你可以轻松调整此模型以根据需要执行其他类型的`Action`。

```csharp
using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

namespace Decoupled_Console {
    class Decoupled_Console {
        // 基于队列的阻塞集合
        private static BlockingCollection<Action> blockingQueue;

        // 处理控制台消息的任务
        private static Task messageWorker;

        static Decoupled_Console() {
            // 创建阻塞集合
            blockingQueue = new BlockingCollection<Action>();
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 8 章 ■ 常见并行算法

```csharp
            // 创建并启动工作线程任务
            messageWorker = Task.Factory.StartNew(() => {
```


```csharp
foreach (Action action in blockingQueue.GetConsumingEnumerable()) {
    // 调用该操作
    action.Invoke();
}
}, TaskCreationOptions.LongRunning);
}

public static void WriteLine(object value) {
    blockingQueue.Add(new Action(() =>
        Console.WriteLine(value)));
}

public static void WriteLine(string format, params object[] values) {
    blockingQueue.Add(new Action(() =>
        Console.WriteLine(format, values)));
}
}
}
```

## 使用代码

使用解耦控制台就像使用常规的 `Console` 类一样。以下代码启动多个 `Task`，每个任务都会写入若干条消息：

```csharp
using System;
using System.Threading.Tasks;

namespace Decoupled_Console {
    class Using_Decoupled_Console {
        static void Main(string[] args) {
            // 创建一组任务，每个任务都会写入消息
            for (int i = 0; i < 10; i++) {
                Task.Factory.StartNew(state => {
                    for (int j = 0; j < 10; j++) {
                        Decoupled_Console.WriteLine("来自任务 {0} 的消息", Task.CurrentId);
                    }
                }, i);
            }

            // 等待输入后再退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

