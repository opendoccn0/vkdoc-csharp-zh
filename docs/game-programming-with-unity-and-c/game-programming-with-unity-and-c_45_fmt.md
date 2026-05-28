# 40. 拉拽与推动

在本章中，我们将利用射线投射，允许玩家将摄像头对准一个带有刚体的游戏对象，并按住鼠标左键将物体拉向自己，或按住鼠标右键将其推离自己。我们不会直接移动 `Transform` 来实现拉拽和推动，而是对刚体施加力，让物理系统为我们处理运动。这将演示如何通过施加力来操控刚体。

## 脚本设置

推拉功能将在单独的脚本中实现，我们会将其挂载到玩家游戏对象上，以便与玩家移动逻辑保持分离。

首先，在项目的 `Scripts` 文件夹中创建一个 `Telekinesis` 脚本。打开它，然后声明我们的变量：

```csharp
public class Telekinesis : MonoBehaviour
{
    public enum State
    {
        Idle,
        Pushing,
        Pulling
    }
    private State state = State.Idle;

    [Header("引用")]
    public Transform baseTrans;
    public Camera cam;

    [Header("属性")]
    [Tooltip("拉取目标时施加的力。")]
    public float pullForce = 60;
    [Tooltip("推动目标时施加的力。")]
    public float pushForce = 60;
    [Tooltip("玩家与念力目标之间的最大距离。")]
    public float range = 70;
    [Tooltip("可被推拉物体的层级遮罩。")]
    public LayerMask detectionLayerMask;

    //当前念力目标（如果有）。
    private Transform target;
    //目标检测射线在当前目标上命中的世界坐标位置。
    private Vector3 targetHitPoint;
    //目标的刚体组件。要成为目标，物体必须拥有刚体组件。
    //因此，只要 'target' 不为空，此项也不会为空。
    private Rigidbody targetRigidbody;
    //如果没有当前目标，此项始终为 false。否则，若目标在范围内则为 true，不在范围内则为 false。
    private bool targetIsOutsideRange = false;

    //根据状态和目标距离获取光标应显示的颜色。
    private Color CursorColor
    {
        get
        {
            if (state == State.Idle)
            {
                //如果没有目标，返回灰色：
                if (target == null)
                    return Color.gray;
                //如果有目标但不在范围内，返回橙色：
                else if (targetIsOutsideRange)
                    return new Color(1, .6f, 0);
                //如果有目标且在范围内，返回白色：
                else
                    return Color.white;
            }
            //如果正在推或拉，返回绿色：
            else
                return Color.green;
        }
    }
}
```

在每一帧中，我们将使用 `detectionLayerMask` 发射一条无限距离（范围）的射线。如果射线找到了有效目标，我们将设置相关变量：

*   `target`
*   `targetHitPoint`
*   `targetRigidbody`
*   `targetIsOutsideRange`

这为我们提供了关于目标所需的一切信息（如果有目标）。我们仍然会瞄准超出 `range` 变量范围的对象，但通过 `targetIsOutsideRange` 布尔值，我们可以判断目标是否真的能被推拉。

然后我们检查输入：当拥有有效且在范围内的目标时，按住鼠标左键会将目标拉向我们，而点击鼠标右键则会推开目标。

我们将根据本帧正在执行的操作来设置 `state`：无操作（`Idle`）、推动或拉取。

我们的 `CursorColor` 属性会响应 `state` 以及 `targetIsOutsideRange`，根据这些因素返回不同的颜色：

*   如果没有目标，返回**灰色**。
*   如果有目标但超出范围，返回**橙色**。
*   如果有目标且在范围内，返回**白色**。
*   当我们在推或拉目标时，返回**绿色**。

“光标”将是一个绘制在屏幕中心（射线发射起点）的小矩形。它将使用 `CursorColor` 来定义其颜色。这将使其根据情况自动更新，为玩家提供一些指示：何时拥有有效目标、目标何时超出范围，以及何时正在主动推拉目标。

在继续之前，让我们设置好 `Telekinesis` 脚本。首先，将脚本的一个实例添加到根玩家游戏对象（即拥有 `Player` 脚本实例的那个对象）上。将 `baseTrans` 引用设置为玩家 `Transform`，并将玩家摄像机游戏对象拖拽到 `cam` 引用字段中。确保将层级遮罩设置为仅包含 **Default** 层。完成后，你的脚本在 Inspector 中应如图 40-1 所示。

![img/486227_2_En_40_Fig1_HTML.jpg](img/486227_2_En_40_Fig1_HTML.jpg)

Telekinesis 对话框的截图显示了引用和属性下的设置。引用包括基础变换和摄像机的设置。属性则标明了拉力、推力、范围和检测层级遮罩。

