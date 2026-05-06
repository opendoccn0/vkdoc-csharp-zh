# 第 8 章 ■ 常见并行算法

鉴于缓存的全部意义在于最小化函数的使用，这个结果可能是不理想的。

问题存在于从请求一个不存在的键值对到该键值对的条目存在于集合中这段时间内。使用`Lazy<TValue>`是一种减少（但不能消除）重复工厂函数调用可能性的技巧。与其直接调用昂贵的工厂函数，不如创建一个`Lazy`值，该值将在键值对添加到集合后调用昂贵的工厂函数。这样做的效果是限制了不存在键值对的时间。`Lazy`值对于并行使用是安全的，并且无论读取`Value`属性多少次，都只会被初始化一次。

## 代码

以下代码实现了`Lazy`值解决方案：

```csharp
using System;
using System.Collections.Concurrent;

namespace Parallel_Cache {
    class Parallel_Cache<TKey,TValue> {
        private ConcurrentDictionary<TKey, Lazy<TValue>> dictionary;
        private Func<TKey, TValue> valueFactory;

        public Parallel_Cache(Func<TKey, TValue> factory) {
            // 设置工厂实例变量
            valueFactory = factory;
            // 初始化字典
            dictionary = new ConcurrentDictionary<TKey,Lazy<TValue>>();
        }

        public TValue GetValue(TKey key) {
            return dictionary.GetOrAdd(key,
                new Lazy<TValue>(() => valueFactory(key))).Value;
        }
    }
}
```

## 使用代码

以下代码创建了一组`Task`，每个任务都从缓存中请求相同的值集合。工厂函数只是对键的值进行平方运算。

```csharp
using System;
using System.Threading.Tasks;

namespace Parallel_Cache {
    class Use_Parallel_Cache {
        static void Main(string[] args) {
            // 创建缓存
            Parallel_Cache<int, double> cache
                = new Parallel_Cache<int, double>(key => {
                    Console.WriteLine("Created value for key {0}", key);
                    return Math.Pow(key, 2);
                });

            for (int i = 0; i < 10; i++) {
                Task.Factory.StartNew(() => {
                    for (int j = 0; j < 20; j++) {
                        Console.WriteLine(
                            "Task {0} got value {1} for key {2}",
                            Task.CurrentId, cache.GetValue(j), j);
                    }
                });
            }

            // 等待输入后退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

## 使用并行映射和规约

本节中的解决方案解决了映射和规约中的常见情况。

## 使用并行映射

映射与投影相同，你在第 6 章中已经看到过。每个源值都被映射（或投影）到一个结果值——这使用 PLINQ 非常容易实现。

## 代码

基本映射操作有无数种变体，其中最常见的一种是将每个源值映射到多个结果值。这可以通过将以下代码中的`Select()`方法替换为`SelectMany()`来实现。

```csharp
using System;
using System.Linq;

namespace Parallel_Map {
    class Parallel_Map {
        public static TOutput[] ParallelMap<TInput, TOutput>(
            Func<TInput, TOutput> mapFunction,
            TInput[] input) {

            return input
                .AsParallel()
                .AsOrdered()
                .Select(value => mapFunction(value))
                .ToArray();
        }
    }
}
```

## 使用代码

以下示例将一个整数数组映射到它们的平方：

```csharp
using System;
using System.Linq;

namespace Parallel_Map {
    class Use_Parallel_Map {
        static void Main(string[] args) {
            // 创建源数据
            int[] sourceData = Enumerable.Range(0, 100).ToArray();

            // 定义映射函数
            Func<int, double> mapFunction = value => Math.Pow(value, 2);

            // 映射源数据
            double[] resultData
        }
    }
}
```



