# 37. 鼠标瞄准摄像机

在赋予玩家任何移动方式之前，我们将先提供一个第一人称和第三人称的摄像机系统，让玩家可以通过鼠标转动角色和摄像机。这两个系统将由一个脚本处理，玩家可以按下快捷键在两者之间平滑切换。

编写第一人称摄像机会稍微简单一些。我们将其放置在玩家眼睛所在的位置，并根据鼠标位置的变化进行旋转。鼠标向左移动，摄像机和玩家就会向左转，以此类推。

第三人称摄像机则需要额外做一些工作。我们希望它始终位于玩家身后一定距离处，随着鼠标移动围绕玩家旋转，但始终注视玩家身上的某个特定点。我们还希望防止它穿过途中的墙壁，而是沿着墙壁表面滑动。

## 玩家设置

让我们在场景中把玩家设置好：

*   创建一个名为 `Player` 的空游戏对象。将其位置设为 (0, 0, 0)。为其应用 `Player` 层。

*   为根级 `Player` 游戏对象添加一个子级空游戏对象。命名为 `Model Holder`。记住，你可以右键点击 `Player` 并选择“创建空对象（Create Empty）”来直接为其添加子对象。它应自动继承 `Player` 层。保持其本地位置和旋转为 (0, 0, 0)。

*   为 `Model Holder` 添加一个胶囊体（Capsule）子对象。将其本地位置设为 (0, 3, 0)，缩放设为 (2, 3, 2)。这将使其高度为 6 个单位，并将其底部正好置于根级 `Player` 的位置。

*   从胶囊体上移除胶囊碰撞器（`Capsule Collider`）组件。我们将改用角色控制器（`CharacterController`）来处理碰撞，这将在下一章中设置。

*   再添加一个空游戏对象作为根级 `Player` 游戏对象的子对象。命名为 `Camera X Target`。将其本地位置保留为 (0, 0, 0)。我们只使用它的变换（`Transform`）组件。

*   复制并粘贴 `Camera X Target`，并将这个新实例重命名为 `Camera Y Target`。

*   在层级（Hierarchy）窗口中，找到场景默认包含的“Main Camera”游戏对象。将其拖拽到 `Player` 上，使其成为根级 `Player` 游戏对象的子对象，就像 `Model Holder` 和 `Camera Targets` 一样。如果你已删除了 Main Camera，可以直接右键点击 `Player` 并创建一个新的摄像机。

*   将摄像机层改为 `Player`，并将其命名为 `Player Camera`。在摄像机组件的**裁剪平面（Clipping Panes）**字段中，将**近（Near）**值设为 0.01（默认值为 0.3）。将其本地位置设为 (0, 5.4, 0)，使其位于玩家胶囊体模型的顶部附近。

## 工作原理

根级 `Player` 游戏对象（`GameObject`）容纳了所有其他对象。该对象永远不会旋转，应始终保持 (0, 0, 0) 的旋转角度。模型持有者（`Model Holder`）是我们应用旋转的对象，使其始终沿着摄像机的朝向方向保持面朝前方，但仅限于 Y 轴旋转，这控制着左右转向。我们不希望影响其 X 轴旋转，因为那会导致它向上倾斜朝向天空或向下倾斜朝向地面。如果你在处理玩家模型，你肯定不希望他们在抬头或低头时整个身体都跟着倾斜，对吧？不过，你可能会希望他们的上半身在低头或抬头时向前或向后弯曲，但我们的玩家只是一个胶囊体，所以无需担心这一点。

两个摄像机目标游戏对象（`Camera Target` `GameObject`）将在我们的摄像机系统中扮演多个重要角色。你可以将它们视为一个整体——摄像机目标（`Camera Target`），但我们将其设置为两个独立的变换组件（`Transform`），一个用于 X 轴旋转，一个用于 Y 轴旋转，以避免将来将两个旋转轴应用于同一个变换组件时可能出现的问题。当我们使用它们的旋转时，会获取 X 和 Y 轴的旋转值，并将其合并为一个 `Vector3`。

下面详细说明摄像机目标的作用：

*   每当玩家移动鼠标时，我们会立即将该旋转应用于摄像机目标。X 轴旋转应用于摄像机 X 目标（`Camera X Target`），Y 轴旋转应用于摄像机 Y 目标（`Camera Y Target`）。

*   **在第一人称模式下**，实际摄像机将通过球面插值（`Slerp`）向摄像机目标的旋转值过渡，为第一人称摄像机的移动增加一些平滑效果。

