# 第 8 章 ■ 常见并行算法

```csharp
            // 返回一个基于复合函数的新管道
            return new Pipeline<TInput, TNewOutput>(compositeFunction);
        }

        public void AddValue(TInput value, Action<TInput, TOutput> callback) {
```



```csharp
// 将值添加到队列中进行处理
valueQueue.Add(new ValueCallBackWrapper {
    Value = value, Callback = callback
});
}

public void StartProcessing() {
    // 初始化集合
    valueQueue = new BlockingCollection<ValueCallBackWrapper>();
    // 创建一个并行循环来消费
    // 集合中的项
    Task.Factory.StartNew(() => {
        Parallel.ForEach(
            valueQueue.GetConsumingEnumerable(),
            wrapper => {
                wrapper.Callback(
                    wrapper.Value,
                    pipelineFunction(wrapper.Value));
            });
    });
}

public void StopProcessing() {
    // 通知集合不再添加新值
    valueQueue.CompleteAdding();
}

private class ValueCallBackWrapper {
    public TInput Value;
    public Action<TInput, TOutput> Callback;
}

}
}
```

## 使用代码

以下代码定义了三个非常简单的函数，并通过一个`Pipeline`将它们串联起来。生成连续的值并放入管道中，同时附带一个回调函数，该函数过滤结果并将选定的值输出到`Console`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 8 章 ■ 常见并行算法

```csharp
using System;

namespace Pipeline {
    class Use_Pipleline {
        static void Main(string[] args) {
            // 创建一组我们希望串联在一起的函数
            Func<int, double> func1 = (input => Math.Pow(input, 2));
            Func<double, double> func2 = (input => input / 2);
            Func<double, bool> func3 = (input => input % 2 == 0 && input > 100);

            // 定义一个回调函数
            Action<int, bool> callback = (input, output) => {
                if (output) {
                    Console.WriteLine("找到值 {0}，结果为 {1}", input, output);
                }
            };

            // 创建管道
            Pipeline<int, bool> pipe = new Pipeline<int, double>(func1)
                .AddFunction(func2)
                .AddFunction(func3);

            // 启动管道
            pipe.StartProcessing();

            // 生成值并将其推入管道
            for (int i = 0; i < 1000; i++) {
                Console.WriteLine("已添加值 {0}", i);
                pipe.AddValue(i, callback);
            }

            // 停止管道
            pipe.StopProcessing();

            // 退出前等待输入
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

