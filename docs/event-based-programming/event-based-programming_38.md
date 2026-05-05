# 信号接线图

在编译时确定绑定的信号被称为*静态绑定*信号。如前所述，此类信号无法在运行时进行接线，其图示方式也与之前介绍的信号有所不同。静态绑定信号有两种使用方式：直接调用目标方法，或通过接口调用目标方法。下面将分别讨论这两种情况。

## 直接调用方法

假设有一个对象加载了名为 `Graphics3D.dll` 的动态库，该库包含用于 3D 绘图和纹理贴图的方法。作为第一个示例，我们假定该库暴露的是方法，而非类或接口。这些方法分别命名为 `Initialize`、`RenderTexture` 和 `ShutDown`。清单 7-1 展示了名为 `GraphicsSurface` 的 C#类如何调用 `Graphics3D` 中的方法。

**清单 7-1.** *调用库中方法的 C#类*

```
using System;
using System.Runtime.InteropServices;

namespace GraphicsRendering
{
    public class GraphicsSurface
    {
        [DllImport("Graphics3D.dll")]
        public static extern void Initialize();

        [DllImport("Graphics3D.dll")]
        public static extern void RenderTexture();

        [DllImport("Graphics3D.dll")]
        public static extern void ShutDown();

        public void AddTexture()
        {
            Initialize();
            RenderTexture();
            ShutDown();
        }
    }
}
```

图 7-30 展示了该系统的接线图。

**图 7-30.** *直接调用方法的静态绑定信号*

静态绑定信号通过特殊的输出引脚表示。这些引脚是空心的，并绘制在发送方的边框内部，以强调信号源自对象内部，超出了运行时绑定器的可及范围。静态绑定输出引脚的名称应反映所发送信号的用途。静态绑定信号表示对发送方而非接收方的约束。接收静态绑定信号的输入引脚并不知晓传入信号的静态特性。

在图 7-30 中，`Graphics3D` 库被表示为一个对象。其方法被直接调用，未使用任何类或接口。在 C#程序中，该库会在其方法首次被调用时自动加载到内存中。`W2` 中为 `Graphics3D` 库中被调用的每个方法都设置了一个独立的输出引脚。

在此示例中，`GraphicsSurface` 发送给 `Graphics3D` 的信号均为 PC 信号，但 SR 信号同样可以进行静态绑定。如果发送方使用了在编译时初始化的 SR 引用，则该信号即为静态绑定。

当连接发送方与接收方的连线较短时，如果接收方的引脚已命名，则可以省略信号名称。此时，指示信号方向的箭头可以直接放置在连线上，并附着在各自的目标引脚上，如图 7-31 所示。

**图 7-31.** *短连线上省略信号名称*

## 通过接口调用方法

静态绑定信号也可用于通过接口调用类型化对象的方法。

举例来说，假设 `GraphicsSurface` 使用了 `Graphics3D` 库的面向对象版本，名为 `OoGraphics3D.dll`。这个新库可能暴露一个名为 `GraphicsDrawing` 的类，其中包含之前使用过的相同方法：`Initialize`、`RenderTexture` 和 `ShutDown`。图 7-32 是一个类图，展示了 `GraphicsSurface` 类将如何使用 `OoGraphics3D` 库中的 `GraphicsDrawing` 类。

类图中类之间连线的存在，直接表明了静态绑定信号的存在。该连线代表一个接口——一个通道——通过它可以进行调用。接口引用并未指明哪些方法会被调用。其假设是客户端*知道*要调用哪些方法以及何时调用。

**图 7-32.** *通过类接口调用对象*

即使 `renderingEngine` 链接可以在运行时切换以引用不同的 `GraphicsDrawing` 对象，通过接口调用的方法仍被视为静态绑定：你无法在运行时更改它们。清单 7-2 展示了如何在 C#中实现 `GraphicsSurface` 类。

**清单 7-2.** *通过接口调用静态绑定方法的 C#类*

```
using System;
using OoGraphics3D;

namespace GraphicsRendering
{
    public class GraphicsSurface
    {
        GraphicsDrawing renderingEngine = new GraphicsDrawing();

        public void AddTexture()
        {
            renderingEngine.Initialize();
            renderingEngine.RenderTexture();
            renderingEngine.ShutDown();
        }
    }
}
```

`GraphicsSurface` 通过 `GraphicsDrawing` 类调用 `OoGraphics3D` 的方法。调用通过传出接口进行这一事实有时很重要，可能需要在接线图中展示。图 7-33 展示了与传出接口关联的静态绑定信号。

**图 7-33.** *调用与接口关联方法的静态绑定信号*

静态绑定信号的传出引脚被封装在一个标有传出接口名称的方框中。如有必要，可以包含接口的命名空间。仅当有助于读者了解传出信号是通过接口调用时，才应显示带标签的方框。为了强调接口的存在，接收信号的输入引脚可以包含接口名称。更进一步，你可以将输入引脚封装在一个表示它们所属输入接口的方框中。请注意输出引脚没有名称。静态绑定输出引脚没有名称，因为没有与引脚关联的变量。输出引脚上使用的信号名称是任意的，但通常使用被调用的接口方法的名称。

## 组件

虽然接线图的主角是对象和信号，但有时展示对象所属或源自哪个组件也很有用。只需将对象绘制在组件符号内部即可，如图 7-34 所示。

**图 7-34.** *展示对象所属的组件*

组件框也是 UML 2 中使用的符号。一个组件可以包含任意数量的对象或类。在图中展示组件有助于强调跨越组件边界的信号路径。值得注意的是，组件不需要编号。

在顶层图中，可以方便地展示进出组件的信号，而无需关心涉及哪些内部对象。当展示进出组件的信号时，不使用引脚，因为引脚是接收和发送信号的内部机制的指示。相反，信号直接连接到组件框上，如图 7-35 所示。

**图 7-35.** *在组件级别展示的信号*

如果某张图在组件级别展示了信号，那么还应该有一张图揭示组件的内部对象，精确展示哪些对象发送和接收这些信号，如图 7-36 所示。



在同一组件内的对象之间传输的信号，如果有助于理解，可以显示出来。如前所述，目标是仅显示与图表所描绘的详细程度相匹配的信号。在描述复杂组件时，其内部运作的完整细节可能会通过不同的图表，在不同的层级上展示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 7 章：信号接线图

**235**

**俯仰控制器**

W1

**信号**

`ActualPitch`

**采样器**

W2

**卡尔曼滤波器**

`PitchDesired`

**滤波器**

`NewPitch`

**图 7-36.** *包含处理信号的内部对象的组件*

当一组信号进入或离开一个组件，且无需单独描述每个信号时，可以使用总线，这将在下一节中介绍。

## 总线

为了简化存在大量连线从一个地方连接到另一个地方的图表，你可以将多条连线分组为一种称为*总线*的结构，该术语借用于硬件领域。*总线*一词在软件领域被广泛使用，意指一种用于以多种方式连接对象和组件的基础设施。总线技术的示例包括 CORBA、Ivy、SWBus、Java iBus、Polylith、Eureka Software Factory 和 ToolBus。体系结构描述语言使用了逻辑上等同于总线的抽象概念。许多 ADL（如 ACME、Aesop、C2、UniCon 和 Wright）将这些抽象概念称为*连接器*。Darwin ADL 则将这种互连抽象称为*绑定*。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**236**

接线图中的总线表示包含一组信号的逻辑或物理路径。图 7-37 展示了一个简单的总线。

信号 1

信号 2

信号 3

总线名称

信号 4

总线分支