图 40-1

我们的 `Telekinesis` 脚本，其所有字段已在 Inspector 中正确设置

接下来，让我们通过一些方法来规划基本功能：

```csharp
//Update 逻辑：
void TargetDetection(){}

//FixedUpdate 逻辑：
void PullingAndPushing(){}

//Unity 事件：
void Update()
{
    TargetDetection();
}

void FixedUpdate()
{
    PullingAndPushing();
}
```

你会注意到我们在这里使用了一个新的 Unity 内置事件：`FixedUpdate`。实际的推拉操作将在此处执行，而用于目标检测的射线投射则在我们熟悉的常规 `Update` 事件中进行。

## FixedUpdate

`FixedUpdate` 方法与 `Update` 类似，但如果你打算通过代码与物理系统交互，则应改用 `FixedUpdate`。值得注意的是，对刚体施加力应该通过 `FixedUpdate` 而非 `Update` 来完成。它并非每帧执行一次，而是以固定的时间间隔执行，每次 `FixedUpdate` 之间的时间间隔相同。如果你在 `Update` 中而非 `FixedUpdate` 中与物理组件交互，可能会导致物理组件出现意外结果。

物理更新的调用频率取决于一个值，你可以通过导航到“编辑 ➤ 项目设置”窗口，点击 **Time** 选项卡，找到 **Fixed Timestep** 值来设置，如图 40-2 所示。默认情况下，该值设置为 0.02，这意味着 `FixedUpdate` 每秒被调用 50 次。

![img/486227_2_En_40_Fig2_HTML.jpg](img/486227_2_En_40_Fig2_HTML.jpg)

项目设置窗口的截图，左侧面板高亮显示了时间。右侧则展示了时间下的设置，包括固定时间步长、最大允许时间步长、时间缩放和最大预演时间步长。

图 40-2

项目设置窗口中打开了 Time 选项卡，可以在此找到 Fixed Timestep 字段

将该值设置得更低会每秒产生更多更新，但会牺牲性能。设置得更高可以节省性能，但可能会降低物理精度，在特别高的值下甚至会导致物理效果非常卡顿。

在 `FixedUpdate` 调用中，`Time.deltaTime` 的工作方式仍然相同，始终返回 `Fixed Timestep` 的值。你也可以在代码中通过访问 `Time.fixedDeltaTime` 来获取此值。你甚至可以在游戏中动态设置它，以改变物理更新的频率。

## 目标检测

在编写我们的 `FixedUpdate` 逻辑之前，先让目标检测功能运行起来，这样我们就能知道要处理什么了。

我们将用以下代码填充之前声明的 `TargetDetection` 方法：

# 念力系统实现详解

```
void TargetDetection()
{
    //从屏幕中心发射一条射线：
    var ray = cam.ViewportPointToRay(new Vector3(.5f, .5f, 0));
    RaycastHit hit;
    if (Physics.Raycast(ray, out hit, Mathf.Infinity, detectionLayerMask.value))
    {
        //如果射线击中了带有非运动学刚体的物体：
        if (hit.rigidbody != null && !hit.rigidbody.isKinematic)
        {
            //设置念力目标：
            target = hit.transform;
            targetRigidbody = hit.rigidbody;
            targetHitPoint = hit.point;
            //根据距离，设置 targetIsOutsideRange：
            if (Vector3.Distance(baseTrans.position, hit.point) > range)
                targetIsOutsideRange = true;
            else
                targetIsOutsideRange = false;
        }
        //如果射线击中了没有刚体的物体
        else
            ClearTarget();
    }
    //如果射线没有击中任何物体
    else
        ClearTarget();
}
```

这里，我们使用了 `Camera.ViewportPointToRay` 方法。这个方法类似于我们在第二个项目中用来检测塔楼建造高亮位置的 `ScreenPointToRay` 方法。它返回一条从摄像机射出、起始于屏幕上特定点的射线。

唯一的区别在于，它是通过“视口”而非屏幕上的像素位置来运作的。这只是定位摄像机视图上位置的另一种方式。我们不需要指定像素（例如屏幕宽度和高度的一半），而是为 X 和 Y 值指定一个介于 0 和 1 之间的小数。X 代表左右，Y 代表上下，和像素坐标类似，但我们无需关心屏幕的宽度和高度。(0, 0) 是摄像机的左下角，(1, 1) 是右上角。因此，(.5f, .5f) 就能得到屏幕中心。由于我们不需要将鼠标位置传入该方法，因此用它来从屏幕中心发射射线非常方便。这比使用 `ScreenPointToRay` 并计算 `Screen.width` 和 `Screen.height` 的一半要简单一些。

Z 轴不起作用，所以我们将其设为 0。