*   **在第三人称模式下**，**目标位置**是我们希望第三人称摄像机相对于角色所处的位置。这是通过射线投射（`raycasting`）来确定的，从**轨道点（`orbit point`）**开始，并沿着摄像机目标旋转的反方向直接向后投射。轨道点是一个 `Vector3`，可在我们的检视面板（`Inspector`）中设置，它决定了我们希望第三人称摄像机随着鼠标移动而围绕旋转（轨道运动）的局部位置（相对于玩家位置）。如果射线投射击中了墙壁，目标位置将被设置在射线与墙壁的交点处。否则，如果没有击中墙壁，目标位置将被设置在射线范围的末端，该范围由我们可以在检视面板中更改的变量决定。有了这些设置，我们只需持续将第三人称摄像机的位置通过球面插值向目标位置过渡，使其平滑地移动到应有的位置。

如你所见，我们的整个流程在一定程度上都围绕着摄像机目标展开。在每一帧中，我们都会检测鼠标移动，并首先据此旋转摄像机目标：左右移动鼠标应用于摄像机 Y 目标，上下移动鼠标应用于摄像机 X 目标。然后，我们根据当前处于第一人称还是第三人称模式来运行逻辑。无论哪种模式，该逻辑都将依赖摄像机目标来决定摄像机的移动和旋转方式：第一人称模式只是平滑地跟随目标的旋转，而第三人称模式则根据目标朝向确定其目标位置，然后通过球面插值向该位置过渡，同时持续注视轨道点。

由于第三人称摄像机注视轨道点，且射线投射从轨道点的位置开始，因此摄像机目标的位置并不重要。我们只使用目标的朝向方向。

轨道点将相对于模型持有者（`Model Holder`）设置，这样当模型持有者随着第三人称摄像机的移动而旋转时，轨道点相对于它保持在同一位置。这使我们能够将轨道点放置在角色模型旁边的某个位置，例如其中一个肩膀旁边，并且该点将始终相对于模型旋转保持不变。

## 脚本设置

让我们开始吧。在你的项目中，在脚本文件夹（`Scripts folder`）中创建一个 `PlayerCamera` 脚本。

我们先从变量开始：

# PlayerCamera 脚本参考

## 类定义

```csharp
public class PlayerCamera : MonoBehaviour
{
    //引用：
    [Header("引用")]
    [Tooltip("玩家的基础变换组件，该组件不应旋转。")]
    public Transform playerBaseTrans;
    [Tooltip("设置为带有摄像机组件的变换组件（该组件也应包含 PlayerCamera 组件）。")]
    public Transform trans;
    [Tooltip("摄像机 X 轴目标变换组件的引用。")]
    public Transform cameraXTarget;
    [Tooltip("摄像机 Y 轴目标变换组件的引用。")]
    public Transform cameraYTarget;
    [Tooltip("持有模型的变换组件。当摄像机旋转时，该组件将绕 Y 轴旋转以实现左右转向。")]
    public Transform modelHolder;

    //移动与定位：
    [Header("移动与定位")]
    [Tooltip("摄像机旋转速度。该值作为鼠标输入应用于旋转（以度为单位）的倍率。")]
    public float rotationSpeed = 2.5f;
    [Tooltip("应用于第三人称摄像机的平滑量。值越大，鼠标移动时摄像机转向越平缓。")]
    [Range(0, .99f)]
    public float thirdPersonSmoothing = .25f;
    [Tooltip("第三人称摄像机与所接触墙壁之间保持的距离单位。设置较高值有助于防止摄像机与凹凸不平的墙壁发生穿模。")]
    public float wallMargin = .5f;
    [Tooltip("应用于第一人称摄像机的平滑量。值越大，鼠标移动时摄像机转向越平缓。")]
    [Range(0, .99f)]
    public float firstPersonSmoothing = .8f;
    [Tooltip("第一人称模式下摄像机相对于模型持有者的局部位置。")]
    public Vector3 firstPersonLocalPosition = new Vector3(0, 5.4f, 0);
    [Tooltip("第三人称模式下摄像机环绕轨道点相对于模型持有者的局部位置。")]
    public Vector3 thirdPersonLocalOrbitPosition = new Vector3(0, 5.4f, 0);

    //边界：
    [Header("边界")]
    [Tooltip("第三人称摄像机与其轨道点之间的最小距离。")]
    public float minThirdPersonDistance = 5;
    [Tooltip("第三人称摄像机与其轨道点之间的最大距离。")]
    public float maxThirdPersonDistance = 42;
    [Tooltip("表示当前的第三人称距离。可设置为你想要的初始距离值。")]
    public float thirdPersonDistance = 28;
    [Tooltip("滚轮移动的倍率。值越大，滚动鼠标滚轮时第三人称距离变化越明显。")]
    public float scrollSensitivity = 8;
    [Tooltip("摄像机向下看至极限时的 X 轴欧拉角。")]
    public int xLookingDown = 65;
    [Tooltip("摄像机向上看至极限时的 Y 轴欧拉角。")]
    public int xLookingUp = 310;

    //杂项：
    [Header("杂项")]
    [Tooltip("第三人称摄像机的遮挡层遮罩，定义哪些物体会阻挡摄像机，哪些会被忽略穿透。通常应包含环境物体，但不包含小型实体。")]
    public LayerMask thirdPersonRayLayermask;
    [Tooltip("在第一人称与第三人称之间切换的按键。")]
    public KeyCode modeToggleHotkey = KeyCode.C;
    [Tooltip("按住时固定摄像机、解锁鼠标光标并允许鼠标移动的按键。")]
    public KeyCode mouseCursorShowHotkey = KeyCode.V;
    [Tooltip("摄像机当前是否处于第一人称模式（true）或第三人称模式（false）？可设置此值以确定游戏启动时的默认模式。")]
    public bool firstPerson = true;

    //鼠标光标当前是否显示？通过按住 mouseCursorShowHotkey 键切换。
    private bool showingMouseCursor = false;
    //第三人称摄像机的目标位置。
    private Vector3 thirdPersonTargetPosition;

    //获取世界空间中第三人称摄像机的轨道点。
    private Vector3 OrbitPoint
    {
        get
        {
            return modelHolder.TransformPoint(thirdPersonLocalOrbitPosition);
        }
    }

    //获取 X 轴和 Y 轴摄像机目标组合后的旋转。
    private Quaternion TargetRotation
    {
        get
        {
            //使用 X 轴目标和 Y 轴目标的旋转，通过欧拉角构建新旋转：
            return Quaternion.Euler(cameraXTarget.eulerAngles.x, cameraYTarget.eulerAngles.y, 0);
        }
    }

    //获取沿 TargetRotation 正前方的方向向量。
    private Vector3 TargetForwardDirection
    {
        get
        {
            //返回 TargetRotation 的前轴：
            return TargetRotation * Vector3.forward;
        }
    }
}
```

