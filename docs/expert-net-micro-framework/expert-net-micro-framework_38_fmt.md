# 尝试振荡器组件

要试用振荡器组件，你可以使用现有的 .NET Micro Framework 应用程序。在第 5 章的目录中，你会找到 `GpioInterruptPortEdgeSample` 项目（见代码清单 13-33）。该应用程序创建了一个中断端口，该端口在 GPIO 输入信号的上升沿和下降沿均会触发。此外，它还会在中断处理程序中打印输入端口的当前状态和当前时间。振荡器组件需要配置为在 GPIO 引脚 3 上运行，以满足 .NET Micro Framework 应用程序的要求。

`代码清单 13-33.` `与振荡器组件配合使用的 .NET Micro Framework 应用程序`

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
            InterruptPort port = new InterruptPort(
                Cpu.Pin.GPIO_Pin3,
                false, //无毛刺滤波器
                Port.ResistorMode.PullDown,
                Port.InterruptMode.InterruptEdgeBoth
            );
            port.OnInterrupt += new GPIOInterruptEventHandler(port_OnInterrupt);
            Thread.Sleep(Timeout.Infinite);
        }

        private static void port_OnInterrupt(Cpu.Pin port, bool state, TimeSpan time)
        {
            Debug.Print("Pin=" + port + " State=" + state + " Time=" + time);
        }
    }
}
```

当与代码清单 13-32 中的振荡器配合使用时，代码清单 13-33 中的应用程序会生成以下输出。你可以清晰地看到 GPIO 输入端口每 500 毫秒切换一次状态，这与代码清单 13-31 中的配置一致。

```
Pin=3 State=False Time=01:43:21.729
Pin=3 State=True Time=01:43:22.221
Pin=3 State=False Time=01:43:22.729
Pin=3 State=True Time=01:43:23.223
Pin=3 State=False Time=01:43:23.731
Pin=3 State=True Time=01:43:24.223
Pin=3 State=False Time=01:43:24.726
```

## 内存管理

每个设备都拥有某种类型的内存。通过 `MemoryManager` 类，你可以描述和模拟随机存取存储器（RAM）和闪存。`MemoryManager` 类本身没有可配置的简单属性，但它作为 `RamManager` 和 `FlashManager` 这两个组件的容器。`RamManager` 和 `FlashManager` 都是仿真器组件，内存管理器会自动创建它们（类似于第 12 章前面讨论的链接组件）。这允许你在仿真器配置文件中将 RAM 和闪存管理器配置为复杂属性。

### RAM

`MemoryManager` 有一个 `RamManager` 属性，其类型为 `RamManager`。对于 RAM 内存，只有一个可配置的属性 `Size`，它表示 RAM 内存的大小（以字节为单位）。你可以在 XML 文件中使用 `format` 属性以十六进制表示法指定字节数（见代码清单 13-34）。对于 `RamManager` 属性，你必须在 `Types` 部分声明数据类型 `RamManager`，以便配置引擎能够解析它。声明数据类型后，你需要使用 `type` 属性来指定数据类型。关于使用 `format` 和 `type` 属性进行配置的细节，以及复杂属性的配置，已在第 12 章（涵盖 XML 配置）中详细描述。

`代码清单 13-34.` `配置 RAM 内存`

```
<?xml version="1.0" encoding="utf-8"?>
<Emulator>
  <Types>
    <MemoryManager>Microsoft.SPOT.Emulator.Memory.MemoryManager</MemoryManager>
    <RamManager>Microsoft.SPOT.Emulator.Memory.RamManager</RamManager>
  </Types>
  <EmulatorComponents>
    <MemoryManager>
      <RamManager type="RamManager">
        <Size format="HexNumber">2000000</Size>
      </RamManager>
    </MemoryManager>
  </EmulatorComponents>
