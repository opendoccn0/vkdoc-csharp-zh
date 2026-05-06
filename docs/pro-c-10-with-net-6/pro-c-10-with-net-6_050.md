# C# 异步编程新特性

## 使用 `WaitAsync()` 方法取消异步调用（C# 10.0 新特性）

在 C# 10.0 中，可以通过使用取消令牌和/或超时限制来取消异步调用，方法是使用 `WaitAsync()` 方法。以下示例（位于本章代码的 `FunWithCSharpAsync` 项目中）展示了这一新特性的三种变体：

```
CancellationTokenSource tokenSource = new CancellationTokenSource();

_ = await DoWorkAsync().WaitAsync(TimeSpan.FromSeconds(10));

_ = await DoWorkAsync().WaitAsync(tokenSource.Token);

_ = await DoWorkAsync().WaitAsync(TimeSpan.FromSeconds(10), tokenSource.Token);
```

## 在同步调用中取消 `async/await` 操作

`Wait()` 方法也可以在从非异步方法调用异步方法时接受取消令牌。这可以带超时或不带超时使用。当与超时一起使用时，超时必须以毫秒为单位：

```
CancellationTokenSource tokenSource = new CancellationTokenSource();

MethodReturningTaskOfVoidAsync().Wait(tokenSource.Token);

MethodReturningTaskOfVoidAsync().Wait(10000, tokenSource.Token);
```

从同步代码调用时，还可以使用 `JoinableTaskFactory` 和新的 `WaitAsync()` 方法：

```
JoinableTaskFactory joinableTaskFactory2 = new JoinableTaskFactory(new JoinableTaskContext());

CancellationTokenSource tokenSource2 = new CancellationTokenSource();

joinableTaskFactory2.Run(async () =>
{
    await MethodReturningVoidTaskAsync().WaitAsync(tokenSource.Token);
    await MethodReturningVoidTaskAsync().WaitAsync(TimeSpan.FromSeconds(10), tokenSource.Token);
});
```

## 异步流（C# 8.0 新特性）

在 C# 8.0 中，可以异步创建和使用流（详见第 [19](https://doi.org/10.1007/978-1-4842-7869-7_19) 章）。返回异步流的方法：

