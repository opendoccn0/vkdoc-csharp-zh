# 十四、进程、应用域和加载上下文

在这一章中，你将深入探究运行时如何承载程序集的细节，并开始理解进程、应用域和对象上下文之间的关系。

简而言之，`应用域`（或简称为 `AppDomains`）是给定进程中的逻辑子部分，包含一组相关的 .NET 核心程序集。正如您将看到的，`AppDomain` 被进一步细分为`上下文边界`，用于分组志同道合的 .NET 核心对象。使用上下文的概念，运行时可以确保具有特殊要求的对象得到适当的处理。

虽然您的许多日常编程任务可能不涉及直接使用进程、`AppDomains` 或对象上下文，但在使用大量 .NET 核心 API，包括多线程、并行处理和对象序列化时，它们至关重要。

## Windows 进程的角色

“进程”的概念早在 .NET/.NET 核心平台之前就已存在。简单来说，`进程`就是一个正在运行的程序。然而，从形式上来说，进程是一个操作系统级的概念，用于描述一组资源（如外部代码库和主线程）以及正在运行的应用所使用的必要内存分配。对于每一个 .NET 核心应用加载到内存中时，操作系统会创建一个单独且隔离的进程供其在生命周期中使用。

使用这种应用隔离方法，结果是一个更加健壮和稳定的运行时环境，假设一个进程的失败不会影响另一个进程的运行。此外，一个进程中的数据不能被另一个进程直接访问，除非您使用特定的工具，如 `System.IO.Pipes` 或 `MemoryMappedFile` 类。考虑到这几点，您可以将该进程视为正在运行的应用的一个固定的、安全的边界。

每个 Windows 进程都分配有一个唯一的进程标识符（PID），并且可以根据需要由操作系统独立加载和卸载（也可以通过编程方式）。如您所知，Windows 任务管理器实用程序的“进程”选项卡（在 Windows 上通过 Ctrl+Shift+Esc 组合键激活）允许您查看有关给定计算机上运行的进程的各种统计信息。详细信息选项卡允许您查看分配的 PID 和图像名称（参见图 14-1）。

![img/340876_10_En_14_Fig1_HTML.jpg](img/340876_10_En_14_Fig1_HTML.jpg)

图 14-1。Windows 任务管理器

### 线程的作用

每个 Windows 进程都包含一个初始“线程”，作为应用的入口点。第十五章研究了在 .NET 核心平台中的线程；然而，为了方便这里介绍的主题，您需要一些工作定义。首先，`线程`是一个进程中的执行路径。从形式上讲，进程入口点创建的第一个线程被称为`主线程`。任何 .NET 核心程序（控制台应用、Windows 服务、WPF 应用等）用 `Main()` 方法或包含顶级语句的文件标记它的入口点。调用这段代码时，会自动创建主线程。

包含单个主执行线程的进程本质上是`线程安全的`，因为在给定时间只有一个线程可以访问应用中的数据。但是，如果单线程执行复杂的操作（例如打印一个很长的文本文件，执行数学密集型计算，或者试图连接到数千英里之外的远程服务器），单线程进程（尤其是基于 GUI 的进程）对用户来说通常会显得有点无响应。

鉴于单线程应用的这一潜在缺点，支持 .NET Core（以及 .NET Core 平台）的操作系统使得主线程可以使用一些 API 函数（如 `CreateThread`）来产生额外的辅助线程（也称为`工作线程`）。每个线程（主线程或次线程）都成为进程中唯一的执行路径，并且可以同时访问进程中所有共享的数据点。

您可能已经猜到，开发人员通常会创建额外的线程来帮助提高程序的整体响应能力。多线程进程提供了大量活动同时发生的假象。例如，一个应用可能会产生一个工作线程来执行一个劳动密集型的工作单元（比如打印一个大的文本文件）。当这个辅助线程运行时，主线程仍然响应用户输入，这使得整个进程有可能提供更好的性能。然而，实际情况可能并非如此：在单个进程中使用太多线程实际上会降低性能，因为 CPU 必须在进程中的活动线程之间切换（这需要时间）。

