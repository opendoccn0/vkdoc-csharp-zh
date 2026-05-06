# 本章迄今介绍的主题

本章迄今介绍的主题（尤其是在你研究并发问题时）在创建多线程应用程序时将极具价值。基于这一基础，现在你将把注意力转向 .NET 4.0 引入并延续至 .NET Core 的几个以线程为中心的新主题。首先，你将研究另一种线程模型——任务并行库的作用。

## 使用任务并行库进行并行编程

在本章的这个阶段，你已经研究了 `System.Threading` 命名空间中的对象，这些对象允许你构建多线程软件。从 .NET 4.0 发布开始，微软引入了一种新的多线程应用程序开发方法，使用一个名为*任务并行库*（TPL）的并行编程库。通过使用 `System.Threading.Tasks` 中的类型，你可以构建细粒度、可扩展的并行代码，而无需直接处理线程或线程池。

然而，这并不意味着在使用 TPL 时你不会使用 `System.Threading` 中的类型。这两个线程工具包可以非常自然地协同工作。尤其因为 `System.Threading` 命名空间仍然提供了你之前研究过的大部分同步原语（`Monitor`、`Interlocked` 等）。不过，你很可能会发现自己更倾向于使用 TPL 而不是原始的 `System.Threading` 命名空间，因为同样的任务集可以用更直接的方式完成。

### `System.Threading.Tasks` 命名空间

总的来说，`System.Threading.Tasks` 中的类型被称为*任务并行库*。TPL 将使用运行时线程池，自动将应用程序的工作负载动态分配到可用的 CPU 上。TPL 处理工作分区、线程调度、状态管理以及其他底层细节。结果是，你可以在屏蔽许多直接处理线程的复杂性的同时，最大化 .NET Core 应用程序的性能。

### `Parallel` 类的作用

TPL 的一个关键类是 `System.Threading.Tasks.Parallel`。这个类包含的方法允许你以并行方式遍历数据集合（具体来说，是实现 `IEnumerable<T>` 的对象），主要通过两个主要的静态方法 `Parallel.For()` 和 `Parallel.ForEach()`，每个方法都定义了多个重载版本。

这些方法允许你编写一组将以并行方式处理的代码语句。从概念上讲，这些语句与你通常在循环结构（通过 C# 的 `for` 或 `foreach` 关键字）中编写的逻辑类型相同。其好处在于，`Parallel` 类会代表你从线程池中提取线程（并管理并发）。

这两个方法都要求你指定一个兼容 `IEnumerable` 或 `IEnumerable<T>` 的容器，该容器保存你需要以并行方式处理的数据。这个容器可以是一个简单的数组、一个非泛型集合（如 `ArrayList`）、一个泛型集合（如 `List<T>`），或者一个 LINQ 查询的结果。

