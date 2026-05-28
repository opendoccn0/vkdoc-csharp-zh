# 43. 力场与跳跃板

在本章中，我们将实现一个可配置的 `ForceField` 脚本，该脚本与触发器碰撞体配合，向刚体和/或玩家施加力。根据检视面板中设置的变量（决定施加力的类型），我们将在触发器被触碰时持续施加力，或者在首次进入触发器时一次性施加力。换句话说，根据你选择的力模式，你可以让物体像被大风扇吹动一样被推开，或者像“跳跃板”一样一次性向上弹射。

## 脚本设置

首先，在 Scripts 文件夹中创建一个名为 `ForceField` 的脚本，并声明我们的变量：

```csharp
public class ForceField : MonoBehaviour
{
    [Tooltip("力场是否影响玩家？")]
    public bool affectsPlayer = true;
    [Tooltip("力场是否影响刚体？")]
    public bool affectsRigidbodies = true;
    [Tooltip("施加力的方法。")]
    public ForceMode forceMode;
    [Tooltip("施加的力的大小。")]
    public Vector3 force;
    [Tooltip("力是在世界空间施加，还是相对于此变换朝向的局部空间施加？")]
    public Space forceSpace = Space.World;

    //获取世界空间中的力。
    public Vector3 ForceInWorldSpace
    {
        get
        {
            //如果是世界空间，我们可以直接返回 'force'：
            if (forceSpace == Space.World)
                return force;
            //如果是局部空间，我们使用变换将 'force' 从局部空间转换到世界空间：
            else
                return transform.TransformDirection(force);
        }
    }
}
```

这为我们提供了一个设置，允许通过调整检视面板中的变量来控制每个脚本的行为。我们可以让力场只影响玩家、只影响刚体，或者两者都影响。我们可以更改力模式、施加力的大小，以及力是在局部空间（`Space.Self`）还是世界空间（`Space.World`）施加。我们还有一个属性，可以快速获取要施加的力的大小，如果 `forceSpace` 是 `Space.Self`，它会自动将力转换为相对于 `ForceField` 所附加变换的世界空间方向。这是通过我们之前使用过的 `Transform.TransformDirection` 方法完成的。它接收一个 `Vector3`，并将其从相对于该变换的局部坐标转换为世界空间坐标。

这样，我们就不必直接使用 `force`，而是在调用 `Rigidbody.AddForce` 时使用 `ForceInWorldSpace`，并且我们知道它正在以正确的世界空间方向施加力（这正是 `Rigidbody.AddForce` 所期望的）。

在我们学习如何为隔空取物脚本拉拽和推动刚体时，我们介绍了四种不同的 `ForceMode` 设置。总结一下，`Force` 和 `Acceleration` 模式施加持续力，其中 `Force` 受刚体质量影响，而 `Acceleration` 不受影响。相反，`Impulse` 和 `VelocityChange` 模式施加突然的推力，其中 `Impulse` 受刚体质量影响，而 `VelocityChange` 不受影响。

## 力场设置

让我们设置一个简单的力场游戏对象，以便在我们完成编码后即可使用：

*   首先创建一个空的游戏对象作为根节点。将其命名为 `Force Field`，并将其层级设置为 `Force Field`。添加一个刚体，将其标记为 `kinematic`，并添加 `ForceField` 脚本。
*   为力场添加一个立方体子对象。将其缩放保持为 (1, 1, 1)，并将其局部位置设置为 (0, .5, 0)。这将使立方体的底部位于根力场游戏对象的位置。
*   勾选立方体盒碰撞体组件的 `Is Trigger` 复选框。
*   在你的 Materials 文件夹中创建一个名为 “Force Field” 的材质。将第一个字段 `Rendering Mode` 更改为 `Transparent`。我将应用一种十六进制值为 AAFFE3 的蓝绿色，并通过将 A（alpha）字段设置为 25 来赋予其 75% 的透明度。将材质应用于我们创建的立方体。
*   将层级视图中的力场根游戏对象拖放到项目视图的 Prefabs 文件夹中，以创建一个预制件。

这为我们提供了一个带有触发器碰撞体的半透明小盒子，如图 43-1 所示。我们可以使用该预制件创建任意大小的力场。缩放根变换将增加力场的大小，同时保持其在地面上的位置不变。

![img/486227_2_En_43_Fig1_HTML.jpg](img/486227_2_En_43_Fig1_HTML.jpg)

一个插图展示了一个位于三维平面内的立方体。立方体内部标明了 x、y 和 z 轴的方向。

图 43-1 力场游戏对象

## 为玩家添加速度

在我们让 `ForceField` 施加力之前，我们还需要某种方法来为我们的玩家施加力。由于玩家不使用刚体，我们必须自己实现这一点。幸运的是，这并不难。我们将在 `Player` 脚本中添加这个方法，就在我们之前的 `WallIsNearby` 方法下方：

```csharp
public void AddVelocity(Vector3 amount)
{
    //将速度的 X 和 Z 分量添加到我们的 'worldVelocity' 中：
    worldVelocity += new Vector3(amount.x, 0, amount.z);
    //将速度的 Y 分量添加到我们的 'yVelocity' 中：
    yVelocity += amount.y;
    //如果我们的 Y 速度被提升到 0 以上，确保我们处于空中状态。
    //如果不这样做，如果我们在地面上，它会在 ApplyVelocity 中再次被设置为 -.1f。
    if (yVelocity > 0)
        grounded = false;
}
```