在某些机器上，多线程通常是操作系统提供的假象。承载单个（非超线程）CPU 的机器不具备同时处理多个线程的能力。相反，单个 CPU 将部分基于线程的优先级在单位时间（称为`时间片`）内执行一个线程。当一个线程的时间片结束时，现有的线程被挂起，以允许另一个线程执行其业务。为了让一个线程记住在它被踢出之前发生了什么，每个线程都被赋予了写入线程本地存储（TLS）的能力，并被提供了一个单独的调用堆栈，如图 14-2 所示。

![img/340876_10_En_14_Fig2_HTML.jpg](img/340876_10_En_14_Fig2_HTML.jpg)

图 14-2。Windows 进程/线程关系

如果线程的主题对你来说是新的，不要为细节伤脑筋。此时，请记住线程是 Windows 进程中唯一的执行路径。每个进程都有一个主线程（通过可执行文件的入口点创建），并且可能包含以编程方式创建的其他线程。

## 使用 .NET 核心与进程交互

虽然进程和线程并不新鲜，但是您在 .NET 核心平台中与它们交互的方式发生了相当大的变化（变得更好）。为了给理解多线程程序集的构建铺平道路（参见第十五章），让我们先看看如何使用 .NET 核心基本类库。

`System.Diagnostics` 名称空间定义了几种类型，允许您以编程方式与进程和各种与诊断相关的类型（如系统事件日志和性能计数器）进行交互。在本章中，你只关心表 14-1 中定义的以过程为中心的类型。

表 14-1。选择 `System.Diagnostics` 名称空间的成员

| 以流程为中心的 `System.Diagnostics` 名称空间类型 | 生命的意义 |
| --- | --- |
| `Process` | `Process` 类提供对本地和远程进程的访问，并允许您以编程方式启动和停止进程。 |
| `ProcessModule` | 这个类型表示一个模块（`*.dll` 或 `*.exe`）被加载到一个进程中。要知道，`ProcessModule` 类型可以代表*任何基于 COM 的*模块、基于 .NET 或传统的基于 C 的二进制文件。 |
| `ProcessModuleCollection` | 这提供了一个强类型的 `ProcessModule` 对象集合。 |
| `ProcessStartInfo` | 这指定了通过 `Process.Start()` 方法启动流程时使用的一组值。 |
| `ProcessThread` | 此类型表示给定进程中的线程。请注意，`ProcessThread` 是一种用于诊断进程线程集的类型，而不是用于在一个进程中产生新的执行线程。 |
| `ProcessThreadCollection` | 这提供了一个强类型的 `ProcessThread` 对象集合。 |

`System.Diagnostics.Process` 类允许您分析在给定机器（本地或远程）上运行的进程。`Process` 类还提供了一些成员，允许您以编程方式启动和终止进程，查看（或修改）进程的优先级，以及获取给定进程中活动线程和/或加载模块的列表。表 14-2 列出了 `System.Diagnostics.Process` 的一些关键属性。

表 14-2。选择 `Process` 类型的属性

| 财产 | 生命的意义 |
| --- | --- |
| `ExitTime` | 该属性获取与已经终止的进程相关联的时间戳（用一个 `DateTime` 类型表示）。 |
| `Handle` | 该属性返回操作系统与进程关联的句柄（由一个 `IntPtr` 表示）。这在构建时会很有用，需要与非托管代码通信的 .NET 应用。 |
| `Id` | 此属性获取关联进程的 PID。 |
| `MachineName` | 此属性获取运行关联进程的计算机的名称。 |
| `MainWindowTitle` | `MainWindowTitle` 获取进程主窗口的标题（如果进程没有主窗口，您会收到一个空的 `string`）。 |
| `Modules` | 该属性提供对强类型 `ProcessModuleCollection` 类型的访问，该类型表示当前进程中加载的模块集（`*.dll` 或 `*.exe`）。 |
| `ProcessName` | 该属性获取进程的名称（如您所想，这是应用本身的名称）。 |
| `Responding` | 此属性获取一个值，该值指示进程的用户界面是否正在响应用户输入（或者当前是否“挂起”）。 |
| `StartTime` | 该属性获取相关进程开始的时间（通过一个 `DateTime` 类型）。 |
| `Threads` | 该属性获取在相关进程中运行的一组线程（通过一组 `ProcessThread` 对象表示）。 |

除了刚刚检查的属性，`System.Diagnostics.Process` 还定义了一些有用的方法（见表 14-3）。

表 14-3。选择 `Process` 类型的方法

# 枚举正在运行的进程