</Emulator>
```

### 闪存

闪存通过 `MemoryManager` 类的 `FlashManager` 属性暴露，该属性是一个 `FlashManager` 组件。闪存被划分为扇区、分区和块；每个块都有特定的用途。

闪存管理器是闪存扇区的容器，它拥有以下三个可配置属性：

- `bool IsReadOnly`
- `uint MaxSectorEraseTime`
- `uint MaxWordWriteTime`

**注意** `FlashManager` 类与 `RamManager` 完全相同，拥有公共且可配置的 `Size` 属性，因为该属性由公共基类 `MemoryManagerBase` 提供。对于 `FlashManager`，你无需设置此属性，因为内存容量会根据闪存扇区自动计算。配置文件中指定的值在任何情况下都会被覆盖。

`FlashSectors` 属性是一个 `FlashSector` 条目的集合，用于描述闪存的布局和用途（参见清单 13-35）。

`清单 13-35.` `Microsoft.SPOT.Emulator.Memory.FlashSector` 类

```
public struct FlashSector
{
    public uint Length;
    public FlashSectorUsage Usage;
    public FlashSectorPartition Partition;
    public FlashSectorBlock Block;
    public FlashSector(uint length,
        FlashSectorUsage usage,
        FlashSectorPartition partition,
        FlashSectorBlock block);
    public FlashSector(uint length,
        FlashSectorUsage usage,
        FlashSectorPartition partition);
}
```

扇区是闪存内可定义的最小单元。每个扇区通过其长度（由 `Length` 成员指示）来描述特定的内存分配。

一个分区由一个或多个块组成，而一个块包含一个或多个扇区。

`Block` 成员定义了该扇区在上级块中的位置。对于 `FlashSectorBlock` 枚举，可能的值如下：

- `Start`：扇区位于开头，定义了一个块的起始位置。
- `End`：扇区位于末尾，定义了一个块的结束位置。
- `None`：扇区位于上级块的中间某处。
- `StartEnd`：上级块仅由这一个扇区组成。

`Partition` 成员定义了该扇区在上级分区中的位置。对于 `FlashSectorPartition` 枚举，可能的值如下：

- `Start`：扇区位于开头，定义了一个分区的起始位置。
- `End`：扇区位于末尾，定义了一个分区的结束位置。
- `None`：扇区位于上级分区的中间某处。
- `StartEnd`：上级分区仅由这一个扇区组成。

闪存的第一个扇区必须将 `Partition` 和 `Block` 设置为 `Start`（如果只有一个定义，则设置为 `StartEnd`）。最后一个扇区必须将 `Partition` 和 `Block` 设置为 `End`（如果只有一个定义，则设置为 `StartEnd`）。`End` 定义不能出现在 `Start` 之前，并且一个 `Start` 必须恰好与一个 `End` 配对。`FlashManager` 组件会验证这些显而易见的规则，并在违反规则时抛出异常。

`Usage` 成员描述了该扇区的用途。系统使用此信息进行优化和验证。`FlashSectorUsage` 枚举的可能值为 `Application`、`Bootstrap`、`Code`、`Config`、`Deployment`、`Log`、`StorageA` 和 `StorageB`。

清单 13-36 演示了一个闪存布局的示例配置。

**清单 13-36.** *配置闪存*

```xml
<?xml version="1.0" encoding="utf-8"?>
<Emulator>
    <Types>
        <MemoryManager>Microsoft.SPOT.Emulator.Memory.MemoryManager</MemoryManager>
        <RamManager>Microsoft.SPOT.Emulator.Memory.RamManager</RamManager>
        <FlashManager>Microsoft.SPOT.Emulator.Memory.FlashManager</FlashManager>
        <FlashSector>Microsoft.SPOT.Emulator.Memory.FlashSector</FlashSector>
    </Types>
    <EmulatorComponents>
        <MemoryManager>
            <RamManager type="RamManager">
                <Size format="HexNumber">2000000</Size>
            </RamManager>
            <FlashManager type="FlashManager">
                <FlashSectors>
                    <FlashSector>
                        <Length format="HexNumber">10000</Length>
                        <Usage>引导程序</Usage>
                        <Partition>起始</Partition>
                        <Block>起始结束</Block>
                    </FlashSector>
                    <FlashSector>
                        <Length format="HexNumber">10000</Length>
                        <Usage>配置</Usage>
                        <Partition>无</Partition>
                        <Block>起始结束</Block>
                    </FlashSector>
                    <FlashSector>
                        <Length format="HexNumber">10000</Length>
                        <Usage>代码</Usage>
                        <Partition>无</Partition>
                        <Block>起始结束</Block>
                    </FlashSector>
                    …
                    <FlashSector>
                        <Length format="HexNumber">10000</Length>
                        <Usage>代码</Usage>
                        <Partition>无</Partition>
                        <Block>起始结束</Block>
                    </FlashSector>
                    <FlashSector>
                        <Length format="HexNumber">10000</Length>
                        <Usage>部署</Usage>
                        <Partition>无</Partition>
                        <Block>起始结束</Block>
                    </FlashSector>
                    …
                    <FlashSector>
                        <Length format="HexNumber">10000</Length>
                        <Usage>部署</Usage>
                        <Partition>无</Partition>
                        <Block>起始结束</Block>
                    </FlashSector>
                    <FlashSector>
                        <Length format="HexNumber">10000</Length>
                        <Usage>日志</Usage>
                        <Partition>无</Partition>
                        <Block>起始结束</Block>
                    </FlashSector>
                    <FlashSector>
                        <Length format="HexNumber">20000</Length>
                        <Usage>日志</Usage>
                        <Partition>无</Partition>
                        <Block>起始结束</Block>
                    </FlashSector>
                    …
                    <FlashSector>
                        <Length format="HexNumber">10000</Length>
                        <Usage>日志</Usage>
                        <Partition>无</Partition>
                        <Block>起始结束</Block>
                    </FlashSector>
                    <FlashSector>
                        <Length format="HexNumber">10000</Length>
                        <Usage>存储 A</Usage>
                        <Partition>无</Partition>
                        <Block>起始结束</Block>
                    </FlashSector>
                    <FlashSector>
                        <Length format="HexNumber">10000</Length>
                        <Usage>存储 B</Usage>
                        <Partition>结束</Partition>
                        <Block>起始结束</Block>
                    </FlashSector>
                </FlashSectors>
            </FlashManager>
        </MemoryManager>
    </EmulatorComponents>