此外，你需要使用 `System.Func<T>` 和 `System.Action<T>` 委托来指定将被调用来处理数据的目标方法。你在研究 LINQ to Objects 时已经在第 [13](https://doi.org/10.1007/978-1-4842-7869-7_13) 章遇到过 `Func<T>` 委托。回想一下，`Func<T>` 表示一个可以有给定返回值以及可变数量参数的方法。`Action<T>` 委托类似于 `Func<T>`，因为它允许你指向一个接受一定数量参数的方法。然而，`Action<T>` 指定的方法只能返回 `void`。

虽然你可以调用 `Parallel.For()` 和 `Parallel.ForEach()` 方法并传递强类型的 `Func<T>` 或 `Action<T>` 委托对象，但你可以通过使用合适的 C# 匿名方法或 lambda 表达式来简化编程。

### 使用 `Parallel` 类进行数据并行

使用 TPL 的第一种方式是执行*数据并行*。简单来说，这个术语指的是使用 `Parallel.For()` 或 `Parallel.ForEach()` 方法以并行方式遍历数组或集合的任务。

假设你需要执行一些劳动密集型的文件 I/O 操作。具体来说，你需要将大量 `*.jpg` 文件加载到内存中，将它们上下翻转，然后将修改后的图像数据保存到新位置。

在这个示例中，你将看到如何使用图形用户界面执行相同的总体任务，以便你可以研究使用“匿名委托”允许辅助线程更新主用户界面线程（即 UI 线程）。

> **注意** 当你构建多线程图形用户界面（GUI）应用程序时，辅助线程永远不能直接访问用户界面控件。原因是控件（按钮、文本框、标签、进度条等）与创建它们的线程具有线程关联性。在下面的示例中，我将说明一种允许辅助线程以线程安全的方式访问 UI 项的方法。当你研究 C# 的 `async` 和 `await` 关键字时，你将看到一个更简化的方法。

为了说明，创建一个名为 `DataParallelismWithForEach` 的新 Windows Presentation Foundation 应用程序（模板缩写为 WPF App (.NET Core)）。要使用 CLI 创建项目并将其添加到本章的解决方案中，请输入以下命令：

```
dotnet new wpf -lang c# -n DataParallelismWithForEach -o .\DataParallelismWithForEach -f net6.0
dotnet sln .\Chapter15_AllProjects.sln add .\DataParallelismWithForEach
```

> **注意** 在此版本的 .NET Core 中，Windows Presentation Foundation (WPF) 仅适用于 Windows，并将在第 [24](https://doi.org/10.1007/978-1-4842-7869-7_24) 章至第 [28](https://doi.org/10.1007/978-1-4842-7869-7_28) 章中详细讨论。如果你没有使用过 WPF，或者无法访问 Windows 机器，本示例所需的所有内容都已在此列出。如果你只想跟随一个已完成的解决方案，可以在 GitHub 仓库的第 [15 章文件夹](https://doi.org/10.1007/978-1-4842-7869-7_15)中找到 `DataParallelismWithForEach`。WPF 开发适用于 Visual Studio Code，尽管没有设计器支持。为了获得更丰富的开发体验，我建议你使用 Visual Studio 2022 来处理本章中的 WPF 示例。

在撰写本文时，WPF 项目模板并未添加对全局隐式 using 语句的支持。将 `DataParallelismWithForEach.csproj` 文件中的主 `PropertyGroup` 更新为以下内容，该内容还禁用了可为空引用类型（更新部分以粗体显示）：

```xml
<PropertyGroup>
  <OutputType>WinExe</OutputType>
  <TargetFramework>net6.0-windows</TargetFramework>
  <ImplicitUsings>enable</ImplicitUsings>
  <Nullable>disable</Nullable>
  <UseWPF>true</UseWPF>
</PropertyGroup>
```

在解决方案资源管理器中双击 `MainWindow.xaml` 文件，并将 XAML 替换为以下内容：

```xml
<Window x:Class="DataParallelismWithForEach.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        mc:Ignorable="d"
        Title="Fun with TPL" Height="400" Width="800">
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>
        <Label Grid.Row="0" Grid.Column="0">
            Feel free to type here while the images are processed...
        </Label>
        <TextBox Grid.Row="1" Grid.Column="0" Margin="10,10,10,10"/>
        <Grid Grid.Row="2" Grid.Column="0">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="Auto"/>
                <ColumnDefinition Width="*"/>
                <ColumnDefinition Width="Auto"/>
            </Grid.ColumnDefinitions>
            <Button Name="cmdCancel" Grid.Row="0" Grid.Column="0" Margin="10,10,0,10"
                    Click="cmdCancel_Click">
                Cancel
            </Button>
        </Grid>
    </Grid>
</Window>
```


```xml
<Button Name="cmdProcess" Grid.Row="0" Grid.Column="2" Margin="0,10,10,10"
        Click="cmdProcess_Click">
    点击翻转你的图片！
</Button>
</Grid>
</Grid>
</Window>

再次强调，不必担心这些标记的含义或工作原理；你将在本书后面花大量时间学习 WPF。该应用程序的 GUI 由一个多行 `TextBox` 和一个 `Button`（名为 `cmdProcess`）组成。文本区域的作用是让你在后台执行工作时输入数据，从而说明并行任务的非阻塞特性。

对于此示例，需要一个额外的 NuGet 包（`System.Drawing.Common`）。要将其添加到项目中，请在命令行（与解决方案文件相同的目录中）或 Visual Studio 的包管理器控制台中输入以下行（全部在一行内）：

```
dotnet add DataParallelismWithForEach package System.Drawing.Common
```

打开 `MainWindow.xaml.cs` 文件（在 Visual Studio 中双击它——你可能需要展开 `MainWindow.xaml` 旁的箭头），并在文件顶部添加以下 `using` 语句：

```csharp
using System.Drawing;
using System.Windows;
using System.IO;
```

> **注意：** 你应该更新传递给以下 `Directory.GetFiles()` 方法调用的字符串，使其指向你计算机上包含一些图像文件的路径（例如家庭照片的个人文件夹）。为了方便起见，我在本章的示例代码中包含了一些示例图像（随 Windows 操作系统提供）。

```csharp
public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }

    private void cmdCancel_Click(object sender, EventArgs e)
    {
        // 稍后将更新此方法
    }

    private void cmdProcess_Click(object sender, EventArgs e)
    {
        this.Title = $"正在启动...";
        ProcessFiles();
        this.Title = "处理完成";
    }

    private void ProcessFiles()
    {
        // 加载所有 *.jpg 文件，并为修改后的数据创建一个新文件夹。
        // 获取文件执行的目录路径
        // 对于 VS 2022 调试，当前目录将是 <项目目录>\bin\debug\net6.0-windows
        // 对于 VS Code 或 "dotnet run"，当前目录将是 <项目目录>
        var basePath = Directory.GetCurrentDirectory();
        var pictureDirectory = Path.Combine(basePath, "TestPictures");
        var outputDirectory = Path.Combine(basePath, "ModifiedPictures");

        // 清除任何现有文件
        if (Directory.Exists(outputDirectory))
        {
            Directory.Delete(outputDirectory, true);
        }
        Directory.CreateDirectory(outputDirectory);

        string[] files = Directory.GetFiles(pictureDirectory, "*.jpg", SearchOption.AllDirectories);

        // 以阻塞方式处理图像数据。
        foreach (string currentFile in files)
        {
            string filename = Path.GetFileName(currentFile);
            // 打印处理当前图像的线程 ID。
            this.Title = $"正在处理 {filename}，线程 {Environment.CurrentManagedThreadId}";

            using (Bitmap bitmap = new Bitmap(currentFile))
            {
                bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
                bitmap.Save(Path.Combine(outputDirectory, filename));
            }
        }
    }
}
```

> **注意：** 如果收到错误，提示 `Path` 在 `System.IO.Path` 和 `System.Windows.Shapes.Path` 之间存在歧义引用，请删除 `System.Windows.Shapes` 的 `using` 语句，或者将 `System.IO` 添加到 `Path`：`System.IO.Path.Combine(...)`。

请注意，`ProcessFiles()` 方法将旋转指定目录下的每个 `*.jpg` 文件。目前，所有工作都在可执行文件的主线程上执行。因此，当单击处理文件的按钮时，程序会看起来像挂起了一样。此外，窗口的标题也会报告同一个主线程正在处理文件，因为我们只有一个执行线程。

为了在尽可能多的 CPU 上处理文件，你可以重写当前的 `foreach` 循环，改用 `Parallel.ForEach()`。回想一下，这个方法已经被重载了很多次；然而，在最简单的形式中，你必须指定包含要处理项的 `IEnumerable<T>` 兼容对象（即 `files` 字符串数组）和一个指向执行工作的方法的 `Action<T>` 委托。

以下是相关的更新，使用了 C# lambda 运算符来代替字面的 `Action<T>` 委托对象。请注意，我们目前*注释掉了*显示执行当前图像文件的线程 ID 的那行代码。请参阅下一节了解原因。

```csharp
// 以并行方式处理图像数据！
Parallel.ForEach(files, currentFile =>
{
    string filename = Path.GetFileName(currentFile);

    // 这行代码现在有问题！请参阅下一节。
    // this.Title = $"正在处理 {filename}，线程
    // {Environment.CurrentManagedThreadId}";

    using (Bitmap bitmap = new Bitmap(currentFile))
    {
        bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
        bitmap.Save(Path.Combine(outputDirectory, filename));
    }
});
```

## 在辅助线程上访问 UI 元素

你会注意到，我注释掉了之前更新主窗口标题以显示当前执行线程 ID 的那行代码。如前所述，GUI 控件与创建它们的线程具有“线程关联性”。如果辅助线程试图访问它们未直接创建的控件，将导致运行时异常。然而，这并不一定会发生，并且可能不会引发异常。线程问题取决于许多不同的变量，通常是间歇性的且很难重现。

> **注意：** 让我重申一下前面的观点：当你调试多线程应用程序时，有时可以捕获到辅助线程“触碰”主线程上创建的控件时出现的错误。然而，通常当你运行应用程序时，它可能看起来运行正常（或者可能立即出错）。在你采取预防措施（接下来会讨论）之前，你的应用程序在这种情况下有可能引发运行时错误。

一种允许这些辅助线程以线程安全方式访问控件的方法是另一种以委托为中心的技术，具体来说是*匿名委托*。WPF 中的 `Control` 父类定义了一个 `Dispatcher` 对象，它管理线程的工作项。该对象有一个名为 `Invoke()` 的方法，它接受一个 `System.Delegate` 作为输入。当你在涉及辅助线程的编码上下文中时，可以调用此方法，以提供一种线程安全的方式来更新给定控件的 UI。现在，虽然你可以直接编写所有必需的委托代码，但大多数开发人员使用表达式语法作为简单的替代方案。以下是之前注释掉的代码语句的相关更新内容：

```csharp
// 哎呀！这行代码不再起作用了！
//this.Title = $"正在处理 {filename}，线程 {Environment.CurrentManagedThreadId}";

// 在 Form 对象上调用 Invoke，以允许辅助线程以线程安全的方式访问控件。
Dispatcher?.Invoke(() =>
{
    this.Title = $"正在处理 {filename}";
});

using (Bitmap bitmap = new Bitmap(currentFile))
{
    bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
    bitmap.Save(Path.Combine(outputDirectory, filename));
}
```

现在，如果你运行程序，TPL 确实会将工作负载分配给线程池中的多个线程，尽可能多地使用 CPU。然而，由于 `Title` 总是从主线程更新，`Title` 更新代码不再显示当前线程，并且在所有图像处理完成之前，如果你在文本框中输入内容，你将看不到任何内容！原因是主 UI 线程仍然被阻塞，等待所有其他线程完成它们的工作。

## Task 类
```


