# 第 13 章：模拟器组件

`private void gpioInButton_MouseUp(object sender, MouseEventArgs e)`

```csharp
{
    this.gpioInPort.BeginInvoke(new MethodInvoker(delegate
    {
        this.gpioInPort.Write(false);
    }
    )
    );
}
```

当您按下按钮时，会模拟高电平状态；释放按钮时，线路状态恢复为低电平。

输入端口的配置文件如清单 13-3 所示。

**清单 13-3.** *描述输入端口*

```xml
<?xml version="1.0" encoding="utf-8"?>
<Emulator>
    <Types>
        <GpioPort>Microsoft.SPOT.Emulator.Gpio.GpioPort</GpioPort>
    </Types>
    <EmulatorComponents>
        <GpioPort id="GPIOIn">
            <Pin>0</Pin>
            <ModesAllowed>InputPort</ModesAllowed>
            <ModesExpected>InputPort</ModesExpected>
        </GpioPort>
    </EmulatorComponents>
</Emulator>
```

实际上，您不仅可以将端口定义为输入端口，还可以将其定义为同时支持输入和输出（通过`ModesAllowed`属性）。这样，使用该端口作为输出端口的应用程序就能在模拟器中正常运行而不会出错。

## 输出端口

通过为.NET Micro Framework 应用程序配置输出端口，您可以在模拟器中获取端口的线路状态。例如，您可以在模拟器用户界面上直接显示由.NET Micro Framework 应用程序控制的 LED 状态指示灯，如清单 13-4 所示。您可以通过订阅 GPIO 端口组件的事件处理程序，在模拟器中监控.NET Micro Framework 应用程序对 GPIO 输出引脚所做的更改。

**清单 13-4.** *模拟输出端口*

```csharp
public partial class Form1 : Form
{
    Private readonly GpioPort gpioOutPort;

    public Form1(Emulator emulator)
    {
        if(emulator == null)
            throw new ArgumentNullException("emulator");

        InitializeComponent();

        this.gpioOutPort = emulator.FindComponentById("GPIOOut");

        gpioOutPort.OnGpioActivity += new GpioActivity(gpioOutPort_OnGpioActivity);
    }

    private void gpioOut_OnGpioActivity(GpioPort sender, bool edge)
    {
        BeginInvoke(new MethodInvoker(delegate
        {
            this.gpioOutCheckBox.Checked = edge;
        }
        )
        );
    }
}
```

每当输出引脚发生变化时，都会调用回调方法。其中略显拗口的`edge`参数会立即指示 GPIO 线路的新电平状态。

输出端口的配置文件如清单 13-5 所示。

**清单 13-5.** *描述输出端口*

```xml
<?xml version="1.0" encoding="utf-8"?>
<Emulator>
    <Types>
        <GpioPort>Microsoft.SPOT.Emulator.Gpio.GpioPort</GpioPort>
    </Types>
    <EmulatorComponents>
        <GpioPort id="GPIOOut">
            <Pin>1</Pin>
            <ModesAllowed>OutputPort</ModesAllowed>
            <ModesExpected>OutputPort</ModesExpected>
        </GpioPort>
    </EmulatorComponents>
</Emulator>
```

## 同步模拟器与 GUI 线程

在前面的示例中，您可能已经注意到使用了`BeginInvoke`。由于模拟器与 GUI 运行在不同的线程中，因此需要同步跨线程的数据访问。

在第一个示例（清单 13-2）中，当按钮被点击时，会从 GUI 线程更改模拟器线程中的模拟器组件（GPIO 输入端口）。因此，更改 GPIO 端口的代码必须在模拟器线程的上下文中执行。您可以通过调用模拟器组件的`BeginInvoke`方法来实现这一点，如清单 13-6 中的代码片段所示。

**清单 13-6.** *访问模拟器组件时同步模拟器与 GUI 线程*

```csharp
this.gpioInPort.BeginInvoke(new MethodInvoker(delegate
{
    this.gpioInPort.Write(true);
}
)
);
```

在第二种情况（清单 13-4）中，每当模拟器线程中的 GPIO 输出端口发生变化时，模拟器用户界面上的控件就会更新。因此，任何指示状态的控件更新都必须在 GUI 线程的上下文中进行。你也可以通过调用 WinForms 控件的 `BeginInvoke` 方法（见清单 13-7）来实现这一点。

**清单 13-7.** *更新 GUI 控件时模拟器与 GUI 线程的同步*

