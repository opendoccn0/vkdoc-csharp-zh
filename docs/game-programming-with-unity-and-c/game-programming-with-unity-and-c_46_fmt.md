# 41. 移动平台

在本章中，我们将实现一个在两个位置之间来回移动的浮动平台，并实现一个简单的系统，允许玩家站在这些平台上并随其移动。这将在玩家降落在平台上时，使平台成为玩家的父级来实现。

我们还将允许由 `Rigidbody` 控制的单个物体在平台移动时粘附在平台上。

## 平台移动

首先，我们需要一个脚本让平台在两个位置之间来回移动。我们将场景中的初始位置设为起点，并在检视面板中暴露一个 `Vector3` 作为目标位置——即平台移动到的点。平台会在初始位置和目标位置之间反复移动，并且可以选择在到达某个点时停留指定时间，让玩家有时间踏上平台。

既然你已经走到了这一步，这不会是什么开创性的内容，所以我们直接开始吧。在 `Scripts` 文件夹中新建一个名为 `PlatformMovement` 的脚本，然后从变量和属性开始：

```csharp
private enum State
{
    Stationary,
    MovingToTarget,
    MovingToInitial
}

private State state = State.Stationary;

[Header("References")]
[Tooltip("The Transform of the platform.")]
public Transform trans;

[Header("Stats")]
[Tooltip("World-space position the platform should move to.")]
public Vector3 targetPosition;
[Tooltip("Amount of time taken to move from one position to the other.")]
public float timeToChangePosition = 3;
[Tooltip("Time to wait after moving to a new position, before beginning to move to the next position.")]
public float stationaryTime = 1f;

//Returns the units to travel per second when moving.
private float TravelSpeed
{
    get
    {
        //Distance between the two positions, divided by number of seconds taken to change position:
        return Vector3.Distance(initialPosition, targetPosition) / timeToChangePosition;
    }
}

//Gets the current position we're moving towards based on state.
private Vector3 CurrentDestination
{
    get
    {
        if (state == State.MovingToInitial)
            return initialPosition;
        else
            return targetPosition;
    }
}

//World position of platform on Start.
private Vector3 initialPosition;

//State for the platform to use next - either MovingToTarget or MovingToInitial.
private State nextState = State.MovingToTarget;
```

唯一可能让你不太清楚用途的变量大概是 `nextState`。这个变量用于存储我们在等待 `stationaryTime` 之后要切换到的状态。由于在此期间我们的 `state` 会被设置为 `Stationary`，我们需要第二个 `State` 变量来存储：当静止时间结束后，我们是应该移向目标位置还是初始位置。

让我们看看这些变量与其余代码如何协同工作：

```csharp
//Transitions 'state' to the 'nextState'.
void GoToNextState()
{
    state = nextState;
}

//Unity events:
void Start()
{
    //Mark the position of the platform at start:
    initialPosition = trans.position;
    //Invoke the first transition in state after 'stationaryTime' seconds:
    Invoke("GoToNextState", stationaryTime);
}

void FixedUpdate()
{
    if (state != State.Stationary)
    {
        trans.position = Vector3.MoveTowards(trans.position, CurrentDestination, TravelSpeed * Time.deltaTime);
        //If we've reached the destination
        if (trans.position == CurrentDestination)
        {
            //Based on our current state, determine what the next state will be:
            if (state == State.MovingToInitial)
                nextState = State.MovingToTarget;
            else
                nextState = State.MovingToInitial;
            //Become stationary and invoke the transition to the next state in 'stationaryTime' seconds:
            state = State.Stationary;
            Invoke("GoToNextState", stationaryTime);
        }
    }
}
```

在这里，我们声明了 `GoToNextState` 方法，以便在平台变为静止后，我们可以通过 `Invoke` 来重新启动移动。然后，我们在 `Start` 调用中确保设置了 `initialPosition`，并且由于我们的 `state` 变量默认设置为 `Stationary`，我们还需要通过 `Invoke` 第一次调用 `GoToNextState` 来启动整个过程。默认情况下，`nextState` 被设置为 `State.MovingToTarget`，这非常完美，因为我们希望平台的初始位置就是它在场景中默认放置的位置。

`GoToNextState` 将开始将平台移向目标，这一过程发生在 `FixedUpdate` 方法中。使用 `FixedUpdate` 而不是 `Update` 可以将平台移动与物理系统同步。由于我们将让刚体和玩家的角色控制器搭载在平台上，这可以避免如果使用 `Update` 可能出现的系统异常问题。

平台的移动通过简单的 `Vector3.MoveTowards` 调用完成，我们已经见过很多次了：我们以每秒 `TravelSpeed` 单位的速度将当前位置移向 `CurrentDestination`。`CurrentDestination` 属性会根据 `state` 的当前值自动返回 `initialPosition` 或 `targetPosition`。

一旦到达目的地，我们将 `nextState` 设置为移向另一个目的地，然后变为静止状态并 `Invoke` 下一次状态切换。

这样就形成了一个简洁的来回移动循环。

让我们来构建一个移动平台游戏对象。这是一个相当简单的设置，但有一个注意事项：我们希望平台有一个空的游戏对象作为根节点，而实际的平台作为子对象。这是因为我们将让平台成为任何想要“搭载”它的对象的父级，所以我们希望根节点的缩放为 (1, 1, 1)，这样它的缩放就不会影响子对象——特别是，如果不这样做，会对任何由刚体控制的对象造成严重问题。

*   创建一个名为 `Moving Platform` 的空游戏对象。为其添加一个**运动学**刚体和一个 `PlatformMovement` 脚本实例，并将 `trans` 引用指向移动平台的 `Transform`。

