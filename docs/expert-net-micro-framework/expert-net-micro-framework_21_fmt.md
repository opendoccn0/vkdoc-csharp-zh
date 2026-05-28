# 引脚管理与 I²C 总线

这些必需的引脚随后会通过 `Microsoft.SPOT.Hardware.Port` 类的静态 `ReservePin` 方法进行预留。如果创建了第二个具有相同 COM 口的串口实例，或者创建了一个使用了已被占用引脚的 GPIO 端口，则会抛出异常。在创建用于寻址串口以及 I²C 和 SPI 总线的对象时，没有构造函数可以传递所需的引脚。你可以通过硬件提供程序以简单且集中的方式管理引脚共享。

清单 5-13 中的示例代码展示了一个自定义硬件提供程序，其中包含 `GetSerialPins` 方法的自定义实现，该方法针对特定的 COM 口号返回接收（RX）和发送（TX）线路的引脚号。

`清单 5-13. RS232 串口的自定义硬件提供程序`

```csharp
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;

namespace HardwareProviderSample
{
    internal sealed class MyHardwareProvider : HardwareProvider
    {
        public override void GetSerialPins(SerialPort.Serial com,
            out Cpu.Pin rxPin,
            out Cpu.Pin txPin)
        {
            switch (com)
            {
                case SerialPort.Serial.COM1:
                    rxPin = Cpu.Pin.GPIO_Pin0;
                    txPin = Cpu.Pin.GPIO_Pin1;
                    break;
                case SerialPort.Serial.COM2:
                    rxPin = Cpu.Pin.GPIO_Pin2;
                    txPin = Cpu.Pin.GPIO_Pin3;
                    break;
                default:
                    rxPin = Cpu.Pin.GPIO_NONE;
                    txPin = Cpu.Pin.GPIO_NONE;
                    break;
            }
        }
    }
}
```

你可以使用以下代码行注册自定义硬件提供程序：`HardwareProvider.Register(new MyHardwareProvider());`

使用前面展示的 `MyHardwareProvider` 硬件提供程序，以下代码将导致运行时错误：

```csharp
SerialPort.Configuration config =
    new SerialPort.Configuration(SerialPort.Serial.COM1,
        SerialPort.BaudRate.Baud9600,
        false);
SerialPort serialPortA = new SerialPort(config);
SerialPort serialPortB = new SerialPort(config); // 将会失败
```

如果在创建 `serialPortB` 之前，通过 `Dispose` 方法释放了 `serialPortA` 的资源，则不会抛出异常。`SerialPort` 的 `Dispose` 方法会释放串口使用的资源并解除引脚预留。

让我们看另一个引脚共享冲突的示例：

```csharp
SerialPort.Configuration config =
    new SerialPort.Configuration(SerialPort.Serial.COM1,
        SerialPort.BaudRate.Baud9600,
        false);
SerialPort serialPortA = new SerialPort(config); // 为 COM1 预留引脚 0 和 1
OutputPort outputPort = new OutputPort(Cpu.Pin.GPIO_Pin1, false);
```

创建 GPIO 端口时，所使用的引脚会被预留，并通过 `Dispose` 再次释放。

此外，也可以使用 `Port` 类的 `ReservePin` 静态方法手动预留引脚：`Port.ReservePin(Cpu.Pin.GPIO_Pin1, true);`

像这样释放预留：

`Port.ReservePin(Cpu.Pin.GPIO_Pin1, false);`

第二个参数的值指示该引脚是要被预留还是释放。

### I²C 总线

I²C 代表内部集成电路（读作“I squared C”）。它用于微控制器和硬件模块之间的通信。I²C 是一种串行总线，最初系统由飞利浦半导体公司在 20 世纪 80 年代初开发。1992 年，第一个规范发布。如今，I²C 总线已成为准标准。

I²C 总线的特殊之处在于它只需要两条双向导线，并且可以访问硬件组件网络。尽管它比大多数其他总线系统慢得多，但由于成本低廉，I²C 非常适合外围设备。此外，在运行期间，可以向总线添加或移除组件，这使得 I²C 总线对于可插拔硬件非常有用。

它经常用于音量控制、模数或数模转换器、实时时钟、小型非易失性存储器、开关和多路复用器。如今，许多电子传感器已经内置了用于 I²C 的 AD 转换器。

第一条线称为串行数据线（SDA），实际数据通过它串行传输。第二条线称为串行时钟线（SCL）；它为总线提供时钟。

原始规范提供的最大总线速度为 100 千赫兹。每个时钟周期传输一位。以 100 千赫兹的总线速度，每秒将传输 100 千比特。由于这对于当今的应用程序可能已不再足够，因此规范已被重新修订。

每个 I²C 模块可以通过一个 7 位地址进行选择。地址字节的第八位称为读/写（R/W）位，它指示微控制器是要从模块读取还是写入。后续的数据字节取决于相应的硬件组件。

总是传输完整的字节，并且一个字节的最高有效位首先传输。

通信在主设备和从设备之间进行。也可以有多个主设备（多主模式），但此处不作描述。主设备首先发送起始条件。之后，总线上的所有从设备都会监听，并将自己的地址与主设备请求的总线地址进行比较。接下来，地址正确的从设备必须向主设备发送一个应答信号，以确认其存在并准备就绪。现在，这两个设备可以交换数据。每个字节之后都会发送一个应答信号，直到通信完成并且主设备发送停止条件。一旦发送了停止条件，总线就再次准备好进行其他通信。表 5-1 说明了对硬件组件进行读取访问的顺序。

`表 5-1. 读取访问`

