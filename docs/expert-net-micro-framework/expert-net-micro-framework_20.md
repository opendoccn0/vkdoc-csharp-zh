# 访问硬件

要使嵌入式设备真正有用，它必须能够与硬件组件进行交互。

本章将介绍如何访问通用输入/输出（GPIO）端口、通过 RS232 串行端口传输数据，以及与集成电路总线（I²C）和串行外设接口（SPI）总线上的设备进行通信。此外，您还将学习如何获取充电状态、处理器速度和系统标识等信息。

### 什么是 GPIO 端口？

通用输入/输出（GPIO）端口很可能是微控制器与其环境交互最常用的方式。GPIO 端口可以初始化为输入或输出线路。输出线路的典型示例是控制发光二极管（LED）。监测按钮或开关则是输入线路的功能。

GPIO 端口可以具有低电平（0 伏）或高电平（正电压，通常为 3.3 伏）状态。在 .NET Micro Framework 中，GPIO 端口的状态表示为布尔值。值 `false` 对应低电平状态，`true` 对应高电平状态。

> **注意** 将 GPIO 输出端口设置为逻辑低电平通常会在 GPIO 引脚上提供 0 伏电压，设置为高电平则提供 3.3 伏电压。GPIO 输入引脚上低于 1 伏的输入电压通常会被解释为逻辑低电平，而 1.7 伏到 5.5 伏之间的电压则代表逻辑高电平。输入电压超过 5.5 伏可能会损坏您的硬件。

本节中的 GPIO 示例代码是专门为 `GpioPortSampleEmulator` 模拟器编写的，如图 5-1 所示；您可以在第 13 章的目录中找到源代码。

> **注意** 要使本章中的示例在实际硬件上运行，您需要根据设备的引脚集更改代码中的引脚编号。您可以在开发板的文档中找到引脚编号。

![图 5-1. GPIO 端口模拟器](img/index-98_1.png)

#### 输出端口

在 `Microsoft.SPOT.Hardware` 命名空间中，存在 `OutputPort` 类，它代表一个 GPIO 输出端口。`OutputPort` 继承自 `Microsoft.SPOT.Hardware.Port`，后者是 GPIO 端口的通用基类。

要使用该类，您需要在项目中添加对 `Microsoft.SPOT.Hardware.dll` 程序集的引用。新项目默认只引用 `Microsoft.SPOT.Native.dll` 程序集。

清单 5-1 演示了如何将 CPU 的第一条线路配置为 GPIO 输出端口，以及如何在一个无限循环中每秒切换输出端口两次。图 5-2 显示了一个连接到 GPIO 输出端口并由其驱动的灯的示意图。该灯连接在地线和 GPIO 引脚之间。如果您向输出端口写入 `false`，灯将从 GPIO 引脚获得 0 伏电压。如果您写入 `true`，输出引脚将提供正电源电压（称为 VCC+），例如 3.3 伏，以驱动灯。

**清单 5-1.** *切换 GPIO 输出端口*

```csharp
using System;
using System.Threading;
using Microsoft.SPOT.Hardware;

namespace GpioOutputPortSample
{
    public class Program
    {
        public static void Main()
        {
            OutputPort outputPort = new OutputPort(Cpu.Pin.GPIO_Pin0, true);
            while (true)
            {
                Thread.Sleep(500);
                outputPort.Write(!outputPort.Read()); //切换端口
            }
        }
    }
}
```

![图 5-2. 由 GPIO 输出端口驱动的灯或 LED](img/index-98_1.png)

`OutputPort` 的构造函数如下：

```csharp
public OutputPort(Cpu.Pin portId, bool initialState);
```

它需要端口 ID 和初始状态，其中 `true` 代表高电平，`false` 代表低电平。

> **注意** 请注意，端口 ID 寻址的是设备 CPU 线路的引脚。然而，微控制器不仅有 GPIO 线路，还有用于串行接口的发送和接收线路以及用于 SPI 和 I²C 总线的控制线路等其他线路。因此，引脚 0 不一定对应第一个 GPIO 端口。这种对应关系取决于您使用的硬件，并在开发板的文档中进行了描述。