请注意工具提示和注释，它们用于解释变量的用途。如果某些变量让你感到困惑，它们将在后续代码中实际使用时得到解释。

## 使用说明

现在，让我们准备好脚本，以便在适当时机运行。将 `PlayerCamera` 脚本组件添加到 `Player Camera` 游戏对象上，并设置引用，使其如图 37-1 所示。请务必将“第三人称射线层遮罩”字段设置为仅包含 `Default` 层。如果不设置，它将不包含任何层，因此第三人称摄像机将无法像我们期望的那样沿墙壁滑动。

![img/486227_2_En_37_Fig1_HTML.jpg](img/486227_2_En_37_Fig1_HTML.jpg)

一个标题为“Player Camera”的对话框截图，展示了引用、移动与定位、边界和杂项等设置。每个部分包含多个设置项。

图 37-1

设置完成后，检视面板中 `Player Camera` 脚本组件的视图

## 基本功能规划

完成上述操作后，让我们按照常规流程，通过一些在 Unity 事件方法中调用的私有方法来规划基本功能：

```csharp
void Start()
{
    //默认不显示鼠标：
    SetMouseShowing(false);
}

void Update()
{
    //处理快捷键：
    Hotkeys();
}

//LateUpdate 在所有 Update 调用之后执行。
void LateUpdate()
{
    //只要未显示鼠标光标，就更新摄像机目标旋转：
    if (!showingMouseCursor)
        UpdateTargetRotation();

    //根据当前模式执行定位逻辑：
    if (firstPerson)
        FirstPerson();
    else
        ThirdPerson();
}
```

这通过我们接下来将逐一编写的私有方法，概述了摄像机的一般行为。

首先，`Start` 方法将调用 `SetMouseShowing`。如果传入 `false` 作为参数，它将隐藏鼠标光标并允许鼠标移动控制摄像机。如果传入 `true`，摄像机将不会响应鼠标移动，并且鼠标光标会显示。

`Update` 方法只调用一个方法：`Hotkeys`。在这里，我们处理模式切换快捷键（在第一人称和第三人称之间切换）和鼠标显示快捷键的按下操作。

接下来，我们使用了一个之前未用过的 Unity 事件方法：`LateUpdate`。它与 `Update` 类似，每帧都会被调用——但所有脚本会先执行它们的 `Update`，然后所有脚本再执行它们的 `LateUpdate`。这样，如果你想确保某些操作在其他脚本执行之后发生，可以将其放在 `LateUpdate` 中，因为当 `LateUpdate` 被调用时，每个脚本都已经执行了该帧的 `Update`。