</Emulator>
```

## 模拟持久性闪存

通常，我们需要模拟持久性闪存的行为和布局以进行测试和调试；例如，您可能希望使用 `ExtendedWeakReference` 引用来测试闪存中的数据存储。遗憾的是，内置的 `FlashManager` 组件并未提供此功能。当模拟器终止时，闪存中的数据会丢失。

在 .NET Micro Framework SDK 中，`Samples` 目录下的 `ExtendedWeakReferences` 解决方案里有一个名为 `EWRSampleEmulator` 的示例模拟器。该模拟器在终止时会将闪存内容写入文件，并在模拟器初始化时从该文件（如果存在）中恢复数据。不幸的是，此功能是内置于该模拟器中的，因此只能在此模拟器上使用。更实用且灵活的做法是从 `FlashManager` 派生一个自定义组件，并利用示例中的功能对其进行扩展。在清单 13-37 中，您可以看到 `PersistentFlashManager` 组件，它允许您在任何模拟器上使用持久性闪存存储。您可以在本章目录下的 `PersistentFlashManagerComponent` 模拟器组件库中找到此组件。

**清单 13-37.** *自定义 PersistentFlashManager 模拟器组件*

```csharp
using System;
using System.IO;
using System.Reflection;
using Microsoft.SPOT.Emulator.Memory;

namespace Kuehner.SPOT.Emulator
{
    public class PersistentFlashManager : FlashManager
    {
        private readonly string flashPath;

        public PersistentFlashManager()
        {
            //闪存文件的文件名与当前模拟器可执行文件同名，
            //但扩展名为.flash，
            //因此每个模拟器都有其自己的闪存文件。
            string emulatorPath =
                Assembly.GetEntryAssembly().GetModules()[0].FullyQualifiedName;
            this.flashPath = Path.ChangeExtension(emulatorPath, ".flash");
        }
    }
}
```

# 第 13 章 模拟器组件

```
}