```csharp
BeginInvoke(new MethodInvoker(delegate { this.gpioOutCheckBox.Checked = edge; }));
```

模拟器组件的 `BeginInvoke` 方法重载签名与 WinForms 控件相同。在上述两个示例中，都使用了匿名方法。

`MethodInvoker` 已在 `System.Windows.Forms` 命名空间中定义。在第一个示例中，使用了以下指令：

```csharp
this.gpioInPort.BeginInvoke(new MethodInvoker(delegate
{
    this.gpioInPort.Write(true);
}
)
);
```

你也可以直接指定 `Write` 方法：

```csharp
this.gpioInPort.BeginInvoke(new PortWriteDelegate(this.gpioInPort.Write),
    new object[] { true });
```

但是，当直接指定方法时，需要一个额外的委托：

```csharp
private delegate void PortWriteDelegate(bool state);
```

在我看来，与直接使用带有额外委托和未类型化参数的 `BeginInvoke` 调用方法相比，匿名方法更易读、类型更安全、扩展性更强，并且需要的额外委托声明更少。

到目前为止的所有示例中，实际操作都封装在 `BeginInvoke` 方法内。模拟器组件和控件都提供了以下与同步相关的方法和属性：

- `IAsyncResult BeginInvoke(Delegate method)`
- `IAsyncResult BeginInvoke(Delegate method, params object[] args)`
- `object EndInvoke(IAsyncResult asyncResult)`
- `object Invoke(Delegate method)`
- `object Invoke(Delegate method, params object[] args)`
- `bool InvokeRequired { get; }`

使用 `BeginInvoke` 时，调用线程不会被阻塞，因为要处理的任务被放入目标线程的队列中。仅当需要评估返回值时，才需要调用 `EndInvoke`。

使用 `Invoke` 时，调用线程会被阻塞，直到任务处理完成。此外，此方法可以提供返回值。

使用 `InvokeRequired` 属性，你可以确定是否需要同步，或者是否已经在正确线程的上下文中操作。

### `GpioCollection` 的 `MaxPorts` 属性

如果你为 GPIO 端口分配一个大于 127（或 SDK 2.0 中的 49）的引脚号，模拟器会输出一条错误消息：

```xml
<?xml version="1.0" encoding="utf-8"?>
<Emulator>
    <Types>
        <GpioPort>Microsoft.SPOT.Emulator.Gpio.GpioPort</GpioPort>
    </Types>
    <EmulatorComponents>
        <GpioPort id="GPIOOut">
            <Pin>150</Pin>
            <ModesAllowed>OutputPort</ModesAllowed>
            <ModesExpected>OutputPort</ModesExpected>
        </GpioPort>
    </EmulatorComponents>
</Emulator>
```

你可以通过配置 `GpioCollection` 类来解决此问题。`GpioCollection` 类是一个组件集合，用于保存和管理 `GpioPort` 类型的模拟器组件。它继承自 `ComponentCollection`，如清单 13-8 所示。

**清单 13-8.** `Microsoft.SPOT.Emulator.Gpio.GpioCollection` 类

```csharp
using Microsoft.SPOT.Emulator;
using Microsoft.SPOT.Hardware;
using System;
using System.Reflection;

namespace Microsoft.SPOT.Emulator.Gpio
{
    public class GpioCollection : EmulatorComponentCollection
    {
        public GpioCollection();
        public uint DebounceTime { get; }
        public bool HardwareDebounceSupported { get; set; }
        public uint MaxPorts { get; set; }
        public GpioPort this[Cpu.Pin pin] { get; }
        public override void Register(EmulatorComponent ec);
        public override void SetupComponent();
        public override void Unregister(EmulatorComponent ec);
    }
}
```

该类根据引脚号管理 GPIO 端口。你可以通过类的索引器根据引脚号确定一个端口。如果不存在具有指定引脚的端口，则会抛出异常。

默认情况下，你只能寻址 128 个（0 到 127）引脚号。你可以通过为 `MaxPorts` 属性分配更高的值来增加最大可能的引脚号，如清单 13-9 所示。

**清单 13-9.** 增加最大端口号

```xml
<?xml version="1.0" encoding="utf-8"?>
<Emulator>
    <Types>
        <GpioPort>Microsoft.SPOT.Emulator.Gpio.GpioPort</GpioPort>
        <GpioPortCollection>
            Microsoft.SPOT.Emulator.Gpio.GpioCollection</GpioPortCollection>
    </Types>
    <EmulatorComponents>
        <GpioPortCollection>
            <MaxPorts>256</MaxPorts>
        </GpioPortCollection>
        <GpioPort id="GPIOOut">
            <Pin>150</Pin>
            <ModesAllowed>OutputPort</ModesAllowed>
            <ModesExpected>OutputPort</ModesExpected>
        </GpioPort>
    </EmulatorComponents>
</Emulator>
```

