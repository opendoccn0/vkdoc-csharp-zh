# SPI 设备模拟器组件

没有独立的读取方法，因为访问 SPI 设备时，始终需要结合写入和读取操作。通常，你可以重写并实现虚拟 `Write` 方法的两个重载之一：一个方法处理字节数组中的数据，另一个方法则处理包含 16 位整数值的数组。你可以根据待发送和接收数据的格式，选择最合适的方法。当模拟器上运行的 .NET Micro Framework 应用程序向该 SPI 模块发送数据（命令或请求）时，会调用 `Write` 方法。该方法会根据接收到的数据（命令或请求）返回相应的结果给 .NET Micro Framework 应用程序。

## `SpiBus` 类

`SpiBus` 类（参见清单 13-27）是一个组件集合，用于包含和管理 `SpiDevice` 类型的模拟器组件。它继承自 `ComponentCollection`，其结构如清单 13-27 所示。

**清单 13-27.** `Microsoft.SPOT.Emulator.Spi.SpiBus` 类

```csharp
using Microsoft.SPOT.Emulator;
using Microsoft.SPOT.Hardware;
using System;
using System.Reflection;

namespace Microsoft.SPOT.Emulator.Spi
{
    public class SpiBus : EmulatorComponentCollection
    {
        public SpiBus();
        public SpiDevice this[Cpu.Pin pin] { get; }
        public override void Register(EmulatorComponent ec);
        public override void Unregister(EmulatorComponent ec);
    }
}
```

`SpiBus` 类根据其片选端口的引脚编号来管理所包含的组件。你可以通过该类的索引器，指定片选引脚编号来寻址和获取所包含的设备。如果查询的片选引脚对应的设备不存在，则会抛出异常。

你无需在配置文件中为 `SpiBus` 组件分配唯一的 ID。

模拟器类拥有一个 `SpiBus` 类型的 `SpiBus` 属性，通过该属性可以直接在程序代码中寻址该类。因此，你可以省略使用模拟器类的 `FindComponentById` 方法来获取组件。

你应该通过 `FindComponentById` 方法按 ID 寻址 SPI 设备，而不是通过 `SpiBus` 组件获取其片选引脚编号。如果这样做，你的模拟器代码将与引脚配置无关，将模拟器移植到新的硬件平台时，只需更改配置文件即可。

## ADC124S101 AD 转换器的模拟器组件

在第 5 章中，你学习了如何使用自定义托管驱动程序控制 ADC124101AD 转换器；本章将介绍如何为此 AD 转换器实现自定义模拟器组件。你可以在清单 13-28 中看到实现代码。

正如你所料，该转换器的自定义模拟器组件继承自 `SpiDevice`，并且只有一个 `uint` 类型的属性 `SupplyVoltage`，用于设置电源电压。

你应该在 XML 配置文件中指定此属性，因为最大可测量电压取决于供电电压。你需要以毫伏为单位将电压指定为整数。将电压指定为整数是为了避免因语言和文化差异导致的小数点分隔符问题。因此，你可以更改待测量的电压，例如，通过模拟器用户界面上的滑块控件进行更改。

你需要重写 `Write` 方法，以接收从 .NET Micro Framework 应用程序发送到该模块的命令。在这种情况下，应用程序需要发送它想要读取的 ADC 通道的地址（1–4）。

**清单 13-28.** AD 转换器的模拟器组件

```csharp
using System;
using Microsoft.SPOT.Emulator.Spi;

namespace Kuehner.SPOT.Emulator
{
    public sealed class ADC124S101 : SpiDevice
    {
        public enum AdcChannel { ADC1, ADC2, ADC3, ADC4 };
        private uint supplyVoltage = 5000;
        private readonly float[] voltages = new float[4];

        protected override ushort[] Write(ushort[] data)
        {
            //写入总线的数据位于 data 中
            int channel = data[0]; //选定的 ADC 通道
            float supplyVoltageVolt = this.supplyVoltage / 1000.0f;
            ushort rawValue = (ushort)(this.voltages[channel] /
                supplyVoltageVolt *
                4096.0f +
                0.5f);
            return new ushort[] { rawValue }; //返回将被读取的数据
        }

        /// <summary>
        /// IC 的供电电压，单位为毫伏。
        /// </summary>
        public uint SupplyVoltage
        {
            get { return this.supplyVoltage; }
            set { this.supplyVoltage = value; }
        }

        /// <summary>
        /// 返回指定 ADC 通道的测量电压，单位为伏特。
        /// </summary>
        public float this[AdcChannel channel]
        {
            get { return this.voltages[(int)channel]; }
            set
            {
                if (value < 0 || value >= this.supplyVoltage / 1000.0f)
                    throw new ArgumentOutOfRangeException("value", value, null);
                this.voltages[(int)channel] = value;
            }
        }
    }
}
```

`SpiAdcConverterSampleEmulator` 仿真器项目实现了一个完整的仿真器，它使用了清单 13-28 中的组件，你可以在本章的目录中找到它。通过一个滑块控件，你可以在仿真器的用户界面上设置可测量的电压。在清单 13-29 中，你可以看到如何使用 XML 来配置和注册该组件。该组件使用 ADC ID 进行注册。通过这个 ID，你可以寻址并获取仿真器中的组件。