| 地址 | 子地址 | R/W | 数据 | 位 |
| :--- | :--- | :--- | :--- | :--- |
| 最高有效 | 最低有效 | MSB | LSB | 位 |
| 位 | | | | |
| 起始 | XXX | 应答 | XXXXXXXX | 停止 |
| 条件 | | | | 条件 |

一些地址被保留以保持总线的可扩展性。保留地址列于表 5-2 中。

`表 5-2. 保留地址`

| 地址 | R/W 位 | 保留用于 |
| :--- | :--- | :--- |
| 通用呼叫 | X | CBUS 设备 |
| X | 另一种总线格式 | X |
| 未来扩展 | 00001XX | X |
| 未来扩展 | 11111XX | X |
| 未来扩展 | 11110XX | X |
| 10 位寻址 | | |

在忽略保留地址后，剩下 112 个空闲地址可用于 7 位寻址。前四位取决于各自的组件类型，不能更改。接下来的三位取决于组件；也就是说，你可以在模块（子地址）处根据需要设置一个唯一的地址。这样，你可以在一条总线上连接八个相同的组件。地址字节中的第八位（R/W 位）仍然指示你是要读取还是写入。

随着时间的推移，越来越多的 I²C 组件被开发出来，因此引入了 10 位寻址。这允许一条总线上最多有 1024 (2¹⁰) 个设备。保留 11110XX 地址及其 R/W 位，意味着在扩展标准时，总线上现有的 7 位模块不会受到干扰。表 5-3 说明了 10 位寻址。你甚至可以在一条总线上混合使用 7 位和 10 位设备。

`表 5-3. 10 位寻址`

| 保留 | 地址的第一部分 | R/W | 地址的第二部分 |
| :--- | :--- | :--- | :--- |
| 地址 | | 位 | |
| XX | X | 应答 | XXXXXXXX |
| 应答 | | | |

# I2C 总线协议

首先，传输保留地址，其前五位保留位为`11110`。因此，如前所述，这不会与 7 位模块产生冲突。接着，实际地址的前两位紧随其后。然后是`R/W`位。由于实际上可能有多个参与者对地址的第一部分做出响应，每个参与者都会发送一个确认信号。在第一个确认信号之后，地址的第二部分（由八位组成）随之而来。所有对地址第一部分做出响应的参与者也会检查第二个地址字节，但只有一个组件能够发送确认信号。在第二个确认信号之后，正确的模块被识别出来，实际的数据交换就可以开始了。

你可以从组件的手册中获取其最大时钟频率。通信不必以特定的时钟频率进行，但不应快于设备所支持的速度。你可以在总线上连接并访问不同速度的组件。

## 使用 .NET Micro Framework 访问 I²C 设备

现在你已经了解了 I²C 总线的架构和功能，接下来将学习如何使用 .NET Micro Framework 对该总线进行编程。I²C 设备通过 `Microsoft.SPOT.Hardware.I2CDevice` 类进行寻址，如清单 5-14 所示。

**清单 5-14.** `Microsoft.SPOT.Hardware.I2CDevice` 类

```csharp
using System;

namespace Microsoft.SPOT.Hardware
{
    public class I2CDevice
    {
        public I2CDevice.Configuration Config;
        public I2CDevice(I2CDevice.Configuration config);
        public I2CDevice.I2CReadTransaction CreateReadTransaction(byte[] buffer);
        public I2CDevice.I2CWriteTransaction CreateWriteTransaction(byte[] buffer);
        public void Dispose();
        public int Execute(I2CDevice.I2CTransaction[] xActions, int timeout);

        public class Configuration
        {
            public readonly ushort Address;
            public readonly int ClockRateKhz;
            public Configuration(ushort address, int clockRateKhz);
        }

        public sealed class I2CReadTransaction : I2CDevice.I2CTransaction
        {
        }

        public class I2CTransaction
        {
            public readonly byte[] Buffer;
            protected I2CTransaction(byte[] buffer);
        }

        public sealed class I2CWriteTransaction : I2CDevice.I2CTransaction
        {
        }
    }
}
```

每个外设设备都需要创建一个 `I2CDevice` 类的实例。构造函数需要传入一个内嵌的 `I2CDevice.Configuration` 类的实例。通过 `Configuration` 类，你可以指定设备地址和以千赫兹为单位的通信速度。

之后，你需要使用 `CreateReadTransaction` 和 `CreateWriteTransaction` 方法创建用于读取和写入访问的事务对象。创建事务时，需要传入一个缓冲区，该缓冲区用于存放要读取或写入的数据。输出缓冲区自然需要预先填充数据。

接着，你需要向 `Execute` 方法提供一个事务数组，通信便会开始。在传递给 `Execute` 方法的数组中，你可以混合使用读取和写入事务。事务的顺序和类型取决于要寻址的特定组件，同时需要向该方法传入第二个参数——以毫秒为单位的超时值。一旦所有事务完成或超时时间到期，`Execute` 方法就会返回。`Execute` 方法返回实际传输的总字节数（发送字节数与接收字节数之和）作为返回值。使用值 `Timeout.Infinite` 或 `-1` 将阻塞 `Execute` 方法，直到所有事务完成。

清单 5-15 中的示例代码演示了如何寻址地址为 `58` 的外设模块，向其发送字节 `0xAA`，并读取四个字节。总线时钟频率为 100 千赫兹。

### 清单 5-15：访问 I²C 设备

