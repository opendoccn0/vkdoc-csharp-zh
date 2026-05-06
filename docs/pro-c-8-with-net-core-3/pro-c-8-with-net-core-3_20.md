# 14. 进程、应用程序域和加载上下文

在本章中，你将深入探讨程序集如何由运行时承载的细节，并理解进程、应用程序域和对象上下文之间的关系。

简而言之，*应用程序域*（或简称为 *AppDomain*）是给定进程内的逻辑子分区，用于承载一组相关的 .NET Core 程序集。你将看到，AppDomain 进一步细分为*上下文边界*，用于对具有相似需求的 .NET Core 对象进行分组。利用上下文的概念，运行时能够确保具有特殊需求的对象得到适当处理。

虽然你日常的许多编程任务可能不直接涉及进程、AppDomain 或对象上下文，但在使用众多 .NET Core API（包括多线程、并行处理和对象序列化）时，理解这些主题非常重要。

## Windows 进程的作用

在 .NET/.NET Core 平台发布之前，“进程”的概念就已经存在于基于 Windows 的操作系统中。简单来说，*进程*是一个正在运行的程序。但正式地说，进程是一个操作系统级别的概念，用于描述一组资源（如外部代码库和主线程）以及运行应用程序所使用的必要内存分配。对于每个加载到内存中的 .NET Core 应用程序，操作系统都会在其生命周期内创建一个独立且隔离的进程。

使用这种应用程序隔离方法，结果是一个更加健壮和稳定的运行时环境，因为一个进程的失败不会影响另一个进程的功能。此外，一个进程中的数据不能被另一个进程直接访问，除非你使用特定的工具，如 `System.IO.Pipes` 或 `MemoryMappedFile` 类。鉴于这些要点，你可以将进程视为运行应用程序的一个固定、安全的边界。

每个 Windows 进程都被分配一个唯一的进程标识符（PID），并且可以由操作系统根据需要（以及通过编程方式）独立加载和卸载。你可能知道，Windows 任务管理器实用程序（在 Windows 上通过 Ctrl+Shift+Esc 组合键激活）的“进程”选项卡允许你查看给定机器上运行进程的各种统计信息。“详细信息”选项卡允许你查看分配的 PID 和映像名称（见图 14-1）。

![../images/340876_9_En_14_Chapter/340876_9_En_14_Fig1_HTML.jpg](img/340876_9_En_14_Fig1_HTML.jpg)

图 14-1. Windows 任务管理器



### 线程的作用

每个 Windows 进程都包含一个初始“线程”，它作为应用程序的入口点。第 15 章详细介绍了在 .NET Core 平台下构建多线程应用程序的细节；然而，为了便于理解此处讨论的主题，你需要了解一些基本定义。首先，*线程*是进程内的一条执行路径。正式来说，由进程入口点创建的第一个线程被称为*主线程*。任何 .NET Core 程序（控制台应用程序、Windows 服务、WPF 应用程序等）都通过 `Main()` 方法标记其入口点。当调用此方法时，主线程会自动创建。

包含单个主执行线程的进程本质上是*线程安全*的，因为在任何给定时间，只有一个线程可以访问应用程序中的数据。然而，单线程进程（尤其是基于 GUI 的进程）如果这个单线程正在执行复杂操作（例如打印长篇文本文件、执行密集型数学计算或尝试连接到数千英里外的远程服务器），通常会对用户显得有点无响应。

鉴于单线程应用程序的这一潜在缺点，.NET Core 支持的操作系统（以及 .NET Core 平台本身）使得主线程能够使用少量 API 函数（例如 `CreateThread`）来生成额外的辅助线程（也称为*工作线程*）。每个线程（主线程或辅助线程）都成为进程中一条独特的执行路径，并且可以并发访问进程内所有共享数据点。

你可能已经猜到，开发人员通常会创建额外的线程来帮助提高程序的整体响应能力。多线程进程营造出一种多个活动几乎同时发生的假象。例如，一个应用程序可能会生成一个工作线程来执行一项劳动密集型工作单元（同样，例如打印大型文本文件）。当这个辅助线程忙碌工作时，主线程仍然能够响应用户输入，这使整个进程有可能提供更高的性能。然而，实际情况可能并非如此：在单个进程中使用过多线程实际上会*降低*性能，因为 CPU 必须在进程中的活动线程之间切换（这需要时间）。

在某些机器上，多线程通常只是操作系统提供的一种假象。搭载单个（非超线程）CPU 的机器实际上无法同时处理多个线程。相反，单个 CPU 会基于线程的优先级等因素，在一个时间单位（称为*时间片*）内执行一个线程。当一个线程的时间片用完时，现有线程会被挂起，以允许另一个线程执行其任务。为了让线程记住在被踢出之前正在做什么，每个线程都被赋予写入线程本地存储（TLS）的能力，并拥有一个独立的调用栈，如图 14-2 所示。

![../images/340876_9_En_14_Chapter/340876_9_En_14_Fig2_HTML.jpg](img/340876_9_En_14_Fig2_HTML.jpg)

