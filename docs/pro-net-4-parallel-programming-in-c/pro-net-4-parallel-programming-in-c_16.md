# 排版后的内容

```csharp
// 创建第三个循环，该循环将使用自旋等待

Task t3 = Task.Factory.StartNew(() => {

    // 进入自旋等待循环

    while (t1.Status != TaskStatus.Canceled) {

        Thread.SpinWait(1000);

    }

    Console.WriteLine("任务 3 退出自旋等待循环");

});

// 提示用户按回车取消

Console.WriteLine("按回车取消令牌");

Console.ReadLine();

tokenSource.Cancel();

// 等待输入后再退出

Console.WriteLine("主方法完成。按回车结束。"); Console.ReadLine();

}

}

}
```

## 本章小结

本章介绍了探索任务并行库（TPL）时将使用的基本构建块。你学习了如何创建和启动`Task`、在`Task`运行时取消它们、在出现问题时处理异常，以及检查`Task`的状态——这些都是编写并行程序的关键。下一章，我们将探讨并行程序员面临的最常见复杂性之一，即任务间的数据共享。

[www.it-ebooks.info](http://www.it-ebooks.info/)