```csharp
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;

namespace I2CSample
{
    public class Program
    {
        public static void Main()
        {
            I2CDevice.Configuration config =
                new I2CDevice.Configuration(
                    58, //地址
                    100 //时钟频率，单位 KHz
                );
            I2CDevice device = new I2CDevice(config);

            //准备用于写入字节 AA 的缓冲区
            byte[] outBuffer = new byte[] { 0xAA };
            I2CDevice.I2CWriteTransaction writeTransaction =
                device.CreateWriteTransaction(outBuffer);

            //准备用于读取四个字节的缓冲区
            byte[] inBuffer = new byte[4];
            I2CDevice.I2CReadTransaction readTransaction =
                device.CreateReadTransaction(inBuffer);

            //执行两个事务
            I2CDevice.I2CTransaction[] transactions =
                new I2CDevice.I2CTransaction[] {
                    writeTransaction,
                    readTransaction
                };
            int transferred = device.Execute(
                transactions,
                100 //超时时间，单位毫秒
            );
            //传输的字节数应为 1 + 4 = 5
        }
    }
}
```

#### 10 位寻址

清单 5-16 中的示例展示了如何对具有 10 位地址 129（二进制为 1000000001）的设备进行寻址，向该设备发送字节 `0xAA`，然后读取 4 个字节。对于 10 位寻址，如前所述，需要额外进行一次写入事务。

##### 清单 5-16：10 位寻址

```csharp
// (此处应为清单5-16的代码，原文未提供)
```

```markdown
## 第 5 章：访问硬件

```csharp
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;

namespace I2C10BitAddressSample
{
    public class Class1
    {
        public static void Main()
        {
            //我们的 10 位地址
            //二进制 1000000001 = 129
            const ushort address10Bit = 0x1001;

            //用于 10 位寻址的保留地址掩码 011110XX
            const byte addressMask = 0x78;

            //地址的第一个 MSB 部分
            //为 7A，包含 10 位地址的高两位
            ushort address1 = addressMask | (address10Bit >> 8);
            I2CDevice.Configuration config = new I2CDevice.Configuration(address1, 100);
            I2CDevice device = new I2CDevice(config);

            //地址的第二个 LSB 部分
            byte address2 = (byte)(address10Bit & 0xFF); //其余 8 位（LSB）
            byte[] address2OutBuffer = new byte[] { address2 };
            I2CDevice.I2CWriteTransaction addressWriteTransaction =
                device.CreateWriteTransaction(address2OutBuffer);

            //准备用于写入数据的缓冲区
            byte[] outBuffer = new byte[] { 0xAA };
            I2CDevice.I2CWriteTransaction writeTransaction =
                device.CreateWriteTransaction(outBuffer);

            //准备用于读取数据的缓冲区
            byte[] inBuffer = new byte[4];
            I2CDevice.I2CReadTransaction readTransaction =
                device.CreateReadTransaction(inBuffer);

            //执行事务
            I2CDevice.I2CTransaction[] transactions =
                new I2CDevice.I2CTransaction[] {
                    addressWriteTransaction,
                    writeTransaction,
                    readTransaction
                };
            device.Execute(transactions, 100);
        }
    }
}
```

> **注意：** 理想情况下，在创建 `I2CDevice` 实例时能够直接传递一个 10 位地址，并由 .NET Micro Framework 运行时在底层自动构建和传输额外的序列。然而，由于微软的开发人员认为没有人*需要* 10 位寻址（除非设备数量超过 112 个的情况），并且由于配置 10 位寻址是可行的（尽管并非最佳方案），他们没有为 10 位寻址提供便捷的方式。因此，.NET Micro Framework 得以保持轻量级，并且不包含大多数开发者永远不需要的累赘功能。

### TI TMP100 温度传感器的托管驱动程序

本节将展示如何通过连接到 I²C 总线的德州仪器 TMP100 温度传感器来测量温度。该传感器可测量 –55°C 至 125°C 的温度范围。可以在一条 I²C 总线上连接最多八个 TMP100 传感器。该温度传感器可测量 9 到 12 位的分辨率。使用 12 位时，测量精度可达 0.0625°C。该传感器平均需要 320 毫秒，最长需要

![图 43](img/index-121_1.png)

`TMP100` 能够以 12 位分辨率每秒提供约三次温度读数，您可将其配置为更快的转换时间或更高的分辨率。该传感器支持单次触发模式（需由主设备触发）和连续测量模式。此外，您还可以配置温度范围；超出范围时传感器会发送警报位。

> **提示** 您可在以下网址找到 TI TMP100 的数据手册：[`focus.ti.com/lit/ds/symlink/tmp100.pdf`](http://focus.ti.com/lit/ds/symlink/tmp100.pdf)。

在代码清单 5-17 中，您可以看到温度传感器如何配置为 12 位分辨率的单次触发模式、如何触发转换以及如何通过 I²C 接口获取结果。该温度传感器提供四个寄存器：用于保存测量值的温度寄存器、配置寄存器，以及用于设置最高和最低温度警报阈值的寄存器。通过设置单次触发/警报位即可触发单次测量。若同时设置配置寄存器中的关断位，传感器将在当前转换完成后立即关断以降低电流消耗。触发转换后，需等待传感器完成温度转换所需的最长转换时间，然后即可从温度寄存器读取当前值。连续测量模式在此不作赘述，您可在传感器数据手册中了解更多信息。

要在模拟器上执行代码清单 5-17 中的示例，您需要构建图 5-7 所示的`I2CTemperatureSensorSampleEmulator`模拟器（其执行代码位于本书源代码第 13 章目录中），以便选择该专用模拟器与此示例项目配合使用。

**图 5-7.** *连接至 I²C 总线的温度传感器模拟器*

TI TMP100 的模拟器允许您通过滑块控件设置传感器的当前温度。该模拟器甚至能模拟传感器的转换时序：您将在对应分辨率的最长转换时间后从模拟器组件获得测量值。关于 I²C 设备模拟的更多内容，将在第 13 章中详述。

**代码清单 5-17.** *温度传感器接口*

```csharp
using System;
using System.Threading;
using Microsoft.SPOT;