现在，你可以添加并寻址引脚号为 0 到 255 的 GPIO 端口。你无需在配置文件中为 `GpioCollection` 分配 ID，因为模拟器类拥有一个 `GpioCollection` 类型的 `GpioPorts` 属性，你可以轻松地使用它从模拟器程序代码中寻址该类。可以省略使用模拟器类的 `FindComponentById` 方法来获取组件。

你应该通过 `FindComponentById` 方法使用其 ID 来寻址 GPIO 端口，而不是使用 `GpioCollection` 组件通过其引脚号来寻址——只有这样，你的模拟器代码才能独立于硬件的引脚配置，并且将模拟器移植到新的硬件平台时，只需更改配置文件。

## 串行端口

你可以使用 `ComPort` 类的子类来模拟串行端口。图 13-1 显示了 .NET Micro Framework SDK 提供的组件的类层次结构。

**图 13-1.** 用于串行端口仿真的类

`ComPortToMemoryStream` 是一个非常有用的组件。使用它，你可以直接从模拟器内部读取和写入数据，并与 .NET Micro Framework 应用程序交换数据。

如果你希望在模拟器和被模拟的应用程序之间进行通信，或者你想为连接到串行端口的设备或传感器编写自己的自定义组件，请使用此组件。如果你希望从自己的代码中提供和分析串行数据，而不仅仅是路由它，此组件也最为有用。

使用 `ComPortToNamedPipe` 组件，你可以让在模拟器上运行的 .NET Micro Framework 应用程序与在 PC 上运行的独立 Windows 应用程序（模拟器外部）进行通信。

本节介绍如何派生 `ComPortToStream` 的自定义子类，以将模拟 COM 端口的数据路由到套接字，从而能够使用 HyperTerminal 工具为被模拟的 .NET Micro Framework 应用程序提供串行输入，或使用 HyperTerminal 监控应用程序的串行输出。此外，你还将了解在模拟器上运行的 .NET Micro Framework 应用程序如何通过物理串行端口与真实硬件进行通信。

所有仅路由串行数据的 COM 端口组件（即除 `ComPortToMemoryStream` 之外的所有组件）都是可互换的。更换它们只需对模拟器配置文件进行少量更改，因此模拟器的程序代码保持不变。这允许您首先在模拟器上开发和调试 .NET Micro Framework 应用程序，并使用 HyperTerminal 将串行测试数据发送到您的 .NET Micro Framework 应用程序，或验证提供的串行输出。之后，您应该通过将套接字模拟器组件替换为物理 COM 端口的模拟器组件，使用连接到物理 PC COM 端口的真实硬件组件来测试模拟的应用程序。最后，您的应用程序应该能够在真实硬件（最终硬件或开发板）上正常工作。

### 模拟器与应用程序之间的通信

模拟串行端口的应用程序提供了模拟器与在该模拟器上运行的 .NET Micro Framework 应用程序之间的直接数据传输。您可以在模拟器的用户界面上以任何形式显示或输入串行数据（例如，COM 端口监视器）。或者，您可能希望提供自己的使用串行端口的模拟器组件（例如，串行测量仪器的模拟）。在任何情况下，数据交换都是直接与 RAM 内存进行的。

模拟器可以使用 `ComPortToMemoryStream` 为在模拟器上运行的 .NET Micro Framework 应用程序提供模拟的串行数据以供读取。模拟器将数据写入流中，.NET Micro Framework 应用程序将能够通过串行端口读取数据。另一个方向的工作方式类似。模拟器能够从 `ComPortToMemoryStream` 读取 .NET Micro Framework 应用程序通过串行端口发送的数据。根据接收到的命令或请求，模拟器可以返回模拟数据，例如代替传感器。使用 XML 配置 `ComPortToMemoryStream` 组件的方法如清单 13-10 所示。此组件随 .NET Micro Framework SDK 提供。

**清单 13-10.** 配置 `ComPortToMemoryStream` 组件

```xml
<?xml version="1.0" encoding="utf-8"?>
<Emulator>
  <Types>
```

# 模拟器串行端口配置与数据交换

