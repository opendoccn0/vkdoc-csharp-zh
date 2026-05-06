# 第 8 章 ■ 常见并行算法

## 创建管道

*管道*将一系列用于处理数据值的函数串联起来。一个函数的结果作为管道中下一个函数的输入——最终函数的结果就是整个管道的输出。

你可以简单地编写一个包含所有单个函数所代表转换的函数，但使用此处这类管道的好处在于灵活性。你可以轻松更改所使用的函数、调整它们的应用顺序，并根据需要重用基本逻辑。

## 代码

此版本是一个*解耦的*、*长期运行的管道*。*长期运行*意味着一旦我们创建实例并启动它，就可以在一段时间内持续输入值，这些值将通过链式函数进行处理。*解耦*意味着当我们添加一个值时，还需要提供一个回调函数，该回调将在值被所有函数处理完毕后被调用——`AddValue()` 方法在函数执行期间不会阻塞。

我们通过提供管道中所需的第一个函数来创建新实例。通过调用 `AddFunction()` 方法添加其他函数。此实现是强类型的，因此当我们向管道添加新函数时，输入类型必须与上一个函数的输出类型匹配。

添加完所有所需函数后，必须调用 `StartProcessing()` 方法。

这将创建底层集合，以及用于通过函数链收集和推送值的 `Task` 和 `Parallel.ForEach` 循环。我们通过调用 `StopProcessing()` 方法来关闭管道。

```csharp
using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

namespace Pipeline {
    class Pipeline<TInput, TOutput> {
        // 基于队列的阻塞集合
        private BlockingCollection<ValueCallBackWrapper> valueQueue;
        // 要使用的函数
        Func<TInput, TOutput> pipelineFunction;

        public Pipeline(Func<TInput, TOutput> function) {
            // 分配函数
            pipelineFunction = function;
        }

        public Pipeline<TInput, TNewOutput>
            AddFunction<TNewOutput>(Func<TOutput, TNewOutput> newfunction) {

            // 创建一个复合函数
            Func<TInput, TNewOutput> compositeFunction = (inputValue => {
                return newfunction(pipelineFunction(inputValue));
            });
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

