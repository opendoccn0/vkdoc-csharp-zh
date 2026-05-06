# 进程、应用程序域和加载上下文

虽然你日常的编程任务可能不直接涉及进程、应用程序域或对象上下文，但理解这些主题对于使用众多`.NET Core`API（包括多线程、并行处理和对象序列化）非常重要。

## Windows 进程的角色

在`.NET/.NET Core`平台发布之前，“进程”的概念就已经存在于基于 Windows 的操作系统中。简单来说，*进程*是一个正在运行的程序。然而，从正式角度讲，进程是一个操作系统级别的概念，用于描述一组资源（如外部代码库和主线程）以及运行应用程序所使用的必要内存分配。

对于每个加载到内存中的`.NET Core`应用程序，操作系统会为其生命周期创建一个独立且隔离的进程。

使用这种应用程序隔离方法，结果是一个更加健壮和稳定的运行时环境，因为一个进程的失败不会影响另一个进程的功能。此外，除非你使用特定工具（如`System.IO.Pipes`或`MemoryMappedFile`类），否则一个进程中的数据不能被另一个进程直接访问。基于这些要点，你可以将进程视为运行应用程序的一个固定、安全的边界。

每个 Windows 进程都被分配一个唯一的进程标识符（PID），并且可以由操作系统根据需要（以及通过编程方式）独立加载和卸载。你可能知道，Windows 任务管理器实用程序（在 Windows 上通过`Ctrl+Shift+Esc`组合键激活）的“进程”选项卡允许你查看有关给定机器上正在运行的进程的各种统计信息。“详细信息”选项卡允许你查看分配的 PID 和映像名称（见图 14-1）。

