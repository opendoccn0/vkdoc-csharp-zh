# I2C 温度传感器仿真器

`I2CTemperatureSensorSampleEmulator` 仿真项目实现了一个完整的仿真器，它使用了清单 13-24 中的组件，你可以在第 13 章的目录中找到它。

通过一个滑块控件，你可以在仿真器的用户界面上设置可测量的温度。在清单 13-25 中，你可以看到如何使用 XML 配置和注册该组件。

该组件使用 `TMP100` ID 进行注册。使用此 ID，你可以通过仿真器寻址并获取该组件。

**清单 13-25.** *使用 XML 配置温度传感器组件*

```xml
<?xml version="1.0" encoding="utf-8" ?>

<Emulator>

<Types>

<TMP100>Kuehner.SPOT.Emulator.TMP100Sensor,

I2CtemperatureSensorSampleEmulator</TMP100>

</Types>

<EmulatorComponents>

<TMP100 id="TMP100">

<Address>72</Address>

</TMP100>

</EmulatorComponents>

</Emulator>
```

在滑块控件的事件处理程序中，可测量的温度被赋值给该组件。设置 `Temperature` 属性会将温度存储到组件中，以便下次从 .NET Micro Framework 应用程序读取温度寄存器时能够返回该值。

```csharp
private void temperatureTrackBar_Scroll(object sender, EventArgs e)
{
    float temperature = this.temperatureTrackBar.Value / 1000.0f;
    this.temperatureSensor.BeginInvoke(new MethodInvoker(delegate
    {
        this.temperatureSensor.Temperature = temperature;
    }));
    this.temperatureLabel.Text = temperature.ToString("F3") + " ° Celsius";
}
```

### SPI 总线

本节将向你展示如何使用 `SpiDevice` 和 `SpiBus` 仿真器组件来模拟连接到 SPI 总线的设备。你还将学习如何编写一个模数转换器仿真器组件。

#### SpiDevice 组件

模拟连接到 SPI 总线的设备也非常直接。仿真器中 SPI 设备的基类是抽象的 `SpiDevice` 类（见清单 13-26）。你只需要为仿真器指明 `Pin` 属性，该属性描述了总线上 SPI 组件的片选线。所有其他可配置属性都是可选的；仿真器根本不会使用它们，它们纯粹是信息性的。不过，你的自定义组件可能会使用这些信息。

**清单 13-26.** *`Microsoft.SPOT.Emulator.Spi.SpiDevice` 类*

```csharp
using Microsoft.SPOT.Emulator;
using Microsoft.SPOT.Hardware;
using System;

namespace Microsoft.SPOT.Emulator.Spi
{
    public abstract class SpiDevice : EmulatorComponent
    {
        protected bool _chipSelectActiveState;
        protected uint _chipSelectHoldTime;
        protected uint _chipSelectSetupTime;
        protected bool _clockEdge;
        protected bool _clockIdleState;
        protected uint _clockRateKHz;
        protected Microsoft.SPOT.Hardware.Spi.SpiModule _spiModule;

        public SpiDevice();
        public SpiDevice(Cpu.Pin pin);
        public SpiDevice(Microsoft.SPOT.Hardware.Spi.Configuration configuation);

        public bool ChipSelectActiveState { get; set; }
        public uint ChipSelectHoldTime { get; set; }
        public uint ChipSelectSetupTime { get; set; }
        public bool ClockEdge { get; set; }
        public bool ClockIdleState { get; set; }
        public uint ClockRateKHz { get; set; }
        public Cpu.Pin Pin { get; set; }
        public Microsoft.SPOT.Hardware.Spi.SpiModule SpiModule { get; set; }

        public override bool IsReplaceableBy(EmulatorComponent ec);
        public override void SetupComponent();

        protected virtual byte[] Write(byte[] data);
        protected virtual ushort[] Write(ushort[] data);
    }
}
```

片选引脚号最好在配置文件中指定。要为 SPI 模块编写自定义仿真器组件，你需要派生并扩展 `SpiDevice` 的子类。