端口 ID 不是整数值；它是枚举类型 `Cpu.Pin`，该枚举提供了值为 -1 的 `GPIO_NONE` 和 16 个预定义的引脚，名称分别为 `GPIO_Pin0` 到 `GPIO_Pin15`，如清单 5-2 所示。

**清单 5-2.** *用于指定 I/O 线路引脚编号的枚举 `Microsoft.SPOT.Hardware.Cpu.Pin`*

```csharp
namespace Microsoft.SPOT.Hardware
{
    public static class Cpu
    {
        public enum Pin
        {
            GPIO_NONE = -1,
            GPIO_Pin0 = 0,
            GPIO_Pin1 = 1,
            GPIO_Pin2 = 2,
            GPIO_Pin3 = 3,
            GPIO_Pin4 = 4,
            GPIO_Pin5 = 5,
            GPIO_Pin6 = 6,
            GPIO_Pin7 = 7,
            GPIO_Pin8 = 8,
            GPIO_Pin9 = 9,
            GPIO_Pin10 = 10,
            GPIO_Pin11 = 11,
            GPIO_Pin12 = 12,
            GPIO_Pin13 = 13,
            GPIO_Pin14 = 14,
            GPIO_Pin15 = 15
        }
    }
}
```

最佳实践是创建一个包含不同控制线路常量的自定义类，如清单 5-3 所示，这样 .NET Micro Framework 应用程序可以更好地适配不同的 .NET Micro Framework 硬件。这个包含分离引脚定义的类可以轻松地为不同平台进行替换。例如，您有一个状态 LED，在一个平台上连接到引脚 0，在另一个平台上连接到引脚 3。如果您在程序代码中使用 `MyPins.StatusLED` 来寻址您的 LED，那么您只需更改 `MyPins` 类中的值即可将应用程序适配到其他平台。应用程序代码的其他部分无需改动。

**清单 5-3.** *用于分离引脚定义的类*

```csharp
public static class MyPins
{
    public const Cpu.Pin StatusLED = Cpu.Pin.GPIO_Pin0;
    public const Cpu.Pin UpButton = Cpu.Pin.GPIO_Pin1;
    public const Cpu.Pin DowButton = Cpu.Pin.GPIO_Pin2;
    public const Cpu.Pin Ser1Rx = Cpu.Pin.GPIO_Pin9;
    public const Cpu.Pin Ser1Tx = Cpu.Pin.GPIO_Pin10;
}
```

例如，您不应直接将 GPIO 引脚传递给 `OutputPort` 的构造函数，而应使用将设备用户界面映射到平台引脚定义的引脚定义类。每个平台可能有自己的引脚布局。第一个 GPIO 引脚在一个平台上可能是引脚 0，而在另一个平台上可能是不同的引脚（例如，引脚 3）。`OutputPort` 的构造函数接受 `Cpu.Pin` 类型的引脚编号。`MyPins` 类允许您在一个中心位置更改引脚编号，从而可以为不同的硬件平台重用代码：

```csharp
OutputPort outputPort = new OutputPort(Cpu.Pin.GPIO_Pin0, true); // 不好
OutputPort outputPort = new OutputPort(MyPins.StatusLED, true); // 好
```

`OutputPort` 最重要的方法是 `Write` 和 `Read`。`Write` 方法控制端口状态，`Read` 返回当前状态，即最后设置的状态。

`Port` 类通过 `Dispose` 方法实现了 `IDisposable` 接口。由于 `OutputPort` 类继承自 `Port`，您可以通过调用 `Dispose` 方法手动释放为端口分配的资源，而无需等待垃圾回收器在释放对象时调用终结器。只有当代码中不再引用该对象时，垃圾回收器才会释放它。

#### 输入端口

在 .NET Micro Framework 中，输入端口通过 `Microsoft.SPOT.Hardware` 进行寻址。



### InputPort 类

`InputPort` 类继承自 `Microsoft.SPOT.Hardware.Port` 基类。与 `OutputPort` 一样，它位于 `Microsoft.SPOT.Hardware.dll` 程序集中。

清单 5-4 展示了如何将微控制器的 CPU 引脚配置为 GPIO 输入端口，并在无限循环中持续读取状态。读取状态（本例中为 GPIO 输入端口的状态）称为轮询。