我们的 `LateUpdate` 方法将调用 `UpdateTargetRotation` 来处理鼠标输入并据此更新摄像机目标的旋转，但仅在光标显示时（换句话说，当鼠标显示快捷键未被按住时）执行。然后，它将根据当前模式调用 `FirstPerson` 或 `ThirdPerson` 方法。

我们将此逻辑放在 `LateUpdate` 而非 `Update` 中，是为了确保玩家的任何移动操作先发生，然后我们再进行诸如使用相对于模型持有者的位置进行射线投射以确定目标位置等操作。这确保了摄像机操作在玩家移动之后执行。如果玩家总是在摄像机确定目标位置之后才移动，那么目标位置就会“落后玩家移动一帧”，这在帧率较低时可能会变得明显。

## 快捷键

## Hotkeys 与 SetMouseShowing 方法

让我们从`Hotkeys`和`SetMouseShowing`方法开始，它们位于我们刚刚声明的 Unity 事件方法之上：

```csharp
void Hotkeys()
{
    //切换第一人称和第三人称模式：
    if (Input.GetKeyDown(modeToggleHotkey))
    {
        firstPerson = !firstPerson;
    }
    //切换鼠标模式：
    if (Input.GetKeyDown(mouseCursorShowHotkey))
        //每当按下鼠标光标快捷键时
        SetMouseShowing(true); //显示鼠标
    if (Input.GetKeyUp(mouseCursorShowHotkey))
        //每当松开鼠标光标快捷键时
        SetMouseShowing(false); //隐藏鼠标
}

void SetMouseShowing(bool value)
{
    //启用或禁用光标可见性：
    Cursor.visible = value;
    showingMouseCursor = value;
    //根据 'value' 设置光标锁定状态：
    if (value)
        Cursor.lockState = CursorLockMode.None;
    else
        Cursor.lockState = CursorLockMode.Locked;
}
```

每当首次按下`modeToggleHotkey`时，我们使用`firstPerson = !firstPerson;`——换句话说，我们翻转`firstPerson`的布尔值。

之后，摄像头会自动通过 Slerp 插值到它应该处于的位置，这将在`FirstPerson`和`ThirdPerson`方法中实现，因此我们无需做任何其他操作即可完成模式切换。

我们还确保每当首次按下`mouseCursorShowHotkey`时，我们调用`SetMouseShowing`（在`Hotkeys`下方声明）并传入`true`，这样光标就会显示，摄像头停止响应鼠标移动；当快捷键松开时，我们撤销该操作，再次隐藏光标，并将控制权交还给摄像头。

接下来，在`SetMouseShowing`方法中，我们使用 Unity 类`Cursor`的几个静态成员来操控光标。

`Cursor.visible`是一个内置的静态成员，我们可以将其设置为隐藏（`false`）或显示（`true`）光标。但如果我们只设置这个，隐藏的光标仍然会碰到屏幕边缘，如果玩家朝一个方向移动太远，光标就会停止；如果游戏以窗口模式运行，一旦鼠标离开屏幕，光标就会再次显示。

我们使用`Cursor.lockState`来解决这个问题。它存储一个名为`CursorLockMode`的枚举。值为`Locked`会将光标锁定在屏幕中心。即使你看不到它，它也会被固定在那里，这让我们可以随意移动鼠标，而不会碰到游戏窗口的边缘。

我们想要一种能轻松切换光标隐藏状态的方法，原因是在测试时，我们可以点击 Unity 编辑器中的其他位置，例如更改 Inspector 中的值，或点击播放按钮停止运行。如果游戏中有 UI，当玩家在游戏中打开需要点击鼠标的菜单（如暂停菜单或背包菜单）时，你也希望显示光标。

## 鼠标输入

解决了光标的隐藏和显示问题后，让我们编写`UpdateTargetRotation`方法来处理摄像头目标：

