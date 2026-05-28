# 将内核定义为接口而非类

如前所述，我们可以不将内核定义为类，而是将其定义为待实现的接口。如果一家公司要分发控制器的多种实现，那么使用接口是合适的，但前提是这些接口的多种实现使用相同的方法集。

不要将多种实现与提供完全不同功能集的多种实现混淆。例如，控制器版本 1 和控制器版本 1000 可能控制相同的房间类型，但各自的输入、输出、逻辑和算法可能不同。在这种情况下，使用接口并无优势。出于遗留系统集成的考虑，你可能会在版本 1000 上使用版本 1 的接口，因为旧接口包含过时的理念。

当多个控制器实现相同的接口时，可以为控制器使用接口；或者，如果你希望将来能灵活地拥有多个使用相同接口的实现，也可以使用接口。另一方面，如果单个接口声明只可能有一种实现，那么将其声明为 `public` 类会简单得多。

如果你决定使用接口和实现来声明控制器，那么项目的结构需要与本章示例的组织方式不同。原因如下：你不能在同一个项目中声明接口和实现。想象一下，要提供多个内核实现——为了让用户能够使用这些接口，他们必须引用一个包含特定内核实现的项目。你需要对结构进行模块化，并采用类似于图 8-5 所示的组织方式。

**图 8-5.** *模块化接口与实现架构的组织方式*

在图 8-5 中，每个单独的方框代表一个 .NET 程序集。每个程序集都有其独特的用途：

- `Definitions`：一个包含所有其他程序集所用接口的程序集。这是一个很少更改的程序集，是应用程序的基石。除了接口，你还可以添加所有程序集都会引用的通用工具类。

- `User`：主应用程序，负责与实现 `Kernel` 或 `Implementations` 程序集中接口的对象进行交互。`User` 程序集负责将所有类型连接在一起——例如，负责将 `Implementations` 程序集中的接口实例分配给 `Kernel` 程序集。

- `Kernel`：定义应用程序主要功能并操作实现 `Definitions` 程序集中接口的实例的程序集。内核不知道接口在哪里实现，它期望其他代码片段知道实现的位置。

- `Implementations`：包含内核所操作接口实现的程序集。程序员可以创建单个实现程序集，也可以创建多个程序集。这些实现仅感知 `Definitions` 程序集，而不感知 `Kernel` 程序集。

## 构建完整应用程序

到目前为止展示的所有代码都与内核相关，看起来我们的应用程序已经完整了。实际上，内核除了组织和操作房间之外，什么也没做。内核没有为特定房间定义任何实现。现在，让我们看看如何定义一些房间，并在内核的上下文中使用这些房间。

其理念是让另一位开发者能够在不影响内核代码的情况下向内核添加功能。我们将使用的示例在博物馆（`Museum` 项目）中定义了几个房间。

> **注意** 此处不讨论 `Home` 项目的实现，但可以在本书的可下载源代码中找到。

### 定义一些房间

这些房间在一个名为 `Museum` 的独立程序集中定义，不属于内核的一部分。以下是一个房间实现的示例。再次提醒，记得添加对 `LibLightingSystem` 的引用（在 `Museum` 中右键单击 `References`，然后选择 `Add Reference` ➤ `Projects` ➤ `LibLightingSystem`）。

```
...
using LibLightingSystem;

namespace Museum
{
    class PrivateRoom : INoRemoteControlRoom {
    }

    class PublicRoom : ISensorRoom {
        public bool IsPersonInRoom {
            get { return false; }
        }

        double _lightLevel;
        public double LightLevel {
            get { return _lightLevel; }
        }

        public void LightSwitch(bool lightState) {
            if (lightState) {
                _lightLevel = 1.0;
            }
            else {
                _lightLevel = 0.0;
            }
        }

        public void DimLight(double level) {
            _lightLevel = level;
        }
    }
}
```

