# 串口仿真器组件

串口对象并非在 `EmulatorComponent` 类的 `InitializeComponent` 虚方法中创建和打开，也并非在 `UninitializeComponent` 方法中关闭；而是在继承自 `SerialPortToStream` 的两个虚方法 `InitializeProtected` 和 `UninitializeProtected` 中打开和关闭。这样做的好处是，PC 的串口仅在必要时才打开，并且仅在需要时保持打开状态。`InitializeComponent` 在初始化仿真器后被调用。`UninitializeComponent` 在移除 `EmulatorComponent` 时被调用，通常是在终止仿真器时。与 `InitializeComponent` 方法不同，`InitializeProtected` 仅在仿真器上运行的 .NET Micro Framework 应用程序打开串口时（即创建 `SerialPort` 对象时）被调用。

`UninitializeProtected` 在 .NET Micro Framework 应用程序释放串口时（即调用 `SerialPort` 实例的 `Dispose` 方法时）被调用。如果此类仿真器组件已注册到仿真器，但所执行的 .NET Micro Framework 应用程序并未使用串口，则 PC 上不会打开任何串口。

在主机 PC 的串口打开后，在 `InitializeProtected` 中，其 `BaseStream` 属性被赋值给仿真器组件的 `Stream` 属性，数据据此进行路由。`SerialPortToStream` 的子类能够路由各种类型的流，后续章节将对此进行说明。

该组件可按清单 13-17 所示进行配置。所有用于配置 PC 串口的参数均为可选参数。如果未描述这些属性，它们将保留其默认值。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**378**

**第 13 章 ■ 仿真器组件**

**清单 13-17.** *自定义 ComPortToPhysicalPcSerialPort 组件的配置*

```xml
<?xml version="1.0" encoding="utf-8" ?>

<Emulator>

<Types>

<Com>Kuehner.SPOT.Emulator.ComPortToPhysicalPcSerialPort,

ComPortEmulatorComponents</Com>

</Types>

<EmulatorComponents>

<Com>

<ComPortHandle>Usart2</ComPortHandle>

<!--可选-->

<RealPortName>COM1</RealPortName>

<Baudrate>9600</Baudrate>

<ReadTimeout>1000</ReadTimeout>

<Handshake>None</Handshake>

</Com>

</EmulatorComponents>

</Emulator>
```

> **注意：** 你可以在仿真器组件库项目 `ComPortEmulatorComponents` 中找到此组件以及后续用于 COM 端口的仿真器组件的源代码。

#### 与 HyperTerminal 交换串行数据

能够将串行测试数据发送到像 HyperTerminal 这样的终端程序，或者使用 HyperTerminal 监视仿真器上运行的应用程序传输到串口的数据，岂不是很好？幸运的是，HyperTerminal 支持通过 TCP/IP 套接字进行连接（见图 13-2），因此你无需使用空调制解调器电缆或虚拟串口。通过套接字，数据可以在主机 PC 内部使用本地主机地址 `127.0.0.1` 进行环回。

`ComPortToStream` 仿真器组件的子类能够使用任何类型的流来路由串行数据。在这种情况下，数据通过网络套接字传输，而不是通过物理或虚拟 PC COM 端口（见清单 13-18）。清单 13-19 演示了此仿真器组件的配置。

与清单 13-16 中的前一个仿真器组件相比，数据流存在一个细微差别。HyperTerminal 充当客户端；也就是说，HyperTerminal 发起连接，而仿真器组件充当监听 HyperTerminal 连接的服务器。因此，一旦 .NET Micro Framework 应用程序使用串口，仿真器组件就会弹出一个消息框，提示从 HyperTerminal 创建连接。此时 .NET Micro Framework 应用程序将被阻塞，直到你单击“确定”确认该消息框。如果在确认后仍未从 HyperTerminal 建立连接，仿真器将显示错误并终止。



## 第 13 章：仿真器组件

**图 13-2.** *从 HyperTerminal 发起套接字连接*

**清单 13-18.** *ComPortToServerSocket 自定义仿真器组件*