```csharp
void UpdateTargetRotation()
{
    //我们应接收的 X 轴旋转使用鼠标 Y 轴，因为沿 X 轴旋转会使我们上下看。
    float xRotation = Input.GetAxis("Mouse Y") * -rotationSpeed;
    //我们应接收的 Y 轴旋转使用鼠标 X 轴，因为沿 Y 轴旋转会使我们左右看。
    float yRotation = Input.GetAxis("Mouse X") * rotationSpeed;
    //将旋转应用于摄像头：
    cameraXTarget.Rotate(xRotation, 0, 0);
    cameraYTarget.Rotate(0, yRotation, 0);
    //防止摄像头上下看过头：
    //如果 X 轴旋转在 180 到 360 之间
    if (cameraXTarget.localEulerAngles.x >= 180)
    {
        //如果小于向上看的值，则设置为 xLookingUp：
        if (cameraXTarget.localEulerAngles.x < xLookingUp)
            cameraXTarget.localEulerAngles = new Vector3(xLookingUp, 0, 0);
    }
    //如果 X 轴旋转在 0 到 180 之间
    if (cameraXTarget.localEulerAngles.x <= 180)
    {
        //如果大于向下看的值，则设置为 xLookingDown：
        if (cameraXTarget.localEulerAngles.x > xLookingDown)
            cameraXTarget.localEulerAngles = new Vector3(xLookingDown, 0, 0);
    }
}
```

首先，我们创建`xRotation`和`yRotation`两个变量。名称中的“x”和“y”指的是摄像头目标将接收的旋转轴。但这与鼠标移动的 X 和 Y 轴并不对应，所以一开始看起来可能像是搞反了：

*   **X 轴旋转** 使变换向上（负值）或向下（正值）倾斜。
*   **鼠标 Y 轴输入** 是向上（正值）和向下（负值）。因此，Y 轴输入用于 X 轴旋转，但必须翻转，使向上为负，向下为正。
*   **Y 轴旋转** 使变换向右（正值）或向左（负值）转动。
*   **鼠标 X 轴输入** 是向左（负值）和向右（正值）。这正好与 Y 轴旋转对应，因此我们无需翻转。

我们还将输入乘以之前声明的`rotationSpeed`变量，该变量可以调高或调低以改变鼠标灵敏度。

然后将旋转应用于相应的摄像头目标变换。每个旋转轴都在单独的变换上执行，以避免将两个旋转应用于同一个变换时可能产生的扭曲。

之后，我们确保 X 目标的 X 轴旋转值被限制在我们之前声明的两个变量之间：`xLookingDown`和`xLookingUp`。

变换的`localEulerAngles`成员是你在 Inspector 中查看变换时看到的“旋转”Vector3。X 轴旋转为 0 时，摄像头直接向前，这相当于 360，此时它会重置为 0。该值也可以表示为负值，向相反方向旋转：例如，旋转 -10 相当于 350，因为小于 0 的旋转（负旋转）会折返到 360 并从此递减。因此，你可以用负值或正值表示相同的旋转：例如，-90 相当于 270。不过，“eulerAngles”成员始终使用正值来表示其旋转——尽管它允许我们设置负值，在这种情况下它会自动将其转换为等效的正值。

这两个变量定义了我们要防止目标超过的 X 轴旋转值：如果尽可能向下看，其 X 轴旋转不应低于`xLookingDown`；如果尽可能向上看，其 X 轴旋转不应高于`xLookingUp`。

图 37-2 展示了从右侧观察到的玩家身上的摄像机。从左到右，我们依次看到摄像机最大幅度向下看、最大幅度向上看，以及将这两个角度合并后，摄像机允许移动的锥形范围。这里我们关注的是代表 Z 轴的蓝色箭头和与之重叠的红色线条，因为它们代表了摄像机的局部前方方向。在最右侧的图示中，绿色箭头已被移除，仅显示向下/向上看时的前方轴。

![图 37-2](img/486227_2_En_37_Fig2_HTML.jpg)

该插图从侧视角展示了玩家与摄像机的设置。从左到右依次展示了摄像机向下看、向上看，以及同时向上和向下看的场景。

**图 37-2**

从右侧观察玩家和摄像机，展示了摄像机完全向下看（左）、完全向上看（中），以及两者结合，显示出允许的 X 轴旋转锥形范围（右）

图 37-3 从相同的右侧视角，直观展示了所涉及的角度。旋转角度为 0（等同于 360）时，摄像机将笔直向前。增加角度将顺时针旋转，使摄像机越来越向下看；而减小角度则使其越来越向上看。如果旋转角度低于 0，则会重置为 360；同样，如果旋转角度高于 360，则会重置为 0。图 37-3 还描绘了我们的`xLookingDown`和`xLookingUp`角度所在的位置。

![图 37-3](img/486227_2_En_37_Fig3_HTML.jpg)

一个从 0 度到 360 度被等分为 4 个部分的圆形示意图。圆的右侧部分进一步标注了指向上的 310 度角和指向下的 65 度角。

**图 37-3**

单一旋转轴的可视化图，以 90 度为增量（红色）划分。绿色部分还显示了 65 度和 310 度角，以直观展示我们默认的`xLookingDown`和`xLookingUp`值