public override void InitializeComponent()
{
    base.InitializeComponent();

    //从文件读取
    if (File.Exists(this.flashPath))
    {
        using (FileStream stream = File.OpenRead(this.flashPath))
        {
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC13.fm 第 404 页 2008 年 3 月 28 日星期五 上午 8:58

**404**

```
            //仅当文件大小与闪存大小匹配时才读取
            if (stream.Length == this._size)
                stream.Read(this._memory, 0, (int)this._size);
        }
    }
}

public override void UninitializeComponent()
{
    //写入文件
    using (FileStream stream = File.OpenWrite(this.flashPath))
        stream.Write(this._memory, 0, (int)this._size);

    //释放内存，因此需要在持久化后调用
    base.UninitializeComponent();
}
```

要使用`FlashManager`组件而不使用自定义扇区定义，而是使用默认扇区定义，只需进行简单的配置即可，如清单 13-38 所示。

**清单 13-38.** *FlashManager 组件的简单配置*

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Emulator>
    <Types>
        <MemoryManager>Microsoft.SPOT.Emulator.Memory.MemoryManager</MemoryManager>
        <FlashManager>Kuehner.SPOT.Emulator.PersistentFlashManager,
            PersistentFlashManagerComponent</FlashManager>
    </Types>
    <EmulatorComponents>
        <MemoryManager>
            <FlashManager type="FlashManager">
            </FlashManager>
        </MemoryManager>
    </EmulatorComponents>
</Emulator>
```

要在闪存管理器中使用清单 13-36 中的自定义扇区定义，您需要替换`Types`部分中的以下行：

`<FlashManager>Microsoft.SPOT.Emulator.Memory.FlashManager</FlashManager>` 替换为以下类型声明：

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC13.fm 第 405 页 2008 年 3 月 28 日星期五 上午 8:58

第 13 章 ■ 模拟器组件

**405**

`<FlashManager>Kuehner.SPOT.Emulator.PersistentFlashManager, PersistentFlashManagerComponent</FlashManager>`

此功能可以借助您的自定义模拟器组件，用于模拟持久闪存，从而轻松添加到任何模拟器中。

## 模拟电池单元

可能需要使用特定的电池配置来测试应用程序的行为。因此，有一个可配置的模拟器组件用于模拟电池单元。此模拟器组件名为`BatteryCell`，随 .NET Micro Framework SDK 一起提供，位于`Microsoft.SPOT.Emulator.dll`程序集中。使用此组件，您可以直接设置充电状态。使用物理硬件测试应用程序在不同充电状态下的行为会复杂得多。您可以在清单 13-39 中看到不同的配置选项。

**清单 13-39.** *配置电池单元*

```xml
<?xml version="1.0" encoding="utf-8"?>
<Emulator>
    <Types>
        <Battery>Microsoft.SPOT.Emulator.Battery.BatteryCell</Battery>
    </Types>
    <EmulatorComponents>
        <Battery>
            <Voltage>5123</Voltage> <!--5.123 V-->
            <Temperature>234</Temperature> <!--23.4 °C-->
            <!--百分比值（整数）-->
            <StateOfCharge>35</StateOfCharge>
            <BatteryLifeMin>10</BatteryLifeMin>
            <BatteryLifeLow>20</BatteryLifeLow>
            <BatteryLifeMed>30</BatteryLifeMed>
            <BatteryLifeFullMin>60</BatteryLifeFullMin>
            <BatteryLifeMax>98</BatteryLifeMax>
            <!--持续时间，单位为毫秒（整数）-->
            <BatteryLifeHysteresis>6</BatteryLifeHysteresis>
            <TimeoutCharging>30</TimeoutCharging>
            <TimeoutCharged>10</TimeoutCharged>
            <TimeoutCharger>5</TimeoutCharger>
            <TimeoutBacklight>5</TimeoutBacklight>
        </Battery>
    </EmulatorComponents>
</Emulator>
```

使用此组件可以配置条件和行为，以及当前的充电状态。您可以在运行时从模拟器代码更改公共属性`Voltage`、`Temperature`和`StateOfCharge`。您可以通过模拟器类的

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC13.fm 第 406 页 2008 年 3 月 28 日星期五 上午 8:58

**406**

第 13 章 ■ 模拟器组件

`BatteryCell`属性来访问该组件。该组件无需通过`FindComponentById`来确定，因此也无需在配置文件中指定唯一 ID。

```csharp
BatteryCell battery = this.emulator.BatteryCell;
battery.StateOfCharge = 55;
battery.Voltage = 6000;
```

所有其他属性都是静态的，只能在模拟器的配置阶段进行初始化。如果您尝试在运行时更改此类属性，将会收到异常。

当在模拟器上执行 .NET Micro Framework 应用程序时，`Battery.OnCharger`方法始终返回`true`；换句话说，模拟器始终连接在电池充电器上。您无法更改或配置此行为。

在运行时设置属性时，该组件不会引发电池事件来通知系统或 .NET Micro Framework 应用程序的`Battery.WaitForEvent`方法。

## LCD 显示器

`Microsoft.SPOT.Emulator.Lcd`命名空间中的`LcdDisplay`组件负责模拟 LCD 显示器。使用此组件，您可以配置分辨率（`Width`和`Height`）和颜色深度（`BitsPerPixel`），如清单 13-40 所示。颜色深度允许的值为每像素 1、4、8 和 16 位。模拟器类拥有一个`LcdDisplay`属性来寻址此组件。

**清单 13-40.** *配置 LCD 显示器*

# 第 13 章 ■ 模拟器组件

```xml
<?xml version="1.0" encoding="utf-8"?>
<Emulator>
    <Types>
        <LcdDisplay>Microsoft.SPOT.Emulator.Lcd.LcdDisplay</LcdDisplay>
    </Types>
    <EmulatorComponents>
        <LcdDisplay>
            <Width>320</Width>
            <Height>240</Height>
            <BitsPerPixel>16</BitsPerPixel>
        </LcdDisplay>
    </EmulatorComponents>
</Emulator>
```

该组件提供了一个事件处理程序，每次 .NET Micro Framework 应用程序在显示器上绘图时都会调用该处理程序。在此处理程序中，您可以实现自定义代码，以通过您的模拟器用户界面呈现显示器的内容。

```csharp
public event OnDevicePaintEventHandler OnDevicePaint;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 114](img/index-431_1.png)

Kuhner_973-XC13.fm 第 407 页 2008 年 3 月 28 日星期五 上午 8:58

**407**

这个`OnDeviceEventHandler`类型的事件处理程序可以按如下方式实现：

```csharp
public void OnDevicePaintEventHandler(object sender, OnDevicePaintEventArgs args)
{
    ...
}
```

`args`参数以`Bitmap`对象的形式提供显示器的内容，以及显示器上最后更新的矩形区域。该方法在模拟器线程的上下文中被调用，因此，当绘制到模拟器用户界面时，您需要将其与 GUI 线程同步。

在 .NET Micro Framework SDK 的`SampleEmulator`项目中，提供了一个名为`Lcd`的类，它继承自`Control`。您可以将此控件放置在模拟器用户界面的窗体上。此控件会自动管理在您的模拟器表面上更新和绘制显示器内容（参见图 13-3）。

**图 13-3.** *带有显示控件的模拟器*

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC13.fm 第 408 页 2008 年 3 月 28 日星期五 上午 8:58

**408**

## 总结

在本章中，您了解了所有内置的模拟器组件，并学习了如何配置和扩展它们。本章涵盖了以下硬件组件的模拟器组件：

- GPIO 端口
- 串行端口
- I2C 总线
- SPI 总线
- 模拟器计时
- RAM 和闪存
- 电池单元
- LCD 显示器

您现在知道了如何同步模拟器线程和 UI 线程，以更改模拟器组件属性或用户界面元素。