```xml
<ComPort>Microsoft.SPOT.Emulator.Com.ComPortToMemoryStream</ComPort>

  </Types>

  <EmulatorComponents>

    <ComPort id="COM1">

      <ComPortHandle>Usart1</ComPortHandle>

    </ComPort>

  </EmulatorComponents>

</Emulator>
```

唯一可配置的属性是 `ComPortHandle`，它描述了要在设备上模拟的串行端口号。您需要将 COM 端口指定为 `Usart`（通用同步异步收发器），后跟端口号，并描述串行接口的实际硬件模块。其他传输类型，如 `Debug` 和 `Messaging`，保留供内部使用。`ComPortHandle` 属性属于 `ComPortHandle` 类型。顺便提一下，该类实现了自己的静态 `Parse` 方法来解释 XML 信息。

清单 13-11 中的示例演示了模拟器如何为 .NET Micro Framework 提供输入数据以供读取。

`清单 13-11. 从模拟器提供输入数据供应用程序读取`

```csharp
private void sendToAppButton_Click(object sender, EventArgs e)
{
    ComPortToMemoryStream comPort1 =
        this.emulator.FindComponentById("COM1") as ComPortToMemoryStream;
    byte[] bytes = Encoding.UTF8.GetBytes(this.com1ToAppTextBox.Text);
    comPort1.BeginInvoke(new MethodInvoker(delegate
    {
        comPort1.StreamOut.Write(bytes, 0, bytes.Length);
    }
    )
    );
}
```

单击按钮时，文本框的文本将被放入串行端口。按钮的事件处理程序在 GUI 线程的上下文中被调用。使用 `BeginInvoke` 方法，数据写入将在模拟器线程的上下文中完成。

接下来，您将学习模拟器如何读取由 .NET Micro Framework 应用程序发送的数据。不幸的是，没有回调方法可以在 .NET Micro Framework 应用程序将数据发送到串行端口时通知模拟器，因此您需要轮询是否有任何数据可供读取。清单 13-12 中的示例创建了一个单独的线程来轮询串行数据。

`清单 13-12. 使用模拟器读取从应用程序写入串行端口的串行数据`

```csharp
using System;
using System.Text;
using System.Threading;
using System.Windows.Forms;
using Microsoft.SPOT.Emulator;
using Microsoft.SPOT.Emulator.Com;

namespace SerialPortSampleEmulator
{
    public partial class Form1 : Form
    {
        private readonly Emulator emulator;

        public Form1(Emulator emulator)
        {
            if (emulator == null)
                throw new ArgumentNullException("emulator");

            InitializeComponent();
            this.emulator = emulator;

            Thread comPortWatcherThread =
                new Thread(new ThreadStart(ComPortWatchThreadMethod));
            comPortWatcherThread.IsBackground = true;
            comPortWatcherThread.Start();
        }

        private void ComPortWatchThreadMethod()
        {
            ComPortToMemoryStream comPort1 =
                this.emulator.FindComponentById("COM1") as ComPortToMemoryStream;
            byte[] buffer = new byte[1024];

            while (true)
            {
                int com1Count = 0;
                comPort1.Invoke(new MethodInvoker(
                    delegate
                    {
                        com1Count = comPort1.StreamOut.Read(buffer,
                                                            0,
                                                            buffer.Length);
                    }
                )
                );

                if (com1Count > 0)
                {
                    string text = Encoding.UTF8.GetString(buffer, 0, com1Count);
                    Invoke(new MethodInvoker(
                        delegate
                        {
                            this.appToCom1TextBox.AppendText(text);
                        }));
                }

                Thread.Sleep(25);
            }
        }
    }
}
```

> **注意** 您可以在本章目录的 `SerialPortSampleEmulator` 项目中找到一个完整的串行端口模拟器。

### 将数据路由到另一个 Windows 应用程序或从另一个 Windows 应用程序路由数据

您还可以在模拟器外部的 Windows 应用程序与在模拟器上运行的 .NET Micro Framework 应用程序之间交换数据。

例如，您可以使用此功能编写一个外部 Windows 应用程序，为模拟器提供模拟的 GPS 数据。您可以通过命名管道，经由 `ComPortToNamedPipe` 模拟器组件，将数据发送到在模拟器上运行的 .NET Micro Framework 应用程序。外部 Windows 应用程序将数据写入命名管道，然后 .NET Micro Framework 应用程序可以通过串行端口接收该数据。另一个方向的数据传输也是可能的：Windows 应用程序从命名管道读取由 .NET Micro Framework 应用程序通过串行端口发送的数据。