这有助于理解为什么我们在限制旋转时必须更加谨慎。例如，仅仅使用一个钳制方法将旋转限制在 65 到 310 度之间，恰恰会做出我们不想看到的事情。因此，我们将逻辑分为两个条件。如果旋转位于该圆的下半部分（0 到 180 度之间），我们不允许它超过设置为 65 度的`xLookingDown`。如果旋转位于该圆的上半部分（180 到 360 度之间），我们不允许它低于设置为 310 度的`xLookingUp`值。

这就解释了当摄像机 X 轴旋转从 5 度变为 355 度时发生的“折返”现象。

## 第一人称模式

在摄像机目标正确旋转后，我们可以实现第一人称摄像机模式。这将完成两件事：如果摄像机尚未就位，则通过 Slerp 将其移动到我们期望的局部位置（由`firstPersonLocalPosition`变量定义）；然后通过 Slerp 将摄像机旋转更新到摄像机目标的当前旋转，该旋转通过`TargetRotation`属性获取（将 X 目标旋转和 Y 目标旋转合并为一个四元数）。

所有这些都将在我们已在 `Update` 中尝试调用的 `FirstPerson` 方法中完成，我们现在就来声明它：

```
void FirstPerson()
{
    //获取第一人称摄像机需要到达的位置：
    Vector3 targetWorldPosition = modelHolder.TransformPoint(firstPersonLocalPosition);
    //如果摄像机尚未到达第一人称摄像机位置，则通过 Slerp 移动过去：
    if (trans.position != targetWorldPosition)
    {
        trans.position = Vector3.Slerp(trans.position, targetWorldPosition, .2f);
    }
    //获取摄像机的旋转，通过 Slerp 向目标旋转插值：
    Quaternion newRotation = Quaternion.Slerp(trans.rotation, TargetRotation, 1.0f - firstPersonSmoothing);
    //仅将 X 和 Y 轴应用于摄像机：
    trans.eulerAngles = new Vector3(newRotation.eulerAngles.x, newRotation.eulerAngles.y, 0);
    //使模型面向与摄像机相同的方向，但移除方向中的 Y 轴：
    modelHolder.forward = new Vector3(trans.forward.x, 0, trans.forward.z);
}
```

首先，如果摄像机尚未就位，则将其移动到第一人称模式下我们期望的位置。这就是我们如何将摄像机从第三人称模式平滑过渡到第一人称模式，将其从玩家身后的位置移动到第一人称模式下预期的局部位置。为此，我们使用 `TransformPoint` 方法，使该位置相对于`modelHolder`的位置、旋转和缩放。例如，如果向 `TransformPoint` 调用传入值 `(0, 5.4, 0)`，它会从“世界原点上方 5.4 个单位”变为“`modelHolder`上方 5.4 个单位”。

这个系统对我们的目的来说运行良好，因为我们会将`firstPersonLocalPosition`变量设置为 `(0, 5.4, 0)`。如果我们的 X 或 Z 值不为 0，则当玩家移动鼠标时，可能会导致第一人称摄像机略微滞后于其应有的位置。这是因为当鼠标左右移动时，模型持有者正在 Y 轴（左右方向）上旋转。这不会影响将 Y 位置从局部空间转换到世界空间的结果，但会影响 X 和 Z 位置。因此，当模型转动时，如果 X 或 Z 存在非零值，目标位置会发生变化，所以它会不断地向该位置平滑移动。

例如，假设您希望`firstPersonLocalPosition`位于角色头部右侧一两英尺处。也许他们是一个脖子非常歪的奇怪外星人，所以他们的头实际上在右肩上方。当模型持有者旋转时，头部会随之旋转，因此摄像机将始终跟随其后，而不是在过渡完成后锁定到位——请记住，摄像机是根玩家游戏对象的子对象，而不是模型持有者的子对象，因此它不会在旋转发生时自动随模型旋转。

就像我说的，这对我们来说不是问题，但如果我们确实有一个头部朝前或朝侧面的模型，并且我们希望将第一人称摄像机与其正确对齐，这可能会导致体验不佳。

解决这个问题的方法是使用一个`transitioning`布尔变量，在我们开始从第三人称过渡到第一人称时将其标记为 `true`。当`transitioning`为 `true` 时，使用 Slerp 将摄像机移动到目标位置，并检查它是否已到达该位置（或接近该位置）。一旦到达该点，就将`transitioning`标记为 `false`。当`transitioning`为 `false` 时，摄像机应锁定到位，因此只需设置其位置，无需使用 Slerp。这样在首次切换到第一人称模式时保持了平滑过渡，但在过渡完成后，它将摄像机锁定在该位置，从而不会在模型旋转时滞后于其应有的位置。