© Andrew Troelsen, Phil Japikse 2022
A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_14`](https://doi.org/10.1007/978-1-4842-7869-7_14#DOI)

![图 14-1](img/index-601_1.png)

***图 14-1.** Windows 任务管理器*

## 线程的角色

每个 Windows 进程都包含一个初始“线程”，它作为应用程序的入口点。第 [15 章](https://doi.org/10.1007/978-1-4842-7869-7_15) 详细介绍了在`.NET Core`平台下构建多线程应用程序的细节；然而，为了便于理解这里介绍的主题，你需要一些工作定义。首先，*线程*是进程内的一条执行路径。正式来说，由进程入口点创建的第一个线程被称为*主线程*。任何`.NET Core`程序（控制台应用程序、Windows 服务、WPF 应用程序等）都通过`Main()`方法或包含顶级语句的文件（如本书前面所示，这会被转换为`Program`类和`Main()`方法）来标记其入口点。当这段代码被调用时，主线程会自动创建。

包含单个主执行线程的进程本质上是*线程安全*的，因为在给定时间只有一个线程可以访问应用程序中的数据。然而，单线程进程（尤其是基于 GUI 的进程）如果这个单线程正在执行复杂操作（例如打印冗长的文本文件、执行数学密集型计算或尝试连接到数千英里外的远程服务器），通常会对用户显得有点不响应。

鉴于单线程应用程序的这个潜在缺点，`.NET Core`支持的操作系统（以及`.NET Core`平台本身）使得主线程可以使用少量 API 函数（如`CreateThread()`）来生成额外的辅助线程（也称为*工作线程*）。每个线程（主线程或辅助线程）都成为进程中的一条唯一执行路径，并且可以并发访问进程内的所有共享数据点。

你可能已经猜到，开发人员通常会创建额外的线程来帮助提高程序的整体响应能力。多线程进程提供了许多活动同时发生的假象。例如，一个应用程序可能会生成一个工作线程来执行劳动密集型的工作单元（再次强调，例如打印大型文本文件）。当这个辅助线程在忙碌时，主线程仍然对用户输入保持响应，这使得整个进程有可能提供更好的性能。然而，实际情况可能并非如此：在单个进程中使用过多线程实际上会*降低*性能，因为 CPU 必须在进程中的活动线程之间切换（这需要时间）。

在某些机器上，多线程通常只是操作系统提供的一种假象。拥有单个（非超线程）CPU 的机器实际上无法同时处理多个线程。相反，单个 CPU 会基于线程的优先级等因素，在一个时间单位（称为*时间片*）内执行一个线程。当一个线程的时间片用完时，现有线程会被挂起，以允许另一个线程执行其任务。为了让线程记住在被踢出之前正在做什么，每个线程都被赋予写入线程本地存储（TLS）的能力，并提供一个单独的调用栈，如图 14-2 所示。

***图 14-2.** Windows 进程/线程关系*

如果线程对你来说是新手，不必纠结于细节。此时，只需记住线程是 Windows 进程内的一条唯一执行路径。每个进程都有一个主线程（通过可执行文件的入口点创建），并且可能包含通过编程方式创建的额外线程。

## 使用 .NET Core 与进程交互

虽然进程和线程并不是什么新鲜事物，但在`.NET Core`平台下与这些原语交互的方式已经发生了很大变化（变得更好）。为了为理解构建多线程程序集的世界铺平道路（见第 [15](https://doi.org/10.1007/978-1-4842-7869-7_15) 章），让我们首先了解如何使用`.NET Core`基类库与进程交互。

`System.Diagnostics`命名空间定义了多种类型，允许你以编程方式与进程以及各种诊断相关类型（如系统事件日志和性能计数器）进行交互。在本章中，我们只关注表 14-1 中定义的进程中心类型。

***表 14-1.** System.Diagnostics 命名空间的选定成员*

| `System.Diagnostics`命名空间的进程中心类型 | 含义 |
| :--- | :--- |
| `Process` | `Process`类提供对本地和远程进程的访问，并允许你以编程方式启动和停止进程。 |
| `ProcessModule` | 此类型表示加载到进程中的模块（`*.dll`或`*.exe`）。请注意，`ProcessModule`类型可以表示*任何*模块——基于 COM、基于 .NET 或传统的基于 C 的二进制文件。 |
| `ProcessModuleCollection` | 这提供了一个强类型的`ProcessModule`对象集合。 |
| `ProcessStartInfo` | 这指定了通过`Process.Start()`方法启动进程时使用的一组值。 |
| `ProcessThread` | 此类型表示给定进程内的一个线程。请注意，`ProcessThread`是用于诊断进程线程集的类型，而不是用于在进程内生成新执行线程的类型。 |
| `ProcessThreadCollection` | 这提供了一个强类型的`ProcessThread`对象集合。 |

`System.Diagnostics.Process`类允许你分析给定机器上正在运行的进程。



`machine`（本地或远程）。`Process` 类还提供了一些成员，允许你以编程方式启动和终止进程、查看（或修改）进程的优先级级别，以及获取给定进程中的活动线程和/或已加载模块列表。表 14-2 列出了 `System.Diagnostics.Process` 的一些关键属性。

**表 14-2.** `Process` 类型的部分属性

| 属性 | 含义 |
| --- | --- |
| `ExitTime` | 该属性获取与已终止进程关联的时间戳（以 `DateTime` 类型表示）。 |
| `Handle` | 该属性返回操作系统分配给该进程的句柄（以 `IntPtr` 表示）。在构建需要与非托管代码通信的 .NET 应用程序时，此属性非常有用。 |
| `Id` | 该属性获取关联进程的 PID。 |
| `MachineName` | 该属性获取关联进程所运行计算机的名称。 |
| `MainWindowTitle` | `MainWindowTitle` 获取进程主窗口的标题（如果进程没有主窗口，则收到一个空字符串）。 |
| `Modules` | 该属性提供对强类型 `ProcessModuleCollection` 类型的访问，该类型表示当前进程中加载的模块集（`*.dll` 或 `*.exe`）。 |
| `ProcessName` | 该属性获取进程的名称（正如你所料，即应用程序本身的名称）。 |
| `Responding` | 该属性获取一个值，指示进程的用户界面是否正在响应用户输入（或者当前是否“挂起”）。 |
| `StartTime` | 该属性获取关联进程的启动时间（通过 `DateTime` 类型表示）。 |
| `Threads` | 该属性获取关联进程中正在运行的线程集（通过 `ProcessThread` 对象的集合表示）。 |

除了刚刚介绍的属性之外，`System.Diagnostics.Process` 还定义了一些有用的方法（见表 14-3）。

**表 14-3.** `Process` 类型的部分方法

| 方法 | 含义 |
| --- | --- |
| `CloseMainWindow()` | 该方法通过向进程的主窗口发送关闭消息来关闭具有用户界面的进程。 |
| `GetCurrentProcess()` | 此静态方法返回一个新的 `Process` 对象，该对象表示当前活动的进程。 |
| `GetProcesses()` | 此静态方法返回一个由新 `Process` 对象组成的数组，这些对象表示在给定计算机上运行的进程。 |
| `Kill()` | 该方法立即停止关联的进程。 |
| `Start()` | 该方法启动一个进程。 |

## 枚举正在运行的进程

为了演示操作 `Process` 对象的过程（请原谅这种重复），创建一个名为 `ProcessManipulator` 的 C# 控制台应用程序项目。接下来，在 `Program.cs` 文件中定义以下静态辅助方法：

```csharp
static void ListAllRunningProcesses()
{
    // 获取本地计算机上的所有进程，并按
    // PID 排序。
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

静态方法 `Process.GetProcesses()` 返回一个 `Process` 对象数组，这些对象表示目标计算机上正在运行的进程（此处显示的点号表示本地计算机）。获取 `Process` 对象数组后，你就可以调用表 14-2 和 14-3 中列出的任何成员。在这里，我们只是按 PID 排序显示每个进程的 PID 和名称。按如下方式更新顶级语句：

```csharp
using System.Diagnostics;

Console.WriteLine("***** Fun with Processes *****\n");
ListAllRunningProcesses();
Console.ReadLine();
```

运行该应用程序时，你将看到本地计算机上所有进程的名称和 PID。



计算机。以下是我当前机器上的部分输出（你的输出很可能不同）：

```
***** 进程趣味探索 *****

-> PID: 0 名称: Idle
-> PID: 4 名称: System
-> PID: 104 名称: Secure System
-> PID: 176 名称: Registry
-> PID: 908 名称: svchost
-> PID: 920 名称: smss
-> PID: 1016 名称: csrss
-> PID: 1020 名称: NVDisplay.Container
-> PID: 1104 名称: wininit
-> PID: 1112 名称: csrss
************************************
```

## 调查特定进程

除了获取给定机器上所有正在运行的进程的完整列表外，静态方法 `Process.GetProcessById()` 还允许你通过关联的 PID 获取单个 `Process` 对象。如果你请求访问一个不存在的 PID，则会抛出 `ArgumentException` 异常。例如，如果你希望获取一个代表 PID 为 30592 的进程的 `Process` 对象，可以编写以下代码：

```
// 如果没有 PID 为 30592 的进程，将引发运行时异常。
static void GetSpecificProcess()
{
    Process theProc = null;
    try
    {
        theProc = Process.GetProcessById(30592);
        Console.WriteLine(theProc?.ProcessName);
    }
    catch(ArgumentException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

至此，你已经学会了如何获取所有进程的列表，以及如何通过 PID 查找获取机器上的特定进程。虽然发现 PID 和进程名称有一定用处，但 `Process` 类还允许你发现给定进程内使用的当前线程和库的集合。让我们来看看如何做到这一点。

## 调查进程的线程集

线程集由强类型的 `ProcessThreadCollection` 集合表示，该集合包含若干独立的 `ProcessThread` 对象。为了说明这一点，请将以下额外的静态辅助函数添加到当前应用程序中：

```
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
        "以下是进程 {0} 使用的线程：", theProc.ProcessName);
    ProcessThreadCollection theThreads = theProc.Threads;
    foreach(ProcessThread pt in theThreads)
    {
        string info =
            $"-> 线程 ID: {pt.Id}\t 启动时间: {pt.StartTime.ToShortTimeString()}\t 优先级: {pt.PriorityLevel}";
        Console.WriteLine(info);
    }
    Console.WriteLine("************************************\n");
}
```

如你所见，`System.Diagnostics.Process` 类型的 `Threads` 属性提供了对 `ProcessThreadCollection` 类的访问。在这里，你正在打印客户端指定进程中每个线程的分配线程 ID、启动时间和优先级级别。现在，更新程序的最顶层语句，提示用户输入要调查的 PID，如下所示：

```
...
// 提示用户输入 PID 并打印出活动线程集。
Console.WriteLine("***** 输入要调查的进程 PID *****");
Console.Write("PID: ");
string pID = Console.ReadLine();
int theProcID = int.Parse(pID);
EnumThreadsForPid(theProcID);
Console.ReadLine();
```

运行程序时，你现在可以输入机器上任何进程的 PID，并查看该进程中使用的线程。以下输出显示了我机器上 PID 为 3804 的进程所使用的部分线程列表，该进程恰好是 Edge 浏览器：

```
***** 输入要调查的进程 PID *****
PID: 3804
以下是进程 msedge 使用的线程：
-> 线程 ID: 3464 启动时间: 01:20 PM 优先级: Normal
-> 线程 ID: 19420 启动时间: 01:20 PM 优先级: Normal
-> 线程 ID: 17780 启动时间: 01:20 PM 优先级: Normal
-> 线程 ID: 22380 启动时间: 01:20 PM 优先级: Normal
-> 线程 ID: 27580 启动时间: 01:20 PM 优先级: -4
...
************************************
```

除了 `Id`、`StartTime` 和 `PriorityLevel` 之外，`ProcessThread` 类型还有其他值得关注的成员。表 14-4 记录了一些值得关注的成员。



**表 14-4.** `ProcessThread` 类型的部分成员

| 成员 | 含义 |
| :--- | :--- |
| `CurrentPriority` | 获取线程的当前优先级 |
| `Id` | 获取线程的唯一标识符 |
| `IdealProcessor` | 设置此线程运行的优选处理器 |
| `PriorityLevel` | 获取或设置线程的优先级级别 |
| `ProcessorAffinity` | 设置关联线程可以运行的处理器 |
| `StartAddress` | 获取操作系统调用的、启动此线程的函数的内存地址 |
| `StartTime` | 获取操作系统启动线程的时间 |
| `ThreadState` | 获取此线程的当前状态 |
| `TotalProcessorTime` | 获取此线程使用处理器的总时间 |
| `WaitReason` | 获取线程等待的原因 |

在继续阅读之前，请注意，`ProcessThread` 类型*并非*用于在 .NET Core 平台下创建、挂起或终止线程的实体。相反，`ProcessThread` 是一个用于获取正在运行的进程中活动 Windows 线程诊断信息的工具。再次提醒，你将在第 [15](https://doi.org/10.1007/978-1-4842-7869-7_15) 章中研究如何使用 `System.Threading` 命名空间构建多线程应用程序。

## 调查进程的模块集

接下来，让我们看看如何遍历特定进程中托管的已加载模块数量。在讨论进程时，*模块*是一个通用术语，用于描述由特定进程托管的某个 `*.dll`（或 `*.exe` 本身）。当你通过 `Process.Modules` 属性访问 `ProcessModuleCollection` 时，你可以枚举进程中托管的*所有模块*：基于 .NET Core 的、基于 COM 的或传统的基于 C 的库。思考以下额外的辅助函数，它将根据 PID 枚举特定进程中的模块：

```csharp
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

