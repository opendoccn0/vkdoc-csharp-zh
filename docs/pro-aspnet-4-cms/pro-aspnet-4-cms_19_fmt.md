# 第 3 章 ■ 并行化

**提示** 消除本示例中死锁问题的一种方法是让两个线程以相同的顺序获取和释放锁。虽然仍然没有同步机制，且输出结果无法保证正确，但程序将按预期完成其迭代过程。

![图 23](img/index-60_1.jpg)

**图 3–2.** 发生死锁，执行中断。

### 竞态条件

当多个线程或进程试图访问同一资源，且事件发生顺序异常时，就会产生竞态条件，导致意外行为或安全漏洞。

例如，考虑清单 3–2 中的简单计算。

**清单 3–2.** 更新整数值的简单循环

```csharp
using System;

namespace Chapter3
{
    class Program
    {
        static int x = 0;
        static void Main(string[] args)
        {
            for (int i = 0; i < 3; i++)
            {
                x++;
            }
            Console.WriteLine("{0}", x);
            Console.ReadLine();
        }
    }
}
```

![图 24](img/index-61_1.jpg)

按顺序处理时，输出是可预测的；图 3–3 显示了正确答案 3。

**图 3–3.** 按顺序处理，结果正确。

如果我们用简单的线程实现修改清单 3–2 中的代码，将得到完全不同的结果。清单 3–3 展示了修改后的代码。请注意，我们为每个线程指定了特定名称；在检查代码输出后，我们将看到 Visual Studio 的 IDE 如何帮助我们诊断问题。

**注意** 如果你已有线程或并行编程经验，看到清单 3–3 时就会立刻明白问题所在。这个示例旨在演示一种看似可行，但在并发访问资源方面存在概念缺陷的情况。

**清单 3–3.** 产生意外结果的简单线程实现

```csharp
using System;
using System.Threading;

namespace Chapter3
{
    class Program
    {
        static int x = 0;
        static void Main(string[] args)
        {
            Thread thread = new Thread(new ThreadStart(Program.computeX1));
            thread.Name = "线程一";
            Thread thread2 = new Thread(new ThreadStart(Program.computeX2));
            thread2.Name = "线程二";
            Thread thread3 = new Thread(new ThreadStart(Program.computeX3));
            thread3.Name = "线程三";
            thread.Start();
            thread2.Start();
            thread3.Start();
            Console.WriteLine("{0}", x);
```

![图 25](img/index-62_1.jpg)

![图 26](img/index-62_2.jpg)

```csharp
            Console.ReadLine();
        }

        static void computeX1()
        {
            x++;
        }

        static void computeX2()
        {
            x++;
        }

        static void computeX3()
        {
            x++;
        }
    }
}
```

运行此代码会产生完全不同的输出，如图 3–4 所示。

**图 3–4.** 结果与预期不同。

输出结果的差异甚至无法保证在多次执行中保持一致。

第二次运行此应用程序时，输出结果如图 3–5 所示。

**图 3–5.** 结果在出错程度上也无法保证一致。

代码中发生了两件重要的事情。无法保证各个线程访问共享资源（整型变量`x`）的顺序，也无法保证在此代码中某个特定线程是否存活并实际访问了该资源。这就是图 3–4 和图 3–5 所示输出的原因；实现方式的不可预测性导致共享资源中存储了不可预测的值。如图 3–6 所示。

![图 27](img/index-63_1.jpg)

![图 28](img/index-63_2.png)

**图 3–6.** 当前线程，与预期不一定相符

请注意，尽管断点已在`thread3`启动时暂停了执行，但“线程”窗口（可通过“调试”>“窗口”>“线程”访问）显示当前没有任何线程在运行。当`thread3`即将开始时，其他线程要么尚未启动，要么已启动并执行完毕。