两个房间声明 `PrivateRoom` 和 `PublicRoom` 都是程序集内部的。每个房间都实现了其认为合适的接口。`PrivateRoom` 实现了 `INoRemoteControlRoom` 接口，表明 `LightingController` 应不干预该房间。`PublicRoom` 实现了 `ISensorRoom` 接口，表明它将告知控制器房间内是否有人，并允许自身被控制。`PublicRoom` 的实现很简单，坦白说并不实用，但它说明了需要实现的最低限度内容。

在生产环境中，`PublicRoom` 将能够访问外部设备，例如热传感器和灯光。`PublicRoom` 的目标是从 `LightingController` 接收信号并发送信号，然后采取行动。`PublicRoom` 无权判断决策是否正确。例如，如果 `LightingController` 指示即使房间内有人也要关灯，那么 `PublicRoom` 不会询问为什么要关灯。

> **注意** 在设计类似内核的架构时，实现是思想的具现化，绝不应质疑控制器。实现可能不了解全局情况，从而可能妨碍算法正常运行。当然，此规则的例外情况是，如果该决策会导致物理损坏或程序崩溃。在这种情况下，实现应抛出异常，表明该决策有误。

### 实例化 `PublicRoom` 和 `PrivateRoom`

正如我们在前一章所述，在开发组件时，您希望将接口与实现分离。这使您可以灵活地更改程序集中的实现，而无需程序集的用户重新编译其代码。

要实例化实现，您需要一个工厂。博物馆及其 `PrivateRoom` 和 `PublicRoom` 实现也不例外。然而，博物馆将提供一个构建器方法，用于组装包含潜在 `PrivateRoom` 和 `PublicRoom` 组合的建筑。构建器方法很有用，因为它预定义了一个现成的建筑，其中所有房间分组和房间都已正确添加。

> **注意** 将构建器方法视为创建预定义结构的一种方式，这可以节省用户自行完成此操作的工作量。构建器方法只是一个起点，之后您应该能够操作该结构以进行微调。

以下是博物馆工厂的实现，已添加到 `Museum` 项目中：

```
public static class FactoryRooms {
    public static IRoom CreatePrivateRoom() {
        return new PrivateRoom();
    }

    public static IRoom CreatePublicRoom() {
        return new PublicRoom();
    }

    public static LightingController CreateBuilding() {
        LightingController controller = new LightingController();
        object publicAreas = controller.AddRoomGrouping("public viewing areas");
        object privateAreas = controller.AddRoomGrouping("private viewing areas");
        controller.AddRoomToGrouping(publicAreas, new PublicRoom());
        controller.AddRoomToGrouping(privateAreas, new PrivateRoom());
        return controller;
    }
}
```

该实现包含三个方法：`CreatePrivateRoom()`、`CreatePublicRoom()` 和 `CreateBuilding()`。`CreatePrivateRoom()` 和 `PrivateRoom` 名称相似纯属巧合。该方法也可以命名为 `CreateNonControlledRoom()`。`CreatePrivateRoom()` 和 `CreatePublicRoom()` 方法旨在定义用户能够理解的方法标识符。方法中实例化的内容必须返回一个 `IRoom` 实例。

# 创建建筑

`CreateBuilding()`是一个构建器方法，它返回一个`LightingController`实例，这没问题，因为该实例是全局定义的类型，可以作为构建器方法的基础。在构建器方法的实现中，房间分组和房间被实例化并添加到`LightingController`实例中。通过提供构建器方法，您为最终用户节省了工作量，并避免了创建存在明显错误的博物馆结构。

> **注意** 工厂类型用于实例化类型和定义构建器方法，但也可用于执行通用的结构操作。假设您的博物馆包含一个侧厅，其中有三个公共房间和一个私人房间。您可以定义一个构建器方法来创建侧厅，然后将该侧厅添加到已创建的建筑中。工厂类型背后的总体理念是避免错误并集中处理重复的实例化操作。

### 深入了解私有类和对象初始化