**清单 5-4.** *轮询 GPIO 输入端口*

```
using System;
using System.Threading;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;

namespace GpioInputPortSample
{
    public class Program
    {
        public static void Main()
        {
            InputPort inputPort = new InputPort(Cpu.Pin.GPIO_Pin2,
                false,
                Port.ResistorMode.PullDown);
            while (true)
            {
                bool state = inputPort.Read(); //轮询端口状态
                Debug.Print("GPIO input port at pin " + inputPort.Id +
                    " is " + (state ? "high" : "low"));
                //使设备休眠或让模拟器响应 Visual Studio
                Thread.Sleep(10);
            }
        }
    }
}
```

`InputPort` 类的构造函数需要以下参数：

`public InputPort(Cpu.Pin portId, bool glitchFilter, Port.ResistorMode resistor);`

创建新的 `InputPort` 对象时，第一个参数 `portId` 传入端口的硬件引脚。

第二个参数 `glitchFilter` 指示是否忽略输入信号中的抖动（这会导致噪声）。抖动会产生毛刺，但有时，使用抖动按钮是不可避免的。机械开关和按钮可能会抖动——按一次按钮可能会产生多个脉冲。毛刺滤波器会滤除高低状态之间的连续快速变化。你可以通过 `Microsoft.SPOT.Hardware.Cpu` 类的 `GlitchFilterTime` 静态属性来定义毛刺滤波器操作的强度。此属性是一个时间跨度：在指定时间跨度内的所有信号变化都将被忽略。默认情况下，`GlitchFilterTime` 等于 0 秒，即不进行任何滤波。

通过以下代码行，你可以将毛刺滤波器的时间跨度设置为 5 毫秒：

`Cpu.GlitchFilterTime = new TimeSpan(0, 0, 0, 0, 5);`

最后一个构造函数参数指示电阻模式。一个简单的开关要么断开，要么闭合。微控制器需要一个确定的输入电压，在数字 GPIO 输入处应为高电平（3.3 伏）或低电平（0 伏）。对于开关，你需要添加一个上拉或下拉电阻，以便微控制器获得确定的电压（保持高电平或低电平，没有中间状态）。如果未添加电阻，则开关断开时输入信号未定义。未定义的输入信号是浮动的——由于外部电气干扰，线路上可能会产生噪声，因为线路可以像天线一样工作。

电阻是上拉还是下拉取决于其连接方式（见图 5-3）。连接在 3.3 伏（VCC+）和 GPIO 线路之间的电阻是上拉电阻。连接在接地端和 GPIO 引脚之间的电阻是下拉电阻。

连接在 3.3 伏（VCC+）和 GPIO 输入端口之间的开关（参见图 5-3 中的下拉配置）在闭合时会设置 GPIO 线路为 3.3 伏。这意味着，如果开关断开，GPIO 输入线路的电压为 0 伏（低电平）；如果开关闭合，则为 3.3 伏（高电平）。使用按钮时，按下按钮将读取到逻辑高电平（`true`）。

如果按钮连接了上拉电阻，逻辑电平将会反转。这意味着，未按下按钮时读取到高电平状态（`true`），按下按钮时读取到低电平（`false`）。

**图 5-3.** *下拉和上拉原理图*

枚举 `Port.ResistorMode` 提供以下模式：

```
public enum ResistorMode
{
    Disabled,
    PullDown,
    PullUp
}
```

电阻模式的指示实际上仅对模拟器相关。指定 `Disabled` 或 `PullDown` 时，端口设置为低电平。指定 `PullUp` 时，设置为逻辑高电平。`Disabled` 并不意味着端口被停用，只是表示没有连接上拉或下拉电阻。

### 中断端口

在上一节中，你学习了如何在连续循环中读取输入端口的状态。如果你希望应用程序等待按键按下，那么使用轮询并不是好做法；它过于繁琐且效率不高。对于触发脉冲的上升沿或下降沿（见图 5-4），这种方法也不适用。持续读取 GPIO 状态会使处理器忙碌，没有空闲时间，因此它永远无法进入低功耗模式。

