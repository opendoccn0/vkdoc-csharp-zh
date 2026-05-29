# 第 4 章 ■ 协调任务

```csharp
class Trying_To_Take_Concurrently {
    static void Main(string[] args) {

        // 创建一个阻塞集合
        BlockingCollection<int> blockingCollection
            = new BlockingCollection<int>();

        // 创建并启动一个生产者
        Task.Factory.StartNew(() => {
            // 向集合中添加项目
            for (int i = 0; i < 1000; i++) {
                blockingCollection.Add(i);
            }
            // 将集合标记为已完成
            blockingCollection.CompleteAdding();
        });

        // 创建并启动一个消费者
        Task.Factory.StartNew(() => {
            while (!blockingCollection.IsCompleted) {
                // 从集合中取出一个项目
                int item = blockingCollection.Take();
                // 打印项目
                Console.WriteLine("项目 {0}", item);
            }
        });

        // 等待输入后退出
        Console.WriteLine("按回车键结束");
        Console.ReadLine();
    }
}
```

### 在生产中重用对象

C# 中一种常用的优化方式是重用对象。这样做是为了避免创建新实例以及随后释放实例的开销。当这种技术应用于从 `BlockingCollection` 中取出项目的消费者时不会产生问题，但应用于生产者时则不安全。这样做会反复将同一个实例添加到集合中，并且每次生产者更改对象的字段时，该更改都会应用于集合中当前所有未处理的引用。

#### 解决方案

不要在生产者中重用对象。

#### 示例

以下示例展示了在生产中重用对象如何导致消费者出现异常行为：

166

[www.it-ebooks.info](http://www.it-ebooks.info/)