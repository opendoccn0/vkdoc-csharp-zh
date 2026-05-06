# C# 中的异步编程

## `DoWork()` 方法与 `Task<string>`

如你所知，`DoWork()` 方法返回 `Task<string>`，并且该值确实是从 `Run()` 方法返回的。你也可以调用仅返回 `Task` 的方法，如下所示：

```csharp
joinableTaskFactory.Run(async () =>
{
    await MethodReturningVoidTaskAsync();
    await SomeOtherAsyncMethod();
});
```

> **注意**：尽管这些包的名称中包含 `VisualStudio`，但它们并不依赖于 Visual Studio。它们是 .NET 包，无论是否安装 Visual Studio 都可以使用。

## `catch` 和 `finally` 块中的 `await`

C# 6 引入了在 `catch` 和 `finally` 块中使用 `await` 调用的能力。为此，方法本身必须是 `async` 的。以下代码示例演示了此功能：

```csharp
static async Task<string> MethodWithTryCatch()
{
    try
    {
        // 执行一些工作
        return "Hello";
    }
    catch (Exception ex)
    {
        await LogTheErrors();
        throw;
    }
    finally
    {
        await DoMagicCleanUp();
    }
}
```

## 泛化异步返回类型（7.0 新特性）

在 C# 7 之前，`async` 方法唯一可用的返回类型是 `Task`、`Task<T>` 和 `void`。C# 7 允许使用其他返回类型，只要它们遵循异步模式即可。一个具体的例子是 `ValueTask`。要查看其实际效果，请创建如下代码：

```csharp
static async ValueTask<int> ReturnAnInt()
{
    await Task.Delay(1_000);
    return 5;
}
```

`ValueTask` 的规则与 `Task` 相同，因为 `ValueTask` 只是值类型的 `Task`，无需强制在堆上分配对象。

## 使用 `async`/`await` 的局部函数（7.0 新特性）