```csharp
using System;
using System.Net;
using System.Net.Sockets;
using System.Windows.Forms;
using Microsoft.SPOT.Emulator.Com;

namespace Kuehner.SPOT.Emulator
{
    public class ComPortToServerSocket : ComPortToStream
    {
        private Socket serverSocket;
        private IPAddress clientIpAddress = IPAddress.Loopback;
        private int ipPort = 23;
        private bool showWaitMessage = true;

        protected override void InitializeProtected()
        {
            base.InitializeProtected();
            if (this.Stream == null)
            {
                this.serverSocket = new Socket(AddressFamily.InterNetwork,
                    SocketType.Stream,
                    ProtocolType.Tcp);
                this.serverSocket.Bind(new IPEndPoint(this.clientIpAddress,
                    this.ipPort)
                );
                this.serverSocket.Listen(1);
                string message = string.Format(null,
                    "The component {0} is waiting " +
                    "for a client to connect at " +
                    "port {1} for COM{2}.",
                    this.ComponentId,
                    this.ipPort,
                    this.ComPortHandle.PortNumber);
                System.Diagnostics.Trace.WriteLine(message);
                if (this.showWaitMessage)
                {
                    MessageBox.Show(message,
                        "ComPortToSocketServer Component waiting at " +
                        "Port " + this.ipPort,
                        MessageBoxButtons.OK);
                }
                //the emulator will block until a client eg. HyperTerm connects
                Socket clientSocket = this.serverSocket.Accept();
                this.Stream = new NetworkStream(clientSocket, true);
            }
        }

        protected override void UninitializeProtected()
        {
            base.UninitializeProtected();
            if (this.Stream != null)
            {
                this.serverSocket.Close();
                this.serverSocket = null;
                this.Stream.Close();
                this.Stream = null;
            }
        }

        #region properties
        public IPAddress ClientIpAddress
        {
            get { return this.clientIpAddress; }
            set { this.clientIpAddress = value; }
        }

        public int IpPort
        {
            get { return this.ipPort; }
            set { this.ipPort = value; }
        }

        public bool ShowWaitMessage
        {
            get { return this.showWaitMessage; }
            set { this.showWaitMessage = value; }
        }
        #endregion
    }
}
```

**清单 13-19.** *配置 ComPortToServerSocket 组件*

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Emulator>
    <Types>
        <ServerSocketCom>Kuehner.SPOT.Emulator.ComPortToServerSocket,
            ComPortEmulatorComponents</ServerSocketCom>
    </Types>
    <EmulatorComponents>
        <ServerSocketCom>
            <ComPortHandle>Usart1</ComPortHandle>
            <!--可选-->
            <ClientIpAddress>127.0.0.1</ClientIpAddress>
            <IpPort>23</IpPort>
            <ShowWaitMessage>true</ShowWaitMessage>
        </ServerSocketCom>
    </EmulatorComponents>
</Emulator>
```

> **注意：** Windows Vista 已不再捆绑 HyperTerminal。你可以从 [`www.hilgraeve.com/htpe/`](http://www.hilgraeve.com/htpe) 下载个人版，仅供个人使用。或者有两个*免费*替代方案：TeraTerm Pro（[www.ayera.com/teraterm](http://www.ayera.com/teraterm)）和 RealTerm（[`realterm.sourceforge.net`](http://realterm.sourceforge.net)）。

#### 通过客户端套接字交换数据

本节介绍对上一节套接字组件的一个小改动。清单 13-21 中的仿真器组件将充当客户端，通过套接字连接到服务器。使用该组件时，可以指定主机 IP 地址（如果服务器主机与仿真器在同一台 PC 上，则为`127.0.0.1`），如清单 13-20 所示。一旦仿真器上的.NET Micro Framework 访问相应的 COM 端口，该组件就会尝试连接服务器。此处无需弹出消息框，因为另一端必须已经启动并正在监听客户端连接。

你可以将此组件与 TeraTerm Pro 配合使用，后者内置了 Web 服务器，可以监听传入连接。

**清单 13-20.** *配置 ComPortToClientSocket 仿真器组件*

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Emulator>
    <Types>
        <ClientSocketCom>Kuehner.SPOT.Emulator.ComPortToClientSocket,
            ComPortEmulatorComponents</ClientSocketCom>
    </Types>
    <EmulatorComponents>
        <ClientSocketCom>
            <ComPortHandle>Usart1</ComPortHandle>
            <!--可选-->
            <HostIpAddress>127.0.0.1</HostIpAddress>
            <IpPort>23</IpPort>
        </ClientSocketCom>
    </EmulatorComponents>
</Emulator>
```

**清单 13-21.** *ComPortToClientSocket 仿真器组件*