namespace I2CTemperatureSensorSample
{
    public class Program
    {
        private const byte sensorAddress = 72;

        public static void Main()
        {
            TMP100Sensor temperatureSensor = new TMP100Sensor(sensorAddress);

            while (true)
            {
                float temperature = temperatureSensor.Temperature();
                Debug.Print("Temperature: " + temperature.ToString("F4") +
                    " ° Celsius");
                Thread.Sleep(100);
            }
        }
    }
}
```

所有控制传感器所需的硬件相关实现细节均封装在`TMP100Sensor`类中，因此主程序保持相当简洁。在主程序中，您只需创建传感器实例并持续调用`Temperature`方法即可获取当前温度。调用代码无需关心具体实现方式。未来若因任何原因需要连接其他类型的温度传感器，只需替换或修改传感器专用类即可，代码其他部分不受影响。这种以对象形式与硬件设备交互的方式称为托管驱动程序，既简单又灵活。您无需在主应用程序中关注硬件细节、位模式或控制寄存器。

硬件组件只需通过更改或替换托管驱动程序即可实现更换。

您可以在清单 5-18 中看到`TMP100Sensor`类，其中包含用于与传感器芯片交互的托管驱动程序。该类特意保持简洁，以便能够清晰地展示测量触发过程。您可以进一步增加该类的可配置性，添加对 9 位、10 位和 11 位精度的支持，以及连续测量功能。此外，更高效的做法是在构造函数中创建用于保存通信数据的各种数组，以避免每次测量时都重新创建它们。
```

# 清单 5-18. 温度传感器的托管驱动程序

```csharp
using System;
using System.Threading;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;

namespace I2CTemperatureSensorSample
{
    /// <summary>
    /// 德州仪器 TMP100 温度传感器芯片在 I2C 总线上的托管驱动程序。
    /// </summary>
    public class TMP100Sensor
    {
        #region 常量
        private const byte clockRateKHz = 59;
        private const byte REGISTER_Control = 0x01; //配置传感器的命令
        private const byte REGISTER_Temperature = 0x00; //请求结果的命令
        private const byte CONTROL_EnergyModeShutdown = 0x01;
        private const byte CONTROL_DataLengthTwelveBits = 0x60;
        private const byte CONTROL_OneShot = 0x80;
        //ms 传感器转换 12 位数据所需的最大时间
        private const int conversionTime = 600;
        private const int transactionTimeout = 1000; //ms
        #endregion

        private readonly byte address;
        private readonly I2CDevice device;

        public TMP100Sensor(byte address)
        {
            this.address = address;
            I2CDevice.Configuration config =
                new I2CDevice.Configuration(address,
                clockRateKHz);
            this.device = new I2CDevice(config);
        }

        public float Temperature()
        {
            //向控制寄存器的单次触发位写入数据以触发测量，
            //即告知传感器捕获数据。
            byte controlByte = CONTROL_OneShot |
                CONTROL_DataLengthTwelveBits |
                CONTROL_EnergyModeShutdown;
            byte[] captureData = new byte[] { REGISTER_Control, controlByte };
            WriteToDevice(captureData);

            //转换时间是传感器将物理读数转换为比特所需的最大时间
            Thread.Sleep(conversionTime);

            //准备控制字节，告知传感器发送温度寄存器数据
            byte[] temperatureData = new byte[] { REGISTER_Temperature };
            WriteToDevice(temperatureData);

            //准备用于保存传感器返回结果的字节数组
            byte[] inputData = new byte[2];
            ReadFromDevice(inputData);

            //获取原始温度寄存器值
            short rawTemperature = (short)((inputData[0] << 8) | inputData[1]);

            //将原始温度寄存器值转换为摄氏度
            //使用 16 位有符号整数（short）中的最高 12 位
            //一位代表 0.0625 摄氏度，除以 16 相当于右移 4 位
            //最终结果相当于除以 256
            float temperature = rawTemperature * (1 / 256.0f);
            return temperature;
        }

        private void WriteToDevice(byte[] outputData)
        {
            //创建要发送到温度传感器的 I2C 写入事务
            I2CDevice.I2CTransaction writeXAction =
                device.CreateWriteTransaction(outputData);

            //在此处将 I2C 数据发送到温度传感器
            int transferred =
                this.device.Execute(new I2CDevice.I2CTransaction[] { writeXAction },
                transactionTimeout);

            //确保数据已发送
            if (transferred != outputData.Length)
                throw new Exception("无法写入设备。");
        }

        private void ReadFromDevice(byte[] inputData)
        {
            //准备从温度传感器读取数据的 I2C 读取事务
            I2CDevice.I2CTransaction readXAction =
                device.CreateReadTransaction(inputData);

            // 此处从温度传感器接收 I2C 数据
            int transferred =
                this.device.Execute(new I2CDevice.I2CTransaction[] { readXAction },
                transactionTimeout);

            // 确保数据已接收
            if (transferred != inputData.Length)
                throw new Exception("无法从设备读取数据。");
        }

        public byte Address
        {
            get { return this.address; }
        }
    }
}
```

## I²C 的硬件提供程序

此外，对于 I²C 总线，你可以实现并注册一个特定于设备的自定义硬件提供程序。该硬件提供程序将保留总线所需的两个引脚——SCL 和 SDA——以防止其他代码使用它们。为此，你需要重写 `GetI2CPins` 虚方法，使其返回这两条线的引脚编号：