清单 13-13 演示了如何注册和配置 `ComPortToNamedPipe` 组件。此组件随 .NET Micro Framework SDK 提供。在大多数情况下，模拟器无需处理 `ComPortToNamedPipe` 组件的方法或属性，因为该组件仅在模拟器和外部应用程序之间路由数据，反之亦然。因此，可以省略为此组件指定 ID。

`清单 13-13. 使用配置文件注册 ComPortToNamedPipe 组件`

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Emulator>
  <Types>
    <ComPort>Microsoft.SPOT.Emulator.Com.ComPortToNamedPipe</ComPort>
  </Types>
  <EmulatorComponents>
    <ComPort>
```

## 配置示例

```xml
<ComPortHandle>Usart1</ComPortHandle>

<Filename>\\.\pipe\SamplePipe</Filename>

</ComPort>

</EmulatorComponents>

</Emulator>
```

## Filename 属性说明

`Filename`属性描述了命名管道的文件名。命名管道的文件名始终以`\\.\pipe\`开头，后跟一个唯一名称，该名称需要被模拟器组件和外部应用程序同时知晓。当模拟器上的.NET Micro Framework 应用程序打开一个串行端口时（创建`SerialPort`对象时打开串行端口），模拟器组件会创建并打开一个命名管道。该命名管道由模拟器组件以客户端管道的形式创建，采用二进制模式（即非消息模式）。另一个端点是 Windows 应用程序，它充当服务器并等待模拟器发起连接。

## 使用 PInvoke

此外，您需要第二个通信端点——外部 Windows 应用程序。遗憾的是，完整的.NET Framework 2.0 和 3.0 不支持管道的托管编程。因此，您需要对原生 Windows API 进行一些平台调用（`PInvoke`）。幸运的是，完整的.NET Framework 3.5 提供了托管管道类。

清单 13-14 演示了如何使用`PInvoke`调用在.NET Framework 2.0 和 3.0 中初始化命名管道。初始化过程可能看起来有些复杂。然而，在成功初始化后，您可以通过流轻松地处理管道数据。与之前一样，写入管道的数据可以通过模拟器上运行的.NET Micro Framework 应用程序从串行端口读取；反之，发送到串行端口的数据可以通过 Windows 应用程序从管道读取。

### 清单 13-14. 在完整.NET Framework 2.0 和 3.0 中使用命名管道

```csharp
using System;
using System.Text;
using System.Runtime.InteropServices;
using System.ComponentModel;
using System.IO;
using Microsoft.Win32.SafeHandles;
using System.Threading;