局部函数在[第 4 章](https://doi.org/10.1007/978-1-4842-7869-7_4)中引入，并在本书中广泛使用。它们对于 `async` 方法也很有用。为了演示其优势，你需要先看到问题所在。添加一个名为 `MethodWithProblems()` 的新方法，并添加以下代码：

```csharp
static async Task MethodWithProblems(int firstParam, int secondParam)
{
    Console.WriteLine("进入");
    await Task.Run(() =>
    {
        // 调用长时间运行的方法
        Thread.Sleep(4_000);
        Console.WriteLine("第一个完成");
        // 调用另一个长时间运行的方法，但由于第二个参数超出范围而失败
        Console.WriteLine("发生了糟糕的事情");
    });
}
```

场景是第二个长时间运行的任务由于输入数据无效而失败。你可以（并且应该）在方法开头添加检查，但由于整个方法是异步的，因此无法保证检查何时执行。最好在调用代码继续执行之前立即进行检查。在以下更新中，检查以同步方式完成，然后私有函数以异步方式执行：

```csharp
static async Task MethodWithProblemsFixed(int firstParam, int secondParam)
{
    Console.WriteLine("进入");
    if (secondParam < 0)
    {
        Console.WriteLine("错误数据");
        return;
    }
    await actualImplementation();

    async Task actualImplementation()
    {
        await Task.Run(() =>
        {
            // 调用长时间运行的方法
            Thread.Sleep(4_000);
            Console.WriteLine("第一个完成");
            // 调用另一个长时间运行的方法，但由于第二个参数超出范围而失败
            Console.WriteLine("发生了糟糕的事情");
        });
    }
}
```

## 取消 `async`/`await` 操作

使用 `async`/`await` 模式也可以实现取消，并且比使用 `Parallel.ForEach` 简单得多。为了演示，我们将使用本章前面相同的 WPF 项目。你可以重用该项目，或者向解决方案中添加一个新的 WPF 应用（.NET Core），并通过执行以下 CLI 命令将 `System.Drawing.Common` 包添加到项目中：

```bash
dotnet new wpf -lang c# -n PictureHandlerWithAsyncAwait -o .\PictureHandlerWithAsyncAwait -f net6.0
dotnet sln .\Chapter15_AllProjects.sln add .\PictureHandlerWithAsyncAwait
dotnet add PictureHandlerWithAsyncAwait package System.Drawing.Common
```

如果你使用的是 Visual Studio，请右键单击解决方案资源管理器中的解决方案名称，选择**添加** ➤ **新建项目**，并将其命名为 `PictureHandlerWithAsyncAwait`。确保将新项目设置为启动项目。



通过右键单击新项目名称并选择“设置为启动项目”来启动项目。添加`System.Drawing.Common` NuGet 包。

```
dotnet add PictureHandlerWithAsyncAwait package System.Drawing.Common
```

替换 XAML 以匹配之前的 WPF 项目（`DataParallelismWithForEach`），但将标题更改为“Picture Handler with Async/Await”。同时确保更新项目文件中的主`PropertyGroup`以禁用可为空引用类型。

```xml
<PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net6.0-windows</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>disable</Nullable>
    <UseWPF>true</UseWPF>
</PropertyGroup>
```

在`MainWindow.xaml.cs`文件中，确保包含以下`using`语句：

```csharp
using System.IO;
using System.Windows;
using System.Drawing;
```

接下来，为`CancellationToken`添加一个类级变量，并添加“取消”按钮的事件处理程序：

```csharp
private CancellationTokenSource _cancelToken = null;

private void cmdCancel_Click(object sender, EventArgs e)
{
    _cancelToken.Cancel();
}
```

该过程与之前的示例相同：获取图片目录，创建输出目录，获取图片文件，旋转它们，并保存到新目录。此新版本不使用`Parallel.ForEach()`，而是使用异步方法来完成工作，并且方法签名接受一个`CancellationToken`作为参数。输入以下代码：

```csharp
private async void cmdProcess_Click(object sender, EventArgs e)
{
    _cancelToken = new CancellationTokenSource();
    var basePath = Directory.GetCurrentDirectory();
    var pictureDirectory =
        Path.Combine(basePath, "TestPictures");
    var outputDirectory =
        Path.Combine(basePath, "ModifiedPictures");

    // 清除任何现有文件
    if (Directory.Exists(outputDirectory))
    {
        Directory.Delete(outputDirectory, true);
    }
    Directory.CreateDirectory(outputDirectory);

    string[] files = Directory.GetFiles(
        pictureDirectory, "*.jpg", SearchOption.AllDirectories);

    try
    {
        foreach(string file in files)
        {
            try
            {
                await ProcessFileAsync(file, outputDirectory, _cancelToken.Token);
            }
            catch (OperationCanceledException ex)
            {
                Console.WriteLine(ex);
                throw;
            }
        }
    }
    catch (OperationCanceledException ex)
    {
        Console.WriteLine(ex);
        throw;
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex);
        throw;
    }
    _cancelToken = null;
    this.Title = "Processing complete";
}
```

初始设置完成后，代码遍历文件并为每个文件异步调用`ProcessFileAsync()`。对`ProcessFileAsync()`的调用被包裹在`try/catch`块中，并且`CancellationToken`被传递给`ProcessFile()`方法。如果在`CancellationTokenSource`上执行了`Cancel()`（例如当用户单击“取消”按钮时），则会抛出`OperationCanceledException`。

> **注意**：`try/catch`代码可以位于调用链中的任何位置（正如你很快会看到的）。将其放在第一次调用处还是异步方法本身中，纯粹取决于个人偏好和应用程序需求。

最后要添加的方法是`ProcessFileAsync()`方法。

```csharp
private async Task ProcessFileAsync(string currentFile,
    string outputDirectory, CancellationToken token)
{
    string filename = Path.GetFileName(currentFile);
    using (Bitmap bitmap = new Bitmap(currentFile))
    {
        try
        {
            await Task.Run(() =>
            {
                Dispatcher?.Invoke(() =>
                {
                    this.Title = $"Processing {filename}";
                });
                bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
                bitmap.Save(Path.Combine(outputDirectory, filename));
            }, token);
        }
        catch (OperationCanceledException ex)
        {
            Console.WriteLine(ex);
            throw;
        }
    }
}
```

此方法使用了`Task.Run`命令的另一个重载，将`CancellationToken`作为参数传入。`Task.Run`命令被包裹在`try/catch`块中（就像调用代码一样），以防用户单击“取消”按钮。

### 使用`WaitAsync()`取消异步/等待操作（新增于 10.0）