中断端口是解决这个问题的关键；名为 `InterruptPort` 的特殊类扩展了 `InputPort` 类。中断是硬件事件。如果微控制器除了等待某个 GPIO 事件外无事可做，处理器可以放心地进入省电模式。一旦输入引脚发生信号变化，微控制器就会唤醒，并执行某个方法，即中断服务例程（ISR）。

你可以配置中断端口，使其等待脉冲的上升沿、下降沿、脉冲的双边沿，或者通常的高电平或低电平信号（图 5-4 展示了这些情况）。

**图 5-4.** *脉冲结构*

构造函数看起来与 `InputPort` 类似，但多了一个 `Port.InterruptMode` 类型的参数 `interrupt`。

`public InterruptPort(Cpu.Pin portId, bool glitchFilter, Port.ResistorMode resistor, Port.InterruptMode interrupt);`

`InterruptMode` 指示你想要触发的事件。图 5-5 展示了中断模式如何应用于脉冲。

```
public enum InterruptMode
{
    InterruptNone,          // 端口已停用
    InterruptEdgeLow,       // 下降沿（从高到低变化）
    InterruptEdgeHigh,      // 上升沿（从低到高变化）
    InterruptEdgeBoth,      // 双边沿（任何状态变化）
    InterruptEdgeLevelHigh, // 高电平
    InterruptEdgeLevelLow   // 低电平
}
```

**图 5-5.** *中断模式*

#### 触发边沿

清单 5-5 中的代码展示了如何触发双边沿。中断处理程序例程通过委托（对方法的引用）`OnInterrupt` 进行分配。一旦 GPIO 端口状态发生变化，就会执行自定义中断处理程序 `port_OnInterrupt`。

**清单 5-5.** *触发双边沿*

```
using System;
using System.Threading;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;

namespace GpioInterruptPortEdgeSample
{
    public class Program
    {
        public static void Main()
        {
            InterruptPort port =
                new InterruptPort(Cpu.Pin.GPIO_Pin3,
                    false, //无毛刺滤波器
                    Port.ResistorMode.PullDown,
                    Port.InterruptMode.InterruptEdgeBoth);
            port.OnInterrupt += new GPIOInterruptEventHandler(port_OnInterrupt);
            Thread.Sleep(Timeout.Infinite);
        }

        private static void port_OnInterrupt(Cpu.Pin port,
            bool state,
            TimeSpan time)
        {
            Debug.Print("Pin=" + port + " State=" + state + " Time=" + time);
        }
    }
}
```

#### 触发电平



如果你希望等待某个特定电平（高电平或低电平），则需要将 `InterruptEdgeLevelHigh` 或 `InterruptEdgeLevelLow` 作为中断模式传入。一旦端口达到所需状态，中断处理程序将仅被调用一次。只有当你通过调用 `ClearInterrupt` 清除中断后，中断处理程序才会再次被调用。清单 5-6 演示了如何触发电平。

**清单 5-6.** *触发电平*

```
using System;
using System.Threading;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;

namespace GpioInterruptPortEdgeSample
{
    public class Program
    {
        private static InterruptPort interruptPort;

        public static void Main()
        {
            interruptPort =
                new InterruptPort(Cpu.Pin.GPIO_Pin2,
                false, //无毛刺滤波器
                Port.ResistorMode.PullUp,
                Port.InterruptMode.InterruptEdgeLevelLow);
            interruptPort.OnInterrupt +=
                new GPIOInterruptEventHandler(port_OnInterrupt);
            Thread.Sleep(Timeout.Infinite);
        }

        private static void port_OnInterrupt(Cpu.Pin port,
            bool state,
            TimeSpan time)
        {
            Debug.Print("Pin=" + port + " State=" + state + " Time=" + time);
            interruptPort.ClearInterrupt();
        }
    }
}
```

在清单 5-6 中，变量 `interruptPort` 不能像清单 5-5 那样在 `Main` 方法中局部声明，因为该变量需要在 `interruptPort_OnInterrupt` 中断方法中被引用。因此，你需要将该变量声明为静态类成员。

中断端口的资源同样可以通过 `Dispose` 方法释放。释放端口后，你将无法再使用它，并且中断方法将不再被调用。如果你只是想临时停用一个中断端口，以便稍后重新激活它，则可以通过以下方式停用：