namespace PipeDesktopSample
{
    class Program
    {
        static void Main(string[] args)
        {
            const string pipeName = @"\\.\pipe\SamplePipe";
            const int inputBufferSize = 4096;
            const int outputBufferSize = 4096;

            IntPtr hPipe =
                NativeMethods.CreateNamedPipe
                (
                    pipeName,
                    NativeMethods.PIPE_ACCESS_DUPLEX, // 读/写访问
                    NativeMethods.PIPE_TYPE_BYTE |    // 消息类型管道
                    NativeMethods.PIPE_READMODE_BYTE | // 消息读取模式
                    NativeMethods.PIPE_WAIT,           // 阻塞模式
                    NativeMethods.PIPE_UNLIMITED_INSTANCES, // 最大实例数
                    outputBufferSize,                  // 输出缓冲区大小
                    inputBufferSize,                   // 输入缓冲区大小
                    0,                                 // WaitNamePipe 方法的默认客户端超时
                    IntPtr.Zero                        // 无安全属性
                );

            SafeFileHandle safeHandle = new SafeFileHandle(hPipe, true);
            if (safeHandle.IsInvalid)
                throw new IOException("Could not open pipe " + pipeName + ".");
            Console.WriteLine("Waiting for client to connect.");

            bool connected = NativeMethods.ConnectNamedPipe(hPipe, IntPtr.Zero) ||
                             Marshal.GetLastWin32Error() ==
                             NativeMethods.ERROR_PIPE_CONNECTED;
            if (!connected)
                throw new Win32Exception(Marshal.GetLastWin32Error());

            Console.WriteLine("Connected to client.");

            Stream stream = new FileStream(safeHandle, FileAccess.ReadWrite, 4096);
            try
            {
                byte[] bytes = Encoding.UTF8.GetBytes("Hello World\n");
                while (true)
                {
                    stream.Write(bytes, 0, bytes.Length);
                    stream.Flush(); // 重要：立即发送
                    Thread.Sleep(1000);
                }
            }
            finally
            {
                // 在关闭句柄前正确断开连接
                NativeMethods.DisconnectNamedPipe(safeHandle.DangerousGetHandle());
                stream.Dispose();
            }
        }
    }
}
```

## 使用托管管道类

使用完整.NET Framework 3.5 的托管管道包装类将简化您的程序代码，如清单 13-15 所示。此处必须省略前缀`\\.\pipe\`；只需指定实际的管道名称。

### 清单 13-15. 在完整.NET Framework 3.5 中使用命名管道

```csharp
using System;
using System.IO.Pipes;
using System.Text;
using System.Threading;
```

```csharp
namespace PipeDesktopSampleV35
{
    class Program
    {
        static void Main(string[] args)
        {
            using (NamedPipeServerStream serverPipeStream =
                new NamedPipeServerStream("SamplePipe"))
            {
                Console.WriteLine("Waiting for client to connect.");
                serverPipeStream.WaitForConnection();
                Console.WriteLine("Connected to client.");
                byte[] bytes = Encoding.UTF8.GetBytes("Hello World\n");
                while (true)
                {
                    serverPipeStream.Write(bytes, 0, bytes.Length);
                    serverPipeStream.Flush(); //to get sure it is sent immediately
                    Thread.Sleep(1000);
                }
            }
        }
    }
}
```

**注意：** 你可以在 `PipeSampleEmulator` 项目中找到其配置文件如清单 13-13 所示的仿真器，并在 `PipeDesktopSample` 和 `PipeDesktopSampleV35` 项目（清单 13-14 和 13-15）中找到外部 Windows 应用程序。这三个项目均位于本章的目录中。

#### 与真实硬件组件交换串行数据

你可能会遇到这样的情况：需要开始开发一个应用程序项目，但目标平台尚不存在或尚未完成，因此需要使用仿真器来模拟目标平台，以便能够为最终尚未可用的硬件开始编写应用程序。此外，例如，你想要连接到最终设备的第三方传感器或控制单元可能已经存在于串行端口上。

在以下示例中，将描述一个自定义仿真器组件，它允许你通过物理 PC COM 端口访问真实硬件模块，同时你的 .NET Micro Framework 应用程序运行在仿真器上。该仿真器组件在仿真器与 Windows COM 端口（物理或虚拟）之间路由所有串行数据。遗憾的是，.NET Micro Framework SDK 并未提供内置的即用型组件。不过，你可以轻松创建自定义仿真器组件，如清单 13-16 所示。

**清单 13-16.** *用于访问连接到物理串行 PC 端口的真实硬件的仿真器组件*

```csharp
using System;
using Microsoft.SPOT.Emulator.Com;
using System.IO.Ports;

namespace Kuehner.SPOT.Emulator
{
    public class ComPortToPhysicalPcSerialPort : ComPortToStream
    {
        private SerialPort serialPort;
        private string physicalPortName = "COM1";
        private int baudrate = 9600;
        private int readTimeout = 1000;
        private Handshake handshake = Handshake.None;

        protected override void InitializeProtected()
        {
            base.InitializeProtected();
            if (this.Stream == null)
            {
                this.serialPort = new SerialPort(this.physicalPortName,
                    this.baudrate);
                this.serialPort.ReadTimeout = this.readTimeout;
                this.serialPort.Handshake = this.handshake;
                this.serialPort.Open();
                this.Stream = this.serialPort.BaseStream;
            }
        }

        protected override void UninitializeProtected()
        {
            base.UninitializeProtected();
            if (this.Stream != null)
            {
                this.serialPort.Close(); //also closes the underlying stream
                this.serialPort = null;
                this.Stream = null;
            }
        }

        #region properties
        public string PhysicalPortName
        {
            get { return this.physicalPortName; }
            set { this.physicalPortName = value; }
        }

        public int Baudrate
        {
            get { return this.baudrate; }
            set { this.baudrate = value; }
        }

        public int ReadTimeout
        {
            get { return this.readTimeout; }
            set { this.readTimeout = value; }
        }

        public Handshake Handshake
        {
            get { return this.handshake; }
            set { this.handshake = value; }
        }
        #endregion
    }
}
```

该自定义仿真器组件扩展了现有的抽象 `ComPortToStream` 仿真器组件。与串行接口的通信通过完整 .NET Framework 中的 `System.IO.Ports.SerialPort` 类实现。该自定义仿真器组件拥有针对主机 PC 上串行端口的可配置属性，包括 COM 端口名称、波特率、读取超时和握手协议。