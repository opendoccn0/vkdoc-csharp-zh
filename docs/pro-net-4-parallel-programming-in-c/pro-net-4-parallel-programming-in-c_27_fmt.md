# 第 4 章 ■ 协调任务

```csharp
Task.Factory.ContinueWhenAny(tasks, (Task<int> antecedent) => {
    Console.WriteLine("前驱任务的结果是 {0}", antecedent.Result);
});

// 启动任务
tasks[1].Start();
tasks[0].Start();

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

### 尝试并发取出

从 `BlockingCollection` 中消费项目时，一个常见问题是：当 `IsCompleted` 属性返回 `false` 时进入循环，并调用阻塞的 `Take()` 方法从集合中移除项目。这会产生潜在的竞态条件，例如：

- 没有待处理的项目。
- 消费者检查 `IsCompleted` 属性并得到 `false`。
- 生产者调用 `CompleteAdding()` 方法。
- 消费者调用 `Take()`。

此序列会导致抛出异常。在调用 `IsCompleted` 和 `Take()` 之间，生产者已完成集合，而尝试从已完成的集合中 `Take()` 会导致异常。

#### 解决方案

使用 `TryTake()` 方法。参见示例 4-19。

#### 示例

以下示例演示了竞态条件：

```csharp
using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

namespace Trying_To_Take_Concurrently {
```

[www.it-ebooks.info](http://www.it-ebooks.info/)