像往常一样，我们在一个 `if` 语句中发射射线。如果射线击中了任何物体，`Raycast` 调用将返回 `true`，并且 `hit` 将包含被击中物体的数据，正如我们对射线投射的理解。

只有当物体具有刚体，并且该刚体不是运动学时，我们才会将其标记为目标。您还记得，运动学刚体不受物理系统控制。我们无法对这种刚体施加力，因此它们不能成为有效的目标。

当我们标记目标时，必须设置四个与目标相关的变量以供后续使用：目标 Transform、目标 Rigidbody、射线击中目标的位置，以及目标是否超出了我们的念力范围。

如果目标没有非运动学刚体，或者射线一开始就没有击中任何物体，我们就调用 `ClearTarget` 方法。

让我们声明这个方法。它很简单，只是将变量的值重置为 `null` 和 `false`。我将把它放在 `CursorColor` 属性下面：

```
void ClearTarget()
{
    //清除并重置与目标相关的变量：
    target = null;
    targetRigidbody = null;
    targetIsOutsideRange = false;
}
```

目标检测就完成了。现在，我们的摄像机将持续从其视野中心发射一条射线，只击中我们在 `detectionLayerMask` 中定义的图层。它会检测并存储射线击中的目标信息（如果有的话）。否则，它会清除目标。

## 拉拽与推动

现在，我们可以填充执行有趣部分的方法了：检测鼠标按钮并施加力来拉拽或推动目标。

我们将用以下代码填充 `PullingAndPushing` 方法：

```
void PullingAndPushing()
{
    //如果我们有一个在范围内的目标：
    if (target != null && !targetIsOutsideRange)
    {
        //如果按下了鼠标左键
        if (Input.GetMouseButton(0))
        {
            //将目标从击中点拉向我们的位置：
            targetRigidbody.AddForce((baseTrans.position - targetHitPoint).normalized * pullForce, ForceMode.Acceleration);
            state = State.Pulling;
        }
        //否则，如果按下了鼠标右键
        else if (Input.GetMouseButton(1))
        {
            //将目标从我们的位置推向击中点：
            targetRigidbody.AddForce((targetHitPoint - baseTrans.position).normalized * pushForce, ForceMode.Acceleration);
            state = State.Pushing;
        }
        //如果两个鼠标按钮都没有按下
        else
            state = State.Idle;
    }
    //如果我们没有目标，或者有目标但不在范围内：
    else
        state = State.Idle;
}
```

我们访问目标刚体，以便调用其 `AddForce` 方法。该方法接受一个 `Vector3` 作为施加力的大小，以及一个 `ForceMode` 枚举，用于定义力如何作用于刚体。

为了施加力，我们使用那个熟悉的公式来获得所需的方向：

```
(to - from).normalized
```

然后，我们将该方向乘以我们想要施加的力，根据操作是拉拽还是推动，分别乘以 `pullForce` 或 `pushForce`。您会注意到我们没有将力乘以 `Time.deltaTime`。在 `FixedUpdate` 中处理力时，我们不需要这样做。请记住，`FixedUpdate` 以固定的每秒次数运行，Unity 会在其内置的物理方法（如 `AddForce`）中自动处理这一点。

`ForceMode` 枚举有四个可能的值，它们会改变力施加方式的两个因素：

*   力是作为持续的推力（比如一个物体压在另一个物体上，或强风），还是作为突然的冲击（比如爆炸）？
*   力是否受刚体质量的影响？

这四个可能的值是：

*   `Force`，一种**持续的**推力，**受**质量**影响**
*   `Acceleration`，一种**持续的**推力，**忽略**质量
*   `Impulse`，一种**突然的**推力，**受**质量**影响**
*   `VelocityChange`，一种**突然的**推力，**忽略**质量

我们选择的 `Acceleration` 确保我们施加的力不是瞬间的冲击，就好像物体被爆炸产生的力波击中一样。它更像是一种逐渐的、持续的影响，将物体拉向我们或推离我们。

它同样忽略了质量，这意味着如果我们拉拽或推动一个质量非常大的刚体，力仍然会同样程度地影响该刚体。这使得你可以制作沉重的物体，同时仍然允许玩家拉拽和推动它们。

除了施加力之外，我们还管理 `state` 枚举，使其始终反映我们在上一次 `FixedUpdate` 调用期间正在执行的操作。

有了这些，我们现在可以拉拽和推动刚体了，但我们仍然需要绘制光标，以便能够看到屏幕中心（射线发射的位置）。

## 光标绘制

我们将在屏幕中心绘制一个基本的彩色方块，用于向玩家指示其念力射线是从何处发射的，并且其颜色会根据情况而变化。

