# 使用 Task 的异步 Void 方法

更好的做法是让方法使用 `Task` 而非 `void`。将方法更新如下：

```csharp
static async Task MethodReturningVoidTaskAsync()
{
    await Task.Run(() =>
    {
        /* 在此处执行一些工作... */
        Thread.Sleep(4_000);
    });
    Console.WriteLine("Void 方法已完成");
}
```

如果调用该方法时不使用 `await` 关键字，结果将与上一个示例相同：

```csharp
MethodReturningVoidTaskAsync();
Console.WriteLine("Void 方法已完成");
```

将 `MethodReturningVoidTaskAsync()` 更新为抛出异常：

```csharp
static async Task MethodReturningVoidTaskAsync()
{
    await Task.Run(() =>
    {
        /* 在此处执行一些工作... */
        Thread.Sleep(4_000);
        throw new Exception("发生了糟糕的事情");
    });
    Console.WriteLine("Void 方法已完成");
}
```

现在将对方法的调用包裹在 `try-catch` 块中：

```csharp
try
{
    MethodReturningVoidTaskAsync();
}
catch (Exception ex)
{
    Console.WriteLine(ex);
}
```

当你运行程序并抛出异常时，会发生两件有趣的事情。第一，整个程序不会崩溃；第二，`catch` 块无法捕获该异常。当异常从 `Task`/`Task<T>` 方法中抛出时，异常会被捕获并放置在 `Task` 对象上。使用 `await` 时，`Exception`（或 `AggregateException`）即可被处理。

将调用代码更新为 `await` 该方法，`catch` 块现在将按预期工作：

```csharp
try
{
    await MethodReturningVoidTaskAsync();
}
catch (Exception ex)
{
    Console.WriteLine(ex);
}
```

总结一下，你应该避免创建 `async void` 方法，而使用 `async Task` 方法。是否对它们使用 `await` 是一个业务决策，但无论如何，至少你的应用不会崩溃！