为了演示操作`Process`对象的过程（原谅冗余），创建一个名为`ProcessManipulator`的 C# 控制台应用项目，该项目在`Program.cs`类中定义了以下静态帮助器方法（确保在代码文件中导入了`System.Diagnostics`和`System.Linq`名称空间）：

```cs
static void ListAllRunningProcesses()
{
  // Get all the processes on the local machine, ordered by
  // PID.
  var runningProcs =
    from proc
    in Process.GetProcesses(".")
    orderby proc.Id
    select proc;

  // Print out PID and name of each process.
  foreach(var p in runningProcs)
  {
    string info = $"-> PID: {p.Id}\tName: {p.ProcessName}";
    Console.WriteLine(info);
  }
  Console.WriteLine("************************************\n");
}
```

静态的`Process.GetProcesses()`方法返回一组`Process`对象，这些对象代表目标机器上正在运行的进程（这里显示的点符号代表本地计算机）。在你获得了`Process`对象的数组后，你可以调用表 14-2 和 14-3 中列出的任何成员。这里，您只是显示 PID 和每个进程的名称，按 PID 排序。按如下方式更新顶级语句：

```cs
using System;
using System.Diagnostics;
using System.Linq;

Console.WriteLine("***** Fun with Processes *****\n");
ListAllRunningProcesses();
Console.ReadLine();
```

当您运行该应用时，您将看到本地计算机上所有进程的名称和 PID。以下是我当前机器的部分输出（您的输出很可能会不同）：

```cs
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

## 调查特定流程

除了获得给定机器上所有正在运行的进程的完整列表，静态`Process.GetProcessById()`方法还允许您通过相关的 PID 获得单个`Process`对象。如果您请求访问一个不存在的 PID，就会抛出一个`ArgumentException`异常。例如，如果您有兴趣获得一个代表 PID 为 30592 的进程的`Process`对象，您可以编写以下代码：

```cs
// If there is no process with the PID of 30592, a runtime exception will be thrown.
static void GetSpecificProcess()
{
  Process theProc = null;
  try
  {
    theProc = Process.GetProcessById(30592);
  }
  catch(ArgumentException ex)
  {
    Console.WriteLine(ex.Message);
  }
}
```

至此，您已经学会了如何通过 PID 查找获得所有进程的列表，以及机器上的特定进程。虽然发现 PID 和进程名有些用处，但是`Process`类还允许您发现给定进程中使用的一组当前线程和库。让我们看看如何做到这一点。

## 调查进程的线程集

线程集由强类型的`ProcessThreadCollection`集合表示，它包含一些单独的`ProcessThread`对象。举例来说，将以下额外的静态 helper 函数添加到您当前的应用中：

```cs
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

  // List out stats for each thread in the specified process.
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

如您所见，`System.Diagnostics.Process`类型的`Threads`属性提供了对`ProcessThreadCollection`类的访问。这里，您将打印客户机指定的进程中每个线程的分配线程 ID、开始时间和优先级。现在，更新程序的顶级语句，提示用户输入要调查的 PID，如下所示：

```cs
...
// Prompt user for a PID and print out the set of active threads.
Console.WriteLine("***** Enter PID of process to investigate *****");
Console.Write("PID: ");
string pID = Console.ReadLine();
int theProcID = int.Parse(pID);

EnumThreadsForPid(theProcID);
Console.ReadLine();
```

当您运行程序时，您现在可以输入机器上任何进程的 PID，并查看该进程中使用的线程。以下输出显示了我的计算机上 PID 3804 使用的线程的部分列表，该计算机恰好托管 Edge：

| 方法 | 生命的意义 |
| --- | --- |
| `CloseMainWindow()` | 此方法通过向主窗口发送关闭消息来关闭具有用户界面的进程。 |
| `GetCurrentProcess()` | 这个静态方法返回一个新的代表当前活动进程的`Process`对象。 |
| `GetProcesses()` | 这个静态方法返回在给定机器上运行的新的`Process`对象的数组。 |
| `Kill()` | 此方法会立即停止关联的进程。 |
| `Start()` | 此方法启动一个进程。 |