为了查看一些可能的输出，让我们检查托管当前示例程序 (`ProcessManipulator`) 的进程的已加载模块。为此，请运行应用程序，通过任务管理器识别分配给 `ProcessManipulator.exe` 的 PID，并将此值传递给 `EnumModsForPid()` 方法。完成后，你可能会惊讶地看到一个简单的控制台应用程序项目所使用的 `*.dlls` 列表（`GDI32.dll`、`USER32.dll`、`ole32.dll` 等）。以下输出是已加载模块的部分列表（为简洁起见已编辑）：

```
以下是 ProcessManipulator 的（部分）已加载模块：
以下是 ProcessManipulator 的已加载模块：
-> 模块名称: ProcessManipulator.exe
-> 模块名称: ntdll.dll
-> 模块名称: KERNEL32.DLL
-> 模块名称: KERNELBASE.dll
-> 模块名称: USER32.dll
-> 模块名称: win32u.dll
-> 模块名称: GDI32.dll
-> 模块名称: gdi32full.dll
-> 模块名称: msvcp_win.dll
-> 模块名称: ucrtbase.dll
-> 模块名称: SHELL32.dll
-> 模块名称: ADVAPI32.dll
-> 模块名称: msvcrt.dll
-> 模块名称: sechost.dll
-> 模块名称: RPCRT4.dll
-> 模块名称: IMM32.DLL
-> 模块名称: hostfxr.dll
-> 模块名称: hostpolicy.dll
-> 模块名称: coreclr.dll
-> 模块名称: ole32.dll
-> 模块名称: combase.dll
-> 模块名称: OLEAUT32.dll
-> 模块名称: bcryptPrimitives.dll
-> 模块名称: System.Private.CoreLib.dll
...
************************************
```