```csharp
public override void GetI2CPins(out Cpu.Pin scl, out Cpu.Pin sda)
{
    scl = Cpu.Pin.GPIO_PIN10;
    sda = Cpu.Pin.GPIO_PIN12;
}
```

## SPI 总线

串行外设接口（SPI）与 I²C 类似，是一种用于连接外设组件的串行总线系统，由摩托罗拉公司推出。SPI 并未完全标准化。例如，你可以配置数据是在上升沿还是下降沿获取。此外，你还可以选择时钟线的空闲状态以及其他时序设置，因此 SPI 非常灵活。

摩托罗拉进一步将 SPI 发展为队列串行外设接口（QSPI）。QSPI 使用一种队列来发送和接收数据，并且向后兼容 SPI。

> **注意：** 美国国家半导体公司开发了一种与 SPI 类似的总线系统，称为 Microwire。Microwire 的组件可以以与 SPI 类似的方式进行访问和配置。并且，与 SPI 一样，它也得到了扩展；美国国家半导体公司将其 Microwire 扩展简称为 MicrowirePLUS。MicrowirePLUS 能够支持更高的时钟速率。

与 I²C 总线不同，SPI 需要三根线。一根线用于时钟；一根是输入数据线，一根是输出数据线。因此 SPI 是全双工的。

这三条总线是：
- 串行数据输出（SDO），也称为主出从入（MOSI）
- 串行数据输入（SDI），也称为主入从出（MISO）
- 串行时钟线（SCKL）

与 I²C 总线不同，这里没有寻址。每个芯片必须通过一个独立的 GPIO 引脚连接到微控制器。微控制器通过这条线来指示它想要与哪个设备通信。这个信号称为从机选择/芯片选择（SS/CS）或从机发送使能（STE）。微控制器作为主机并提供时钟信号。连接的模块是从机。每个总线时钟周期传输一个比特。当主机将芯片选择信号的电平设置为原始状态后，传输完成。

## 使用 .NET Micro Framework 访问 SPI 设备

现在你已经了解了 SPI 总线的工作原理，接下来可以学习如何使用 .NET Micro Framework 对 SPI 设备进行编程。SPI 设备由 `Microsoft.SPOT.Hardware.SPI` 类表示（参见清单 5-19）。

### 清单 5-19. `Microsoft.SPOT.Hardware.SPI` 类

```csharp
using System;

namespace Microsoft.SPOT.Hardware
{
    public sealed class SPI : IDisposable
    {
        public SPI(SPI.Configuration config);
        public SPI.Configuration Config { get; set; }
        public void Dispose();
        public void Write(byte[] writeBuffer);
        public void Write(ushort[] writeBuffer);
        public void WriteRead(byte[] writeBuffer, byte[] readBuffer);
        public void WriteRead(ushort[] writeBuffer, ushort[] readBuffer);
        public void WriteRead(byte[] writeBuffer, byte[] readBuffer,
            int readOffset);
        public void WriteRead(ushort[] writeBuffer, ushort[] readBuffer,
            int readOffset);

        public enum SPI_module
        {
            SPI1 = 0,
            SPI2 = 1,
            SPI3 = 2,
            SPI4 = 3,
        }

        public class Configuration
        {
            public readonly Cpu.Pin ChipSelect_Port;
            public readonly bool ChipSelect_ActiveState;
        }
    }
}
```

```csharp
public readonly uint ChipSelect_SetupTime;

public readonly uint ChipSelect_HoldTime;

public readonly bool Clock_IdleState;

public readonly bool Clock_Edge;

public readonly uint Clock_RateKHz;

public readonly SPI.SPI_module SPI_mod;

public Configuration(Cpu.Pin ChipSelect_Port,

bool ChipSelect_ActiveState,

uint ChipSelect_SetupTime,

uint ChipSelect_HoldTime,

bool Clock_IdleState,

bool Clock_Edge,

uint Clock_RateKHz,

SPI.SPI_module SPI_mod);

}

}

}
```

对于每个 SPI 设备，您需要创建一个 `SPI` 类的实例。创建实例时，必须向构造函数提供一个内部类 `SPI.Configuration` 的实例。

`Configuration` 类保存配置信息，例如用作片选的 GPIO 引脚，以及与 SPI 组件通信的其他配置参数。所有参数都传递给 `Configuration` 的构造函数。请参阅您的 SPI 组件数据手册以了解所有配置参数。以下参数可以配置并提供给 `Configuration` 类的构造函数：
- `Cpu.Pin ChipSelect_Port`：这是用作组件片选的 GPIO 引脚。
- `bool ChipSelect_ActiveState`：这是用于选择并激活设备的片选状态。使用 `true` 时，片选信号将被设置为高电平以选择设备。使用 `false` 时，片选将被设置为低电平。
- `uint ChipSelect_SetupTime`：此参数指定系统在选择芯片后、时钟和数据传输开始前等待的时间，单位为毫秒。
- `uint ChipSelect_HoldTime`：此参数指定数据传输后芯片应保持被选状态的时间，单位为毫秒。
- `bool Clock_IdleState`：此参数指示芯片的空闲状态；即，当芯片未被选择时，指定串行时钟线（SCKL）应设置为高电平还是低电平。值 `true` 表示时钟线将被设置为高电平；否则，将被设置为低电平。
- `bool Clock_Edge`：此参数描述数据是在串行时钟线的上升沿还是下降沿获取。值 `true` 表示在时钟信号的上升沿获取数据；否则，在下降沿获取。
- `uint Clock_RateKHz`：这是时钟速率，单位为千赫兹。
- `SPI.SPI_module SPI_mod`：一个设备可能有多个 SPI 总线。此参数允许您选择要使用的总线。

