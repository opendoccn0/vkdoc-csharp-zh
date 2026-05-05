# 组件导向架构

也许当一个人决定睡觉时，控制器会打开灯。当然，这个人也可以手动开关灯，但这会带来干扰。控制器判断错误所带来的不便超过了其判断正确所带来的好处，因此控制器不应处理这个房间。

以下是控制器库（`LibLightingSystem`）中一个指示控制器应无所作为的接口定义：

```csharp
public interface INoRemoteControlRoom: IRoom { }
```

如你所见，`INoRemoteControlRoom` 缺少方法和属性，就像我们的占位接口 `IRoom` 一样。然而，在这种情况下，没有方法或属性是因为内核系统不需要它们。`INoRemoteControlRoom` 接口背后的理念是：实现该接口的类型表示一个房间，但这是一个不应由控制器管理的房间。以卧室为例，我们的实现如下（定义在 `Home` 项目中）：

```csharp
class Bedroom : INoRemoteControlRoom {

}
```

卧室的定义允许内核使用房间的实例：

```csharp
IRoom[] rooms = new IRoom[ 10];
rooms[0] = new Bedroom();
...
if( rooms[0] is INoRemoteControlRoom) {
    // 不做任何事，并可能改变代码的执行路径
}
```

这段代码创建了一个房间数组，并将索引 0 分配给 `Bedroom` 的实例。`if` 语句询问索引 0 处的 `IRoom` 实例是否为 `INoRemoteControlRoom` 类型。

> **注意**：通过使用占位接口和继承，你可以建立一个强大的架构，从而创建分组。然后，你可以根据分组的细化来过滤单个实例。所有这些在 C# 语言中都可以通过使用 `as` 和 `is` 关键字来实现，这两个关键字允许查询实例的子类化类型。这些查询是非侵入性的，不会引发异常。查询使你能够根据实例是否希望与某个特定分组关联来做出决策，而该分组又是基于接口的。

## 定义 `IRemoteControlRoom` 接口

另一种类型的房间是照明完全由控制器管理的房间。也就是说，控制器不寻求房间的输入，而是根据它认为合适的逻辑来管理照明。

例如，博物馆的公共观赏区在一天中的某个时间之后就不需要灯光了。当博物馆关闭且清洁工完成工作后，灯可以关闭。当博物馆重新开放时，灯再打开。这是简单的逻辑，完全可以由控制器管理。

受控房间的接口定义如下（在 `LibLightController` 中）：

```csharp
public interface IRemoteControlRoom : IRoom {
    double LightLevel { get; }
    void LightSwitch(bool lightState);
    void DimLight(double level);
}
```

`IRemoteControlRoom` 提供的唯一输入是关于灯是开、关还是处于某个特定亮度的信息。这是通过 `LightLevel` 属性指定的，该属性是只读的（只有 `get` 访问器），因为控制器和灯光亮度可能会不同步。

例如，假设博物馆到了关门时间，公共观赏区的灯被关闭。但今天，清洁工比平时多花了一些时间完成工作。他们重新打开灯以便看清自己在做什么。本地设备可以采取两种做法之一：允许在未经控制器批准的情况下打开灯，或者不允许打开灯，需要控制器干预。最好的方法是允许本地覆盖，让清洁工打开灯。`LightLevel` 属性是必要的，这样控制器就可以验证灯的状态是否与控制器期望的一致。

> **注意**：在定义内核时，有时需要在接口中添加验证实现状态的功能。由于内核不控制实现，内核不应假设状态（状态可能因某些未知原因而改变）。在照明系统的例子中，这种变化可能是由于清洁工在灯自动关闭后将其打开造成的。

`IRemoteControlRoom` 的方法 `LightSwitch()` 和 `DimLight()` 分别用于打开或关闭灯，以及将灯设置为特定亮度。这些方法用于控制实现的状态。

## 定义 `ISensorRoom` 接口

另一种类型的房间是可以在特定情况下被控制的房间。让我们回到博物馆的例子，清洁工手动打开了灯。如果控制器注意到灯是亮着的，尽管之前已经关闭，控制器是否应该关掉灯？

想象一种情况：清洁工打开灯，控制器关掉它。清洁工会立即重新打开灯，控制器又会关掉它。清洁工可能会用胶带把开关粘住，导致灯不断开和关的持续战斗（因为这种战斗发生在毫秒级别，灯会一直亮着）。更智能的方法是允许对灯进行定时控制。但需要多长时间——一刻钟、半小时、一小时？

另一种方法，而不是使用时间间隔，是增强接口，让控制器能够判断状态。这个增强后的接口称为 `ISensorRoom`，定义如下（在 `LibLightController` 中）：

```csharp
public interface ISensorRoom : IRemoteControlRoom {
    bool IsPersonInRoom { get; }
}
```

`ISensorRoom` 接口有一个单一属性 `IsPersonInRoom`，它是一个 `bool` 属性。如果该属性的值为 `true`，则表示房间内有人；否则，房间内无人。实现如何判断房间内是否有人不是内核的问题。实现会知道如何做到这一点。

> **注意**：作为经验法则，内核应仅通过接口与实现通信。内核绝不应假设接口的某种特定实现。内核应采取“所见即所得”的方法。因此，如果内核需要额外信息，应在设计时扩展接口，或实现另一个接口。当然，这并不意味着接口应该为每一块状态都进行扩展。有时，你需要定义一个特定的接口，例如前一章描述的税收计算引擎（`ICanadianTaxEngine`）。

现在我们已经创建了接口，准备实现内核。

## 实现内核

在这个例子中，内核将是一个包含控制器所有功能的单一类。这个定义意味着各个实现、测试和应用程序将与一个单一类交互。

以下是使用 `LightingController` 类实现灯光调暗方法的示例：

```csharp
public class LightingController {
    public void DimLights(object grouping, double level) {
    }
}
```

`LightingController` 的用户将通过应用以下代码来调暗灯光：

```csharp
LightingController controller = new LightingController();
object grouping = null;
controller.DimLights(grouping, 0.50);
```

用户代码直接实例化 `LightingController` 类型，并直接使用 `DimLights()` 方法。然而，直接使用类是有代价的：控制器代码无法在不影响用户的情况下更改，因为用户代码与内核之间存在紧密耦合。