```
interruptPort.Interrupt = Port.InterruptMode.InterruptNone;
```

在这种情况下，资源不会被释放；实例仍保留在内存中。稍后通过分配另一种中断模式，端口即可重新激活。

### 三态端口

有时，你可能需要使用一个 GPIO 端口，具体取决于需要输入端口还是输出端口，并且你的应用程序应能在运行时切换方向。为了避免创建新的 `InputPort` 和 `OutputPort` 实例来重新配置端口，.NET Micro Framework 提供了 `TristatePort` 类（参见清单 5-7）。其 `Active` 属性指示方向，因此该端口将作为输入或输出端口运行。“三态”这个术语可能会引起误解，因为它与高低电平之间的高阻抗线路状态无关。

```
public TristatePort(Cpu.Pin portId, bool initialState, bool glitchFilter,
    Port.ResistorMode resistor);
```

`TristatePort` 类的构造函数期望传入与输入和/或输出模式相关的参数：`initialState` 参数对输出模式很重要，而 `glitchFilter` 和 `resistor` 则用于输入方向。如果 `Active` 属性为 `true`，则端口作为输出端口运行；如果为 `false`，则作为输入端口运行。创建新的 `TristatePort` 实例后，端口最初将作为输出端口，因此 `Active` 属性等于 `true`。

**清单 5-7.** *使用 TristatePort 类*

```
TristatePort tristatePort = new TristatePort(Cpu.Pin.GPIO_Pin4,
    false, //初始状态
    false, //无毛刺滤波器
    Port.ResistorMode.PullUp);

Debug.Print("端口已激活，作为输出端口运行。");
tristatePort.Write(true);
tristatePort.Active = false;
Debug.Print("端口未激活，作为输入端口运行。");
Debug.Print("输入 = " + tristatePort.Read());
```

> **注意** 请注意，你不能将 `Active` 属性设置为与其当前值相同的值——



### RS232 串行端口

尽管串行接口的概念已经存在多年，并且 USB 正变得越来越普及，但仍有许多设备需要通过串行端口进行连接，例如测量仪器和 GPS 接收器。此外，蓝牙标准定义了几种用于访问不同设备（如耳机和打印机）的协议（配置文件），并且它还有一个通过蓝牙进行通信的配置文件，名为 `Serial-Port`。目前已经存在一些串行转蓝牙适配器。如果将此类适配器连接到微控制器的串行接口，.NET Micro Framework 应用程序就可以与 PC、PDA、智能手机或其他微控制器进行无线通信（参见第 7 章）。

与串行接口一起，你经常会听到术语“UART”、“USART”和“RS232”。UART 和 USART 是串行硬件组件的名称，即通用（同步）异步收发器。RS232 标准描述了数据如何通过电缆进行物理传输。其他标准还有 RS422 和 RS485。

#### SerialPort 类

在 .NET Micro Framework 中，串行端口通过 `Microsoft.SPOT.Hardware.SerialPort` 类进行寻址。该类与完整 .NET Framework 或 .NET Compact Framework 中的 `System.IO.Ports.SerialPort` 类或其子集并不相同。该类是专门为 .NET Micro Framework 设计的，因此位于 `Microsoft.SPOT.Hardware` 命名空间中。

`SerialPort` 类的构造函数需要一个 `SerialPort.Configuration` 类的实例。通过 `Configuration` 类，你可以指定 COM 端口号、波特率以及是否使用流控制（握手）。串行接口有几种流控制方式。.NET Micro Framework 仅支持软件流控制（使用 XON/XOFF 字符）或不进行流控制。使用软件流控制时，会发送 XOFF 字节来停止传输，发送 XON 字节来恢复数据传输。

要在模拟器上执行本章的串行端口示例，你首先需要构建图 5-6 所示的 `SerialPortSampleEmulator` 模拟器（其执行代码位于本书源代码的第 13 章目录中），以便你可以选择并使用这个特殊的串行端口模拟器来运行你的示例项目。

![Image 42](img/index-108_1.png)

**图 5-6.** *串行端口模拟器*

清单 5-8 展示了 `SerialPort` 类及其内部的 `Configuration` 类、用于寻址 COM 端口的 `Serial` 枚举以及用于选择波特率的 `BaudRate` 枚举。