```csharp
using System;
using System.Net;
using System.Net.Sockets;
using Microsoft.SPOT.Emulator.Com;

namespace Kuehner.SPOT.Emulator
{
    public class ComPortToClientSocket : ComPortToStream
    {
        private IPAddress hostIpAddress = IPAddress.Loopback;
        private int ipPort = 23;

        protected override void InitializeProtected()
        {
            base.InitializeProtected();
            if (this.Stream == null)
            {
                Socket clientSocket = new Socket(AddressFamily.InterNetwork,
                    SocketType.Stream,
                    ProtocolType.Tcp);
                clientSocket.Connect(this.hostIpAddress, this.ipPort);
                this.Stream = new NetworkStream(clientSocket, true);
            }
        }

        protected override void UninitializeProtected()
        {
            base.UninitializeProtected();
            if (this.Stream != null)
            {
                this.Stream.Close();
                this.Stream = null;
            }
        }

        #region properties
        public IPAddress HostIpAddress
        {
            get { return this.hostIpAddress; }
            set { this.hostIpAddress = value; }
        }

        public int IpPort
        {
            get { return this.ipPort; }
            set { this.ipPort = value; }
        }
        #endregion
    }
}
```

### I2C 总线

本节介绍如何使用`I2cDevice`和`I2cBus`仿真器组件来模拟连接到 I2C 总线的设备。你还将学习如何编写温度传感器仿真器组件。

#### I2cDevice 组件

你可以像模拟串行设备一样轻松地模拟连接到 I2C 总线的设备。作为仿真器中所有模拟 I2C 设备的基类，你需要扩展抽象仿真器组件类`I2cDevice`（见清单 13-22）。`I2cDevice`类仅包含`Address`属性，该属性描述了仿真器在总线上 I2C 模块的地址。

**清单 13-22.** *Microsoft.SPOT.Emulator.I2c.I2cDevice 类*

```csharp
using Microsoft.SPOT.Emulator;
using System;

namespace Microsoft.SPOT.Emulator.I2c
{
    public abstract class I2cDevice : EmulatorComponent
    {
        protected byte _address;

        public I2cDevice();
        public byte Address { get; set; }

        protected virtual void DeviceBeginTransaction();
        protected virtual void DeviceEndTransaction();
        protected virtual void DeviceRead(byte[] data);
        protected virtual void DeviceWrite(byte[] data);

        public override bool IsReplaceableBy(EmulatorComponent ec);
        public static bool IsValidAddress(byte address);
        public override void SetupComponent();
    }
}
```



#### I2cBus 组件

`I2cBus` 类是一个组件集合，用于包含和管理 `I2cDevice` 类型的仿真器组件。它继承自 `ComponentCollection` 类，并具有清单 13-23 所示的成员。

**清单 13-23.** *`Microsoft.SPOT.Emulator.I2c.I2cBus` 类*

```
using Microsoft.SPOT.Emulator;
using System;
using System.Reflection;

namespace Microsoft.SPOT.Emulator.I2c
{
    public class I2cBus : EmulatorComponentCollection
    {
        public I2cBus();
        public I2cDevice this[byte address] { get; }
        public override void Register(EmulatorComponent ec);
        public override void Unregister(EmulatorComponent ec);
    }
}
```

`I2cBus` 类根据其总线地址管理所包含的组件。您可以通过指定总线地址，使用该类的索引器来寻址和获取所包含的设备。如果查询地址对应的设备不存在，则会抛出异常。

您无需在配置文件中为 `I2cBus` 组件分配唯一 ID。

仿真器类拥有 `I2cBus` 类型的 `I2cBus` 属性，通过该属性您可以直接在程序代码中寻址该类。因此，您可以省略使用仿真器类的 `FindComponentById` 方法来获取组件。

您应该通过 `FindComponentById` 方法使用 I2C 设备的 ID 来寻址它们，而不是通过 `I2cBus` 组件使用其地址来获取。如果这样做，您的仿真器代码将与地址配置无关，将仿真器移植到新的硬件平台时，您只需更改配置文件。

#### 用于 TI TMP100 温度传感器的仿真器组件

在第 5 章中，您学习了如何使用自定义托管驱动程序控制 TI TMP100 温度传感器；本章将介绍如何为此传感器实现自定义仿真器组件。

该传感器的自定义仿真器组件（参见清单 13-24）按预期继承自 `I2cDevice`，并且只有一个公共属性 `Temperature`，类型为 `float`，允许您设置以摄氏度为单位的测量温度。您可以通过配置文件将此属性一次性设置为固定值，也可以在运行时通过仿真器更改它。例如，您可以使用仿真器用户界面上的滑块控件来更改温度。使用 XML 配置文件设置温度属性时，需要注意正确的小数点分隔符。

您需要重写 `DeviceWrite` 方法来拦截 .NET Micro Framework 应用程序发送给传感器的命令——在本例中，是触发新测量或从温度寄存器获取上次测量温度的命令。

**清单 13-24.** *温度传感器的仿真器组件*