总之，在处理完移动之后，我们继续处理第一人称摄像机的旋转。当我们对摄像机旋转进行 Slerp 时，我们计算从当前旋转向`TargetRotation`进行 Slerp 调用的结果，并将其存储在局部变量`newRotation`中。然后，我们仅将该结果的 X 和 Y 角度应用于摄像机，以确保不会发生奇怪的 Z 轴旋转。我们不希望有 Z 轴旋转，因为它会使摄像机向左或向右倾斜，就像玩家歪着头一样（想象摄像机做横滚动作，那就是 Z 轴旋转）。

我们还将第一人称摄像机的旋转应用于模型持有者游戏对象。这里我们使用的是方向，而不是角度，因此我们获取摄像机的前方方向，排除 Y 轴，并将其设为模型持有者变换的新前方方向。

## 第三人称模式

我们的第三人称逻辑将使用之前声明的`OrbitPoint`属性来定义射线的原点，并使用`TargetRotation`属性来确定墙体检测射线投射的方向。由于`TargetRotation`始终指向摄像机应向前看的方向，我们将从该旋转方向直接向后发射射线，射线长度仅延伸至`thirdPersonDistance`变量所定义的距离。如果射线击中了墙体，我们将目标位置设置为该碰撞点。否则，我们将目标位置设置为射线的终点。

一旦设置了目标位置，我们还需要通过 Slerp（球面线性插值）将摄像机位置平滑地过渡到目标位置。

让我们声明这个方法并看看它的实现：

```
void ThirdPerson()
{
    // 我们将通过从轨道点向后发射一条射线来计算第三人称目标位置。
    // 在轨道点位置创建一条新射线，从摄像机目标方向直接向后发射：
    Ray ray = new Ray(OrbitPoint, -TargetForwardDirection);
    RaycastHit hit;
    // 使用 thirdPersonDistance 加上 wallMargin 来发射射线，以检测刚好在距离之外的墙体：
    if (Physics.Raycast(ray, out hit, thirdPersonDistance + wallMargin, thirdPersonRayLayermask.value))
    {
        // 如果射线击中了物体，将目标位置设置为碰撞点：
        thirdPersonTargetPosition = hit.point;
        // 我们将它向摄像机目标方向偏移 'wallMargin' 距离：
        thirdPersonTargetPosition += TargetForwardDirection * wallMargin;
    }
    else // 如果射线没有击中任何物体
    {
        // 将目标位置设置为摄像机目标正后方 'distance' 单位处
        thirdPersonTargetPosition = OrbitPoint - (TargetForwardDirection * thirdPersonDistance);
    }
    // 使用我们的平滑设置，通过 Slerp 将摄像机向目标位置过渡：
    trans.position = Vector3.Slerp(trans.position, thirdPersonTargetPosition, 1.0f - thirdPersonSmoothing);
    // 现在摄像机已正确移动，使其朝向轨道点：
    trans.forward = (OrbitPoint - trans.position).normalized;
    // 使模型朝向与摄像机相同的方向，但不影响 Y 轴位置：
    modelHolder.forward = new Vector3(trans.forward.x, 0, trans.forward.z);
}
```

如果你检查`OrbitPoint`属性返回的内容，你会发现它只是使用`modelHolder`调用 `TransformPoint` 来获取`thirdPersonLocalOrbitPosition`的世界坐标位置，使其不再相对于模型持有者，这和我们之前处理第一人称本地位置的方式类似。为了避免每次都输入那行冗长的代码，我们给它起了一个更简洁的名字：“`OrbitPoint`”。

我们还使用了之前声明的`TargetForwardDirection`属性，它使用了一个简单的技巧：将我们的 X 目标和 Y 目标的欧拉角组合成一个四元数（旋转），然后将其乘以一个方向：前向。这样就得到了一个沿着该旋转方向前进的方向。这个属性基本上指向第一人称摄像机应该指向的方向，而它的反方向则是第三人称摄像机瞄准的位置。

然后我们使用了在第二个项目中探索过的`Raycast`方法。我们传入刚刚创建的射线和“out hit”参数。第三个参数是射线的距离，第四个参数是要使用的层级遮罩值。

你可能想知道为什么射线距离参数要加上`wallMargin`。可以这样理解：如果我们将摄像机的墙体边距设置为 2，这意味着我们希望摄像机与身后的墙体保持 2 个单位的距离。然而，如果射线的长度仅仅等于`thirdPersonDistance`，并且当没有墙体时我们将摄像机定位在射线的末端，那么如果墙体距离射线末端只有 1 个单位，甚至 0.005 个单位呢？这样我们的摄像机距离墙体就会小于 2 个单位。通过延长射线，我们确保即使墙体距离射线末端稍远一点，它仍然能被检测到，并且摄像机因此会与墙体保持`wallMargin`个单位的距离，正如预期的那样。