**清单 13-29.** 使用 XML 配置 ADC 仿真器组件

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Emulator>
  <Types>
    <ADC124S101>Kuehner.SPOT.Emulator.ADC124S101,
      SpiAdConverterSampleEmulator</ADC124S101>
  </Types>
  <EmulatorComponents>
    <ADC124S101 id="ADC">
      <Pin>10</Pin> <!—-片选-->
      <SupplyVoltage>5000</SupplyVoltage>
      <!--SPI-->
      <ClockRateKHz>15000</ClockRateKHz>
      <ChipSelectActiveState>false</ChipSelectActiveState>
      <ChipSelectSetupTime>1</ChipSelectSetupTime>
      <ChipSelectHoldTime>1</ChipSelectHoldTime>
      <ClockIdleState>true</ClockIdleState>
      <ClockEdge>false</ClockEdge>
      <SpiModule>Spi1</SpiModule>
    </ADC124S101>
  </EmulatorComponents>
</Emulator>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC13.fm 第 392 页 2008 年 3 月 28 日星期五 上午 8:58

**392** 第 13 章 ■ 仿真器组件

Kuhner_973-XC13.fm 第 393 页 2008 年 3 月 28 日星期五 上午 8:58

第 13 章 ■ 仿真器组件

**393**

在滑块控件的事件处理程序中，一旦滑块被移动，可测量的电压就会被赋值给该组件。设置电压只会将值存储到仿真器组件中，以便下次.NET Micro Framework 应用程序从 AD 转换器读取时返回该电压。

```csharp
private void voltageTrackBar_Scroll(object sender, EventArgs e)
{
    float voltage = this.voltageTrackBar.Value / 1000.0f;
    this.adc.BeginInvoke(new MethodInvoker(delegate
    { this.adc[ADC124S101.AdcChannel.ADC1] = voltage; }));
    this.voltageLabel.Text = voltage.ToString("F3") + " Volt";
}
```

### 仿真器时序

本节涵盖仿真器时序和特殊的仿真器定时器。为此，.NET Micro Framework SDK 提供了`Microsoft.SPOT.Emulator.Time.TimingServices`仿真器组件及其内嵌的类。本节将深入研究这些类，并展示如何模拟特定的处理器速度。此外，还将解释如何将任务异步放入仿真器的队列中进行处理。你将了解什么是延续和完成，以及如何使用特殊的仿真器定时器来模拟正确的时间间隔。最后，你将看到如何为仿真器实现一个自定义的振荡器组件，该组件可以周期性地切换 GPIO 引脚的电平。

#### 模拟处理器速度

`Microsoft.SPOT.Emulator.Time.TimingServices`类只有一个可配置的属性——`SystemClockFrequency`属性，用于设置处理器的时钟频率，单位为赫兹。要模拟一个 32 MHz 的处理器，你需要使用清单 13-30 中的 XML 配置。

**清单 13-30.** *设置处理器速度*

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Emulator>
  <Types>
    <TimingServices>Microsoft.SPOT.Emulator.Time.TimingServices</TimingServices>
  </Types>
  <EmulatorComponents>
    <TimingServices>
      <SystemClockFrequency>32000000</SystemClockFrequency>
    </TimingServices>
  </EmulatorComponents>