- 使用 `async` 修饰符声明
- 返回 `IAsyncEnumerable<T>`
- 包含 `yield return` 语句（详见第 [8](https://doi.org/10.1007/978-1-4842-7869-7_8) 章），用于在异步流中返回连续元素

以下是一个示例：

```
public static async IAsyncEnumerable<int> GenerateSequence()
{
    for (int i = 0; i < 20; i++)
    {
        await Task.Delay(100);
        yield return i;
    }
}
```

该方法声明为 `async`，返回 `IAsyncEnumerable<int>`，并使用 `yield return` 从序列中返回整数。要调用此方法，请在调用代码中添加以下内容：

```
await foreach (var number in GenerateSequence())
{
    Console.WriteLine(number);
}
```

## `Parallel.ForEachAsync()` 方法（C# 10.0 新特性）

在 C# 10 中，`Parallel` 类新增了 `ForEachAsync()` 方法，顾名思义，它是异步的，并且为循环体提供了异步方法。回到 `DataParallelismWithForEach` 项目中，创建一个名为 `ProcessFilesAsync()` 的新异步方法，并从 `ProcessFiles()` 方法中复制代码。

复制代码后，将之前对 `Parallel.ForEach()` 的调用替换为 `await Parallel.ForEachAsync()`。前两个参数（`files`、`parOpts`）在两个调用中相同。变化在于循环体，它接受两个参数：`currentFile` 和取消令牌：

```
// 旧代码：
//Parallel.ForEach(files, parOpts, currentFile =>

// 新代码：
await Parallel.ForEachAsync(files, parOpts, async (currentFile, token) =>
```

传递给循环体的取消令牌与 `ParallelOptions` 实例中的取消令牌相同。这意味着我们可以检查 `token` 参数以请求取消，而不是检查 `ParallelOptions` 实例上的令牌：

```
// 旧代码：
//parOpts.CancellationToken.ThrowIfCancellationRequested();

// 新代码：
token.ThrowIfCancellationRequested();
```

完整的方法如下所示：

```
private async Task ProcessFilesAsync()
{
    // 加载所有 *.jpg 文件，并为修改后的数据创建新文件夹。
    var basePath = Directory.GetCurrentDirectory();
    var pictureDirectory = Path.Combine(basePath, "TestPictures");
    var outputDirectory = Path.Combine(basePath, "ModifiedPictures");

    // 清除任何现有文件
}
```



```csharp
if (Directory.Exists(outputDirectory))
{
    Directory.Delete(outputDirectory, true);
}
Directory.CreateDirectory(outputDirectory);

string[] files = Directory.GetFiles(pictureDirectory, "*.jpg", SearchOption.AllDirectories);

// 使用 ParallelOptions 实例来存储 CancellationToken。
ParallelOptions parOpts = new ParallelOptions();
parOpts.CancellationToken = _cancelToken.Token;
parOpts.MaxDegreeOfParallelism = System.Environment.ProcessorCount;

try
{
    // 以并行方式处理图像数据！
    await Parallel.ForEachAsync(files, parOpts, async (currentFile, token) =>
    {
        token.ThrowIfCancellationRequested();
        string filename = Path.GetFileName(currentFile);
        Dispatcher?.Invoke(() =>
        {
            this.Title = $"正在线程 {Environment.CurrentManagedThreadId} 上处理 {filename}";
        });

        using (Bitmap bitmap = new Bitmap(currentFile))
        {
            bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
            bitmap.Save(Path.Combine(outputDirectory, filename));
        }
        Thread.Sleep(2000);
    });

    Dispatcher?.Invoke(() => this.Title = "完成！");
}
catch (OperationCanceledException ex)
{
    Dispatcher?.Invoke(() => this.Title = ex.Message);
}
```

最后的改动是在按钮被点击时调用这个新方法：

```csharp
private void cmdProcess_Click(object sender, EventArgs e)
{
    this.Title = $"正在启动...";
    ProcessFilesAsync().Wait();
}
```

## 使用 async/await 更新图书阅读器应用

现在你已经理解了 async/await 模式，让我们更新图书阅读器应用，使用 `HttpClient` 替代 `WebClient`。创建一个名为 `GetBookAsync()` 的新方法。

第 15 章 ■ 多线程、并行与异步编程

```csharp
async Task GetBookAsync()
{
    HttpClient client = new HttpClient();
    _theEBook = await client.GetStringAsync("http://www.gutenberg.org/files/98/98-0.txt");
    Console.WriteLine("下载完成。");
    GetStats();
}
```

创建 `HttpClient` 类的新实例后，代码调用 `GetStringAsync()` 方法发起 HTTP Get 请求，从网站检索文本。如你所见，`HttpClient` 提供了一种更简洁的 HTTP 调用方式。`HttpClient` 类将在介绍 ASP.NET Core 的章节中详细探讨。

## 总结 async 和 await

本节包含大量示例，以下是本节的关键要点：

- 方法（以及 lambda 表达式或匿名方法）可以用 `async` 关键字标记，使方法能够以非阻塞方式执行工作。
- 用 `async` 关键字标记的方法（以及 lambda 表达式或匿名方法）会同步运行，直到遇到 `await` 关键字。
- 单个 `async` 方法可以包含多个 `await` 上下文。
- 当遇到 `await` 表达式时，调用线程会被挂起，直到等待的任务完成。在此期间，控制权会返回给方法的调用者。
- `await` 关键字会隐藏返回的 `Task` 对象，使其看起来直接返回底层返回值。没有返回值的方法则直接返回 `void`。
- 参数检查和其他错误处理应在方法的主体部分完成，实际的异步部分应移至私有函数。
- 对于栈变量，`ValueTask` 比 `Task` 对象更高效，因为后者可能导致装箱和拆箱。
- 按照命名约定，需要异步调用的方法应以 `Async` 后缀标记。

#### 总结

本章首先探讨了 `System.Threading` 命名空间的作用。如你所学，当应用程序创建额外的执行线程时，结果是该程序可以（看似）同时执行多项任务。你还学习了多种保护线程敏感代码块的方法，以确保共享资源不会变成无法使用的虚假数据单元。

随后，本章探讨了一些用于多线程开发的新模型。



自 .NET 4.0 引入，特别是 `Task Parallel Library` 和 `PLINQ`。最后，我通过介绍 `async` 和 `await` 关键字的作用来收尾。如你所见，这些关键字在后台使用了 `TPL` 框架的许多类型；然而，编译器替你完成了大部分工作，以创建复杂的线程和同步代码。

##### 第 16 章：构建和配置类库

在本书迄今为止的大多数示例中，你创建的都是“独立”的可执行应用程序，其中所有编程逻辑都打包在单个程序集（`*.dll`）中，并使用 `dotnet.exe`（或一个以该程序集命名的 `dotnet.exe` 副本）来执行。这些程序集仅使用了 .NET 基类库。虽然一些简单的 .NET 程序可能仅使用基类库就能构建，但对你（或你的队友）来说，将可重用的编程逻辑隔离到*自定义*类库（`*.dll` 文件）中，以便在应用程序之间共享，这很可能会成为常态。

在本章中，你将首先学习将类型划分到 .NET 命名空间的细节。之后，你将深入探讨 .NET 中的类库、.NET 与 .NET Standard 之间的区别、应用程序配置、发布 .NET 控制台应用程序，以及将你的库打包成可重用的 NuGet 包。

### 定义自定义命名空间（更新至 10.0）

在深入探讨库的部署和配置细节之前，首要任务是学习如何将你的自定义类型打包到 .NET 命名空间中。在本书中，到目前为止，你一直在构建利用 .NET 世界中现有命名空间（特别是 `System`）的小型测试程序。然而，当你构建包含许多类型的大型应用程序时，将相关类型分组到自定义命名空间中会很有帮助。在 C# 中，这是通过 `namespace` 关键字实现的。在创建共享程序集时，显式定义自定义命名空间甚至更为重要，因为其他开发者需要引用该库并导入你的自定义命名空间才能使用你的类型。自定义命名空间还可以通过将你的自定义类与其他可能同名的自定义类隔离开来，从而防止名称冲突。

为了亲身体验这些问题，首先创建一个名为 `CustomNamespaces` 的新 .NET 控制台应用程序项目。现在，假设你正在开发一组几何类，名为 `Square`、`Circle` 和 `Hexagon`。鉴于它们的相似性，你希望将它们分组到 `CustomNamespaces.exe` 程序集内一个名为 `CustomNamespaces.MyShapes` 的独特命名空间中。

> **指导建议** 虽然你可以为命名空间自由选择任何名称，但命名约定通常类似于 `CompanyName.ProductName.AssemblyName.Path`。

© Andrew Troelsen, Phil Japikse 2022  
A. Troelsen 和 P. Japikse，《精通 C# 10 与 .NET 6》，[`doi.org/10.1007/978-1-4842-7869-7_16`](https://doi.org/10.1007/978-1-4842-7869-7_16#DOI)

虽然 C# 编译器允许单个 C# 代码文件包含多个类型，但这在团队环境中可能会带来问题。如果你正在处理 `Circle` 类，而你的同事需要处理 `Hexagon` 类，那么你们将不得不轮流处理这个单一的大文件，否则就会面临难以解决（至少是耗时）的合并冲突。

更好的方法是将每个类放在其自己的文件中，并包含命名空间定义。为了确保每个类型都打包到同一个逻辑组中，只需将给定的类定义包裹在相同的命名空间范围内即可。以下示例使用了 C# 10 之前的命名空间语法，其中每个命名空间声明都将其内容包裹在花括号内，如下所示：

```csharp
// Circle.cs
namespace CustomNamespaces.MyShapes
{
    // Circle 类
    public class Circle { /* 有趣的方法... */ }
}
```

```csharp
// Hexagon.cs
namespace CustomNamespaces.MyShapes
{
    // Hexagon 类
}
```



```csharp
public class Hexagon { /* 更多有趣的方法... */ }
```

**// Square.cs**

```csharp
namespace CustomNamespaces.MyShapes
{
    // Square 类
    public class Square { /* 更有趣的方法...*/ }
}
```

C# 10 的更新之一就是增加了文件范围的命名空间。这消除了用花括号包裹内容的需要。只需声明命名空间，该命名空间声明之后的所有内容都将包含在该命名空间中。以下代码示例与使用花括号包裹内容的命名空间示例产生相同的结果：

**// Circle.cs**

```csharp
namespace CustomNamespaces.MyShapes;

// Circle 类
public class Circle { /* 有趣的方法... */ }
```

**// Hexagon.cs**

```csharp
namespace CustomNamespaces.MyShapes;

// Hexagon 类
public class Hexagon { /* 更多有趣的方法... */ }
```

**// Square.cs**

```csharp
namespace CustomNamespaces.MyShapes;

// Square 类
public class Square { /* 更有趣的方法...*/ }
```

C# 团队所做的这一更改（连同全局 using 语句和隐式全局 using 语句）消除了在 C# 10 之前的版本中所需的大量样板代码。事实上，在我为这个版本更新本书时，仅通过删除（现在）不必要的 using 语句和花括号，我就能平均每章减少两页内容！

请注意 `CustomNamespaces.MyShapes` 命名空间如何充当这些类的概念性“容器”。当另一个命名空间（例如 `CustomNamespaces`）想要使用另一个命名空间中的类型时，你可以使用 `using` 关键字，就像使用 .NET 基类库的命名空间一样，如下所示：

```csharp
// 使用 MyShapes 命名空间中定义的类型。
using CustomNamespaces.MyShapes;

Hexagon h = new Hexagon();
Circle c = new Circle();
Square s = new Square();
```

在此示例中，假设定义 `CustomNamespaces.MyShapes` 命名空间的 C# 文件属于同一个控制台应用程序项目；换句话说，所有文件都编译到同一个程序集中。如果你在外部程序集中定义了 `CustomNamespaces.MyShapes` 命名空间，则还需要添加对该库的引用，然后才能成功编译。在本章中，你将了解构建使用外部库的应用程序的所有细节。

## 使用完全限定名称解决名称冲突

从技术上讲，在引用外部命名空间中定义的类型时，你并不需要使用 C# 的 `using` 关键字。你可以使用类型的*完全限定名称*，正如你可能从第 1 章中回忆的那样，它是类型名称前面加上定义它的命名空间。示例如下：

```csharp
// 注意我们不再导入 CustomNamespaces.MyShapes！
CustomNamespaces.MyShapes.Hexagon h = new CustomNamespaces.MyShapes.Hexagon();
CustomNamespaces.MyShapes.Circle c = new CustomNamespaces.MyShapes.Circle();
CustomNamespaces.MyShapes.Square s = new CustomNamespaces.MyShapes.Square();
```

通常，没有必要使用完全限定名称。它不仅需要更多的按键操作，而且在代码大小或执行速度方面也毫无区别。事实上，在 CIL 代码中，类型*总是*使用完全限定名称来定义。从这个角度来看，C# 的 `using` 关键字只是一个节省输入时间的工具。

然而，当使用包含同名类型的多个命名空间时，完全限定名称有助于（有时是必要的）避免潜在的名称冲突。假设你有一个名为 `CustomNamespaces.My3DShapes` 的新命名空间，它定义了以下三个类，能够以惊艳的 3D 效果渲染形状：

**// Circle.cs**

```csharp
namespace CustomNamespaces.My3DShapes;

// 3D Circle 类。
public class Circle { }
```

**// Hexagon.cs**

```csharp
namespace CustomNamespaces.My3DShapes;

// 3D Hexagon 类。
public class Hexagon { }
```

**// Square.cs**

```csharp
namespace CustomNamespaces.My3DShapes;

// 3D Square 类。
```


##### 第 16 章：构建和配置类库

`public class Square { }`

如果按如下所示更新顶级语句，将会出现多个编译时错误，因为两个命名空间都定义了同名的类：

```csharp
// 歧义丛生！
using CustomNamespaces.MyShapes;
using CustomNamespaces.My3DShapes;

// 我该引用哪个命名空间？
Hexagon h = new Hexagon(); // 编译器错误！
Circle c = new Circle(); // 编译器错误！
Square s = new Square(); // 编译器错误！
```

可以使用类型的完全限定名来解决歧义，如下所示：

```csharp
// 现在我们已经解决了歧义。
CustomNamespaces.My3DShapes.Hexagon h = new CustomNamespaces.My3DShapes.Hexagon();
CustomNamespaces.My3DShapes.Circle c = new CustomNamespaces.My3DShapes.Circle();
CustomNamespaces.MyShapes.Square s = new CustomNamespaces.MyShapes.Square();
```

## 使用别名解决名称冲突

C# 的 `using` 关键字还允许你为类型的完全限定名创建别名。这样做时，你定义了一个标记，该标记在编译时会被替换为类型的完整名称。定义别名提供了解决名称冲突的第二种方法。示例如下：

```csharp
using MyShapes;
using My3DShapes;

// 使用自定义别名解决类型的歧义。
using The3DHexagon = My3DShapes.Hexagon;

// 这实际上是在创建一个 My3DShapes.Hexagon 类。
The3DHexagon h2 = new The3DHexagon();
...
```

还有另一种（更常用的）`using` 语法，允许你为命名空间而不是类型创建别名。例如，你可以为 `CustomNamespaces.My3DShapes` 命名空间创建别名，并按如下方式创建 3D Hexagon 的实例：

```csharp
using ThreeD = CustomNamespaces.My3DShapes;
ThreeD.Hexagon h2 = new ThreeD.Hexagon();
```

> **注意：** 请注意，过度使用 C# 类型别名可能会导致代码库混乱。如果你团队中的其他程序员不了解你为类型定义的自定义别名，他们可能难以在项目中找到实际的类型。

## 创建嵌套命名空间

在组织类型时，你可以自由地在其他命名空间内定义命名空间。基类库在许多地方都这样做，以提供更深层次的类型组织。例如，`IO` 命名空间嵌套在 `System` 中，形成了 `System.IO`。实际上，你在前面的示例中已经创建了嵌套命名空间。多部分命名空间（`CustomNamespaces.MyShapes` 和 `CustomNamespaces.My3DShapes`）嵌套在根命名空间 `CustomNamespaces` 下。

正如你在本书中已经看到的，.NET 项目模板会在名为 `Program.cs` 的文件中添加控制台应用程序的初始代码。该文件包含一个以项目命名的命名空间和一个单独的类 `Program`。这个基础命名空间被称为*根*命名空间。在我们当前的示例中，由 .NET 模板创建的根命名空间是 `CustomNamespaces`。要将 `MyShapes` 和 `My3DShapes` 命名空间嵌套在根命名空间内，有三种选择。第一种是简单地嵌套 `namespace` 关键字，如下所示（使用 C# 10 之前的语法）：

```csharp
namespace CustomNamespaces
{
    namespace MyShapes
    {
        // Circle 类
        public class Circle
        {
            /* 有趣的方法... */
        }
    }
}
```

第二种选择，使用 C# 10（及更高版本），使用文件范围的命名空间，后跟嵌套命名空间的块范围命名空间：

```csharp
namespace CustomNamespaces;
namespace MyShapes
{
    // Circle 类
    public class Circle
    {
        /* 有趣的方法... */
    }
}
```

第三种选择（也是更常用的）是在命名空间定义中使用“点表示法”，就像我们在之前的类示例中所做的那样：

```csharp
namespace CustomNamespaces.MyShapes;

// Circle 类
public class Circle
{
    /* 有趣的方法... */
}
```

命名空间不必直接包含任何类型。这允许开发人员使用命名空间来提供更深层次的作用域。

> **指导建议：** 一种常见的做法是按目录将文件分组到命名空间中。文件在目录结构中的位置对命名空间没有影响。但是，它确实使命名空间结构对其他开发人员更清晰。因此，许多开发人员和代码检查工具期望命名空间与文件夹结构匹配。

## 使用 Visual Studio 2022 更改根命名空间

如前所述，当你使用 Visual Studio（或 .NET CLI）创建新的 C# 项目时，应用程序的根命名空间名称将与项目名称相同。从那时起，当你使用 Visual Studio 通过 **项目 ➤ 添加新项** 菜单选择插入新的代码文件时，类型将自动包装在根命名空间内，并附加目录路径。如果你想更改根命名空间的名称，只需使用项目属性窗口的 **应用程序/常规** 选项卡访问“默认命名空间”选项（见图 16-1）。

**图 16-1.** 配置默认/根命名空间

> **注意：** Visual Studio 属性页仍将根命名空间称为*默认*命名空间。你将在下面看到我为什么将其称为*根*命名空间。

## 使用项目文件更改根命名空间

如果不使用 Visual Studio（或者即使使用 Visual Studio），你也可以通过更新项目（`*.csproj`）文件来配置根命名空间。对于 .NET 项目，在 Visual Studio 中编辑项目文件就像在**解决方案资源管理器**中双击项目文件（或在**解决方案资源管理器**中右键单击项目文件并选择“编辑项目文件”）一样简单。打开文件后，通过添加 `RootNamespace` 节点来更新主 `PropertyGroup`，如下所示：

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net6.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>disable</Nullable>
    <RootNamespace>CustomNamespaces2</RootNamespace>
  </PropertyGroup>
</Project>
```

到目前为止，一切顺利。现在你已经了解了如何将自定义类型打包到组织良好的命名空间中的一些细节，让我们快速回顾一下 .NET 程序集的优点和格式。之后，你将深入研究创建、部署和配置自定义类库的细节。

## .NET 程序集的作用

.NET 应用程序是通过拼凑任意数量的*程序集*来构建的。简而言之，程序集是一个由 .NET 运行时托管的、带版本号的、自描述的二进制文件。现在，尽管 .NET 程序集与以前的 Windows 二进制文件具有相同的文件扩展名（`*.exe` 或 `*.dll`），但它们在底层与这些文件几乎没有共同之处。在解释最后这句话之前，让我们先考虑一下程序集格式提供的一些好处。

### 程序集促进代码重用

在之前的章节中构建控制台应用程序项目时，你可能觉得*所有*应用程序的功能都包含在你正在构建的可执行程序集中。实际上，你的应用程序一直在利用始终可访问的 .NET 基类库中包含的众多类型。

你可能知道，*代码库*（也称为*类库*）是一个 `*.dll` 文件，其中包含供外部应用程序使用的类型。在创建可执行程序集时，你无疑会利用许多系统提供的和自定义的代码库。但请注意，代码库不必采用 `*.dll` 文件扩展名。可执行程序集使用外部可执行文件中定义的类型是完全可能的（尽管肯定不常见）。从这个角度来看，被引用的 `*.exe` 也可以被视为一个代码库。

无论代码库如何打包，.NET 平台都允许你在...



##### 排版后的内容

以一种与语言无关的方式。例如，你可以用 C# 创建一个代码库，并在任何其他 .NET 编程语言中重用该库。不仅可以在不同语言之间分配类型，还可以从它们派生类型。在 C# 中定义的基类可以由用 Visual Basic 编写的类进行扩展。

在 F# 中定义的接口可以由在 C# 中定义的结构体实现，等等。关键在于，当你开始将一个单一的可执行文件拆分成多个 .NET 程序集时，你就实现了一种*语言无关*的代码重用形式。

## 程序集建立类型边界

回想一下，类型的*完全限定名*是通过将类型的命名空间（例如 `System`）前缀到其名称（例如 `Console`）上来组成的。然而，严格来说，类型所在的程序集进一步确立了类型的标识。例如，如果你有两个名称唯一的程序集（比如 `MyCars.dll` 和 `YourCars.dll`），它们都定义了一个包含名为 `SportsCar` 的类的命名空间（`CarLibrary`），那么在 .NET 世界中，它们被视为不同的类型。

## 程序集是可版本化的单元

.NET 程序集被分配一个四部分的数字版本号，格式为 `<主版本号>.<次版本号>.<生成号>.<修订号>`。（如果你没有显式提供版本号，根据默认的 .NET 项目设置，程序集将自动分配版本 `1.0.0.0`。）这个数字允许同一程序集的多个版本在一台机器上和谐共存。

## 程序集是自描述的

程序集被认为是*自描述的*，部分原因是它们在程序集的*清单*中记录了其正常运行所必须能够访问的每个外部程序集。回顾一下[第 1 章](https://doi.org/10.1007/978-1-4842-7869-7_1)，清单是一块描述程序集本身（名称、版本、所需的外部程序集等）的元数据。

除了清单数据之外，程序集还包含描述每个包含类型的组成（成员名称、实现的接口、基类、构造函数等）的元数据。由于程序集被如此详细地记录，.NET 运行时*不*会查询 Windows 系统注册表来解析其位置（这与微软传统的 COM 编程模型截然不同）。这种与注册表的分离是使 .NET 应用程序能够在 Windows 之外的其他操作系统上运行，并支持在同一台机器上存在多个 .NET 版本的因素之一。

正如你将在本章中发现的，.NET 运行时使用一种全新的方案来解析外部代码库的位置。

## 理解 .NET 程序集的格式

现在你已经了解了 .NET 程序集提供的几个好处，让我们换个角度，更好地理解程序集在底层是如何组成的。从结构上讲，一个 .NET 程序集（`*.dll` 或 `*.exe`）包含以下元素：

- 一个操作系统（例如 Windows）文件头
- 一个 CLR 文件头
- CIL 代码
- 类型元数据
- 一个程序集清单
- 可选的嵌入资源

虽然前两个元素（操作系统头和 CLR 头）是你通常可以忽略的数据块，但它们确实值得简要考虑。以下是每个元素的概述。

![index-680_1.jpg](img/index-680_1.jpg)

![index-680_2.jpg](img/index-680_2.jpg)

## 安装 C++ 分析工具

接下来的几节将使用一个名为 `dumpbin.exe` 的实用程序，它随 C++ 分析工具一起提供。要安装它们，请在快速搜索栏中键入 *C++ 分析工具*，然后点击提示安装该工具，如图 16-2 所示。

***图 16-2.** 从快速启动安装 C++ 分析工具*

这将启动 Visual Studio 安装程序，并已选中该工具。或者，你可以自行启动 Visual Studio 安装程序，并选择图 16-3 中所示的组件。



***图 16-3.** 安装 C++ 性能分析工具*

**操作系统（Windows）文件头**

操作系统文件头用于确认该程序集能够被目标操作系统（如下例中的 Windows）加载和操作。此头部数据还标识了操作系统将要承载的应用程序类型（基于控制台、基于 GUI 或 `*.dll` 代码库）。

## 第 16 章 ■ 构建和配置类库

使用 `dumpbin.exe` 工具（通过开发者命令提示符）并带上 `/headers` 标志，打开 `CarLibrary.dll` 文件（位于本书仓库中或本章稍后创建），命令如下：

`dumpbin /headers CarLibrary.dll`

这将显示程序集的操作系统头部信息（如下所示，针对 Windows 构建时）。以下是 `CarLibrary.dll` 的（部分）Windows 头部信息：

```
Dump of file carlibrary.dll

PE signature found

File Type: DLL

FILE HEADER VALUES
14C machine (x86)
3 number of sections
877429B3 time date stamp
0 file pointer to symbol table
0 number of symbols
E0 size of optional header
2022 characteristics
Executable
Application can handle large (>2GB) addresses
DLL
...
```

现在请记住，大多数 .NET 程序员永远无需关心嵌入在 .NET 程序集中的头部数据格式。除非你恰好正在构建一个新的 .NET 语言编译器（这种情况下你*确实*需要关心此类信息），否则你可以完全不必了解这些头部数据的繁琐细节。但请注意，当操作系统将二进制映像加载到内存时，这些信息会在底层被使用。

**CLR 文件头**

CLR 文件头是一块数据，所有 .NET 程序集都必须支持（并且在 C# 编译器的帮助下确实支持）才能被 .NET 运行时承载。简而言之，此头部定义了众多标志，使运行时能够理解托管文件的布局。例如，存在一些标志用于标识文件中元数据和资源的位置、程序集所针对的运行时版本、（可选的）公钥值等。再次使用 `/clrheader` 标志执行 `dumpbin.exe`。

`dumpbin /clrheader CarLibrary.dll`

你将看到给定 .NET 程序集的内部 CLR 头部信息，如下所示：

```
Dump of file CarLibrary.dll

File Type: DLL

clr Header:
48 cb
2.05 runtime version
2158 [ B7C] RVA [size] of MetaData Directory
1 flags
IL Only
0 entry point token
0 [ 0] RVA [size] of Resources Directory
0 [ 0] RVA [size] of StrongNameSignature Directory
0 [ 0] RVA [size] of CodeManagerTable Directory
0 [ 0] RVA [size] of VTableFixups Directory
0 [ 0] RVA [size] of ExportAddressTableJumps Directory
0 [ 0] RVA [size] of ManagedNativeHeader Directory

Summary
2000 .reloc
2000 .rsrc
2000 .text
```

同样，作为 .NET 开发者，你无需关心程序集 CLR 头部信息的繁琐细节。只需理解每个 .NET 程序集都包含这些数据，当映像数据加载到内存时，.NET 运行时会在幕后使用它们。现在，请将注意力转向一些在日常编程任务中更有用的信息。

**CIL 代码、类型元数据和程序集清单**

程序集的核心包含 CIL 代码，正如你所记得的，这是一种与平台和 CPU 无关的中间语言。在运行时，内部的 CIL 会根据平台和 CPU 特定的指令，使用即时（JIT）编译器动态编译。基于这种设计，.NET 程序集确实可以在各种架构、设备和操作系统上执行。（尽管不了解 CIL 编程语言的细节你也能过上幸福且高效的生活，但[第 18 章](https://doi.org/10.1007/978-1-4842-7869-7_18)仍会介绍 CIL 的语法和语义。）

程序集还包含元数据，这些元数据完整描述了所包含类型的格式，如下所示：



### .NET 程序集的作用

程序集还必须包含一个关联的*清单*（也称为*程序集元数据*）。该清单记录了程序集中的每个*模块*，确立了程序集的版本，并记录了当前程序集所引用的任何*外部*程序集。正如你将在本章中看到的，CLR 在定位外部程序集引用的过程中会大量使用程序集的清单。

### 可选的程序集资源

最后，.NET 程序集可能包含任意数量的嵌入资源，例如应用程序图标、图像文件、声音片段或字符串表。事实上，.NET 平台支持*附属程序集*，这些程序集仅包含本地化资源。如果你希望根据特定区域性（英语、德语等）来划分资源以构建国际化软件，这会非常有用。构建附属程序集的主题不在本文讨论范围之内。如果你感兴趣，请查阅 .NET 文档中关于附属程序集和本地化的信息。

## 第 16 章 ■ 构建和配置类库

### 类库与控制台应用程序

到目前为止，本书中的示例几乎都是 .NET 控制台应用程序。如果你是一位正在阅读本书的 .NET Framework 开发者，它们类似于 .NET 控制台应用程序，主要区别在于配置过程（将在后面介绍），当然，还有它们运行在 .NET Core 上。

控制台应用程序有一个单一入口点（指定的 `Main()` 方法或顶级语句），可以与控制台交互，并且可以直接从操作系统启动。.NET Framework 和 .NET 控制台应用程序之间的另一个区别是，.NET 中的控制台应用程序是使用 .NET 应用程序主机（`dotnet.exe`）启动的。

另一方面，类库没有入口点，因此无法直接启动。它们用于封装逻辑、自定义类型等，并被其他类库和/或控制台应用程序引用。换句话说，类库用于包含“.NET 程序集的作用”一节中讨论的内容。

### .NET Standard 与 .NET (Core) 类库

.NET（包括 .NET Core/.NET 5/.NET 6）类库运行在 .NET Core 上，而 .NET Framework 类库运行在 .NET Framework 上。虽然这很直接，但存在一个问题。假设你的组织有一个庞大的 .NET Framework 代码库，你和你的团队可能已经开发了多年。你和你的团队多年来构建的应用程序可能利用了大量的共享代码。这些代码可能是集中式日志记录、报告或特定领域的功能。

现在，你（和你的组织）希望将所有新开发迁移到新的 .NET。那么所有这些共享代码怎么办？将所有遗留代码重写为 .NET 6 程序集的工作量可能非常巨大，并且在你将所有应用程序迁移到 .NET 6 之前，你将不得不支持两个版本（一个在 .NET Framework 中，一个在 .NET 6 中）。这将使生产力陷入停滞。

幸运的是，.NET (Core) 的构建者考虑到了这种情况。.NET Standard 是一种新型的类库项目，随 .NET Core 1.0 引入，可以被 .NET Framework 以及 .NET (Core) 应用程序引用。不过，在你抱有希望之前，.NET 5 和 .NET 6 有一个限制。稍后会详细介绍。



