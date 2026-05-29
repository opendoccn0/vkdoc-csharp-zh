# 第 8 章 ■ 常见并行算法

## 投机缓存

*投机缓存*是对本章前面介绍的并行缓存的改进，它根据当前请求推测未来可能被请求的键。当准确预测后续请求时，缓存可以通过预先构建一组预计算值来提升性能。那些被计算但从未被请求的值则属于浪费的计算资源。

## 代码

以下实现将投机函数和工厂函数作为构造函数参数。当请求一个当前缓存中不存在的键时，该键会被放入一个队列中，以便在 `Parallel.ForEach` 循环中进行后台处理。处理时，投机函数会生成一个应被预计算的值的数组，如果这些值尚未存在于缓存中，则将其传递给工厂函数。

你会注意到再次使用了 `Lazy` 类型；这与原始并行缓存中的目的一样，是为了最小化对工厂函数的重复调用。

```csharp
using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

namespace Speculative_Cache {
    class Speculative_Cache<TKey, TValue> {
        private ConcurrentDictionary<TKey, Lazy<TValue>> dictionary;
        private BlockingCollection<TKey> queue;
        private Func<TKey, TKey[]> speculatorFunction;
        private Func<TKey, TValue> factoryFunction;

        public Speculative_Cache(Func<TKey, TValue> factory,
            Func<TKey, TKey[]> speculator) {
            // 设置投机函数实例变量
            speculatorFunction = speculator;
            // 初始化字典
            dictionary = new ConcurrentDictionary<TKey, Lazy<TValue>>();
            // 初始化队列
            queue = new BlockingCollection<TKey>();
            // 创建包装函数
            factoryFunction = (key => {
                // 调用工厂函数
                TValue value = factory(key);
                // 将键添加到推测队列
                queue.Add(key);
                // 返回结果
                return value;
            });
        }
    }
}
```

288

[www.it-ebooks.info](http://www.it-ebooks.info/)