</Emulator>
```

请注意，您无需为组件指定唯一 ID，因为可以通过模拟器类的 `TimingServices` 属性在模拟器代码中获取该组件。

如果您未指定系统时钟频率，则默认采用 27 MHz。顺便提一下，.NET Micro Framework 能够运行的最慢处理器，其时钟频率恰好就是 27 MHz。

## 延续（Continuations）

延续是指被放入模拟器队列中等待处理的任务。将延续放入队列后，程序会立即继续执行。延续始终在模拟器的上下文中执行，并且即使是由其他线程放入队列，它们也会在模拟器线程中执行。如果队列中有多个延续，它们将按照放入的顺序依次处理（先进先出）。只有当模拟器不忙于其他任务（即处于空闲状态）、模拟器等待事件发生，或者应用程序的程序执行因 `Thread.Sleep` 而暂停时，才会处理延续。当任务结束时无需关心其结果（因为任务不返回需要评估的结果），或者您的任务应在尽可能早的时间（而非特定时间）执行时，延续都是合适的选择。

延续是通过 `TimingServices` 中内嵌的抽象 `Continuation` 类来实现的。

幸运的是，您无需使用此类，也无需从中派生自定义的延续类即可使用延续。如前所述，使用 `BeginInvoke` 方法同步模拟器和 GUI 线程的机制，在内部就使用了延续。

由于模拟器本身也是一个模拟器组件，只需调用模拟器类的某个 `BeginInvoke` 方法即可。

## 完成（Completions）

完成与延续类似。完成是一种延续，区别在于完成并非尽可能早地执行，而是在经过一段特定的时间后执行。

完成是通过 `TimingServices` 中内嵌的抽象 `Continuation` 类来实现的。

幸运的是，完全无需直接使用此类或从中派生自定义的完成。

下一节将介绍 .NET Micro Framework SDK 提供的一个特殊定时器类，它极大地简化了与完成相关的工作，并且可以像普通定时器一样使用。

## 定时器（Timers）

内嵌的 `Microsoft.SPOT.Emulator.Time.TimingServices.Timer` 类可以像 `System.Threading` 命名空间中的普通定时器一样使用。如前所述，此模拟器定时器抽象并简化了在模拟器上处理时间关键型任务的过程。

要在模拟器上实现时间关键型任务（例如，定期调用某个方法或实现一个在特定时间后调用的单次定时器），您绝不应使用 `System.Threading` 命名空间中的 Windows 定时器；而应始终使用模拟器专用的定时器 `Microsoft.SPOT.Emulator.Time.TimingServices.Timer`。例如，您可能需要使用模拟器切换一个 GPIO 输入端口，以便在模拟器上运行的 .NET Micro Framework 应用程序读取。使用模拟器定时器将每秒为应用程序切换一次 GPIO 端口。如果使用 Windows 定时器，其精度将取决于 PC 处理器的速度。

此外，如果模拟器上的 .NET Micro Framework 应用程序正在调试，并且被断点中断，那么模拟器专用定时器的计时也会暂停。

在前面关于 SPI 的章节中，介绍了一个用于温度传感器的模拟器组件。触发测量后，最多需要 600 毫秒才能完成 12 位精度的新读数转换并提供可用数据。该组件通过一个模拟器定时器来模拟这一时间性能。

```csharp
//最坏情况下，12 位转换需要 600 毫秒
//经过此延迟后，温度数据可用
new TimingServices.Timer(this.Emulator,
                         new TimerCallback(Convert),
                         null,
                         600, //毫秒
                         -1); //单次触发
```

下一节将展示如何在一个具体示例中使用模拟器定时器。该示例描述了一个振荡器组件，它定期切换一个 GPIO 输入引脚。

#### 振荡器组件

现在，需要提供一个振荡器组件。该振荡器定期切换一个 GPIO 输入端口，从而生成方波信号。

该组件继承并扩展了 `GpioPort` 组件。最重要的可配置属性是要切换的引脚编号以及周期时长（以毫秒为单位）。可用的 GPIO 端口必须通过 `ModesAllowed` 和 `ModesExpected` 进行配置，使其能够用作输入端口（通过指定 `InputPort` 或 `InputOutputPort`）。定时器方法在模拟器的上下文中执行；因此，切换端口无需同步。振荡器组件的模拟器配置如清单 13-31 所示，组件代码如清单 13-32 所示。

**清单 13-31.** *使用 XML 配置振荡器模拟器组件*

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Emulator>
  <Types>
    <Oscillator>Kuehner.SPOT.Emulator.Oscillator, OscillatorComponent</Oscillator>
  </Types>
  <EmulatorComponents>
    <Oscillator>
      <Pin>3</Pin>
      <ModesAllowed>InputPort</ModesAllowed>
      <ModesExpected>InputPort</ModesExpected>
      <Period>500</Period>
    </Oscillator>
  </EmulatorComponents>
</Emulator>
```

**清单 13-32.** *振荡器组件*

```
using System;
using System.Threading;
using Microsoft.SPOT.Hardware;
using Microsoft.SPOT.Emulator;
using Microsoft.SPOT.Emulator.Time;
using Microsoft.SPOT.Emulator.Gpio;

namespace Kuehner.SPOT.Emulator
{
    public sealed class Oscillator : GpioPort
    {
        private int period = 500;
        private TimingServices.Timer timer;

        public Oscillator()
        {
            this.ModesAllowed = GpioPortMode.InputPort;
            this.ModesExpected = GpioPortMode.InputPort;
        }

        public override void InitializeComponent()
        {
            base.InitializeComponent();
            this.timer = new TimingServices.Timer(this.Emulator,
                                                  new TimerCallback(OnTimer),
                                                  null,
                                                  0,
                                                  this.period);
        }

        public override void UninitializeComponent()
        {
            this.timer.AbortCompletion();
            base.UninitializeComponent();
        }

        private void OnTimer(object target)
        {
            bool status = Read();
            Write(!status);
        }

        /// <summary>
        /// 切换 GPIO 引脚的时间间隔，以毫秒为单位。
        /// </summary>
        public int Period
        {
            get { return this.period; }
            set
            {
                if (value <= 0)
                    throw new ArgumentOutOfRangeException("value",
                        "Period 必须是一个正数（毫秒）。");
                this.period = value;
                if (this.timer != null)
                    this.timer.Change(0, value);
            }
        }
    }
}
```

> **注意** 您可以在 `OscillatorComponent` 组件库项目中找到振荡器组件。同时，在 `OscillatorSampleEmulator` 项目中可以找到为使用此组件而配置的模拟器。包含该组件的库程序集必须与模拟器位于同一目录，或者安装在全局程序集缓存（`GAC`）中。