*   为移动平台添加一个子级立方体，局部位置为 (0, 0, 0)，缩放为 (25, .5, 25)。

*   将移动平台放置在你希望它开始的位置。将其目标位置字段设置为与其位置相同，但在 X 或 Z 轴上增加约 50 个单位。

现在平台应该可以来回移动了。如果你希望它移动得更快或更慢，或者想改变它在停止后再次开始移动前的等待时间，可以在检视面板中调整时间变量。

## 平台检测

# 移动平台与玩家附着

如果我们只使用 `PlatformMovement` 脚本，平台移动时并不会带动玩家一起移动。这是因为这里实际上并没有涉及任何*物理*机制。正如我们之前所确认的，当游戏对象挂载了非运动学刚体时，Unity 的物理系统就会接管控制，使物体之间发生真实的碰撞、受重力影响等。为了与这些物体交互，我们必须向它们的刚体施加力。然而，在我们的设置中并没有涉及非运动学刚体：我们的平台使用的是运动学刚体，而玩家使用的是角色控制器。我们所做的只是直接调整平台的 `Transform` 位置。因此，如果我们希望玩家能随平台一起移动，就必须自己实现这一功能。让我们开始吧。

我们将提供两种方法，使游戏对象能够附着在平台上。一种方法通过触发器碰撞器实现，我们将用于玩家——当触发器接触到平台时，它会将平台设为 `Transform` 的父级；当触发器离开平台时，它会将父级设为 `null`，从而有效地将玩家从平台上“分离”。

另一种方法则响应普通的物理碰撞，可用于让例如受刚体控制的立方体在接触时附着到平台上。

无论游戏对象以何种方式附着到平台，它只需要一个简单的脚本，我们现在就来创建它，命名为 `PlatformDetector`，以启用此功能：

```csharp
public class PlatformDetector : MonoBehaviour
{
    [Tooltip("随平台移动的 Transform。")]
    public Transform trans;
}
```

这个脚本几乎只用于通知平台：持有该脚本的游戏对象希望被附着到平台上。

实际工作将由我们附加到任何希望作为移动平台的物体上的脚本来完成。创建一个名为 `Platform` 的脚本，并赋予以下代码：

```csharp
public class Platform : MonoBehaviour
{
    void OnTriggerEnter(Collider other)
    {
        var detector = other.GetComponent<PlatformDetector>();
        if (detector != null)
            detector.trans.SetParent(transform);
    }
    void OnTriggerExit(Collider other)
    {
        var detector = other.GetComponent<PlatformDetector>();
        if (detector != null)
            detector.trans.SetParent(null);
    }
    void OnCollisionEnter(Collision col)
    {
        var detector = col.gameObject.GetComponent<PlatformDetector>();
        if (detector != null)
            detector.trans.SetParent(transform);
    }
    void OnCollisionExit(Collision col)
    {
        var detector = col.gameObject.GetComponent<PlatformDetector>();
        if (detector != null)
            detector.trans.SetParent(null);
    }
}
```

相当重复，对吧？我们所做的只是为触发器碰撞和物理碰撞提供相同的代码。`Platform` 脚本会检测与其发生的碰撞，如果发现碰撞物体上挂载了 `PlatformDetector` 脚本，它就知道接触它的游戏对象想要附着到平台上。当碰撞器接触时，它成为另一个 `Transform` 的父级；当它们停止接触时，则将父级设为 `null`。

在设置父级时，它使用了 `PlatformDetector` 的 `trans` 引用。我们将需要改变父级的 `Transform` 暴露为一个变量，而不是直接使用 `PlatformDetector` 脚本所挂载的 `Transform`，这是因为这样可以让作为平台检测器的碰撞器作为子游戏对象使用，并指向根 `Transform`。

你马上就会明白我的意思，因为我们即将对玩家进行同样的操作：

*   创建一个空的游戏对象作为玩家的子级，并将其命名为“Platform Detector”。保持其局部位置和缩放为 `(0, 0, 0)`。
*   为其添加一个球体碰撞器，勾选 `Is Trigger` 复选框，将 `Radius` 改为 `1`，并将其 `Center Y` 位置设为 `0.8`，这样它就会在作为玩家模型的胶囊体下方稍微突出一点。
*   为其添加一个运动学刚体和一个 `PlatformDetector` 脚本，并将 `trans` 字段设置为根玩家游戏对象的 `Transform`。

这样，我们就在玩家的“脚部”位置有了一个小球体触发器碰撞器。由于它挂载了 `PlatformDetector` 脚本，任何与之接触的 `Platform` 脚本都会检测到它，并使用 `trans` 引用将玩家设为 `Platform` 的 `Transform` 的子级。

现在，我们只需要在根移动平台游戏对象上添加一个 `Platform` 脚本组件。然后你就可以开始游戏，跑到移动平台旁并跳上去。玩家会随平台一起移动，如果你走下来或跳起来，就会从平台上分离。你可以在层级视图中看到玩家从移动平台的子级变回“孤儿”（即没有父级的 `Transform`）。

我们还可以制作一个不使用任何触发器碰撞器就能附着到平台上的盒子。只需创建一个新的立方体，添加一个非运动学刚体，再添加一个 `PlatformDetector`。将 `PlatformDetector` 的 `trans` 设置为立方体的 `Transform`，并将其放置在移动平台上方。由于 `Platform` 脚本同时使用了触发器和非触发器碰撞事件，它无需任何额外设置就能与此类物体配合工作。

## 总结

我们现在有了一个简单的移动平台脚本，以及一种将玩家附着到这些移动平台上的方法，使玩家能够随着平台移动。受刚体控制的物体也可以添加 `PlatformDetector` 脚本，使它们在接触平台时附着上去。