SPI 配置的示例如下所示：

```csharp
SPI.Configuration config = new SPI.Configuration(
    chipSelectPin, // 片选端口
    false, // 片选为低电平时访问 IC
    1, // 建立时间 1 毫秒
    1, // 传输后保持片选 1 毫秒
    true, // 设备未选择时时钟线为高电平
    false, // 在时钟下降沿采样数据
    15000, // 时钟速率为 15 MHz
    SPI.SPI_module // 使用第一个 SPI 总线
);

SPI spi = new SPI(config);
```

创建 `SPI` 类的实例后，可以通过 `Write` 和 `WriteRead` 方法进行数据通信。片选引脚由系统自动处理。您无需手动设置 GPIO 端口。`Write` 和 `WriteRead` 有多个重载，可以以字节数组或 16 位值的形式提供数据。

通过以下代码片段，您可以向芯片发送一个 16 位命令，然后读取一个 16 位的结果值：

```csharp
ushort writeBuffer = new ushort[1] = 0xAAAA;
ushort readBuffer = new ushort[1];
spi.WriteRead(writeBuffer, readBuffer);
```

### AD124S101 AD 转换器的托管驱动程序

在本节中，您将学习如何通过 SPI 总线使用美国国家半导体公司的四通道 12 位模数转换器 AD124S101 测量输入电压。

最大可测量电压取决于芯片的供电电压；可测量范围是从 0 伏到供电电压。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图 44](img/index-129_1.png)

Kuhner_973-XC05.fm 第 105 页 2008 年 3 月 25 日星期二 下午 3:28

## 第 5 章：访问硬件

**105**

要完成一次测量，你需要以 16 位数值的形式将所需 AD 通道的编号发送给 AD 转换器，然后你将收到一个以 12 位分辨率编码在 16 字节值中的测量电压。最小的可测量单位是供电电压的 1/4096。

为简单起见，清单 5-20 中的示例展示了如何从第一个 AD 通道获取电压。