```
using System;
using System.Threading;
using Microsoft.SPOT.Emulator.I2c;
using Microsoft.SPOT.Emulator.Time;

namespace Kuehner.SPOT.Emulator
{
    public class TMP100Sensor : I2cDevice
    {
        private float temperature = 20.0f;
        private ushort temperatureRegister;
        private bool readTemperature;
        private const byte REGISTER_Control = 0x01;
        private const byte REGISTER_Temperature = 0x00;
        private const byte CONTROL_EnergyModeShutdown = 0x01;
        private const byte CONTROL_DataLengthTwelveBits = 0x60;
        private const byte CONTROL_OneShot = 0x80;

        protected override void DeviceWrite(byte[] data)
        {
            switch (data[0])
            {
                case REGISTER_Control:
                    if ((data[1] & CONTROL_OneShot) != 0) //进行转换
                    {
                        //仅实现 12 位转换
                        if ((data[1] & CONTROL_DataLengthTwelveBits) ==
                            CONTROL_DataLengthTwelveBits)
                        {
                            //12 位转换在最坏情况下需要 600 毫秒
                            //经过此延迟后，温度值可用
                            new TimingServices.Timer(this.Emulator,
                                new TimerCallback(Convert),
                                null,
                                600, //毫秒
                                -1); //单次触发
                        }
                    }
                    break;
                case REGISTER_Temperature: //从寄存器读取转换结果
                    this.readTemperature = true;
                    break;
            }
        }

        private void Convert(object state)
        {
            this.temperatureRegister = (ushort)(this.temperature * 256.0);
            this.temperatureRegister &= 0xFFF0; //仅保留前 12 位
        }

        protected override void DeviceRead(byte[] data)
        {
            if(this.readTemperature) //如果收到读取命令
            {
                data[0] = (byte)(this.temperatureRegister >> 8);
                data[1] = (byte)this.temperatureRegister;
                this.readTemperature = false;
            }
        }

        public float Temperature
        {
            get { return this.temperature; }
            set
            {
                if (value < -128.0f || value >= 128.0f)
                    throw new ArgumentOutOfRangeException("value", value, null);
                this.temperature = value;
            }
        }
    }
}
```

触发 12 位转换后，在最坏情况下，可能需要长达 600 毫秒，转换后的测量温度才会在温度寄存器中可供读取。可扩展的仿真器也能够使用该组件模拟此行为。您可以在 `DeviceWrite` 方法中，在接收到 `OneShot` 命令后，通过启动一个间隔为 600 毫秒的计时器来实现这一点。当测量的转换时间到期时，`Temperature` 属性中的测量温度会被写入温度寄存器。

读取温度寄存器时，会调用 `DeviceRead` 方法，该方法将温度寄存器值提供给 .NET Micro Framework 应用程序。在此示例中，使用了特殊的仿真器计时器 `Microsoft.SPOT.Emulator.Time.TimingServices.Timer`。仿真器中的时序和计时器将在本章后面详细讨论。

---

为模拟的 I2C 设备指定地址的最佳且最灵活的位置是配置文件。为了为您自己的 I2C 模块创建仿真器组件，您需要扩展 `I2cDevice`。通常，您将重写两个虚方法 `DeviceRead` 和 `DeviceWrite`。如果仿真器上的 .NET Micro Framework 应用程序已寻址并向该模块发送了数据，则会调用 `DeviceWrite`。当 .NET Micro Framework 应用程序想要从该模块读取数据时，会调用 `DeviceRead`。传递给 `DeviceRead` 的 `data` 参数是一个字节数组，其长度为请求的数据长度。这意味着，如果 .NET Micro Framework 应用程序想要从 I2C 设备读取 10 个字节，则 `DeviceRead` 方法将被调用，并且 `data` 被设置为包含十个元素。您无需自行分配任何内存；只需用适当的数据填充已设置好维度的字节数组即可。

`DeviceBeginTransaction` 和 `DeviceEndTransaction` 这两个方法，分别在 .NET Micro Framework 应用程序对事务调用 `Execute` 方法之前和之后立即被调用。基类实现不执行任何操作，但您可以在自定义组件中重写这些方法。在 .NET Micro Framework 应用程序中，以下代码片段：

```
I2CDevice.I2CTransaction writeXAction = device.CreateWriteTransaction(outputData);
I2CDevice.I2CTransaction readXAction = device.CreateReadTransaction(inputData);
this.device.Execute(new I2CDevice.I2CTransaction[] { writeXAction, readXAction }, transactionTimeout);
```

将导致以下方法调用序列：

1. `BeginTransaction`
2. `DeviceWrite`
3. `DeviceRead`
4. `EndTransaction`