图 14-2. Windows 进程/线程关系

如果你对线程主题不熟悉，不必纠结于细节。此时，只需记住线程是 Windows 进程内的一条独特执行路径。每个进程都有一个主线程（通过可执行文件的入口点创建），并且可能包含通过编程方式创建的额外线程。

## 使用 .NET Core 与进程交互

虽然进程和线程并非新事物，但在 .NET Core 平台下与这些基本元素交互的方式已经发生了相当大的变化（变得更好）。为了为理解构建多线程程序集的世界铺平道路（参见第 15 章），让我们首先了解如何使用 .NET Core 基类库与进程交互。

`System.Diagnostics` 命名空间定义了许多类型，允许你以编程方式与进程以及各种诊断相关类型（如系统事件日志和性能计数器）进行交互。在本章中，我们只关注表 14-1 中定义的以进程为中心的类型。

表 14-1. `System.Diagnostics` 命名空间的选定成员

| `System.Diagnostics` 命名空间中与进程相关的类型 | 含义 |
| --- | --- |
| `Process` | `Process` 类提供对本地和远程进程的访问，还允许你以编程方式启动和停止进程。 |
| `ProcessModule` | 此类型表示加载到特定进程中的模块（`*.dll` 或 `*.exe`）。请注意，`ProcessModule` 类型可以表示*任何*模块——基于 COM 的、基于 .NET 的或传统的基于 C 的二进制文件。 |
| `ProcessModuleCollection` | 这提供了一个强类型的 `ProcessModule` 对象集合。 |
| `ProcessStartInfo` | 这指定了通过 `Process.Start()` 方法启动进程时使用的一组值。 |
| `ProcessThread` | 此类型表示给定进程内的一个线程。请注意，`ProcessThread` 是用于诊断进程线程集的类型，而不是用于在进程内生成新执行线程的类型。 |
| `ProcessThreadCollection` | 这提供了一个强类型的 `ProcessThread` 对象集合。 |

`System.Diagnostics.Process` 类允许你分析给定机器（本地或远程）上运行的进程。`Process` 类还提供了一些成员，允许你以编程方式启动和终止进程、查看（或修改）进程的优先级级别，以及获取给定进程内的活动线程和/或已加载模块的列表。表 14-2 列出了 `System.Diagnostics.Process` 的一些关键属性。

表 14-2. `Process` 类型的选定属性

| 属性 | 含义 |
| --- | --- |
| `ExitTime` | 此属性获取与已终止进程关联的时间戳（以 `DateTime` 类型表示）。 |
| `Handle` | 此属性返回操作系统分配给该进程的句柄（以 `IntPtr` 表示）。这在构建需要与非托管代码通信的 .NET 应用程序时可能很有用。 |
| `Id` | 此属性获取关联进程的 PID。 |
| `MachineName` | 此属性获取关联进程正在其上运行的计算机名称。 |
| `MainWindowTitle` | `MainWindowTitle` 获取进程主窗口的标题（如果进程没有主窗口，你将收到一个空的 `string`）。 |
| `Modules` | 此属性提供对强类型 `ProcessModuleCollection` 类型的访问，该类型表示当前进程中加载的模块集（`*.dll` 或 `*.exe`）。 |
| `ProcessName` | 此属性获取进程的名称（正如你所料，即应用程序本身的名称）。 |
| `Responding` | 此属性获取一个值，该值指示进程的用户界面是否正在响应用户输入（或者当前是否“挂起”）。 |
| `StartTime` | 此属性获取关联进程启动的时间（通过 `DateTime` 类型表示）。 |
| `Threads` | 此属性获取关联进程中正在运行的线程集（通过 `ProcessThread` 对象的集合表示）。 |



除了刚刚检查的属性之外，`System.Diagnostics.Process`还定义了一些有用的方法（见表 14-3）。

表 14-3. `Process`类型的选择方法

| 方法 | 含义 |
| --- | --- |
| `CloseMainWindow()` | 此方法通过向具有用户界面的进程的主窗口发送关闭消息来关闭该进程。 |
| `GetCurrentProcess()` | 此静态方法返回一个新的`Process`对象，该对象表示当前活动的进程。 |
| `GetProcesses()` | 此静态方法返回一个在给定机器上运行的新`Process`对象数组。 |
| `Kill()` | 此方法立即停止关联的进程。 |
| `Start()` | 此方法启动一个进程。 |

### 枚举正在运行的进程

为了说明操作`Process`对象的过程，创建一个名为`ProcessManipulator`的 C#控制台应用程序项目，并在`Program`类中定义以下静态辅助方法（请确保在代码文件中导入`System.Diagnostics`和`System.Linq`命名空间）：

```csharp
static void ListAllRunningProcesses()
{
    // 获取本地机器上的所有进程，按 PID 排序。
    var runningProcs =
        from proc
        in Process.GetProcesses(".")
        orderby proc.Id
        select proc;
    // 打印每个进程的 PID 和名称。
    foreach(var p in runningProcs)
    {
        string info = $"-> PID: {p.Id}\tName: {p.ProcessName}";
        Console.WriteLine(info);
    }
    Console.WriteLine("************************************\n");
}
```

