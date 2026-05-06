# 任务章节

`WaitingForChildrenToComplete`

关于此值的详细信息，请参阅第 4 章。

## 延迟执行任务

如果希望在首次需要结果时才并行执行某些工作，可以使用延迟任务执行，它结合了延迟变量初始化和 `Task<>.Factory.StartNew()` 方法。

延迟变量在需要时才会被初始化，这使你可以避免在不需要时进行潜在的高开销计算，或者完全避免为可能用不到的变量做无用功。

你可以将延迟变量与任务结合使用，创建一个直到读取延迟变量时才执行的任务。

清单 2-24 通过两个示例演示了延迟任务执行：第一个示例将任务主体定义为一个函数，然后用它创建延迟变量。第二个示例则用一条语句完成相同操作。我保留了第一个版本，因为当两部分分开创建时，代码更容易理解。

*清单 2-23. 延迟任务执行*

```
using System;
using System.Threading.Tasks;

namespace Listing_23 {
    class Listing_23 {
        static void Main(string[] args) {

            // 定义函数
            Func<string> taskBody = new Func<string>(() => {
                Console.WriteLine("任务主体正在工作...");
                return "任务结果";
            });

            // 创建延迟变量
            Lazy<Task<string>> lazyData = new Lazy<Task<string>>(() => Task<string>.Factory.StartNew(taskBody));

            Console.WriteLine("正在调用延迟变量");
            Console.WriteLine("任务结果: {0}", lazyData.Value.Result);

            // 用一条语句完成相同操作
            Lazy<Task<string>> lazyData2 = new Lazy<Task<string>>(
                () => Task<string>.Factory.StartNew(() => {
                    Console.WriteLine("任务主体正在工作...");
                    return "任务结果";
                }));

            Console.WriteLine("正在调用第二个延迟变量");
            Console.WriteLine("任务结果: {0}", lazyData2.Value.Result);

            // 等待输入后退出
            Console.WriteLine("主方法执行完毕。按回车键结束。");
            Console.ReadLine();
        }
    }
}
```

## 了解常见问题及其原因

请参考本节中的示例，以帮助排查常见的 `Task` 编程问题。

### 任务依赖死锁

如果两个或多个 `Task` 相互依赖才能完成，那么在没有其他任务的情况下，任何一个都无法继续执行，从而发生*死锁*（即涉及的 `Task` 无法继续执行的状态）。

#### 解决方案

避免此问题的唯一方法是确保你的 `Task` 之间不存在相互依赖。这需要在编写 `Task` 主体时格外小心，并进行全面测试。你还可以使用 Visual Studio 2010 的调试功能来帮助检测死锁（详见第 7 章）。

#### 示例

在以下示例中，两个 `Task` 相互依赖，每个任务都需要另一个任务的结果来生成自己的结果。程序运行时，两个 `Task` 都由主应用程序线程启动，并发生死锁。由于主线程等待 `Task` 完成，整个程序陷入停滞，永远无法完成。

```
using System;
using System.Threading.Tasks;

namespace Dependency_Deadlock {
    class Dependency_Deadlock {
        static void Main(string[] args) {

            // 定义一个数组来存放任务
            Task<int>[] tasks = new Task<int>[2];

            // 创建并启动第一个任务
            tasks[0] = Task.Factory.StartNew(() => {
                // 获取另一个任务的结果，
                // 加上 100 后作为本任务的结果返回
                return tasks[1].Result + 100;
            });

            // 创建并启动第二个任务
            tasks[1] = Task.Factory.StartNew(() => {
                // 获取另一个任务的结果，
                // 加上 100 后作为本任务的结果返回
                return tasks[1].Result + 100;
            });
        }
    }
}
```



