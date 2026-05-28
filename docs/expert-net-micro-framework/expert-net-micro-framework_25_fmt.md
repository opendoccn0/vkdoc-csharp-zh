# 获取处理器速度信息

`Microsoft.SPOT.Hardware.Cpu` 类包含一个内部 `Pin` 类，用于指定 GPIO 端口、串行端口以及 I²C 和 SPI 总线的引脚编号。此外，它还包含三个进一步的静态属性：`SystemClock`、`SlowClock` 和 `GlitchFilterTime`。`SystemClock` 属性提供系统时钟的时钟频率，即处理器时钟的速度，单位为赫兹。

`SlowClock` 属性返回一个比系统时钟更慢但更精确的定时器的时钟频率，单位为赫兹。`SlowClock` 与节能模式下降低时钟频率无关。`SlowClock` 用于控制 GPIO 端口的时序。

`SystemClock` 和 `SlowClock` 都是只读属性。

最后，`Cpu` 类允许你使用 `GlitchFilterTime` 属性来指定输入 GPIO 端口去抖动的时间。值为 `0` 表示滤波器被禁用。详细信息在本章的 `InputPort` 类部分有描述。

`Cpu` 类的成员如代码清单 5-24 所示。

**代码清单 5-24.** `Microsoft.SPOT.Hardware.Cpu` 类

```
namespace Microsoft.SPOT.Hardware
{
    public static class Cpu
    {
        public static TimeSpan GlitchFilterTime { get; set; }
        public static uint SlowClock { get; }
        public static uint SystemClock { get; }

        public enum Pin
        {
            GPIO_NONE = -1,
            GPIO_Pin0 = 0,
            …
            GPIO_Pin15 = 15
        }
    }
}
```

代码清单 5-25 演示了如何使用 `Cpu` 类。首先，将毛刺滤波器的时间设置为 100 毫秒。接着，打印处理器速度和毛刺滤波器的信息。

**提示：** 使用 `TimingServicesSampleEmulator` 模拟器，你可以在配置文件中更改处理器速度。你将在第 13 章（涵盖硬件模拟器组件）中了解更多关于配置模拟器的信息。

**代码清单 5-25.** 使用 `Cpu` 类

```
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;

namespace CpuSample
{
    public class Program
    {
        public static void Main()
        {
            Cpu.GlitchFilterTime = new TimeSpan(0, 0, 0, 0, 100); //100 ms
            float systemClock = Cpu.SystemClock / 1000000.0f;
            Debug.Print("System Clock: " + systemClock.ToString("F6") + " MHz");
            float slowClock = Cpu.SlowClock / 1000000.0f;
            Debug.Print("Slow Clock: " + slowClock.ToString("F6") + " MHz");
            float glitchFilterTimeMs = Cpu.GlitchFilterTime.Ticks /
                (float)TimeSpan.TicksPerMillisecond;
            Debug.Print("Glitch Filter Time: " + glitchFilterTimeMs.ToString("F1") +
                " ms");
        }
    }
}
```

在模拟器上运行代码清单 5-25 将得到以下结果：

```
System Clock: 27.000000 MHz
Slow Clock: 0.000000 MHz
Glitch Filter Time: 100.0 ms
```

另一方面，Digi Connect ME 硬件会打印以下内容：

```
System Clock: 55.296000 MHz
Slow Clock: 0.001000 MHz
Glitch Filter Time: 100.0 ms
```

## 系统识别

你可能需要一个应用程序能在各种 .NET Micro Framework 硬件平台上运行。在应用程序的某些部分，你可能需要运行特定的硬件相关代码。实现这一点的一种方法是使用 `#if`、`#else` 和 `#endif` 进行条件编译。如果采用这种方法，你需要为每个平台单独重新编译应用程序。另一种选择是在运行时确定应用程序运行在哪个平台上，然后决定执行哪段代码。

关于运行时平台的信息可以通过 `Microsoft.SPOT.Hardware.SystemID` 类来确定。代码清单 5-26 显示了该类的成员。你可以在 `Microsoft.SPOT.Hardware` 命名空间中找到这个类。但是，与之前讨论过的该命名空间中的硬件类不同，`Microsoft.SPOT.Hardware.SystemID` 不在 `Microsoft.SPOT.Hardware.dll` 程序集中。相反，它在 `Microsoft.SPOT.Native.dll` 程序集中。该类被定义为静态类，并且只拥有静态属性。这些属性提供的信息不是字符串形式，而是整数 ID。每个制造商和每个硬件型号都有一个唯一的编号。

**代码清单 5-26.** `Microsoft.SPOT.Hardware.SystemID` 类

```
namespace Microsoft.SPOT.Hardware
{
    public static class SystemID
    {
        public static byte Model { get; }
        public static byte OEM { get; }
        public static ushort SKU { get; }
    }
}
```

代码清单 5-27 中的应用程序会打印所有可用的系统信息。

**代码清单 5-27.** 打印系统信息

```
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;

namespace SystemIdentificationSample
{
    public class Program
    {
        public static void Main()
        {
            Debug.Print("Model: " + SystemID.Model);
            Debug.Print("Original Equipment Manufacturer (OEM): " +
                SystemID.OEM);
            Debug.Print("Stock Keeping Unit (SKU): " + SystemID.SKU);
        }
    }
}
```

如果你在模拟器上运行代码清单 5-27，将得到以下输出：

```
Model: 2
Original Equipment Manufacturer (OEM): 1
Stock Keeping Unit (SKU): 3
```

另一方面，使用 Digi Connect ME 硬件，你将得到以下输出：

```
Model: 0
Original Equipment Manufacturer (OEM): 255
Stock Keeping Unit (SKU): 65535
```

## 总结

本章涵盖了硬件通信的各个方面。现在，你知道了如何读写 GPIO 端口，以及如何使用中断端口和三态端口。本章描述了如何使用 RS232 串行端口进行串行通信。你还学习了如何编写托管驱动程序来与 I²C 和 SPI 硬件组件交互。最后，你学习了如何获取关于你的平台的信息。

下一章将介绍以太网网络，并描述如何建立与其他网络节点的连接以与其他设备通信。

# 第 6 章：网络

本章探讨了 .NET Micro Framework 为编写支持网络的应用程序提供的可能性，这些应用程序通过以太网与其他设备通信。这使你能够使用一组类来编写互联网、局域网（LAN）和无线局域网（WLAN）通信应用程序。

## 套接字与网络连接

首先，我们将探讨如何使用套接字来建立和接受连接，并通过网络交换数据。你将了解什么是客户端和服务器，以及它们如何通过传输控制协议（TCP）/互联网协议（IP）或用户数据报协议（UDP）协同进行数据交换。

## 设备Web服务（DPWS）

本章的后半部分涵盖了设备的 Web 服务。设备 Web 服务配置文件（DPWS）描述了一种在网络中发现和与设备通信的标准。

DPWS 规范定义了 Web 服务规范的一个子集，但增加了一种机制，使客户端能够轻松发现设备。你将学习如何编写可发现的设备应用程序，为其他通信伙伴提供服务，以及如何发现其他设备并使用它们的服务。我们将探讨以下 DPWS 主题：

- DPWS 堆栈的架构
- 发现设备
- 描述设备和交换元数据
- 控制设备
- 事件通知
- 处理错误
- 使用 SOAP 进行消息传递