## 以编程方式启动和停止进程

这里研究的 `System.Diagnostics.Process` 类的最后两个方面是 `Start()` 和 `Kill()` 方法。正如其名，这些成员提供了一种以编程方式启动



`StartAndKillProcess()` 是一个用于启动和终止进程的辅助方法。例如，考虑以下静态 `StartAndKillProcess()` 辅助方法。

> **注意**：根据操作系统的安全设置，您可能需要以管理员权限运行才能启动新进程。

```csharp
static void StartAndKillProcess()
{
    Process proc = null;

    // 启动 Edge，并导航到 Facebook！
    try
    {
        proc = Process.Start(@"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe",
            "www.facebook.com");
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine(ex.Message);
    }

    Console.Write("--> 按回车键终止 {0}...",
        proc.ProcessName);
    Console.ReadLine();

    // 终止所有 msedge.exe 进程。
    try
    {
        foreach (var p in Process.GetProcessesByName("MsEdge"))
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

静态方法 `Process.Start()` 已被重载多次。至少，您需要指定要启动的进程的路径和文件名。此示例使用了 `Start()` 方法的一个变体，允许您指定要传递给程序入口点的任何附加参数，在本例中为要加载的网页。

调用 `Start()` 方法后，您将获得对新激活进程的引用。当您想要终止进程时，只需调用实例级别的 `Kill()` 方法。在此示例中，由于 Microsoft Edge 会启动大量进程，您需要循环遍历以终止所有已启动的进程。同时，您将 `Start()` 和 `Kill()` 的调用包裹在 `try/catch` 块中，以处理任何 `InvalidOperationException` 错误。这在调用 `Kill()` 方法时尤其重要，因为如果进程在调用 `Kill()` 之前已被终止，则会引发此错误。

> **注意**：在使用 .NET Framework（.NET Core 之前）时，`Process.Start()` 方法允许使用进程的完整路径和文件名或操作系统快捷方式（例如 `msedge`）来启动进程。而在 .NET Core 及跨平台支持下，您必须指定完整的路径和文件名。可以使用 `ProcessStartInfo` 来利用操作系统关联，这将在接下来的两节中介绍。

## 使用 `ProcessStartInfo` 类控制进程启动

`Process.Start()` 方法还允许您传入一个 `System.Diagnostics.ProcessStartInfo` 类型，以指定有关给定进程应如何启动的额外信息。以下是 `ProcessStartInfo` 的部分定义（完整细节请参阅文档）：

```csharp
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