```markdown
## 调查进程的线程

```
***** Enter PID of process to investigate *****
PID: 3804
Here are the threads used by: msedge
-> Thread ID: 3464      Start Time: 01:20 PM    Priority: Normal
-> Thread ID: 19420     Start Time: 01:20 PM    Priority: Normal
-> Thread ID: 17780     Start Time: 01:20 PM    Priority: Normal
-> Thread ID: 22380     Start Time: 01:20 PM    Priority: Normal
-> Thread ID: 27580     Start Time: 01:20 PM    Priority: -4
…
************************************
```

除了`Id`、`StartTime`和`PriorityLevel`之外，`ProcessThread`类型还有其他感兴趣的成员。表 14-4 记录了一些感兴趣的成员。

表 14-4。`ProcessThread`类型的成员

| 成员 | 描述 |
| --- | --- |
| `CurrentPriority` | 获取线程的当前优先级 |
| `Id` | 获取线程的唯一标识符 |
| `IdealProcessor` | 设置此线程运行的首选处理器 |
| `PriorityLevel` | 获取或设置线程的优先级 |
| `ProcessorAffinity` | 设置相关线程可以运行的处理器 |
| `StartAddress` | 获取操作系统调用的启动此线程的函数的内存地址 |
| `StartTime` | 获取操作系统启动线程的时间 |
| `ThreadState` | 获取该线程的当前状态 |
| `TotalProcessorTime` | 获取该线程使用处理器的总时间 |
| `WaitReason` | 获取线程等待的原因 |

在您进一步阅读之前，请注意`ProcessThread`类型不是用于在.NET Core平台中构建多线程应用的。更确切地说，`ProcessThread`是一种工具，用于获取正在运行的进程中的活动Windows线程的诊断信息。同样，您将在第十五章中研究如何使用`System.Threading`命名空间构建多线程应用。

## 调查进程的模块集

接下来，让我们看看如何迭代给定进程中托管的已加载模块的数量。当谈到进程时，`模块`是一个通用术语，用于描述由特定进程托管的给定`*.dll`（或`*.exe`本身）。当您通过`Process.Modules`属性访问`ProcessModuleCollection`时，您可以通过`枚举托管在一个进程中的所有模块`。基于.NET Core、基于COM或传统的基于C的库。思考下面的附加帮助函数，它将基于PID枚举特定进程中的模块：

```cs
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

  Console.WriteLine("Here are the loaded modules for: {0}",
    theProc.ProcessName);
  ProcessModuleCollection theMods = theProc.Modules;
  foreach(ProcessModule pm in theMods)
  {
    string info = $"-> Mod Name: {pm.ModuleName}";
    Console.WriteLine(info);
  }
  Console.WriteLine("************************************\n");
}
```

为了查看一些可能的输出，让我们检查托管当前示例程序（`ProcessManipulator`）的进程的已加载模块。为此，运行应用，识别分配给`ProcessManipulator.exe`的PID（通过任务管理器），并将该值传递给`EnumModsForPid()`方法。一旦你这样做了，你可能会惊讶地看到一个简单的控制台应用项目使用的`*.dll`列表（`GDI32.dll`、`USER32.dll`、`ole32.dll`等）。以下输出是加载的模块的部分列表（为简洁起见进行了编辑）：

```cs
Here are (some of) the loaded modules for: ProcessManipulator
Here are the loaded modules for: ProcessManipulator
-> Mod Name: ProcessManipulator.exe
-> Mod Name: ntdll.dll
-> Mod Name: KERNEL32.DLL
-> Mod Name: KERNELBASE.dll
-> Mod Name: USER32.dll
-> Mod Name: win32u.dll
-> Mod Name: GDI32.dll
-> Mod Name: gdi32full.dll
-> Mod Name: msvcp_win.dll
-> Mod Name: ucrtbase.dll
-> Mod Name: SHELL32.dll
-> Mod Name: ADVAPI32.dll
-> Mod Name: msvcrt.dll
-> Mod Name: sechost.dll
-> Mod Name: RPCRT4.dll
-> Mod Name: IMM32.DLL
-> Mod Name: hostfxr.dll
-> Mod Name: hostpolicy.dll
-> Mod Name: coreclr.dll
-> Mod Name: ole32.dll
-> Mod Name: combase.dll
-> Mod Name: OLEAUT32.dll
-> Mod Name: bcryptPrimitives.dll
-> Mod Name: System.Private.CoreLib.dll
…
************************************
```

## 以编程方式启动和停止进程

这里考察的`System.Diagnostics.Process`类的最后一个方面是`Start()`和`Kill()`方法。正如您可以通过它们的名称收集的那样，这些成员分别提供了一种以编程方式启动和终止进程的方法。例如，考虑下面的静态`StartAndKillProcess()` helper方法。

> **注意**：根据操作系统的安全设置，您可能需要以管理员权限运行才能启动新进程。

```cs
static void StartAndKillProcess()
{
  Process proc = null;

  // Launch Edge, and go to Facebook!
  try
  {
    proc = Process.Start(@"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe", "www.facebook.com");
  }
  catch (InvalidOperationException ex)
  {
    Console.WriteLine(ex.Message);
  }

  Console.Write("--> Hit enter to kill {0}...",
    proc.ProcessName);
  Console.ReadLine();

  // Kill all of the msedge.exe processes.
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

静态的`Process.Start()`方法被重载了几次。至少，您需要指定想要启动的进程的路径和文件名。这个例子使用了一个`Start()`方法的变体，它允许您指定任何额外的参数来传递到程序的入口点，在这个例子中是要加载的 web 页面。

在您调用了`Start()`方法之后，您将返回一个对新激活的进程的引用。当您想要终止流程时，只需调用实例级的`Kill()`方法。在本例中，由于 Microsoft Edge 启动了许多进程，因此您将循环终止所有已启动的进程。您还将对`Start()`和`Kill()`的调用包装在`try` / `catch`块中，以处理任何`InvalidOperationException`错误。这在调用`Kill()`方法时尤其重要，因为如果在调用`Kill()`之前进程已经终止，就会出现这个错误。

> **Note**
> 使用时。NET Framework(之前的版本。NET Core)，`Process.Start()`方法允许启动进程的完整路径和文件名或操作系统快捷方式(例如，`msedge`)。和。NET 核心和跨平台支持，您必须指定完整的路径和文件名。可以使用`ProcessStartInfo`来利用操作系统关联，这将在接下来的两节中介绍。

### 使用 ProcessStartInfo 类控制进程启动

`Process.Start()`方法还允许您传入一个`System.Diagnostics.ProcessStartInfo`类型来指定关于给定流程应该如何运行的附加信息。下面是`ProcessStartInfo`的部分定义(参见文档了解全部细节):

```cs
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

为了说明如何微调您的流程启动，下面是一个修改后的`StartAndKillProcess()`版本，它将加载 Microsoft Edge 并导航到 [`www.facebook.com`](http://www.facebook.com) ，使用 windows 关联`MsEdge`:

```cs
static void StartAndKillProcess()
{
  Process proc = null;

  // Launch Microsoft Edge, and go to Facebook, with maximized window.
  try
  {
    ProcessStartInfo startInfo = new
      ProcessStartInfo("MsEdge", "www.facebook.com");
    startInfo.UseShellExecute = true;
    proc = Process.Start(startInfo);
  }
  catch (InvalidOperationException ex)
  {
    Console.WriteLine(ex.Message);
  }
...
}
```

在 .NET Core 中，`UseShellExecute`属性默认为 false，而在以前版本的 .NET 中，`UseShellExecute`属性默认为 true。这就是上一版本流程的原因。如果不使用`ProcessStartInfo`并将`UseShellExecute`属性设置为 true，这里显示的 Start()将不再工作:

```cs
Process.Start("msedge")
```

### 通过 ProcessStartInfo 利用操作系统动词

除了使用操作系统快捷方式启动应用，您还可以利用与`ProcessStartInfo`的文件关联。在 Windows 上，如果右键单击 Word 文档，会出现编辑或打印文档的选项。让我们使用`ProcessStartInfo`来确定可用的动词，然后使用它们来操纵流程。

使用以下代码创建一个新方法:

```cs
static void UseApplicationVerbs()
{
  int i = 0;
  //adjust this path and name to a document on your machine
  ProcessStartInfo si =
    new ProcessStartInfo(@"..\TestPage.docx");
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

运行此代码时，第一部分打印出 Word 文档的所有可用动词，如下所示:

```cs
***** Fun with Processes *****
  0\. Edit
  1\. OnenotePrintto
  2\. Open
  3\. OpenAsReadOnly
  4\. Print
  5\. Printto
  6\. ViewProtected
```

将`WindowStyle`设置为最大化后，动词被设置为`Edit`，这将在编辑模式下打开文档。如果将动词设置为`Print`，文档将被直接发送到打印机。

现在，您已经了解了 Windows 进程的作用以及如何从 C# 代码中与它们进行交互，您已经准备好研究 .NET 应用域的概念了。

> **Note**
> 应用运行的目录取决于您如何运行示例应用。如果使用 CLI 命令`dotnet run`，当前目录与项目文件所在的目录相同。如果使用的是 Visual Studio，当前目录将是编译后的程序集的目录，也就是`.\bin\debug\net5.0`。您需要相应地调整 Word 文档的路径。

## 理解 .NET 应用域

在下面 .NET 和 .NET 核心平台中，可执行文件不像传统的非托管应用那样直接驻留在 Windows 进程中。更确切地说 .NET 和 .NET 核心可执行文件由一个名为*应用域*的进程中的一个逻辑分区托管。传统 Windows 进程的这种划分提供了几个好处，其中一些如下:

*   AppDomains 是 .NET 核心平台，因为这种逻辑划分抽象出了底层操作系统如何表示加载的可执行文件的差异。

*   就处理能力和内存而言，AppDomains 远比成熟的进程便宜。因此，CoreCLR 可以比正式进程更快地加载和卸载应用域，并且可以极大地提高服务器应用的可伸缩性。

appdomain 与进程中的其他 appdomain 完全隔离。鉴于这一事实，请注意，在一个 AppDomain 中运行的应用无法在另一个 AppDomain 中获得任何类型的数据(全局变量或静态字段)，除非它们使用分布式编程协议。

> **Note**

# 对 AppDomains 的支持

对 `AppDomains` 的支持在 .NET Core 中有所更改。在 .NET Core 中，正好有一个 `AppDomain`。不再支持创建新的 `AppDomain`，因为它们需要运行时支持，并且创建起来通常很昂贵。`ApplicationLoadContext`（本章稍后介绍）在 .NET Core 中提供组件隔离。

## 系统。AppDomain 类

`AppDomain` 类在 .NET Core 中很大程度上被弃用。而剩下的大部分支持都是为了从 .NET 4.x 到 .NET Core 更容易，剩下的特性仍然可以提供价值，这将在接下来的两节中介绍。

## 与默认应用域交互

您的应用可以使用静态的 `AppDomain.CurrentDomain` 属性访问默认的应用域。有了这个访问点之后，您可以使用 `AppDomain` 的方法和属性来执行一些运行时诊断。

要了解如何与默认应用域交互，首先创建一个名为 `DefaultAppDomainApp` 的新控制台应用项目。现在，用下面的逻辑更新您的 `Program.cs` 类，这将使用 `AppDomain` 类的一些成员简单地显示关于默认应用域的一些细节：

```cs
using System;
using System.IO;
using System.Linq;
using System.Reflection;
using System.Runtime.Loader;

Console.WriteLine("***** Fun with the default AppDomain *****\n");
DisplayDADStats();
Console.ReadLine();

static void DisplayDADStats()
{
  // Get access to the AppDomain for the current thread.
  AppDomain defaultAD = AppDomain.CurrentDomain;
  // Print out various stats about this domain.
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
```

此示例的输出如下所示：

```cs
***** Fun with the default AppDomain *****
Name of this domain: DefaultAppDomainApp
ID of domain in this process: 1
Is this the default domain?: True
Base directory of this domain: C:\GitHub\Books\csharp8-wf\Code\Chapter_14\DefaultAppDomainApp\DefaultAppDomainApp\bin\Debug\net5.0\
Setup Information for this domain:
  Application Base: C:\GitHub\Books\csharp8-wf\Code\Chapter_14\DefaultAppDomainApp\DefaultAppDomainApp\bin\Debug\net5.0\
  Target Framework: .NETCoreApp,Version=v5.0
```

请注意，默认应用域的名称将与其中包含的可执行文件的名称相同（在本例中为 `DefaultAppDomainApp.exe`）。另请注意，将用于探测外部所需私有程序集的基目录值映射到已部署的可执行文件的当前位置。

## 枚举加载的程序集

也有可能发现所有加载的 .NET Core 程序集在给定的应用域中使用实例级的 `GetAssemblies()` 方法。这个方法将返回给你一个 `Assembly` 对象的数组（在第十七章中涉及）。为此，您必须将 `System.Reflection` 名称空间添加到您的代码文件中（正如您在本节前面所做的）。

举例来说，在 `Program` 类中定义一个名为 `ListAllAssembliesInAppDomain()` 的新方法。这个帮助器方法将获取所有加载的程序集，并打印每个程序集的友好名称和版本。

```cs
static void ListAllAssembliesInAppDomain()
{
  // Get access to the AppDomain for the current thread.
  AppDomain defaultAD = AppDomain.CurrentDomain;

  // Now get all loaded assemblies in the default AppDomain.
  Assembly[] loadedAssemblies = defaultAD.GetAssemblies();
  Console.WriteLine("***** Here are the assemblies loaded in {0} *****\n",
    defaultAD.FriendlyName);
  foreach(Assembly a in loadedAssemblies)
  {
    Console.WriteLine($"-> Name, Version: {a.GetName().Name}:{a.GetName().Version}" );
  }
}
```

假设您已经更新了顶级语句来调用这个新成员，您将会看到承载您的可执行文件的应用域当前正在使用 .NET Core 库：

```cs
***** Here are the assemblies loaded in DefaultAppDomainApp *****
-> Name, Version: System.Private.CoreLib:5.0.0.0
-> Name, Version: DefaultAppDomainApp:1.0.0.0
-> Name, Version: System.Runtime:5.0.0.0
-> Name, Version: System.Console:5.0.0.0
-> Name, Version: System.Threading:5.0.0.0
-> Name, Version: System.Text.Encoding.Extensions:5.0
```

现在要明白，当您编写新的 C# 代码时，加载的程序集列表可能会随时改变。例如，假设您已经更新了您的 `ListAllAssembliesInAppDomain()` 方法以利用 LINQ 查询，该查询将按名称对加载的程序集进行排序，如下所示：

```cs
using System.Linq;
static void ListAllAssembliesInAppDomain()
{
  // Get access to the AppDomain for the current thread.
  AppDomain defaultAD = AppDomain.CurrentDomain;

  // Now get all loaded assemblies in the default AppDomain.
  var loadedAssemblies =
    defaultAD.GetAssemblies().OrderBy(x=>x.GetName().Name);
  Console.WriteLine("***** Here are the assemblies loaded in {0} *****\n", defaultAD.FriendlyName);
  foreach(Assembly a in loadedAssemblies)
  {
    Console.WriteLine($"-> Name, Version: {a.GetName().Name}:{a.GetName().Version}" );
  }
}
```

如果您再次运行该程序，您将会看到`System.Linq.dll`也被加载到内存中。

```cs
** Here are the assemblies loaded in DefaultAppDomainApp **
-> Name, Version: DefaultAppDomainApp:1.0.0.0
-> Name, Version: System.Console:5.0.0.0
-> Name, Version: System.Linq:5.0.0.0
-> Name, Version: System.Private.CoreLib:5.0.0.0
-> Name, Version: System.Runtime:5.0.0.0
-> Name, Version: System.Text.Encoding.Extensions:5.0.0.0
-> Name, Version: System.Threading:5.0.0
```

## 具有应用加载上下文的程序集隔离

正如您刚才看到的，`AppDomains` 是用于托管的逻辑分区。NET 核心程序集。此外，应用域可以进一步细分为多个加载上下文边界。从概念上讲，加载上下文创建了加载、解析和可能卸载一组程序集的范围。简而言之，. NET 核心加载上下文为单个 `AppDomain` 提供了一种为给定对象建立“特定主目录”的方式。

> **Note**
> 虽然理解过程和应用域非常重要，但是大多数。NET 核心应用永远不会要求您使用对象上下文。我已经包括了这个概述材料，只是为了描绘一个更完整的画面。

`AssemblyLoadContext` 类提供了将附加程序集加载到它们自己的上下文中的能力。为了进行演示，首先添加一个名为 `ClassLibary1` 的类库项目，并将其添加到您当前的解决方案中。使用。NET Core CLI，在包含当前解决方案的目录中执行以下命令:

```cs
dotnet new classlib -lang c# -n ClassLibrary1 -o .\ClassLibrary1 -f net5.0
dotnet sln .\Chapter14_AllProjects.sln add .\ClassLibrary1
```

接下来，通过执行以下 CLI 命令，从 `DefaultAppDomainApp` 添加对 `ClassLibrary1` 项目的引用:

```cs
dotnet add DefaultAppDomainApp reference ClassLibrary1
```

如果使用的是 Visual Studio，请在解决方案资源管理器中右击解决方案节点，选择“添加➤新项目”,然后添加一个名为 `ClassLibrary1` 的. NET 核心类库。这将创建项目并将其添加到您的解决方案中。接下来，通过右键单击 `DefaultAppDomainApp` 项目并选择“添加➤引用”来添加对此新项目的引用。选择左边栏中的项目➤解决方案选项，并选中类库 1 复选框，如图 14-3 所示。

![img/340876_10_En_14_Fig3_HTML.jpg](img/340876_10_En_14_Fig3_HTML.jpg)

图 14-3。在 Visual Studio 中添加项目引用

在这个新类库中，添加一个 `Car` 类，如下所示:

```cs
namespace ClassLibrary1
{
  public class Car
  {
    public string PetName { get; set; }
    public string Make { get; set; }
    public int Speed { get; set; }
  }
}
```

有了这个新的程序集，添加下面的 `using` 语句:

```cs
using System.IO;
using System.Runtime.Loader;
```

您将添加的下一个方法需要已经在 `Program.cs` 中添加的 `System.IO` 和 `System.Runtime.Loader using` 语句。该方法如下所示:

```cs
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
  Console.WriteLine("*** Loading Additional Assemblies in Different Contexts ***");
  Console.WriteLine($"Assembly1 Equals(Assembly2) {cl1.Equals(cl2)}");
  Console.WriteLine($"Assembly1 == Assembly2 {cl1 == cl2}");
  Console.WriteLine($"Class1.Equals(Class2) {c1.Equals(c2)}");
  Console.WriteLine($"Class1 == Class2 {c1 == c2}");
}
```

第一行使用静态的 `Path.Combine` 方法为 `ClassLibrary1` 组件构建目录。

> **Note**
> 您可能想知道为什么要为动态加载的程序集创建引用。这是为了确保当项目构建时，`ClassLibrary1` 程序集也构建，并且与 `DefaultAppDomainApp` 在同一目录中。这仅仅是为了这个例子的方便。不需要引用将动态加载的程序集。

接下来，代码创建一个名为 `NewContext1`(方法的第一个参数)的新 `AssemblyLoadContext`，并且不支持卸载(第二个参数)。这个 `LoadContext` 用于加载 `ClassLibrary1` 程序集，然后创建一个 `Car` 类的实例。如果其中一些代码对你来说是新的，我们会在第十九章对其进行更全面的解释。使用新的 `AssemblyLoadContext` 重复该过程，然后比较程序集和类的相等性。当您运行这个新方法时，您将看到以下输出:

```cs
*** Loading Additional Assemblies in Different Contexts ***
Assembly1 Equals(Assembly2) False
Assembly1 == Assembly2 False
Class1.Equals(Class2) False
Class1 == Class2 False
```

这表明同一个程序集已被加载到应用域中两次。正如所料，类也是不同的。

接下来，添加一个新方法，它将从同一个 `AssemblyLoadContext` 加载程序集。

```cs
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

这段代码的主要区别是只创建了一个`AssemblyLoadContext`。现在，当`ClassLibrary1`程序集被加载两次时，第二个程序集只是一个指向第一个程序集实例的指针。运行代码会产生以下输出：

```cs
*** Loading Additional Assemblies in Same Context ***
Assembly1.Equals(Assembly2) True
Assembly1 == Assembly2 True
Class1.Equals(Class2) False
Class1 == Class2 False
```

## 汇总流程、AppDomains 和加载上下文

至此，您应该对运行库如何承载. NET 核心程序集有了更好的了解。如果前几页对你来说有点太低级了，不用担心。在很大程度上。NET Core 代表您自动处理进程、应用域和负载上下文的细节。不过，好消息是这些信息为理解。NET 核心平台。

### 摘要

本章的重点是研究. NET 核心应用是如何由？NET 核心平台。正如您所看到的，长期存在的 Windows 进程的概念已经被改变，以适应 CoreCLR 的需要。单个流程(可以通过`System.Diagnostics.Process`类型以编程方式操作)现在由一个应用域组成，它代表流程中隔离和独立的边界。

应用域能够承载和执行任意数量的相关程序集。此外，单个应用域可以包含任意数量的加载上下文，用于进一步的程序集隔离。使用这种额外级别的类型隔离，CoreCLR 可以确保特殊需要的对象得到正确处理。