静态方法`Process.GetProcesses()`返回一个`Process`对象数组，这些对象代表目标机器上正在运行的进程（此处点号表示本地计算机）。获取`Process`对象数组后，您可以调用表 14-2 和 14-3 中列出的任何成员。这里，我们只是按 PID 排序显示每个进程的 PID 和名称。按如下方式更新`Main()`方法：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Processes *****\n");
    ListAllRunningProcesses();
    Console.ReadLine();
}
```

运行应用程序时，您将看到本地计算机上所有进程的名称和 PID。以下是我当前机器上的部分输出（您的输出很可能不同）：

```
***** Fun with Processes *****
-> PID: 0       Name: Idle
-> PID: 4       Name: System
-> PID: 104     Name: Secure System
-> PID: 176     Name: Registry
-> PID: 908     Name: svchost
-> PID: 920     Name: smss
-> PID: 1016    Name: csrss
-> PID: 1020    Name: NVDisplay.Container
-> PID: 1104    Name: wininit
-> PID: 1112    Name: csrss
************************************
```

### 调查特定进程

除了获取给定机器上所有正在运行的进程的完整列表之外，静态方法`Process.GetProcessById()`允许您通过关联的 PID 获取单个`Process`对象。如果您请求访问一个不存在的 PID，则会抛出`ArgumentException`异常。例如，如果您有兴趣获取一个代表 PID 为 987 的进程的`Process`对象，可以编写以下代码：

```csharp
// 如果没有 PID 为 987 的进程，将引发运行时异常。
static void GetSpecificProcess()
{
    Process theProc = null;
    try
    {
        theProc = Process.GetProcessById(987);
    }
    catch(ArgumentException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

至此，您已经学会了如何获取所有进程的列表，以及如何通过 PID 查找获取机器上的特定进程。虽然发现 PID 和进程名称有一定用处，但`Process`类还允许您发现给定进程中使用的当前线程和库集。让我们看看如何做到这一点。

### 调查进程的线程集

线程集由强类型的`ProcessThreadCollection`集合表示，该集合包含一些单独的`ProcessThread`对象。为了说明，将以下额外的静态辅助函数添加到您当前的应用程序中：

```csharp
static void EnumThreadsForPid(int pID)
{
    Process theProc = null;
    try
    {
        theProc = Process.GetProcessById(pID);
    }
    catch(ArgumentException ex)
    {
        Console.WriteLine(ex.Message);
        return;
    }
    // 列出指定进程中每个线程的统计信息。
    Console.WriteLine(
        "Here are the threads used by: {0}", theProc.ProcessName);
    ProcessThreadCollection theThreads = theProc.Threads;
    foreach(ProcessThread pt in theThreads)
    {
        string info =
            $"-> Thread ID: {pt.Id}\tStart Time: {pt.StartTime.ToShortTimeString()}\tPriority: {pt.PriorityLevel}";
        Console.WriteLine(info);
    }
    Console.WriteLine("************************************\n");
}
```

如您所见，`System.Diagnostics.Process`类型的`Threads`属性提供了对`ProcessThreadCollection`类的访问。这里，我们打印客户端指定进程中每个线程的分配线程 ID、开始时间和优先级级别。现在，更新程序的`Main()`方法，提示用户输入要调查的 PID，如下所示：

```csharp
static void Main(string[] args)
{
    ...
    // 提示用户输入 PID 并打印出活动线程集。
    Console.WriteLine("***** Enter PID of process to investigate *****");
    Console.Write("PID: ");
    string pID = Console.ReadLine();
    int theProcID = int.Parse(pID);
    EnumThreadsForPid(theProcID);
    Console.ReadLine();
}
```

运行程序时，您现在可以输入机器上任何进程的 PID，并查看该进程中使用的线程。以下输出显示了我机器上 PID 为 61356 的进程（恰好是 Chrome）使用的部分线程列表：

```
***** Enter PID of process to investigate *****
PID: 61356
Here are the threads used by: chrome
-> Thread ID: 27068   Start Time: 04:34 PM  Priority: Normal
-> Thread ID: 40072   Start Time: 04:34 PM  Priority: Normal
-> Thread ID: 60516   Start Time: 04:34 PM  Priority: Normal
-> Thread ID: 33568   Start Time: 04:34 PM  Priority: Normal
-> Thread ID: 11568   Start Time: 04:34 PM  Priority: Normal
-> Thread ID: 7564    Start Time: 04:34 PM  Priority: Normal
-> Thread ID: 34904   Start Time: 04:34 PM  Priority: Normal
-> Thread ID: 40344   Start Time: 04:34 PM  Priority: Normal
-> Thread ID: 34060   Start Time: 04:34 PM  Priority: Normal
-> Thread ID: 52780   Start Time: 04:34 PM  Priority: Normal
-> Thread ID: 56156   Start Time: 04:34 PM  Priority: Normal
-> Thread ID: 2004    Start Time: 04:34 PM  Priority: Normal
-> Thread ID: 28968   Start Time: 04:34 PM  Priority: Lowest
-> Thread ID: 23156   Start Time: 04:34 PM  Priority: Normal
-> Thread ID: 31000   Start Time: 04:34 PM  Priority: Normal
-> Thread ID: 22536   Start Time: 04:34 PM  Priority: Normal
-> Thread ID: 10272   Start Time: 04:34 PM  Priority: Normal
************************************
```

除了`Id`、`StartTime`和`PriorityLevel`之外，`ProcessThread`类型还有其他感兴趣的成员。表 14-4 记录了一些感兴趣的成员。

表 14-4. `ProcessThread`类型的选择成员



| 成员 | 含义 |
| --- | --- |
| `CurrentPriority` | 获取线程的当前优先级 |
| `Id` | 获取线程的唯一标识符 |
| `IdealProcessor` | 设置此线程运行的首选处理器 |
| `PriorityLevel` | 获取或设置线程的优先级级别 |
| `ProcessorAffinity` | 设置关联线程可以运行的处理器 |
| `StartAddress` | 获取操作系统调用以启动此线程的函数的内存地址 |
| `StartTime` | 获取操作系统启动线程的时间 |
| `ThreadState` | 获取此线程的当前状态 |
| `TotalProcessorTime` | 获取此线程使用处理器的总时间 |
| `WaitReason` | 获取线程等待的原因 |

在继续阅读之前，请注意，`ProcessThread` 类型*并非*用于在 .NET Core 平台下创建、挂起或终止线程的实体。相反，`ProcessThread` 是一个用于获取正在运行的进程中活动 Windows 线程的诊断信息的工具。再次提醒，你将在第 15 章中研究如何使用 `System.Threading` 命名空间构建多线程应用程序。

### 调查进程的模块集

接下来，让我们看看如何遍历给定进程中托管的已加载模块数量。在讨论进程时，*模块*是一个通用术语，用于描述由特定进程托管的给定 `*.dll`（或 `*.exe` 本身）。当你通过 `Process.Modules` 属性访问 `ProcessModuleCollection` 时，你可以枚举进程中托管的*所有模块*：基于 .NET Core、基于 COM 或传统的基于 C 的库。思考以下基于 PID 枚举特定进程中模块的附加辅助函数：

```
static void EnumModsForPid(int pID)
{
Process theProc = null;
try
{
theProc = Process.GetProcessById(pID);
}
catch(ArgumentException ex)
{
Console.WriteLine(ex.Message);
return;
}
Console.WriteLine("以下是 {0} 的已加载模块：",
theProc.ProcessName);
ProcessModuleCollection theMods = theProc.Modules;
foreach(ProcessModule pm in theMods)
{
string info = $"-> 模块名称: {pm.ModuleName}";
Console.WriteLine(info);
}
Console.WriteLine("************************************\n");
}
```

为了查看一些可能的输出，让我们检查托管当前示例程序（`ProcessManipulator`）的进程的已加载模块。为此，运行应用程序，通过任务管理器识别分配给 `ProcessManipulator.exe` 的 PID，并将此值传递给 `EnumModsForPid()` 方法（确保相应地更新你的 `Main()` 方法）。完成后，你可能会惊讶地看到一个简单的控制台应用程序项目所使用的 `*.dll` 列表（`GDI32.dll`、`USER32.dll`、`ole32.dll` 等）。以下输出是已加载模块的部分列表（为简洁起见已编辑）：

```
以下是 ProcessManipulator 的（部分）已加载模块：
-> 模块名称: ProcessManipulator.exe
-> 模块名称: ntdll.dll
-> 模块名称: KERNEL32.DLL
-> 模块名称: KERNELBASE.dll
-> 模块名称: USER32.dll
-> 模块名称: win32u.dll
-> 模块名称: GDI32.dll
-> 模块名称: gdi32full.dll
-> 模块名称: msvcp_win.dll
-> 模块名称: coreclr.dll
-> 模块名称: ole32.dll
-> 模块名称: OLEAUT32.dll
-> 模块名称: bcrypt.dll
-> 模块名称: System.Memory.dll
-> 模块名称: Microsoft.Win32.Primitives.dll
-> 模块名称: System.Resources.ResourceManager.dll
-> 模块名称: System.Runtime.InteropServices.dll
-> 模块名称: System.Collections.NonGeneric.dll
-> 模块名称: System.Collections.dll
************************************
```

### 以编程方式启动和停止进程

此处研究的 `System.Diagnostics.Process` 类的最后方面是 `Start()` 和 `Kill()` 方法。正如你可以从其名称中推断的那样，这些成员分别提供了一种以编程方式启动和终止进程的方法。例如，考虑以下静态 `StartAndKillProcess()` 辅助方法：

注意

根据操作系统的安全设置，你可能需要以管理员权限运行 Visual Studio 才能启动新进程。

```
static void StartAndKillProcess()
{
Process ffProc = null;
// 启动 Firefox，并访问 Facebook！
try
{
ffProc = Process.Start(@"C:\Program Files\Mozilla Firefox\firefox.exe", "www.facebook.com");
}
catch (InvalidOperationException ex)
{
Console.WriteLine(ex.Message);
}
Console.Write("--> 按回车键终止 {0}...",
ffProc.ProcessName);
Console.ReadLine();
// 终止所有 firefox.exe 进程。
try
{
foreach (var p in Process.GetProcessesByName("FireFox"))
{
p.Kill(true);
}
}
catch (InvalidOperationException ex)
{
Console.WriteLine(ex.Message);
}
}
```

静态的 `Process.Start()` 方法已被重载多次。至少，你需要指定要启动的进程的路径和文件名。此示例使用了 `Start()` 方法的一个变体，该变体允许你指定要传递给程序入口点的任何附加参数，在本例中为要加载的网页。

调用 `Start()` 方法后，你将获得对新激活进程的引用。当你想终止该进程时，只需调用实例级别的 `Kill()` 方法。在此示例中，由于 FireFox 会启动大量进程，因此你正在循环遍历以终止所有已启动的进程。你还需要将对 `Start()` 和 `Kill()` 的调用包装在 `try`/`catch` 块中，以处理任何 `InvalidOperationException` 错误。这在调用 `Kill()` 方法时尤其重要，因为如果在调用 `Kill()` 之前进程已被终止，则会引发此错误。

注意

在 .NET Framework 的早期版本中，`Process.Start` 方法允许使用完整路径和文件名或操作系统的快捷方式（例如“firefox”）来启动进程。对于 .NET Core 和跨平台支持，你必须指定完整路径和文件名。可以使用 `ProcessStartInfo` 来利用操作系统关联，这将在接下来的两节中介绍。



### 使用 `ProcessStartInfo` 类控制进程启动

`Start()` 方法还允许你传入一个 `System.Diagnostics.ProcessStartInfo` 类型，以指定关于给定进程应如何启动的额外信息。以下是 `ProcessStartInfo` 的部分定义（完整详情请参阅文档）：

```
public sealed class ProcessStartInfo : object
{
public ProcessStartInfo();
public ProcessStartInfo(string fileName);
public ProcessStartInfo(string fileName, string arguments);
public string Arguments { get; set; }
public bool CreateNoWindow { get; set; }
public StringDictionary EnvironmentVariables { get; }
public bool ErrorDialog { get; set; }
public IntPtr ErrorDialogParentHandle { get; set; }
public string FileName { get; set; }
public bool LoadUserProfile { get; set; }
public SecureString Password { get; set; }
public bool RedirectStandardError { get; set; }
public bool RedirectStandardInput { get; set; }
public bool RedirectStandardOutput { get; set; }
public Encoding StandardErrorEncoding { get; set; }
public Encoding StandardOutputEncoding { get; set; }
public bool UseShellExecute { get; set; }
public string Verb { get; set; }
public string[] Verbs { get; }
public ProcessWindowStyle WindowStyle { get; set; }
public string WorkingDirectory { get; set; }
}
```

为了说明如何微调进程启动，以下是 `StartAndKillProcess()` 的一个修改版本，它将加载 Firefox 并使用 Windows 关联 `"firefox"` 导航到 [`www.facebook.com`](http://www.facebook.com)：

```
static void StartAndKillProcess()
{
Process ffProc = null;
// 启动 Firefox，并前往 Facebook，窗口最大化。
try
{
ProcessStartInfo startInfo = new
ProcessStartInfo("FireFox", "www.facebook.com");
startInfo.UseShellExecute = true;
ffProc = Process.Start(startInfo);
}
catch (InvalidOperationException ex)
{
Console.WriteLine(ex.Message);
}
...
}
```

在 .NET Core 中，`UseShellExecute` 属性默认为 `false`，而在 .NET 的早期版本中，`UseShellExecute` 属性默认为 `true`。这就是为什么之前的进程启动方式

```
Process.Start("firefox")
```

在不使用 `ProcessStartInfo` 并将 `UseShellExecute` 属性设置为 `true` 的情况下不再有效的原因。

### 利用 `ProcessStartInfo` 使用操作系统谓词

除了使用操作系统快捷方式启动应用程序外，你还可以利用 `ProcessStartInfo` 的文件关联功能。在 Windows 上，如果你右键单击一个 Word 文档，会有编辑或打印该文档的选项。让我们使用 `ProcessStartInfo` 来确定可用的谓词，然后使用它们来操作进程。

创建一个包含以下代码的新方法：

```
static void UseApplicationVerbs()
{
int i = 0;
// 将此路径和名称调整为你机器上的一个文档
ProcessStartInfo si =
new ProcessStartInfo(@"..\..\..\..\..\TestPage.docx");
foreach (var verb in si.Verbs)
{
Console.WriteLine($"  {i++}. {verb}");
}
si.WindowStyle = ProcessWindowStyle.Maximized;
si.Verb = "Edit";
si.UseShellExecute = true;
Process.Start(si);
}
```

当你运行此代码时，第一部分会打印出 Word 文档的所有可用谓词，如下所示：

```
***** Fun with Processes *****
0\. Edit
1\. OnenotePrintto
2\. Open
3\. OpenAsReadOnly
4\. Print
5\. Printto
6\. ViewProtected
```

将 `WindowStyle` 设置为最大化后，谓词被设置为 `Edit`，这将以编辑模式打开文档。如果你将谓词设置为 `Print`，文档将被直接发送到打印机。

现在你已经了解了 Windows 进程的角色以及如何从 C# 代码与之交互，接下来可以准备研究 .NET 应用程序域的概念了。

## 理解 .NET 应用程序域

在 .NET 和 .NET Core 平台下，可执行文件并不像传统的非托管应用程序那样直接托管在 Windows 进程中。相反，.NET 和 .NET Core 可执行文件由进程内一个称为*应用程序域*的逻辑分区托管。这种传统 Windows 进程的分区提供了几个好处，其中包括：

*   应用程序域是 .NET Core 平台与操作系统无关特性的一个关键方面，因为这种逻辑划分抽象了底层操作系统表示已加载可执行文件的方式差异。
*   就处理能力和内存而言，应用程序域的开销远低于一个完整的进程。因此，CoreCLR 能够比正式进程快得多地加载和卸载应用程序域，并能显著提高服务器应用程序的可伸缩性。

应用程序域与进程内的其他应用程序域完全隔离。鉴于此，请注意，在一个应用程序域中运行的应用程序无法获取另一个应用程序域中的任何类型数据（全局变量或静态字段），除非它们使用分布式编程协议。

**注意**

对应用程序域的支持在 .NET Core 中已发生改变。在 .NET Core 中，恰好只有一个应用程序域。不再支持创建应用程序域，因为它们需要运行时支持，并且创建成本通常很高。`ApplicationLoadContext`（本章后面会介绍）在 .NET Core 中提供了程序集隔离。

### `System.AppDomain` 类

`AppDomain` 类在 .NET Core 中已基本弃用。剩余的大部分支持旨在帮助从 .NET 4.x 迁移到 .NET Core。剩余的功能仍然可以提供价值，如下两节所述。

### 与默认应用程序域交互

你的应用程序可以使用静态的 `AppDomain.CurrentDomain` 属性访问默认应用程序域。获得此访问点后，你便能够使用 `AppDomain` 的方法和属性来执行一些运行时诊断。

要学习如何与默认应用程序域交互，首先创建一个名为 `DefaultAppDomainApp` 的新控制台应用程序项目。然后，使用以下逻辑更新你的 `Program` 类，该逻辑将使用 `AppDomain` 类的一些成员简单地显示关于默认应用程序域的一些详细信息：

```
class Program
{
static void Main(string[] args)
{
Console.WriteLine("***** Fun with the default AppDomain *****\n");
DisplayDADStats();
Console.ReadLine();
}
private static void DisplayDADStats()
{
// 获取当前线程的 AppDomain 访问权限。
AppDomain defaultAD = AppDomain.CurrentDomain;
// 打印关于此域的各种统计信息。
Console.WriteLine("Name of this domain: {0}",
defaultAD.FriendlyName);
Console.WriteLine("ID of domain in this process: {0}",
defaultAD.Id);
Console.WriteLine("Is this the default domain?: {0}",
defaultAD.IsDefaultAppDomain());
Console.WriteLine("Base directory of this domain: {0}",
defaultAD.BaseDirectory);
Console.WriteLine("Setup Information for this domain:");
Console.WriteLine("\t Application Base: {0}",
defaultAD.SetupInformation.ApplicationBase);
Console.WriteLine("\t Target Framework: {0}",
defaultAD.SetupInformation.TargetFrameworkName);
}
}
```

此示例的输出如下所示：

```
***** Fun with the default AppDomain *****
Name of this domain: DefaultAppDomainApp
ID of domain in this process: 1
Is this the default domain?: True
Base directory of this domain: C:\GitHub\Books\csharp8-wf\Code\Chapter_14\DefaultAppDomainApp\DefaultAppDomainApp\bin\Debug\netcoreapp3.1\
Setup Information for this domain:
Application Base: C:\GitHub\Books\csharp8-wf\Code\Chapter_14\DefaultAppDomainApp\DefaultAppDomainApp\bin\Debug\netcoreapp3.1\
Target Framework: .NETCoreApp,Version=v3.1
```

请注意，默认应用程序域的名称将与其中包含的可执行文件的名称相同（在此示例中为 `DefaultAppDomainApp.exe`）。另请注意，基目录值（将用于探测外部所需的私有程序集）映射到已部署可执行文件的当前位置。



### 枚举已加载的程序集

还可以使用实例级方法 `GetAssemblies()` 来发现给定应用程序域中所有已加载的 .NET Core 程序集。该方法将返回一个 `Assembly` 对象数组（详见第 17 章）。现在，只需将以下命名空间添加到你的代码文件中：

```
using System.Reflection;
```

为了演示，在 `Program` 类中定义一个名为 `ListAllAssembliesInAppDomain()` 的新方法。这个辅助方法将获取所有已加载的程序集，并打印每个程序集的友好名称和版本。

```
static void ListAllAssembliesInAppDomain()
{
    // 获取当前线程的 AppDomain 访问权限。
    AppDomain defaultAD = AppDomain.CurrentDomain;
    // 现在获取默认 AppDomain 中所有已加载的程序集。
    Assembly[] loadedAssemblies = defaultAD.GetAssemblies();
    Console.WriteLine("***** 以下是 {0} 中加载的程序集 *****\n",
        defaultAD.FriendlyName);
    foreach(Assembly a in loadedAssemblies)
    {
        Console.WriteLine($"-> 名称, 版本: {a.GetName().Name}:{a.GetName().Version}" );
    }
}
```

假设你已经更新了 `Main()` 方法来调用这个新成员，你将看到托管可执行文件的应用程序域当前正在使用以下 .NET Core 库：

```
** 以下是 DefaultAppDomainApp 中加载的程序集 **
-> 名称, 版本: System.Private.CoreLib:4.0.0.0
-> 名称, 版本: DefaultAppDomainApp:1.0.0.0
-> 名称, 版本: System.Runtime:4.2.2.0
-> 名称, 版本: System.Console:4.1.2.0
-> 名称, 版本: System.Threading:4.1.2.0
-> 名称, 版本: System.Runtime.Extensions:4.2.2.0
-> 名称, 版本: System.Text.Encoding.Extensions:4.1.2.0
```

现在要明白，随着你编写新的 C# 代码，已加载程序集的列表随时可能发生变化。例如，假设你更新了 `ListAllAssembliesInAppDomain()` 方法，使其使用 LINQ 查询按名称对已加载的程序集进行排序，如下所示：

```
using System.Linq;
static void ListAllAssembliesInAppDomain()
{
    // 获取当前线程的 AppDomain 访问权限。
    AppDomain defaultAD = AppDomain.CurrentDomain;
    // 现在获取默认 AppDomain 中所有已加载的程序集。
    var loadedAssemblies =
        defaultAD.GetAssemblies().OrderBy(x=>x.GetName().Name);
    Console.WriteLine("***** 以下是 {0} 中加载的程序集 *****\n", defaultAD.FriendlyName);
    foreach(Assembly a in loadedAssemblies)
    {
        Console.WriteLine($"-> 名称, 版本: {a.GetName().Name}:{a.GetName().Version}" );
    }
}
```

如果你再次运行该程序，你会看到 `System.Linq.dll` 也已加载到内存中。

```
** 以下是 DefaultAppDomainApp 中加载的程序集 **
-> 名称, 版本: DefaultAppDomainApp:1.0.0.0
-> 名称, 版本: System.Console:4.1.2.0
-> 名称, 版本: System.Linq:4.2.2.0
-> 名称, 版本: System.Private.CoreLib:4.0.0.0
-> 名称, 版本: System.Runtime:4.2.2.0
-> 名称, 版本: System.Runtime.Extensions:4.2.2.0
-> 名称, 版本: System.Text.Encoding.Extensions:4.1.2.0
-> 名称, 版本: System.Threading:4.1.2.0
```

### 使用应用程序加载上下文进行程序集隔离

正如你刚才所见，AppDomain 是用于托管 .NET Core 程序集的逻辑分区。此外，应用程序域可以进一步细分为多个加载上下文边界。从概念上讲，加载上下文为加载、解析以及可能卸载一组程序集创建了一个作用域。简而言之，.NET Core 加载上下文为单个 AppDomain 提供了一种为给定对象建立“特定归属地”的方法。

**注意**

虽然理解进程和应用程序域非常重要，但大多数 .NET Core 应用程序永远不会要求你处理对象上下文。我包含这些概述材料只是为了描绘更完整的图景。

`AssemblyLoadContext` 类提供了将其他程序集加载到其自身上下文中的能力。为了演示，首先向你的解决方案中添加另一个项目。你可以通过右键单击解决方案资源管理器中的解决方案节点，选择“添加”➤“新建项目”，然后在你的项目中添加一个名为 `ClassLibrary1` 的 .NET Core 类库来实现。在这个类库中，添加我们的基类 `Car`，如下所示：

```
public class Car
{
    public string PetName { get; set; }
    public string Make { get; set; }
    public int Speed { get; set; }
}
```

通过右键单击 `DefaultAppDomainApp` 项目，选择“添加”➤“引用”，来添加对这个新项目的引用。在左侧栏中选择“项目”➤“解决方案”选项，然后选中 `ClassLibrary1` 复选框，如图 14-3 所示。

![../images/340876_9_En_14_Chapter/340876_9_En_14_Fig3_HTML.jpg](img/340876_9_En_14_Fig3_HTML.jpg)

**图 14-3.** 添加项目引用

有了这个新程序集后，添加以下 using 语句：

```
using System.IO;
using System.Runtime.Loader;
```

然后在你的 `Program` 类中添加另一个方法，如下所示：

```
static void LoadAdditionalAssembliesDifferentContexts()
{
    var path =
        Path.Combine(AppDomain.CurrentDomain.BaseDirectory,
        "ClassLibrary1.dll");
    AssemblyLoadContext lc1 =
        new AssemblyLoadContext("NewContext1",false);
    var cl1 = lc1.LoadFromAssemblyPath(path);
    var c1 = cl1.CreateInstance("ClassLibrary1.Car");
    AssemblyLoadContext lc2 =
        new AssemblyLoadContext("NewContext2",false);
    var cl2 = lc2.LoadFromAssemblyPath(path);
    var c2 = cl2.CreateInstance("ClassLibrary1.Car");
    Console.WriteLine("*** 在不同上下文中加载附加程序集 ***");
    Console.WriteLine($"Assembly1.Equals(Assembly2) {cl1.Equals(cl2)}");
    Console.WriteLine($"Assembly1 == Assembly2 {cl1 == cl2}");
    Console.WriteLine($"Class1.Equals(Class2) {c1.Equals(c2)}");
    Console.WriteLine($"Class1 == Class2 {c1 == c2}");
}
```

第一行使用静态方法 `Path.Combine` 来构建 `ClassLibrary1` 程序集的目录。

**注意**

你可能想知道为什么为将要动态加载的程序集创建了引用。这是为了确保在项目生成时，`ClassLibrary1` 程序集也能生成，并且位于与 `DefaultAppDomainApp` 相同的目录中。

接下来，代码创建了一个名为 `NewContext1` 且不支持卸载的新 `AssemblyLoadContext`。这个 `LoadContext` 用于加载 `ClassLibrary1` 程序集，然后创建一个 `Car` 类的实例。如果其中一些代码对你来说是新的，将在第 19 章中更详细地解释。这个过程使用一个新的 `AssemblyLoadContext` 重复进行，然后比较程序集和类的相等性。当你运行这个新方法时，你将看到以下输出：

```
*** 在不同上下文中加载附加程序集 ***
Assembly1.Equals(Assembly2) False
Assembly1 == Assembly2 False
Class1.Equals(Class2) False
Class1 == Class2 False
```

这表明同一个程序集已被加载到应用程序域中两次。正如预期的那样，这些类也是不同的。

接下来，添加一个将从同一个 `AssemblyLoadContext` 加载程序集的新方法：



```csharp
static void LoadAdditionalAssembliesSameContext()
{
var path =
Path.Combine(AppDomain.CurrentDomain.BaseDirectory,
"ClassLibrary1.dll");
AssemblyLoadContext lc1 =
new AssemblyLoadContext(null,false);
var cl1 = lc1.LoadFromAssemblyPath(path);
var c1 = cl1.CreateInstance("ClassLibrary1.Car");
var cl2 = lc1.LoadFromAssemblyPath(path);
var c2 = cl2.CreateInstance("ClassLibrary1.Car");
Console.WriteLine("*** Loading Additional Assemblies in Same Context ***");
Console.WriteLine($"Assembly1.Equals(Assembly2) {cl1.Equals(cl2)}");
Console.WriteLine($"Assembly1 == Assembly2 {cl1 == cl2}");
Console.WriteLine($"Class1.Equals(Class2) {c1.Equals(c2)}");
Console.WriteLine($"Class1 == Class2 {c1 == c2}");
}
```

这段代码的主要区别在于只创建了一个 `AssemblyLoadContext`。现在，当 `ClassLibrary1` 程序集被加载两次时，第二个程序集只是第一个程序集实例的一个指针。运行代码会产生以下输出：

```
*** Loading Additional Assemblies in Same Context ***
Assembly1.Equals(Assembly2) True
Assembly1 == Assembly2 True
Class1.Equals(Class2) False
Class1 == Class2 False
```

## 总结进程、AppDomain 和加载上下文

至此，你应该对 .NET Core 程序集如何被运行时托管有了更清晰的认识。如果前面的内容对你来说似乎有点过于底层，不必担心。在大多数情况下，.NET Core 会自动为你处理进程、应用程序域和加载上下文的细节。不过，好消息是，这些信息为理解 .NET Core 平台下的多线程编程奠定了坚实的基础。

## 本章小结

本章的重点是深入探讨 .NET Core 应用程序是如何被 .NET Core 平台托管的。如你所见，长期以来 Windows 进程的概念在底层已经发生了改变，以适应 CoreCLR 的需求。单个进程（可以通过 `System.Diagnostics.Process` 类型以编程方式操作）现在由一个应用程序域组成，该域代表了进程内隔离且独立的边界。

一个应用程序域能够托管和执行任意数量的相关程序集。此外，单个应用程序域可以包含任意数量的加载上下文，以实现进一步的程序集隔离。通过使用这种额外的类型隔离级别，CoreCLR 可以确保具有特殊需求的对象得到正确处理。