> **提示** 你可以在网上找到 AD124S101 的数据手册，网址为 [www.national.com/ds/DC/ADC124S101.pdf](http://www.national.com/ds/DC/ADC124S101.pdf)。

要在模拟器上执行清单 5-20 中的 SPI 示例，你需要选择 `SpiAdConverterSampleEmulator` 项目的模拟器，如图 5-8 所示（执行模拟器的代码位于本书源代码第 13 章的目录中）。该模拟器允许你通过一个轨迹条更改 AD 转换器第一个通道的可测量电压。

## 图 5-8. SPI 总线上 AD 转换器的模拟器

## 清单 5-20. 在 SPI 总线上连接 AD 转换器

```csharp
using System.Threading;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;

namespace SpiAdConverterSample
{
    public class Program
    {
        public static void Main()
        {
            ADC124S101 adc = new ADC124S101(Cpu.Pin.GPIO_Pin10, //芯片选择端口
                                             5,                 //供电电压
                                             15000,             //时钟频率，单位 KHz
                                             SPI.SPI_module.SPI1 //第一个 SPI 总线
                                             );
            while (true)
            {
                float voltage = adc.GetVoltage(ADC124S101.AdcChannel.ADC1);
                Debug.Print("ADC1: " + voltage.ToString("F3") + " 伏特");
                Thread.Sleep(10); //给模拟器时间以响应 Visual Studio
            }
        }
    }
}
```

清单 5-20 展示了主程序以及从 AD 转换器读取数据的主循环。所有访问 AD 转换器的细节都被封装在一个托管驱动中。在主程序中，你只需创建一个驱动类的实例，并通过指定所需通道，使用 `GetVoltage` 即可获取电压。如果你需要将 AD 转换器更换为其他型号，只需调整或替换驱动类即可；应用程序的其余部分无需更改。

清单 5-21 展示了用于编程 AD 转换器的 `ADC124S101` 托管驱动类。

## 清单 5-21. AD 转换器的托管驱动

```csharp
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;

namespace SpiAdConverterSample
{
    /// <summary>
    /// 用于美国国家半导体公司 4 通道 12 位模数转换器的托管驱动。
    /// </summary>
    public sealed class ADC124S101
    {
        public enum AdcChannel {ADC1, ADC2, ADC3, ADC4};

        private readonly Cpu.Pin chipSelectPin;
        //最大输入电压取决于供电电压，
        //因此需要供电电压来计算测量电压
        private readonly float supplyVoltage;
        private readonly SPI spi;
        private readonly ushort[] writeBuffer = new ushort[1];
        private readonly ushort[] readBuffer = new ushort[1];

        public ADC124S101(Cpu.Pin chipSelectPin,
                          float supplyVoltage,
                          uint clockRateKHz,
                          SPI.SPI_module spiModule)
        {
            if (chipSelectPin == Cpu.Pin.GPIO_NONE)
                throw new ArgumentOutOfRangeException("chipSelectPin");
            if (supplyVoltage <= 0.0f)
                throw new ArgumentOutOfRangeException("supplyVoltage");

            this.chipSelectPin = chipSelectPin;
            this.supplyVoltage = supplyVoltage;

            SPI.Configuration config =
                new SPI.Configuration
                (
                    chipSelectPin, //芯片选择端口
                    false,        //当芯片选择为低电平时访问 IC
                    1,            //建立时间 1 ms，实际最小为 10 ns
                    1,            //传输后保持片选 1 毫秒
                    true,         //未选择设备时时钟线为高电平
                    false,        //数据在时钟下降沿采样
                    clockRateKHz, //可能为 10000 - 20000 KHz
                    spiModule     //选择 SPI 总线
                );

            this.spi = new SPI(config);
        }

        public float GetVoltage(AdcChannel channel)
        {
            this.writeBuffer[0] = (ushort)channel; //选择 ADC 通道
            this.readBuffer[0] = 0; //为安全起见重置缓冲区

            //触发转换并读取结果
            spi.WriteRead(writeBuffer, readBuffer);

            //原始值为 12 位，ushort 的最高 4 位为零
            ushort rawValue = readBuffer[0];

            //最小变化量为电源电压的 1/4096
            return rawValue / 4096.0f * this.supplyVoltage;
        }

        public Cpu.Pin ChipSelectPin
        {
            get { return this.chipSelectPin; }
        }

        public float SupplyVoltage
        {
            get { return this.supplyVoltage; }
        }
    }
}
```

### SPI 的硬件提供程序

此外，对于 SPI 总线，你可以为你的平台实现并注册一个硬件提供程序，以便保留总线所需的三个引脚，从而避免被其他用途占用。

为此，必须重写虚拟的 `GetSpiPins` 方法，并为指定的 SPI 总线提供三个引脚的引脚编号。

```markdown
# 第 5 章：访问硬件

```csharp
public override void GetSpiPins(SPI.SPI_module spi_mod,
    out Cpu.Pin msk,
    out Cpu.Pin miso,
    out Cpu.Pin mosi)
{
    msk = Cpu.Pin.GPIO_Pin10;
    miso = Cpu.Pin.GPIO_Pin11;
    mosi = Cpu.Pin.GPIO_Pin12;
}
```

以下是各条线的名称：

- `msk` 是串行时钟线。
- `miso` 是主设备输入/从设备输出线。
- `mosi` 是主设备输出/从设备输入线。

## 其他硬件

尽管.NET Micro Framework 缺乏对脉宽调制（PWM）、文件系统和 USB 设备的直接支持，但你仍然可以使用这些功能，本节将对此进行说明。

### PWM

一些.NET Micro Framework 模块具有板载脉宽调制器。但目前，只有通过设备厂商的特殊集成，才能在少数几个模块上使用 PWM。此外，使用 PWM 需要你的平台提供本机和托管驱动程序。

通过专有库支持 PWM 的设备包括：Device Solutions 公司的 Meridian CPU、GHI Electronics 公司的 Embedded Master Module，以及 SJJ Embedded Micro Solutions 公司的 Embedded Development Kit (EDK)。这些设备在第 2 章中有更详细的描述。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC05.fm 第 109 页 2008 年 3 月 25 日星期二 下午 3:28

**109**

### 带文件系统的大容量存储设备

.NET Micro Framework 没有内置的文件系统支持，但 GHI Electronics 公司的 Embedded Master Module（见第 2 章）是第一个也是唯一一个添加了文件分配表（FAT）文件系统支持（通过`System.IO`类的子集）的.NET Micro Framework OEM 设备。这使得托管代码可以访问 SD/MMC 卡以及 USB 存储设备（如硬盘和 U 盘）上的文件。

GHI Electronics 公司还推出了一款名为`uALFAT`的产品，这是一个扩展模块，用于容纳带有 FAT 文件系统的闪存，可通过串口、SPI 或 I²C 进行编程。该 OEM 模块提供 SD（用于 SD 卡）或 USB（用于 USB 加密狗）接口。

理论上，为`uALFAT`组件编写一个托管驱动程序，以便你能够为.NET Micro Framework 设备使用 FAT 文件系统是可行的（尽管我尚未尝试过）。

### USB

目前，.NET Micro Framework 缺乏 USB 支持，并且在 2.5 版本中尚未实现任何 USB 协议栈。即使设备具有 USB 连接，它也仅用于调试和部署.NET Micro Framework 应用程序。

与其他设备的串行通信可以通过 RS232 串口配合 RS232 转 USB 适配器进行，或者通过无线局域网、蓝牙或 ZigBee 进行无线通信，如第 7 章所述。

## 嵌入式主模块

嵌入式主模块（参见第 2 章）是首款且唯一一款具备 USB 主机功能的.NET Micro Framework OEM 设备。凭借其嵌入式 USB 主机和设备协议栈，USB 设备（鼠标、键盘、摇杆、打印机、蓝牙适配器等）可通过托管代码进行操控。

## 获取电源与充电状态信息

位于`Microsoft.SPOT.Hardware`命名空间中的`Battery`类提供了获取设备电源及充电状态信息的方法。该类如代码清单 5-22 所示，仅包含静态方法；使用这些方法时无需创建类的实例。

> **注意** .NET Micro Framework 基类库中的`Battery`类应声明为静态类，因为它不包含任何实例成员。但实际情况并非如此，你仍可创建该类的实例。可能是微软忘记将其标记为静态类。

`StateOfCharge`方法以百分比形式返回蓄电池或电池单元的充电状态。与`ReadVoltage`、`ReadTemperature`、`OnCharger`和`IsFullyCharged`一样，`StateOfCharge`是一个方法，而非你可能预期的属性。

> **注意** 微软《设计指南》中关于类库开发的规则指出：属性必须对连续调用返回相同值。但充电状态并非如此，它会持续变化。将`StateOfCharge`实现为方法是为了说明：两次调用该方法可能返回不同值。然而微软并非始终遵循此规则，例如`System.DateTime.Now`返回当前时间，该属性自.NET Framework 首个版本就已存在，而当时该规则尚未制定。出于向后兼容性考虑，该规则将不再修改。关于《设计指南》的细节就到此为止。

`ReadVoltage`方法以整数形式返回以毫伏为单位的电压值。

`ReadTemperature`方法返回蓄电池组或电池单元的当前温度。该方法提供的温度值为摄氏度乘以十。因此温度的最小单位为十分之一度，无需使用更复杂的浮点数。

`IsFullyCharged`在蓄电池正常充电时返回`true`；“正常充电”并不意味着蓄电池必须充至 100%，仅指其从 40%充电容量起提供充足电能。若`IsFullyCharged`返回`false`，应用程序应启动节能操作。

`OnCharger`方法指示设备是否连接至充电器。

使用`WaitForEvent`方法，可让应用程序等待充电状态变化。该方法需要传入等待的最长时间（以毫秒为单位）。一旦充电状态发生变化或超时时间到达，该方法立即返回。返回值指示是发生了状态变化还是超时。若返回`true`，则表示充电状态已变化。若将`System.Threading.Timeout.Infinite`指定为超时参数，该方法将阻塞直至充电状态变化。

### 代码清单 5-22. `Microsoft.SPOT.Hardware.Battery`类

```csharp
using System;

namespace Microsoft.SPOT.Hardware
{
    public sealed class Battery
    {
        public Battery();
        public static Battery.ChargerModel GetChargerModel();
        public static bool IsFullyCharged();
        public static bool OnCharger();
        public static int ReadTemperature();
        public static int ReadVoltage();
        public static int StateOfCharge();
        public static bool WaitForEvent(int timeout);
    }
}
```

`public sealed class ChargerModel`

```csharp
{
    public readonly int Charge_Full;
    public readonly int Charge_FullMin;
    public readonly int Charge_Hysteresis;
    public readonly int Charge_Low;
    public readonly int Charge_Medium;
    public readonly int Charge_Min;
    public readonly TimeSpan Timeout_Backlight;
    public readonly TimeSpan Timeout_Charged;
    public readonly TimeSpan Timeout_Charger;
    public readonly TimeSpan Timeout_Charging;
}
```

`GetChargerModel` 方法提供了 `Battery.ChargerModel` 类的一个实例。该类包含有关蓄电池充电行为的信息。

清单 5-23 中的 .NET Micro Framework 应用程序会打印设备电源的所有可用信息。该程序也可以在标准的 .NET Micro Framework 模拟器或 `BatterySampleEmulator` 自定义模拟器上运行（运行模拟器的代码位于本书源代码第 13 章的目录中）。特殊的 `BatterySampleEmulator` 模拟器不使用图形用户界面，仅打印充电配置，你可以在模拟器的配置文件中指定该配置。

### 清单 5-23. 打印充电状态及其他充电信息
```

# 电池信息示例

```csharp
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;
using System.Threading;

namespace BatterySample
{
    public class Program
    {
        public static void Main()
        {
            PrintBatteryInfo();
            PrintChargerModel();
            while (true)
            {
                if (Battery.WaitForEvent(Timeout.Infinite))
                    PrintBatteryInfo();
            }
        }

        private static void PrintBatteryInfo()
        {
            Debug.Print("*** 电池信息 ***");
            Debug.Print("充电状态: " + Battery.StateOfCharge() + "%");
            Debug.Print("是否充满: " + (Battery.IsFullyCharged() ? "是" : "否"));
            float voltageVolt = Battery.ReadVoltage() / 1000.0f;
            Debug.Print("电压: " + voltageVolt.ToString("F3") + " 伏特");
            float degreesCelsius = Battery.ReadTemperature() / 10.0f;
            Debug.Print("温度: " + degreesCelsius.ToString("F1") + "° 摄氏度");
            Debug.Print("充电中: " + (Battery.OnCharger() ? "是" : "否"));
        }

        private static void PrintChargerModel()
        {
            Battery.ChargerModel chargerModel = Battery.GetChargerModel();
            Debug.Print("*** 充电器模型 ***");
            Debug.Print("最低电量: " + chargerModel.Charge_Min + "%");
            Debug.Print("低电量: " + chargerModel.Charge_Low + "%");
            Debug.Print("中等电量: " + chargerModel.Charge_Medium + "%");
            Debug.Print("充满最低电量: " + chargerModel.Charge_FullMin + "%");
            Debug.Print("充满电量: " + chargerModel.Charge_Full + "%");
            Debug.Print("充电迟滞: " + chargerModel.Charge_Hysteresis + " 毫秒");
            float timeoutChargingMinutes = chargerModel.Timeout_Charging.Ticks / (float)TimeSpan.TicksPerMinute;
            Debug.Print("充电超时: " + timeoutChargingMinutes.ToString("F0") + " 分钟");
            float timeoutChargedMinutes = chargerModel.Timeout_Charged.Ticks / (float)TimeSpan.TicksPerMinute;
            Debug.Print("已充满超时: " + timeoutChargedMinutes.ToString("F0") + " 分钟");
            float timeoutChargerSec = chargerModel.Timeout_Charger.Ticks / (float)TimeSpan.TicksPerSecond;
            Debug.Print("充电器超时: " + chargerModel.Timeout_Charger.Seconds + " 秒");
            float timeoutBacklightSec = chargerModel.Timeout_Backlight.Ticks / (float)TimeSpan.TicksPerSecond;
            Debug.Print("背光超时: " + timeoutBacklightSec.ToString("F0") + " 秒");
        }
    }
}
```

在 `BatterySampleEmulator` 模拟器上运行清单 5-23 中的应用程序时，将产生以下输出：

```
*** 电池信息 ***
充电状态: 35%
是否充满: 是
电压: 5.123 伏特
温度: 23.4° 摄氏度
充电中: 是
*** 充电器模型 ***
最低电量: 10%
低电量: 20%
中等电量: 30%
充满最低电量: 60%
充满电量: 98%
充电迟滞: 6 毫秒
```