**清单 5-8.** *Microsoft.SPOT.Hardware.SerialPort 类*

```csharp
using System;

namespace Microsoft.SPOT.Hardware
{
    public sealed class SerialPort : IDisposable
    {
        public SerialPort(SerialPort.Configuration config);
        public SerialPort.Configuration Config { get; set; }
        public void Dispose();
        public void Flush();
        public int Read(byte[] buffer, int offset, int count, int timeout);
        public int Write(byte[] buffer, int offset, int count);

        public enum BaudRate
        {
            Baud4800 = 4800,
            Baud9600 = 9600,
            Baud19200 = 19200,
            Baud38400 = 38400,
            Baud57600 = 57600,
            Baud115200 = 115200,
            Baud230400 = 230400,
        }

        public enum Serial
        {
            COM1 = 0,
            COM2 = 1,
            COM3 = 2,
            COM4 = 3,
        }

        public class Configuration
        {
            public readonly SerialPort.Serial Com;
            public readonly bool FlowControl;
            public readonly SerialPort.BaudRate Speed;

            public Configuration(SerialPort.Serial com, SerialPort.BaudRate speed, bool flowControl);
        }
    }
}
```

你可以使用 `Write` 方法向串行端口发送数据，使用 `Read` 方法接收数据。`Flush` 方法会立即发送所有缓冲的输入和输出数据。通常，你不需要手动调用 `Flush` 方法，因为 UART 控制器会很好地处理缓冲。

#### 发送数据

清单 5-9 中的代码片段展示了如何配置通过第一个 COM 端口以 9600 波特率进行串行通信，且不进行任何流控制。然后，通过串行端口发送一个字符串，后跟一个 Windows 兼容的换行符。

`Write` 方法没有其他重载。它期望以字节数组的形式写入数据。要写入字符串数据，你首先需要将其转换为字节数组。写入字节缓冲区时，你还需要将缓冲区中第一个字节的索引以及要发送的字节数传递给 `Write` 方法。

请注意，.NET Micro Framework 中的 `SerialPort` 类没有提供 `Open` 方法，因此不能显式地打开和关闭。在创建 `SerialPort` 实例后，你就可以立即使用该串行端口。当你不再需要访问某个 COM 端口时，`Dispose` 方法将释放所有资源。

**清单 5-9.** *向串行端口发送数据*

```csharp
using System;
using System.Text;
using System.Threading;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;

namespace SerialPortWriteSample
{
    public class Program
    {
        public static void Main()
        {
            SerialPort.Configuration config =
                new SerialPort.Configuration(SerialPort.Serial.COM1,
                                             SerialPort.BaudRate.Baud9600,
                                             false);
            SerialPort serialPort = new SerialPort(config);
            byte[] outBuffer = Encoding.UTF8.GetBytes("Hello World!\r\n");
            serialPort.Write(outBuffer, 0, outBuffer.Length);
            serialPort.Dispose();
            //保持模拟器运行以查看结果
            Thread.Sleep(Timeout.Infinite);
        }
    }
}
```

#### 接收数据

在清单 5-10 中，你可以看到如何接收一个字符串并将其显示在 Visual Studio 的“调试”窗口中。数据以 115200 波特率读取。

**清单 5-10.** *从串行端口接收数据*

```csharp
using System;
using System.Text;
using System.Threading;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;

namespace SerialPortReadSample
{
    public class Program
    {
        public static void Main()
        {
            SerialPort.Configuration config =
                new SerialPort.Configuration(SerialPort.Serial.COM1,
                                             SerialPort.BaudRate.Baud115200,
                                             false);
            SerialPort serialPort = new SerialPort(config);
            byte[] inBuffer = new byte[32];

            while (true)
            {
                int count = serialPort.Read(inBuffer, 0, inBuffer.Length, 0);
                if (count > 0) //至少读取了一个字节
                {
                    char[] chars = Encoding.UTF8.GetChars(inBuffer);
                    string str = new string(chars, 0, count);
                    Debug.Print(str);
                }
                Thread.Sleep(25); //给设备时间休眠
            }
        }
    }
}
```

#### 请求-响应方法

