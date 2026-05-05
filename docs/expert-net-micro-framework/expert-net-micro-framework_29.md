# 硬件仿真

#### 调试仿真器

如果在仿真器的命令行中添加 `/verbose` 选项，你将看到仿真器基础实现中（即无源代码可用时）抛出和处理的异常所附带的额外信息；不仅会打印异常的 `message` 属性，还会显示堆栈跟踪等附加信息。不使用 `/verbose` 时，仅显示异常的 `message` 属性（见图 12-8）。使用 `/verbose` 时，会通过异常的 `ToString` 方法显示更多信息（见图 12-9）。这对于调试由配置引擎解析的仿真器配置文件可能很有帮助。

**图 12-8.** *未使用 /verbose 选项时显示的异常信息*

调试仿真器的另一种方法是先在仿真器上执行 .NET Micro Framework 应用程序，然后将调试器附加到当前仿真器进程。如果 .NET Micro Framework 应用程序以调试模式执行，你可以同时调试 .NET Micro Framework 应用程序和仿真器。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 109](img/index-378_1.png)

![Image 110](img/index-378_2.png)

Kuhner_973-X.book 第 354 页 2008 年 3 月 25 日星期二 下午 3:47

**354**

第 12 章 ■ 硬件仿真

**图 12-9.** *使用 /verbose 选项时的异常文本*

因此，在仿真器上启动 .NET Micro Framework 应用程序后，使用 Visual Studio 打开仿真器项目，并通过菜单项 **调试 ➤ 附加到进程** 将调试器附加到仿真器进程。在列表中查找并选择仿真器的可执行文件，如图 12-10 所示，然后点击 **附加** 按钮。

**图 12-10.** *将调试器附加到正在运行的仿真器进程*

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-X.book 第 355 页 2008 年 3 月 25 日星期二 下午 3:47

第 12 章 ■ 硬件仿真

**355**

#### 命令行选项

在上一节中，你学习了如何使用 Visual Studio 调试仿真器，以及如何为仿真器指定命令行参数（如 `/verbose`）。其他可能的选项如下：

- `/waitfordebugger`：此布尔参数指示仿真器在运行前是否应等待调试器；可能的值有 `/waitfordebugger:true` 和 `/waitfordebugger:false`。当此参数缺失时，默认值为 `false`。当使用 Visual Studio 调试 .NET Micro Framework 应用程序时，此选项已设置为 `true`。当调试仿真器时（如上一节所述），你需要移除此选项或将其设置为 `false`。

- `/verbose`：如果你需要更详细的异常错误信息（如堆栈跟踪），请使用此选项。当仿真器处理异常并显示错误消息时，如果未启用 `/verbose`，默认会显示异常的 `Message` 属性。启用 `/verbose` 后，会显示从异常的 `ToString` 方法获取的更多信息。

- `/config`：此选项指定配置引擎的附加 XML 配置文件的路径和文件名，配置引擎将从该文件加载所描述的组件。你可以多次指定此参数以加载多个附加配置文件。如果此参数被指定一次或多次，配置引擎将加载并分析所有附加配置文件，并将其数据与主 XML 配置文件合并。无论是否指定附加配置文件，仿真器始终会在其目录中查找一个与仿真器同名且文件扩展名为 `.emulatorconfig` 的配置文件。

- `/nomessagebox`：如果将此布尔选项设置为 `true`，则在发生错误时禁止显示任何消息框，错误消息仅会输出到控制台。此选项对于仿真器的任何自动化任务（例如单元测试）很有帮助。默认情况下，会显示可点击的消息框（`/nomessagebox:false`），这在使用 Visual Studio 进行交互式调试时很有用。

- `/nodefaultconfig`：此参数的存在会导致仿真器仅加载配置文件中描述的组件，而不加载其默认组件。换句话说，此参数将跳过 `LoadDefaultComponents` 虚方法。`LoadDefaultComponents` 的默认实现会加载默认组件 `Hal`、`ComPortCollection`、`GpioCollection`、`SpiBus`、`MemoryManager`、`TimingServices`、`I2cBus`、`SerialPortCollection` 和 `NamedPipeServer`。如果你添加此选项，则需要手动创建这些关键或基础组件中的大部分。

- `/load`：使用此选项，你可以指示仿真器加载额外的 .NET Micro Framework 程序集。当从 Visual Studio 启动仿真器以运行 .NET Micro Framework 应用程序时，该应用程序引用的所有程序集都将被加载。可加载的文件包括 `.pe`、`.exe`、`.dll`、`.dat` 和 `.manifest`。但官方仅支持 `.pe` 程序集；这些程序集是专为 .NET Micro Framework 设计的非常紧凑的程序集，由元数据处理器在构建过程中根据编译后的标准 .NET 程序集创建。如果文件名包含空格，则整个路径应加引号，例如 `"/load:C:\myassembly.pe"`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 111](img/index-380_1.png)

Kuhner_973-X.book 第 356 页 2008 年 3 月 25 日星期二 下午 3:47

**356**

第 12 章 ■ 硬件仿真

- `/commandlinearguments`：与仿真器以及每个其他 Windows 或智能设备应用程序一样，.NET Micro Framework 应用程序也可以接受命令行参数。向 .NET Micro Framework 应用程序传递命令行可以通过两种方式实现：一是在 Visual Studio 中，在项目属性的 **调试** 页面的“命令行参数”字段中输入参数（正如之前为仿真器描述的那样，见图 12-7）；二是通过仿真器的命令行参数，例如 `"/commandlinearguments:arg1 arg2 "arg with space" arg4"`。入口点（`Main` 方法）必须从 `public static void Main()` 更改为 `public static void Main(string [] args)` 才能接受命令行参数。

- `@filename`：如果第一个命令行参数的第一个字符是“@”，则其后应跟一个路径和文件名。使用此选项，你可以让仿真器从单独的文本文件中加载所有参数。该选项和文件名应加引号：`"/load:C:\myargs.txt"`。包含选项的文件是一个简单的文本文件，每行一个参数。此处不要对参数加引号。注释行以字符“#”开头。

当使用 Visual Studio 在仿真器上调试 .NET Micro Framework 应用程序时，Visual Studio 会自动启动仿真器。Visual Studio 根据项目信息（例如引用的程序集）和注册表信息生成并传递仿真器的命令行。仿真器的构建过程会将哪些信息写入注册表，将在下一节讨论。

#### 仿真器与注册表

当使用 Visual Studio 编译仿真器项目时，构建过程会自动将仿真器注册到注册表中。之后，该仿真器就可以被其他 .NET Micro Framework 应用程序选择使用。

在构建过程中，仿真器的信息会存储在 `HKEY_CURRENT_USER` 下的 `Software\Microsoft\.NETMicroFramework\v2.0.3036\Emulators` 中（具体取决于 .NET Micro Framework 版本）其自身全局唯一的子键下；见图 12-11。

**图 12-11.** *由构建过程自动注册的仿真器*



[www.it-ebooks.info](http://www.it-ebooks.info/)

![图片 112](img/index-381_1.png)

Kuhner_973-X.book 第 357 页 2008 年 3 月 25 日星期二 下午 3:47

