# 异步方法命名约定

当然，你注意到了方法名从`DoWork()`改成了`DoWorkAsync()`，但为什么要这样改呢？假设新版本的方法仍然命名为`DoWork()`，但调用代码是这样实现的：

```
//糟糕！这里没有 await 关键字！
string message = DoWork();
```

注意，你确实用`async`关键字标记了该方法，但在调用`DoWork()`方法时，你忽略了使用`await`关键字作为修饰符。此时，你会遇到编译器错误，因为`DoWork()`的返回值是一个`Task`对象，而你正试图将其直接赋值给一个`string`变量。请记住，`await`标记会提取`Task`对象中包含的内部返回值。由于你没有使用这个标记，就产生了类型不匹配。

> **注意**：一个“可等待”方法就是返回`Task`或`Task<T>`的方法。

鉴于返回`Task`对象的方法现在可以通过`async`和`await`标记以非阻塞方式调用，建议将所有返回`Task`的方法都加上`Async`后缀。这样，了解该命名约定的开发人员会得到一个视觉提醒：如果他们打算在异步上下文中调用该方法，就需要使用`await`关键字。

> **注意**：GUI 控件的事件处理程序（如按钮的`Click`处理程序）以及使用`async`/`await`关键字的 MVC 风格应用中的操作方法，不遵循此命名约定（按照约定——请原谅这种冗余说法！）。

## 不返回数据的异步方法

目前，你的`DoWorkAsync()`方法返回的是`Task<string>`，其中包含调用者将通过`await`关键字透明获取的“真实数据”。但是，如果你想构建一个不返回任何内容的异步方法呢？虽然有两种方法可以实现，但真正正确的方法只有一种。首先，让我们看看定义`async void`方法的问题。

### 异步 Void 方法

下面是一个使用`void`作为返回类型（而非`Task`）的异步方法示例：

```
static async void MethodReturningVoidAsync()
{
    await Task.Run(() =>
    {
        /* 在这里做一些工作... */
        Thread.Sleep(4_000);
    });
    Console.WriteLine("即发即忘的 void 方法已完成");
}
```

如果你调用这个方法，它会在不阻塞主线程的情况下独立运行。以下代码会在`MethodReturningVoidAsync()`方法的消息之前显示“已完成”消息：

```
MethodReturningVoidAsync();
Console.WriteLine("Completed");
Console.ReadLine();
```

虽然这看起来像是“即发即忘”场景的一个可行选项，但存在一个更大的问题。如果该方法抛出异常，该异常无处可去，只能进入调用方法的同步上下文。将方法更新为以下内容：

```
static async void MethodReturningVoidAsync()
{
    await Task.Run(() =>
    {
        /* 在这里做一些工作... */
        Thread.Sleep(4_000);
        throw new Exception("发生了不好的事情");
    });
    Console.WriteLine("即发即忘的 void 方法已完成");
}
```

为了安全起见，将对这个方法的调用包装在`try-catch`块中，然后再次运行程序：

```
try
{
    MethodReturningVoidAsync();
}
catch (Exception e)
{
    Console.WriteLine(e);
}
```

不仅`catch`块无法捕获异常，而且异常会被放置在线程执行上下文中。因此，虽然这看起来像是“即发即忘”场景的一个好主意，但你最好希望`async void`方法中没有抛出异常，否则你的整个应用程序可能会崩溃。

## 关于`ConfigureAwait(false)`的说明

如果你正在编写应用程序代码（例如，`Main`方法、事件处理程序等），请保留默认行为。如果你正在编写非应用程序代码（例如，库代码），则使用`ConfigureAwait(false)`。唯一的例外是 ASP.NET Core（从第[29](https://doi.org/10.1007/978-1-4842-7869-7_29)章开始介绍）。

ASP.NET Core 不会创建自定义的`SynchronizationContext`；因此，在使用其他框架时，`ConfigureAwait(false)`不会带来好处。