`Read` 方法的最后一个参数是读取超时时间，以毫秒为单位。调用该方法会导致读取阻塞，并且阻塞时间不会超过指定的超时时间。如果所有请求的字节都已收到或超时时间已到，`Read` 方法会恢复执行。`Read` 方法返回实际接收到的字节数，因此如果在超时时间内未收到所有字节，也不会抛出异常。在前面的示例（清单 5-10）中，超时时间为零，这会导致立即返回所有可用的字节，而不会阻塞。



通常，微控制器需要通过串行接口与测量仪器通信以获取测量数据。因此，微控制器会请求测量结果并接收提供的测量数据。测量设备需要一定时间来处理请求并提供数据。清单 5-11 演示了微控制器如何发送请求并等待响应。如果测量设备在超时时间内未响应，应用程序将在 Visual Studio 的调试窗口中显示错误消息。

**清单 5-11.** *发送请求并等待应答*

```
using System;
using System.Text;
using System.Threading;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;

namespace SerialPortWriteReadSample
{
    public class Program
    {
        public static void Main()
        {
            SerialPort.Configuration config =
                new SerialPort.Configuration(SerialPort.Serial.COM1,
                SerialPort.BaudRate.Baud115200,
                false);
            SerialPort serialPort = new SerialPort(config);
            byte[] outBuffer = Encoding.UTF8.GetBytes("All right?\r\n");
            byte[] inBuffer = new byte[2];

            while (true)
            {
                Debug.Print("请求数据");
                serialPort.Write(outBuffer, 0, outBuffer.Length);
                int count = serialPort.Read(inBuffer, 0, 2, 5000);
                if (count == 2)
                {
                    Debug.Print("已接收到预期的两个字节！");
                }
                else
                {
                    if (count == 0)
                        Debug.Print("无响应！");
                    if(count == 1)
                        Debug.Print("接收到的字节数不足！");
                }
                Debug.Print(string.Empty);
            }
        }
    }
}
```

### 引脚使用与预留

本节将解释为何预留引脚有助于提升应用程序的健壮性。

#### 为何要预留引脚？

通过预留 CPU 引脚，您可以显式控制引脚的使用。注册硬件提供程序后，您可以为串行接口以及 I²C 和 SPI 总线预留所需引脚，从而检测引脚的多重使用并避免由此产生的冲突。硬件提供程序的使用是可选的，但它们提供了对共享引脚的简单集中管理。

#### HardwareProvider 类

`Microsoft.SPOT.HardwareProvider`类提供有关串行通信硬件引脚使用情况的信息。串行通信不仅包括 RS232 串行端口，还包括 SPI 和 I²C 总线。请注意，尽管`HardwareProvider`类在本章中是在串行接口之后介绍的，但它并非串行端口独有。`HardwareProvider`类拥有清单 5-12 所示的方法。

**清单 5-12.** *Microsoft.SPOT.Hardware.HardwareProvider 类*

```
namespace Microsoft.SPOT.Hardware
{
    public class HardwareProvider
    {
        public static HardwareProvider HwProvider;
        public HardwareProvider();
        public virtual void GetI2CPins(out Cpu.Pin scl, out Cpu.Pin sda);
        public virtual void GetSerialPins(SerialPort.Serial com, out Cpu.Pin rxPin, out Cpu.Pin txPin);
        public virtual void GetSpiPins(SPI.SPI_module spi_mod, out Cpu.Pin msk,
            out Cpu.Pin miso, out Cpu.Pin mosi);
        public static void Register(HardwareProvider provider);
    }
}
```

自定义硬件提供程序必须继承自`HardwareProvider`类，并且应至少重写`GetI2CPins`、`GetSerialPins`和`GetSpiPins`这三个虚方法中的一个。然后通过静态的`Register`方法注册您的自定义硬件提供程序。

重写的方法会返回底层硬件所使用的引脚编号。并非所有方法都必须重写。所有方法都有默认实现，这些实现返回`Cpu.Pin.GPIO_NONE`。

#### 自定义硬件提供程序

创建`SerialPort`实例时，CLR 会检查是否已注册硬件提供程序。如果已注册，则会通过已注册的硬件提供程序确定所需引脚。