此方法暴露了一个简单的过程，用于在所有三个轴上为玩家添加速度，并与我们现有的系统协同工作。你会记得，玩家的 `worldVelocity` 是一个 `Vector3`，但它仅用于 X 和 Z 轴，其 Y 轴保持为 0。而 `yVelocity` 浮点数则处理 Y 轴。因此，我们不能简单地将速度添加到 `worldVelocity` 中，所以我们在将速度添加到 `worldVelocity` 时，创建了一个仅应用 X 和 Z 轴的新 `Vector3`。然后，我们单独将 `amount.y` 添加到 `yVelocity` 中。

你可能还记得，在 `ApplyVelocity` 方法（该方法使玩家每秒按其速度移动）中，当玩家在地面上时，我们会持续应用 -0.1 的 `yVelocity`。因此，如果玩家已经在地面上时，有一个力场将玩家向上推，那么在移动之前，玩家的速度会立即被覆盖回 -0.1。这就是为什么如果 Y 速度变为正值，我们必须确保将 `grounded` 设置为 `false`。

## 施加力

要对接触的物体施加力，我们需要两个独立的触发器碰撞事件。`OnTriggerStay` 将处理**力**和**加速度**力模式，使它们在触发器被接触时以每秒“力”的速率持续施加力。`OnTriggerEnter` 将处理**冲量**和**速度变化**力模式，使它们不是每秒施加“力”，而是在触发器首次被接触时仅施加一次。

这些事件中的每一个都为我们提供了一个参数，指向被接触的另一个碰撞器。

回到 `ForceField` 脚本，让我们声明这些方法：

```
void OnColliderTouched(Collider other)
{
    //如果影响玩家，
    if (affectsPlayer)
    {
        //检查其他碰撞器的 GameObject 上是否有 Player 组件：
        var player = other.GetComponent();
        //如果找到了，调用 AddVelocity：
        if (player != null)
        {
            //如果力模式是持续推动模式，使用 Time.deltaTime 使力变为“每秒”施加。
            if (forceMode == ForceMode.Force || forceMode == ForceMode.Acceleration)
                player.AddVelocity(ForceInWorldSpace * Time.deltaTime);
            //否则，直接使用力。
            else
                player.AddVelocity(ForceInWorldSpace);
        }
    }
    //如果影响刚体，
    if (affectsRigidbodies)
    {
        //检查其他碰撞器的 GameObject 上是否有 Rigidbody 组件：
        var rb = other.GetComponent();
        //如果找到了，调用 AddForce：
        if (rb != null)
            rb.AddForce(ForceInWorldSpace, forceMode);
    }
}

void OnTriggerEnter(Collider other)
{
    //冲量和速度变化模式仅在触发器首次进入时施加力。
    if (forceMode == ForceMode.Impulse || forceMode == ForceMode.VelocityChange)
        OnColliderTouched(other);
}

void OnTriggerStay(Collider other)
{
    //加速度和力模式将在碰撞保持接触时持续施加力。
    if (forceMode == ForceMode.Acceleration || forceMode == ForceMode.Force)
        OnColliderTouched(other);
}
```

## 我们通过 `OnTriggerEnter` 和 `OnTriggerStay` 方法检测被接触的碰撞器

每个方法都调用同一个 `OnColliderTouched` 方法。

### 如果 `affectsPlayer` 布尔值为 true

该方法会检查接触碰撞器的 `GameObject` 上是否有 `Player` 组件，如果找到，则向玩家施加力。是否在力中使用 `Time.deltaTime` 取决于 `ForceMode`，因为力和加速度模式预期通过 `OnTriggerStay` 方法“每秒”施加，而冲量和速度变化模式预期通过 `OnTriggerEnter` 方法仅施加一次。

对刚体大致执行相同的操作：如果 `affectsRigidbodies` 布尔值为 true 并且附加了刚体，则施加力。对于刚体，我们不需要使用 `Time.deltaTime` 来施加持续力。如果我们使用力或加速度模式，`Rigidbody.AddForce` 方法会自动将力视为“每秒”施加。

有了这些，你可以在场景中设置一些力场并尝试它们。默认情况下它们有点小，但我们可以将它们的缩放值设置为我们想要的任何值，或者直接使用缩放工具（快捷键 R）凭眼力缩放它们。

将 `force` 向量设置为一个明显的值：例如，尝试 Y 值为 200。使用力或加速度模式会使接触的实体在力场中向上悬浮。使用冲量或速度变化模式会一次性施加力，导致实体向上猛冲。这对于制作某种“跳跃板”很有用，允许玩家通过踩踏到达高处，或者通过使用念力功能将物体推或拉到其上，从而将物体发射到远处。

你也可以将力场侧向放置在墙壁上，并将力模式切换为“自身”，以相对于力场朝向的方向施加力。只需记住在设置 `force` 变量时跟踪你的轴指向哪里。当你选择力场时，位置工具（快捷键 W）显示的箭头将指向每个轴的局部方向，这样你就可以知道在哪个轴上施加力。

如果箭头指向世界方向，只需按 X 快捷键使其相对于所选变换组件变为局部方向。例如，图 43-2 显示了一个旋转后放置在墙壁侧面的力场，位置工具箭头显示为力场的局部方向。在这种情况下，如果你希望力场将实体推离墙壁，你应该将 `force` 向量的 Y 轴（绿色箭头）设置为力的方向。

![一幅插图展示了一个从 3D 空间内墙壁侧面伸出的矩形棱柱。矩形内部标明了 x、y 和 z 轴的方向。](img/486227_2_En_43_Fig2_HTML.jpg)

图 43-2 一个力场从墙壁侧面伸出，其局部 Y 轴指向远离墙壁的方向

## 总结

在本章中，我们实现了一个力场脚本，可用于突然的猛推（例如玩家的跳跃板）或持续力。我们结合了向刚体施加力的知识，以及触发器碰撞器及其相关的碰撞检测事件：`OnTriggerStay`、`OnTriggerEnter` 和 `OnTriggerExit`。