如果射线击中了任何物体，我们将目标位置设置为碰撞点，然后使用`TargetForwardDirection`（与我们发射射线的方向相反）将其从墙体移开。我们还使用`wallMargin`来确定它应该离墙体多远。如果`wallMargin`设置为 0，目标位置将简单地保持在碰撞点。这可能会导致尴尬的穿模现象，即摄像机视图的一部分“穿透”墙体，尤其是在墙体不平整的情况下——这就是我们首先添加定义墙体边距功能的原因。

如果射线没有击中任何物体，我们仍然需要设置目标位置。我们将其设置为`OrbitPoint`，从摄像机目标向后（即我们发射射线的相同方向）移动所需的`thirdPersonDistance`距离。

之后，我们只需要确保始终使用之前用过的“1 - smoothing”公式（确保*更高*的平滑值带来*更平滑*的运动，正如你设置变量时所期望的那样）通过 Slerp 将摄像机位置平滑过渡到目标位置。

我们还必须确保摄像机始终指向`OrbitPoint`，因此我们使用多次使用过的公式来获取从一个位置指向另一个位置的方向：

```
(to - from).normalized
```

所以我们的公式获取了从摄像机位置到轨道点的方向，并将其作为摄像机的“前向”方向。

最后，我们旋转模型持有者，使其始终与摄像机一起指向前方，就像我们对第一人称摄像机所做的那样，并且我们使用了与第一人称摄像机相同的系统。由于我们只希望模型持有者左右旋转，而不是上下倾斜，我们构造了一个新的`Vector3`，并“切掉”了摄像机前向方向的 Y 分量。这给了我们一个模拟摄像机前向方向的方向，但仅限于 X 和 Z 轴，从而防止了任何向上或向下倾斜的可能性。

现在剩下的就是让玩家能够改变第三人称距离，我们可以将其绑定到滚轮上。由于我们已经有了处理此类基本输入的`Hotkeys`方法，我们可以添加一小段代码，在检测到滚轮滚动时改变距离变量。

这完全不会复杂——只需获取这一帧的滚轮输入，并将其应用到`thirdPersonDistance`变量上，使用`scrollSensitivity`变量来调整它。

我们将这段代码添加到`Hotkeys`方法中现有代码的下方：

```
// 用于第三人称摄像机距离的滚轮：
if (!firstPerson)
{
    // 获取这一帧的滚轮增量：
    float scrollDelta = Input.GetAxis("Mouse ScrollWheel");
    // 从 thirdPersonDistance 中减去增量，并乘以滚动灵敏度：
    thirdPersonDistance = Mathf.Clamp(thirdPersonDistance - scrollDelta * scrollSensitivity, minThirdPersonDistance, maxThirdPersonDistance);
}
```

我们减去`scrollDelta`而不是加上，是因为我们希望**向后滚动**时，摄像机**远离**玩家，这意味着`thirdPersonDistance`**增大**，而向后滚动时滚轮输入将是**负值**。

## 测试

现在你应该能够通过游戏测试来观察摄像头的实际运行效果了，但如果场景中没有任何物体能表明摄像头确实在移动，那测试的意义就不大——此外，我们还需要在玩家附近放置一些墙壁，以便演示第三人称摄像头在向前移动时如何避免穿过物体。

在场景中添加一个名为“地板”的平面，将其位置设为 (0, 0, 0)，缩放设为 (100, 1, 100)。然后只需添加一个高立方体，并将其放置在玩家附近，即可获得测试第三人称摄像头的参照物。

请记住，我们的默认快捷键是：按 C 切换摄像头模式，按住 V 可重新显示光标并冻结摄像头。当你从游戏窗口点击到其他窗口（例如检查器或层级视图）时，可以松开 V 键，摄像头将保持冻结状态，直到你重新点击游戏窗口并再次按下 V 键。

你可能还想调整玩家摄像头脚本中的平滑变量。如果你感觉不到平滑效果，可以在检查器中将其数值调高，效果就会变得非常明显。

## 总结

至此，我们实现了一个能够在第一人称和第三人称模式之间平滑切换的摄像头。我们的摄像头目标对象每帧都会应用旋转，而实际的摄像头游戏对象则利用该旋转来确定第一人称的旋转角度和第三人称的目标位置。我们每帧都会将第一人称摄像头的旋转向目标旋转进行平滑过渡。对于第三人称摄像头，它会持续向目标位置移动，围绕轨道点进行环绕，并始终保持面向轨道点的前方。