# 第 13 章

■ ■ ■

### 仿真器组件

**本**章将全面介绍仿真器组件。我将教您如何使用和配置内置的仿真器组件、扩展现有组件，以及从头开始为第 5 章描述的各种硬件组件编写自定义组件。

### GPIO 端口

本节介绍如何模拟 GPIO 端口。GPIO 端口在仿真器中由 `Microsoft.SPOT.Emulator.Gpio.GpioPort` 仿真器组件表示。`GpioPortSampleEmulator` 项目提供了一个带有 GPIO 端口的完整仿真器，您可以在本章的目录中找到它。

对于 GPIO 端口组件，`Pin`、`ModesAllowed` 和 `ModesExpected` 属性可以通过配置文件进行配置。`ModesAllowed` 指示相应的 GPIO 端口是否可以用作输入端口、输出端口或两者兼用。`ModesExpected` 实际上从未被使用，应始终设置为与 `ModesAllowed` 相同的值。

#### XML 配置

使用 XML 配置 GPIO 端口可能如清单 13-1 所示。

**清单 13-1.** *配置 GPIO 端口*

```xml
<?xml version="1.0" encoding="utf-8"?>
<Emulator>
  <Types>
    <GpioPort>Microsoft.SPOT.Emulator.Gpio.GpioPort</GpioPort>
  </Types>
  <EmulatorComponents>
    <GpioPort id="GPIO0">
      <Pin>0</Pin>
      <ModesAllowed>InputOutputPort</ModesAllowed>
      <ModesExpected>InputOutputPort</ModesExpected>
    </GpioPort>
    <GpioPort id="StatusLED">
      <Pin>1</Pin>
      <ModesAllowed>OutputPort</ModesAllowed>
      <ModesExpected>OutputPort</ModesExpected>
    </GpioPort>
    <GpioPort id="ButtonLeft">
      <Pin>2</Pin>
      <ModesAllowed>InputPort</ModesAllowed>
      <ModesExpected>InputPort</ModesExpected>
    </GpioPort>
  </EmulatorComponents>
</Emulator>
```

**361**

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC13.fm Page 362 Friday, March 28, 2008 8:58 AM

**362**

#### 输入端口

对于 .NET Micro Framework 应用程序，您可以通过输入端口从仿真器内部设置线路状态。例如，当您点击仿真器用户界面上的按钮时，仿真器可能会改变 GPIO 引脚的状态（参见清单 13-2）。您可以使用 `Write` 方法更改 GPIO 端口仿真器组件的状态。

**清单 13-2.** *模拟输入端口*

```csharp
public partial class Form1 : Form
{
    private readonly GpioPort gpioInPort;

    public Form1(Emulator emulator)
    {
        if(emulator == null)
            throw new ArgumentNullException("emulator");

        InitializeComponent();

        this.gpioInPort = emulator.FindComponentById("GPIOIn");
    }

    private void gpioInButton_MouseDown(object sender, MouseEventArgs e)
    {
        this.gpioInPort.BeginInvoke(new MethodInvoker(delegate
        {
            this.gpioInPort.Write(true);
        }
        )
        );
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)