为此，我们只需要在 `OnGUI` 事件方法中编写一行代码。正如你在第一个项目中可能记得的，我们可以从内置的 `OnGUI` 事件中调用 `GUI` 方法来在屏幕上绘制 2D 用户界面元素。在我们的场景中，这将是一种快速简便的方法，通过代码在屏幕上绘制一个简单的彩色方块，而不是为光标设置一个带有 UI 元素的 Canvas。

我们将在 `FixedUpdate` 方法下方编写 `OnGUI` 方法：

```
void OnGUI()
{
    //在屏幕中心绘制一个 CursorColor 颜色的矩形：
    UnityEditor.EditorGUI.DrawRect(new Rect(Screen.width * .5f, Screen.height * .5f, 8, 8), CursorColor);
}
```

我们正在访问 `UnityEditor` 命名空间来使用这个方法，因为它只能通过 `EditorGUI` 使用，而不是普通的 `GUI`。如果你愿意，可以在脚本文件的最顶部添加一行 `using UnityEditor;`，然后去掉引用中的 `UnityEditor` 部分，但由于我们在脚本中只使用了一个 `UnityEditor` 引用，这并不会节省多少输入量。

需要注意的一点是，如果你在游戏代码中运行`EditorGUI`方法，你将无法构建游戏。这些方法实际上仅用于Unity编辑器，这满足我们的目的。如果你是为真正的游戏编码，而不是像我们这样仅仅测试功能，你会希望使用实际的UI元素（如Panel）来实现光标，并通过引用来更改其颜色。你也可以使用图像文件作为光标，并使用`GUI.DrawTexture`方法将该图像绘制到屏幕上——然而，由于我们专注于代码而不处理图像，`DrawRect`方法完全可以胜任。

我们调用的方法是一个基本方法，它只是绘制一个具有给定纯色的矩形。它接受一个`Rect`作为第一个参数，`Color`作为第二个参数。

你可能还记得我们在第一个项目中使用`Rect`数据类型（矩形的缩写）：

*   第一个参数是矩形左侧的X位置。

*   第二个参数是矩形顶部的Y位置。

*   第三个参数是宽度，以像素为单位。

*   第四个参数是高度，以像素为单位。

X位置为0表示屏幕的左边缘，而值为`Screen.width`则将其置于屏幕的右边缘。

类似地，Y轴为0表示屏幕的底部边缘，而`Screen.height`表示顶部。

我们只需使用屏幕宽度和高度的一半作为其位置，将矩形放在屏幕正中央。我们将其设为8x8像素，如果你希望它更小或更大，可以更改此值。

至此，我们所有的念力功能都已就位。要测试它们，请尝试在玩家附近的地面上创建三个立方体。为每个立方体添加一个非运动学的`Rigidbody`，并将每个`Rigidbody`的`Mass`值设置得比前一个更高。如果你愿意，也可以让缩放比例与质量匹配——例如，让第二个立方体的缩放为(2, 2, 2)，质量为2。然后，用摄像机的中心对准它们，尝试拉取（左键点击）和推动（右键点击）。你会看到`Rigidbody`如何接管物理效果，导致物体在移动时旋转和弹跳。光标指向的立方体上的位置会影响力如何施加到它身上，让你在推拉边缘、角落或中心时看到差异。

最后一点：你的`Rigidbody`在移动时，特别是下落时，是否看起来像是慢动作？这很可能是因为，粗略地说，我们一直使用英尺作为测量单位，例如玩家的大小，以及相对于玩家的立方体大小。然而，Unity的引力默认设置为使用米作为测量单位，以呈现逼真的效果。

这可以在`Edit ➤ Project Settings ➤ Physics`中轻松更改，第一个字段是`Gravity`。默认情况下，它设置为-9.81，表示每秒9.81个单位的向下动量——这在现实世界中是准确的，但仅当使用米测量时。

由于我们使用英尺测量，我们可以将引力调整为-32.18，如图40-3所示，以获得大约相似的引力大小，但以英尺而非米为单位。

![](img/486227_2_En_40_Fig3_HTML.jpg)

项目设置窗口的截图，左侧面板高亮显示了Physics选项。右侧展示了物理设置，包括重力、默认材质、弹跳阈值、默认最大穿透速度、睡眠阈值和其他值。

图40-3

显示了项目设置窗口，选中了Physics选项卡，并且Gravity Y字段设置为-32.18

## 总结

本章教会了我们如何使用`AddForce`方法向`Rigidbody`施加外力，以及Unity提供给我们的四种不同的施力选项。我们还了解到Unity的物理模拟以固定的时间步长进行，而不是像`Update`方法那样“每帧一次”。任何持续与物理系统交互的代码，例如向`Rigidbody`施加力，都应该在`FixedUpdate`事件中执行，而不是`Update`。