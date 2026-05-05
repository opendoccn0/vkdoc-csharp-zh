# `finally` 块

有时，你有一段代码块，无论是否发生错误都必须执行。例如，释放硬件组件的资源以供程序后续或其他部分使用。你可以通过 `finally` 块来实现这一点：

```
try
{
    //使用资源
}
catch
{
    //处理异常
}
finally
{
    //释放资源
}
```

即使你在 `try` 块中使用 `return` 关键字退出方法，`finally` 块中的代码也会在离开方法之前执行。

如果 `finally` 块中的代码（例如释放资源）也可能抛出异常，你应该使用 `try-catch` 结构来保护它。

#### 处理多种异常类型

你可以实现不同的 `catch` 块来分别处理不同的异常类型：

```
try
{
    ...
}
catch(IOException)
{
    ...
}
catch(NotSupportedException)
{
    ...
}
catch(Exception)
{
    ...
}
```

请确保最通用的异常的 `catch` 块放在最后；否则，特定的 `catch` 块将永远不会被执行。`catch` 块会按出现顺序进行检查，一旦某个块匹配，其他块就会被忽略。在上面的示例中，第一个 `catch` 块将处理所有派生自 `IOException` 的异常。如果将 `catch(Exception)` 块放在第一位，其他块将变得无用，因为所有异常都派生自 `Exception`，因此只要抛出异常，这个块就会被执行。

#### 从异常中获取信息

除了捕获异常，你还可以检查它，获取关于错误原因的更多详细信息以及异常发生的位置信息。

```
try
{
    throw new Exception("描述错误情况的文本。");
}
catch(Exception ex)
{
    Debug.Print("消息: " + ex.Message);
    Debug.Print("堆栈跟踪: " + ex.StackTrace);
}
```

每个异常都有一个 `Message` 属性，但如果异常是由 .NET Micro Framework 运行时库的方法抛出的，则错误消息可能不会传递给异常的构造函数。

`StackTrace` 属性提供了关于异常抛出位置的有用信息。

#### 重新抛出异常

在异常处理程序中捕获异常并执行了 `catch` 块中的一些处理代码后，你可以重新抛出此异常，将其传递给另一个异常处理程序，并通知代码的其他部分有关错误的信息。

```
try
{
    ...
}
catch(Exception)
{
    //特殊处理代码
    throw; //重新抛出，保留堆栈跟踪
}
```

甚至可以捕获某种类型的异常，然后将其作为另一种类型的异常重新抛出。在下面的示例中，所有类型的异常都被捕获，并作为 `IOException` 实例重新抛出。

```
try
{
    //例如，向硬件组件发送数据
}
catch(Exception) //捕获所有异常
{
    throw new IOException("发送数据失败。"); //抛出某种特殊异常
}
```

### 总结

本章介绍了用于调试应用程序的跟踪技术，并学习了如何有效使用定时器、数字、数组、列表和异常。在此过程中，本章将 .NET Micro Framework 与完整的 .NET Framework 进行了比较，并解释了为什么某些类型被移到了特定的 `Microsoft.SPOT` 命名空间。你了解到，你可以利用现有的 .NET 知识来使用 .NET Micro Framework 进行编程。

现在你已经准备就绪，可以开始学习如何与各种硬件组件进行交互了。我们下一章见。