为了说明如何微调进程启动，以下是 `StartAndKillProcess()` 的修改版本，它将加载 Microsoft Edge 并使用 Windows 关联 `MsEdge` 导航到 [www.facebook.com](http://www.facebook.com)：

```csharp
static void StartAndKillProcess()
{
    Process proc = null;

    // 启动 Microsoft Edge，并导航到 Facebook，窗口最大化。
    try
    {
        ProcessStartInfo startInfo = new
        ProcessStartInfo("MsEdge", "www.facebook.com");
    }
}
```



`startInfo.UseShellExecute = true;`

`proc = Process.Start(startInfo);`

```
}

catch (InvalidOperationException ex)

{

Console.WriteLine(ex.Message);

}

...

}
```

在`.NET Core`中，`UseShellExecute`属性默认为`false`，而在`.NET`的早期版本中，`UseShellExecute`属性默认为`true`。这就是为什么之前版本的`Process.Start()`（如下所示）在没有使用`ProcessStartInfo`并将`UseShellExecute`属性设置为`true`的情况下不再有效的原因：

`Process.Start("msedge")`

## 利用 ProcessStartInfo 使用操作系统动词

除了使用操作系统快捷方式启动应用程序外，您还可以利用`ProcessStartInfo`的文件关联。在 Windows 上，如果您右键单击一个 Word 文档，会有编辑或打印该文档的选项。让我们使用`ProcessStartInfo`来确定可用的动词，然后使用它们来操作进程。

创建一个包含以下代码的新方法：

```
static void UseApplicationVerbs()

{

int i = 0;

//adjust this path and name to a document on your machine

ProcessStartInfo si =

new ProcessStartInfo(@"..\TestPage.docx");

foreach (var verb in si.Verbs)

Chapter 14 ■ proCesses, appDomains, anD LoaD Contexts

{

Console.WriteLine($" {i++}. {verb}");

}

si.WindowStyle = ProcessWindowStyle.Maximized;

si.Verb = "Edit";

si.UseShellExecute = true;

Process.Start(si);

}
```

运行此代码时，第一部分会打印出 Word 文档的所有可用动词，如下所示：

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

将`WindowStyle`设置为`Maximized`后，动词被设置为`Edit`，这将以编辑模式打开文档。如果您将动词设置为`Print`，文档将直接发送到打印机。

现在您已经了解了 Windows 进程的角色以及如何从 C#代码与之交互，接下来可以研究.NET 应用程序域的概念了。

**注意：** 应用程序运行的目录取决于您运行示例应用程序的方式。如果您使用 CLI 命令`dotnet run`，当前目录与项目文件所在的目录相同。如果您使用的是 Visual Studio，当前目录将是编译后的程序集所在的目录，即`.\bin\debug\net6.0\`。您需要相应地调整 Word 文档的路径。

## 理解 .NET 应用程序域

在.NET 和.NET Core 平台下，可执行文件并不像传统的非托管应用程序那样直接托管在 Windows 进程中。相反，.NET 和.NET Core 可执行文件由进程内的一个称为*应用程序域*的逻辑分区托管。这种传统 Windows 进程的分区提供了几个好处，其中一些如下：

- 应用程序域是.NET Core 平台与操作系统无关特性的关键方面，因为这种逻辑划分抽象了底层操作系统表示已加载可执行文件的差异。
- 就处理能力和内存而言，应用程序域的开销远低于一个完整的进程。因此，CoreCLR 可以比正式进程更快地加载和卸载应用程序域，并且可以显著提高服务器应用程序的可扩展性。

应用程序域与进程内的其他应用程序域完全隔离。鉴于此，请注意，在一个应用程序域中运行的应用程序无法获取另一个应用程序域中的任何类型的数据（全局变量或静态字段），除非它们使用分布式编程协议。

**注意：** 对应用程序域的支持在.NET Core 中有所改变。在.NET Core 中，只有一个应用程序域。不再支持创建新的应用程序域，因为它们需要运行时支持，并且通常创建成本很高。`ApplicationLoadContext`（本章后面会介绍）在.NET Core 中提供了程序集隔离。

## System.AppDomain 类



`AppDomain`类在 .NET Core 中已基本被弃用。虽然保留的大部分支持旨在简化从 .NET 4.x 到 .NET Core 的迁移，但剩余的功能仍然可以提供价值，如下两节所述。

## 与默认应用程序域交互

你的应用程序可以通过静态属性`AppDomain.CurrentDomain`访问默认应用程序域。获得此访问点后，你可以使用`AppDomain`的方法和属性来执行一些运行时诊断。

要了解如何与默认应用程序域交互，首先创建一个名为`DefaultAppDomainApp`的新控制台应用程序项目，并在项目文件中禁用可为空性。然后，用以下逻辑更新你的`Program.cs`文件，该逻辑将使用`AppDomain`类的一些成员来显示默认应用程序域的一些详细信息：

```csharp
using System.Reflection;
using System.Runtime.Loader;

Console.WriteLine("***** 玩转默认 AppDomain *****\n");
DisplayDADStats();
Console.ReadLine();

static void DisplayDADStats()
{
    // 获取当前线程的 AppDomain 访问权限。
    AppDomain defaultAD = AppDomain.CurrentDomain;

    // 打印关于此域的各种统计信息。
    Console.WriteLine("此域的名称: {0}",
        defaultAD.FriendlyName);
    Console.WriteLine("此进程中域的 ID: {0}",
        defaultAD.Id);
    Console.WriteLine("这是默认域吗?: {0}",
        defaultAD.IsDefaultAppDomain());
    Console.WriteLine("此域的基目录: {0}",
        defaultAD.BaseDirectory);
    Console.WriteLine("此域的设置信息:");
    Console.WriteLine("\t 应用程序基目录: {0}",
        defaultAD.SetupInformation.ApplicationBase);
    Console.WriteLine("\t 目标框架: {0}",
        defaultAD.SetupInformation.TargetFrameworkName);
}
```

此示例的输出如下所示：

```
***** 玩转默认 AppDomain *****
此域的名称: DefaultAppDomainApp
此进程中域的 ID: 1
这是默认域吗?: True
此域的基目录: C:\GitHub\Books\csharp8-wf\Code\Chapter_14\
DefaultAppDomainApp\DefaultAppDomainApp\bin\Debug\net6.0\
此域的设置信息:
    应用程序基目录: C:\GitHub\Books\csharp8-wf\Code\Chapter_14\DefaultAppDomainApp\
DefaultAppDomainApp\bin\Debug\net6.0\
    目标框架: .NETCoreApp,Version=v5.0
```

请注意，默认应用程序域的名称将与其中包含的可执行文件的名称相同（在此示例中为`DefaultAppDomainApp.exe`）。还要注意，基目录值（将用于探测外部所需的私有程序集）映射到已部署可执行文件的当前位置。

## 枚举已加载的程序集

还可以使用实例方法`GetAssemblies()`发现给定应用程序域中所有已加载的 .NET Core 程序集。此方法将返回一个`Assembly`对象数组（在第 [17](https://doi.org/10.1007/978-1-4842-7869-7_17) 章中介绍）。为此，你必须将`System.Reflection`命名空间添加到你的代码文件中（正如你之前在本节中所做的那样）。

为了说明这一点，在`Program.cs`文件中定义一个名为`ListAllAssembliesInAppDomain()`的新方法。此辅助方法将获取所有已加载的程序集，并打印每个程序集的友好名称和版本。

```csharp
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

假设你已经更新了顶级语句以调用这个新成员，你将看到



托管可执行文件的应用程序域当前正在使用以下 .NET Core 库：

***** 以下是加载到 `DefaultAppDomainApp` 中的程序集 *****

-> 名称，版本：`System.Private.CoreLib:5.0.0.0`

-> 名称，版本：`DefaultAppDomainApp:1.0.0.0`

-> 名称，版本：`System.Runtime:5.0.0.0`

-> 名称，版本：`System.Console:5.0.0.0`

-> 名称，版本：`System.Threading:5.0.0.0`

-> 名称，版本：`System.Text.Encoding.Extensions:5.0`

现在需要理解的是，随着你编写新的 C# 代码，已加载程序集的列表随时可能发生变化。

例如，假设你更新了 `ListAllAssembliesInAppDomain()` 方法，使其使用 LINQ 查询按名称对已加载的程序集进行排序，如下所示：

```
static void ListAllAssembliesInAppDomain()
{
    // 获取当前线程的 AppDomain 访问权限。
    AppDomain defaultAD = AppDomain.CurrentDomain;

    // 现在获取默认 AppDomain 中所有已加载的程序集。
    var loadedAssemblies =
        defaultAD.GetAssemblies().OrderBy(x=>x.GetName().Name);

    Console.WriteLine("***** 以下是加载到 {0} 中的程序集 *****\n",
        defaultAD.FriendlyName);

    foreach(Assembly a in loadedAssemblies)
    {
        Console.WriteLine($"-> 名称，版本: {a.GetName().Name}:{a.GetName().Version}" );
    }
}
```

如果你再次运行该程序，你会看到 `System.Linq.dll` 也已加载到内存中。

**以下是加载到 `DefaultAppDomainApp` 中的程序集**

-> 名称，版本：`DefaultAppDomainApp:1.0.0.0`

-> 名称，版本：`System.Console:5.0.0.0`

-> 名称，版本：`System.Linq:5.0.0.0`

-> 名称，版本：`System.Private.CoreLib:5.0.0.0`

-> 名称，版本：`System.Runtime:5.0.0.0`

-> 名称，版本：`System.Text.Encoding.Extensions:5.0.0.0`

-> 名称，版本：`System.Threading:5.0.0`

## 使用应用程序加载上下文进行程序集隔离

正如你刚才所见，`AppDomain` 是用于托管 .NET Core 程序集的逻辑分区。此外，一个应用程序域可以进一步细分为多个加载上下文边界。从概念上讲，加载上下文为加载、解析以及可能卸载一组程序集创建了一个作用域。简而言之，.NET Core 加载上下文为单个 `AppDomain` 提供了一种为给定对象建立“特定归属地”的方法。

![](img/index-616_1.jpg)

第 14 章 ■ 进程、AppDomain 和加载上下文

> **注意** 虽然理解进程和应用程序域非常重要，但大多数 .NET Core 应用程序永远不会要求你处理对象上下文。我提供这些概述材料只是为了描绘一幅更完整的图景。

`AssemblyLoadContext` 类提供了将其他程序集加载到其自身上下文中的能力。为了演示，首先添加一个名为 `ClassLibary1` 的类库项目，并将其添加到当前解决方案中。使用 .NET Core CLI，在包含当前解决方案的目录中执行以下命令：

```
dotnet new classlib -lang c# -n ClassLibrary1 -o .\ClassLibrary1 -f net6.0
dotnet sln .\Chapter14_AllProjects.sln add .\ClassLibrary1
```

接下来，通过执行以下 CLI 命令，将 `DefaultAppDomainApp` 对 `ClassLibrary1` 项目的引用添加进去：

```
dotnet add DefaultAppDomainApp reference ClassLibrary1
```

如果你使用的是 Visual Studio，请在解决方案资源管理器中右键单击解决方案节点，选择 **添加** ➤ **新建项目**，然后添加一个名为 `ClassLibrary1` 的 .NET Core 类库。这将创建项目并将其添加到你的解决方案中。接下来，右键单击 `DefaultAppDomainApp` 项目并选择 **添加** ➤ **项目引用**，以添加对此新项目的引用。在左侧栏中选择 **项目** ➤ **解决方案** 选项，然后选中 `ClassLibrary1` 复选框，如图 14-3 所示。

***图 14-3.** 在 Visual Studio 中添加项目引用*

在这个新的类库中，添加一个 `Car` 类，如下所示：

```
namespace ClassLibrary1;

public class Car
{
    public string PetName { get; set; }
    public string Make { get; set; }
    public int Speed { get; set; }
}
```

第 14 章 ■ 进程、AppDomain 和加载上下文

有了这个新程序集后，请确保以下 `using` 语句位于文件顶部



`DefaultAppDomainApp` 项目中的 `Program.cs` 文件：

```csharp
using System.Reflection;
using System.Runtime.Loader;
```

`DefaultAppDomainApp` 顶层语句中的下一个方法是 `LoadAdditionalAssembliesDifferentContexts()` 方法，如下所示：

```csharp
static void LoadAdditionalAssembliesDifferentContexts()
{
    var path =
        Path.Combine(AppDomain.CurrentDomain.BaseDirectory,
        "ClassLibrary1.dll");
    AssemblyLoadContext lc1 =
        new AssemblyLoadContext("NewContext1", false);
    var cl1 = lc1.LoadFromAssemblyPath(path);
    var c1 = cl1.CreateInstance("ClassLibrary1.Car");
    AssemblyLoadContext lc2 =
        new AssemblyLoadContext("NewContext2", false);
    var cl2 = lc2.LoadFromAssemblyPath(path);
    var c2 = cl2.CreateInstance("ClassLibrary1.Car");
    Console.WriteLine("*** Loading Additional Assemblies in Different Contexts ***");
    Console.WriteLine($"Assembly1 Equals(Assembly2) {cl1.Equals(cl2)}");
    Console.WriteLine($"Assembly1 == Assembly2 {cl1 == cl2}");
    Console.WriteLine($"Class1.Equals(Class2) {c1.Equals(c2)}");
    Console.WriteLine($"Class1 == Class2 {c1 == c2}");
}
```

第一行使用静态 `Path.Combine` 方法构建 `ClassLibrary1` 程序集的目录。

> **注意** 你可能想知道为什么为将要动态加载的程序集创建引用。这是为了确保在项目生成时，`ClassLibrary1` 程序集也能生成，并且与 `DefaultAppDomainApp` 位于同一目录中。这仅仅是为了本例的方便。没有必要引用将要动态加载的程序集。

接下来，代码创建了一个名为 `NewContext1`（方法的第一个参数）的新 `AssemblyLoadContext`，并且不支持卸载（第二个参数）。此 `LoadContext` 用于加载 `ClassLibrary1` 程序集，然后创建 `Car` 类的实例。如果其中某些代码对你来说比较陌生，将在[第 18 章](https://doi.org/10.1007/978-1-4842-7869-7_18)中进行更全面的解释。使用新的 `AssemblyLoadContext` 重复此过程，然后比较程序集和类的相等性。运行此新方法时，你将看到以下输出：

```
*** Loading Additional Assemblies in Different Contexts ***
Assembly1 Equals(Assembly2) False
Assembly1 == Assembly2 False
Class1.Equals(Class2) False
Class1 == Class2 False
```

这表明同一个程序集已被加载到应用程序域中两次。类也不同，这符合预期。

接下来，添加一个将从同一个 `AssemblyLoadContext` 加载程序集的新方法。

```csharp
static void LoadAdditionalAssembliesSameContext()
{
    var path =
        Path.Combine(AppDomain.CurrentDomain.BaseDirectory,
        "ClassLibrary1.dll");
    AssemblyLoadContext lc1 =
        new AssemblyLoadContext(null, false);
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

这段代码的主要区别在于只创建了一个 `AssemblyLoadContext`。现在，当 `ClassLibrary1` 程序集被加载两次时，第二个程序集只是第一个程序集实例的指针。运行代码会产生以下输出：

```
*** Loading Additional Assemblies in Same Context ***
Assembly1.Equals(Assembly2) True
Assembly1 == Assembly2 True
Class1.Equals(Class2) False
Class1 == Class2 False
```

## 总结进程、AppDomain 和加载上下文

至此，你应该对 .NET Core 程序集如何由运行时托管有了更清晰的认识。如果前面的内容对你来说似乎有点过于底层，请不要担心。在大多数情况下，.NET



Core 会自动为您处理进程、应用程序域和加载上下文的细节。不过，好消息是，这些信息为理解 .NET Core 平台下的多线程编程奠定了坚实的基础。

## 第 14 章：进程、AppDomain 和加载上下文

### 本章小结

本章的重点是考察 .NET Core 应用程序如何被 .NET Core 平台托管。如您所见，长期以来 Windows 进程的概念已在底层进行了修改，以适应 CoreCLR 的需求。单个进程（可通过 `System.Diagnostics.Process` 类型以编程方式操作）现在由一个应用程序域组成，该域代表了进程内隔离且独立的边界。

一个应用程序域能够托管和执行任意数量的相关程序集。此外，单个应用程序域可以包含任意数量的加载上下文，以实现进一步的程序集隔离。通过使用这种额外的类型隔离级别，CoreCLR 可以确保具有特殊需求的对象得到正确处理。

##### 第 15 章：多线程、并行和异步编程

没有人喜欢使用一个执行时反应迟钝的应用程序。同样，也没有人喜欢在应用程序中启动一个任务（可能是通过单击工具栏项发起的），却导致程序的其他部分无法尽可能快地响应。在 .NET（和 .NET Core）发布之前，构建能够执行多项任务的应用程序通常需要编写使用 Windows 线程 API 的复杂 C++ 代码。值得庆幸的是，.NET/.NET Core 平台为您提供了多种方式来构建能够在独立执行路径上执行复杂操作、且痛点少得多的软件。

本章首先定义了“多线程应用程序”的整体性质。接下来，您将了解自 .NET 1.0 以来就存在的原始线程命名空间，特别是 `System.Threading`。在这里，您将研究多种类型（`Thread`、`ThreadStart` 等），它们允许您显式创建额外的执行线程并同步您的共享资源，这有助于确保多个线程能够以非易失的方式共享数据。

本章的其余部分将考察 .NET Core 开发人员可以用来构建多线程软件的三种较新技术，特别是任务并行库 (TPL)、并行 LINQ (PLINQ) 以及相对较新的（自 C# 6 起）C# 内置异步关键字（`async` 和 `await`）。正如您将看到的，这些特性可以极大地简化构建响应式多线程软件应用程序的方式。

### 进程/AppDomain/上下文/线程的关系

在第 14 章中，*线程*被定义为可执行应用程序内的一条执行路径。虽然许多 .NET Core 应用程序可以愉快且高效地以单线程方式运行，但程序集的主线程（在应用程序的入口点执行时由运行时生成）可以随时创建辅助执行线程来执行额外的工作单元。通过创建额外的线程，您可以构建响应更快的应用程序（但在单核机器上不一定执行得更快）。

`System.Threading` 命名空间随 .NET 1.0 一起发布，并提供了一种构建多线程应用程序的方法。`Thread` 类可能是核心类型，因为它代表一个给定的线程。如果您想以编程方式获取对当前正在执行某个成员的线程的引用，只需调用静态的 `Thread.CurrentThread` 属性，如下所示：

```
static void ExtractExecutingThread()
{
    // 获取当前正在执行此方法的线程。
    Thread currThread = Thread.CurrentThread;
}
```

© Andrew Troelsen, Phil Japikse 2022  
A. Troelsen 和 P. Japikse，《Pro C# 10 with .NET 6》，[`doi.org/10.1007/978-1-4842-7869-7_15`](https://doi.org/10.1007/978-1-4842-7869-7_15)



