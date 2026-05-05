# 27. 摄像机移动

我们为项目要做的第一件事，就是让摄像机能够正常工作移动。毕竟，玩家必须能够在场景中移动，才能看到整个场景。我们将允许玩家使用方向键移动摄像机，以及通过鼠标右键拖拽来移动。我们还将提供使用鼠标滚轮拉近或拉远视角的选项，让玩家可以控制摄像机与场景之间的距离。

所有的移动都将应用于一个名为 **“targetPosition”** 的 Vector3 变量，而不是直接应用于摄像机 Transform 本身。我们根据想要对摄像机进行的任何位置变化来更新这个“targetPosition”向量。在每一帧中，我们使用 Slerp 将摄像机平滑地移动到目标位置，这样我们就可以利用 Slerp 的第三个参数（移动比例）来使移动平滑且渐进。

这也使得将摄像机限制在特定区域变得容易。在将摄像机移向目标位置之前，我们会确保目标位置的每个轴都在特定范围内。我们为允许摄像机移动的最小和最大 X、Y、Z 值定义变量。通过设置这些值，我们可以防止玩家意外地将摄像机移动得太远，以至于看不到场景，迷失在无尽的虚空中。这也能防止他们拉近或拉远得太过分。



## 设置

在默认的主场景打开后，让我们在开始编写代码前先进行一些设置。

创建一个平面（Plane），将其命名为 **“舞台”**，它将作为地面。将其位置设置为 (0, 0, 0)，缩放设置为 (7, 1, 20)。我还会在材质文件夹中创建一个材质，命名为 Stage，并将其应用到舞台游戏对象上。我会给它一个浅蓝色的十六进制颜色值 9DE0F3。

好了。我们只花了几秒钟就设计好了关卡。我们真是才华横溢。

现在来设置摄像机。场景自带的默认摄像机就可以用。如果你删除了它，只需通过顶部工具栏的 GameObject ➤ Camera 新建一个即可。我们将其重命名为 **“玩家摄像机”**，并将其定位在关卡上方，向下俯视，同时带有一点向上的角度，这样它就不会垂直向下看。Y 轴位置设为 54 就很好。我们将 X 轴旋转设为 70。X 轴旋转 90 度会垂直向下，所以我们将其倾斜 20 度，以获得我们想要的那种轻微倾斜效果。

我们将创建一个 **Player** 脚本，并将其附加到玩家摄像机游戏对象上。

你之前已经做过类似操作——让我们声明将在 Player 脚本中使用的变量，然后逐一介绍那些 Tooltip 属性未能完全描述的变量：

```
[Header("References")]
public Transform trans;
[Header("X Bounds")]
public float minimumX = -70;
public float maximumX = 70;
[Header("Y Bounds")]
public float minimumY = 18;
public float maximumY = 80;
[Header("Z Bounds")]
public float minimumZ = -130;
public float maximumZ = 70;
[Header("Movement")]
[Tooltip("Distance traveled per second with the arrow keys.")]
public float arrowKeySpeed = 80;
[Tooltip("Multiplier for mouse drag movement. A higher value will result in the camera moving a greater distance when the mouse is moved.")]
public float mouseDragSensitivity = 2.8f;
[Tooltip("Amount of smoothing applied to camera movement. Should be a value between 0 and .99.")]
[Range(0, .99f)]
public float movementSmoothing = .9f;
//Current position the camera is moving towards:
private Vector3 targetPosition;
[Header("Scrolling")]
[Tooltip("Amount of Y distance the camera moves per mouse scroll increment.")]
public float scrollSensitivity = 1.6f;
```

首先，我们有熟悉的“trans”引用。这是我们的摄像机所需引用的全部内容。

接下来，我们为三个轴分别声明了用于限制摄像机位置的最小值和最大值。Y 轴将限制我们使用鼠标滚轮进行缩放时的范围，而 X 和 Z 轴将限制我们通过右键拖拽鼠标或使用方向键进行移动时的范围。

**“movementSmoothing”** 决定了我们传递给 Slerp 方法的第三个参数的值：即每帧将摄像机移向目标位置的距离比例。较高的值会导致*更多*的平滑效果，因为我们实际传递给第三个参数的比例是 (1 - movementSmoothing)，这意味着随着平滑度提高，移动比例会变小（每帧移动距离更少）。在实现时我会进一步解释。

你会注意到，在“movementSmoothing”变量上方声明了一个新的“Range”属性。这将改变该变量在 Inspector 中的显示和行为方式。我们给这个属性传递了参数 0 和 0.99f。

和往常一样，该变量会在 Inspector 的字段中显示当前值，并允许我们通过输入字段来设置特定值。不过，它还会显示一个滑块条，可以点击并拖动以在范围内设置值——范围在 0 到 0.99f 之间。最重要的是，无论你是使用滑块条还是直接输入值，Unity 都会将变量值限制在给定范围内。这对我们来说很方便，因为稍后我们会讨论到，我们永远不希望“mouseSmoothing”的值超出 0 到 0.99f 的范围。

**“targetPosition”** 是实际由方向键、鼠标拖拽和鼠标滚轮滚动来移动的对象。在确保它处于我们之前声明的边界内（即 X、Y、Z 的最小值和最大值）之后，我们使用 Slerp 将摄像机移向它，并在移动过程中应用“movementSmoothing”。

现在，保存对脚本的更改，转到玩家摄像机游戏对象上的脚本组件，并设置“trans”引用，以便在实现其功能时摄像机已准备好进行测试。

我们将从定义实现功能所需调用的方法开始。我们将使用 Start 和 Update，并创建一些在 Update 中调用的私有方法。就像我们在第一个项目中的 Player 脚本一样，这样做只是为了将代码拆分成整洁的模块，保持代码清晰，并根据实现的功能来分离代码。

声明方法后，我们将逐个编写每个方法。不过现在，我们先将它们留空，并确保在 Update 中调用它们：

```
void ArrowKeyMovement()
{
}
void MouseDragMovement()
{
}
void Zooming()
{
}
void MoveTowardsTarget()
{
}
//Events:
void Start()
{
}
void Update()
{
ArrowKeyMovement();
MouseDragMovement();
Zooming();
MoveTowardsTarget();
}
```

这勾勒出了我们的整体流程。只看 Update 方法，你就能明白我们计划如何运行程序。从这些方法的命名来看，它们几乎用通俗易懂的英语说明了自身功能：

*   首先，检查**方向键移动**。如果玩家按下了任何方向键，移动效果将应用到我们的“targetPosition”变量上。

*   然后，同样将**鼠标拖拽移动**添加到“targetPosition”中，检查玩家是否按住右键并移动鼠标。

*   现在，添加由**缩放**引起的上下移动。在世界坐标系中，这种移动是上下方向的，即 Y 轴，但如果你通过摄像机观察，这就像前进或后退，因为摄像机是向下俯视舞台的。我们称之为缩放，因为它能让玩家看到舞台的更近或更远视图。

*   最后，我们将**摄像机移向“targetPosition”**。我们知道目标位置已经更新，以匹配玩家最后给出的任何输入，无论是方向键移动、鼠标移动还是滚动缩放。现在，我们只需将目标位置限制在边界内，然后使用 Slerp 将摄像机移向目标位置。



## 方向键移动

为了实现方向键移动，我们将采用比第一个项目中玩家移动代码更简洁的方式。我们使用 `Input.GetKey` 方法来检测按键是否被按下，如果按下，则直接对 `targetPosition` 应用移动。

在开始之前，有一件容易被忽略的事：我们的目标位置默认会是 (0, 0, 0)，因为我们将其声明为私有 Vector3 变量且未赋予任何值。这意味着游戏开始时，摄像机总会试图移动到世界坐标 (0, 0, 0) 的位置。要解决这个问题，我们只需在 **Start 方法** 中将目标位置设置为摄像机位置：

```
void Start()
{
    targetPosition = trans.position;
}
```

这样一来，无论我们在场景中把玩家摄像机放在什么位置，它都会从该位置开始运行。

现在，将以下代码添加到 **ArrowKeyMovement 方法内部**：

```
//如果按住上箭头键，
if (Input.GetKey(KeyCode.UpArrow))
{
    //...增加目标 Z 位置：
    targetPosition.z += arrowKeySpeed * Time.deltaTime;
}
//否则，如果按住下箭头键，
else if (Input.GetKey(KeyCode.DownArrow))
{
    //...减少目标 Z 位置：
    targetPosition.z -= arrowKeySpeed * Time.deltaTime;
}
//如果按住右箭头键，
if (Input.GetKey(KeyCode.RightArrow))
{
    //..增加目标 X 位置：
    targetPosition.x += arrowKeySpeed * Time.deltaTime;
}
//否则，如果按住左箭头键，
else if (Input.GetKey(KeyCode.LeftArrow))
{
    //...减少目标 X 位置：
    targetPosition.x -= arrowKeySpeed * Time.deltaTime;
}
```

这样就完成了。`targetPosition` 将应用方向键移动，使用 `arrowKeySpeed` 乘以 `Time.deltaTime` 来确保移动是“每秒”而非“每帧”。对于上箭头，我们应用正向 Z 轴移动；对于下箭头，应用负向 Z 轴移动。由于我们的摄像机从上方俯视舞台，正向（正 Z）会使摄像机相对于舞台向上移动，反向（负 Z）则相反。这与障碍赛项目中的玩家移动非常相似，只是我们不再追踪速度——而是依靠向目标位置进行 Slerp 插值来保持平滑。

不过，移动目前还不会实际生效。让我们来解决这个问题，以便在实现功能时进行测试。

## 应用移动

为了应用移动，我们只需将目标位置的每个轴（X、Y 和 Z）限制在最小值和最大值之间，然后通过 Slerp 将摄像机位置向目标位置插值。

与其使用 if 和 else 块手动将值限制在最小值和最大值之间（每个轴需要多行代码），我们可以使用 `Mathf.Clamp` 静态方法，它接受三个数字参数——值、最小值和最大值：

*   如果 **值** 低于 **最小值**，则返回 **最小值**。
*   如果 **值** 高于 **最大值**，则返回 **最大值**。
*   否则，如果 **值** 介于两者之间，则原样返回。

将以下代码添加到 **MoveTowardsTarget 方法中**：

```
//将目标位置限制在边界变量内：
targetPosition.x = Mathf.Clamp(targetPosition.x, minimumX, maximumX);
targetPosition.y = Mathf.Clamp(targetPosition.y, minimumY, maximumY);
targetPosition.z = Mathf.Clamp(targetPosition.z, minimumZ, maximumZ);
//如果尚未到达目标位置，则向它移动：
if (trans.position != targetPosition)
    trans.position = Vector3.Slerp(trans.position, targetPosition, 1 - movementSmoothing);
```

我们分别设置 `targetPosition` 向量的每个轴，对每个轴调用 `Mathf.Clamp`。这会产生三行相当重复的代码，唯一的区别在于我们引用的轴字母：X、Y 或 Z。当你输入这些代码时，请仔细检查以确保正确——不要复制粘贴后只修改部分 X 为 Y 或 Z。这可能会导致一些非常令人困惑的行为，而且很容易被忽略！

接下来，移动仅在摄像机（`trans.position`）尚未到达目标位置（`targetPosition`）时才会应用。这只是为了确保在不需要移动时不会移动，以节省一点处理能力。移动时，我们将位置设置为 Slerp 调用的结果。该调用将使摄像机向目标位置移动。

如前所述，我们在 Slerp 调用中作为第三个参数传入的分数并非直接使用 `movementSmoothing` 变量。相反，我们传入 `1 - movementSmoothing`，以确保当我们增加 `movementSmoothing` 时，分数会变小，这意味着移动需要更长时间——每帧向目标移动的距离更少。考虑到变量名，这样做更合理：当你增加一个声称是平滑量的变量时，你期望值越高越平滑，而不是相反。

通过 `1 - movementSmoothing`，我们确保如果平滑度是 0.8f，我们会得到 1 - 0.8f，即 0.2f——一个较低的值，导致更多的平滑。换句话说，我们在将其传递给 Slerp 调用时，基本上“翻转”了该值，使其行为符合变量名所期望的那样。

至此，你可能已经明白为什么我们的 Range 属性将 `movementSmoothing` 的最大值设置为 0.99f 而不是 1。如果允许平滑度为 1，那么我们将传入 `1 - 1` 作为分数，结果为 0。这意味着摄像机将永远不会移动！通过将其最大值设为 0.99f，我们确保永远不会意外地破坏移动。如果你能预见到代码可能崩溃的情况，那么最好不要相信自己能记住这种可能性并在未来避免它——因为你很可能记不住。几个月后，你就会搞砸它。然后你会花两个小时，揪掉几撮头发，试图找出问题所在。当你意识到问题的原因时，你会恨不得踢自己一脚。

现在，你应该能够在游戏中测试方向键移动了。尝试通过 Inspector 调整平滑值，并注意其高低不同时的差异。非常高的值会使移动非常缓慢且带有滑动感，而非常低的值则会使移动迅速，但可能带来令人不快的突兀感。



## 鼠标拖拽

下一步是通过拖拽鼠标来实现摄像机移动。

将以下代码添加**到 MouseDragMovement 方法中**：

```
//如果按住鼠标右键，
if (Input.GetMouseButton(1))
{
//获取本帧的移动量：
Vector3 movement = new Vector3(-Input.GetAxis("Mouse X"), 0, -Input.GetAxis("Mouse Y")) * mouseDragSensitivity;
//如果有任何移动，
if (movement != Vector3.zero)
{
//...将其应用到 targetPosition：
targetPosition += movement;
}
}
```

这个首次使用的方法调用是：**“Input.GetMouseButton****”**。这是一个简单的方法，很像“Input.GetKey”。它检查某个鼠标按钮当前是否被按住。它使用一个整数值作为参数，用于标识要检查哪个鼠标按钮：

*   **0** 代表**鼠标左键**。

*   **1** 代表**鼠标右键**。

*   **2** 代表**鼠标中键**（在大多数鼠标上都可以按下进行点击）。

当鼠标右键被按住时，此方法返回 true，否则返回 false。同样，与“Input.GetKey”非常相似，还有一个版本用于检查鼠标按钮是否在本帧刚刚被按下：“Input.GetMouseButtonDown”。

然后我们声明一个名为“movement”的局部 Vector3。这里我们使用了另一个新的输入方法：**“****Input.GetAxis****”**。这是一种更通用的读取输入的方式，你提供一个字符串来标识你想要获取的输入类型。在我们的例子中，我们使用了“Mouse X”和“Mouse Y”。它们返回的是鼠标位置的所谓“增量”，意思是“本帧相对于上一帧位置移动了多少”。例如，如果用户在本帧没有左右移动鼠标，“Mouse X”返回 0。如果移动了，它会返回一个表示鼠标移动量的分数。

不过，这些值的作用方向与我们希望它们影响目标位置的方式相反：

*   **Mouse X** 在鼠标光标向**右**移动时为**正**，向**左**移动时为**负**。

*   **Mouse Y** 在鼠标光标向**上**移动时为**正**，向**下**移动时为**负**。

如果我们直接将其应用于目标位置的移动，会得到一个奇怪的结果：摄像机跟随鼠标光标的方向移动。这与你在这类游戏中拖拽摄像机时通常期望的工作方式相反。这有点违背“拖拽”的概念。

这就是为什么我们在每个“Input.GetAxis”调用前都加了“-”符号。它会翻转返回的值：如果增量为正，则变为负，反之亦然。换句话说，如果鼠标光标向右移动，摄像机向左移动，其他方向以此类推。

如果你想亲自验证，可以去掉“Input.GetAxis”调用前的“-”符号，然后尝试一下。你可能会觉得用鼠标移动摄像机时感觉完全不对劲。

我们创建的“movement”向量也正确地将鼠标轴映射到了我们希望摄像机移动的实际 3D 方向。请记住，我们在这里操作的是世界方向，而不是摄像机的局部方向。同样，Mouse Y 在游戏中实际上并不是“上下”移动，因为摄像机是向下看的。从摄像机的视角来看，要“向上”移动，我们实际上需要沿着世界方向向前移动。因此，当我们移动摄像机时，鼠标的 Y 轴移动需要对应 Z 轴，所以我们在创建“movement”向量时将其作为 Z 轴提供，并将 Y 轴设为 0，这样 Y 轴就不会发生移动——只有鼠标滚轮缩放会影响我们的 Y 轴。

创建向量后，我们将其乘以“mouseDragSensitivity”变量，这样我们就可以方便地调整鼠标为摄像机产生的移动量。由于它与这样一个变量绑定，我们以后可以实现让玩家自己设置该值的方法，例如通过游戏中的选项菜单。

之后，剩下的工作就是假设有移动发生，将移动量应用到“targetPosition”上。我们检查移动向量是否不等于“Vector3.zero”——这只是“new Vector3(0, 0, 0)”的简写——如果不等于，则直接将移动量加到目标位置上。

这就是使此功能工作所需的全部内容。你现在可以测试一下。注意改变灵敏度变量如何影响移动。

## 缩放

要实现缩放，我们需要检测鼠标滚轮滚动。我们可以使用 Input 的一个新成员来实现，名为 **“mouseScrollDelta”**。这是一个 Vector2，与 Vector3 类似，但它只有 X 和 Y 轴——没有 Z 轴。X 轴对应鼠标滚轮向左或向右按压，某些鼠标支持此功能（但并非所有鼠标都支持）。如果滚轮向左拨动，值为 -1；如果向右拨动，值为 1。但我们不需要这个功能。我们需要的是 Y 轴：它测量本帧滚轮向上（正）或向下（负）滚动了多少。

与鼠标拖拽类似，该值与我们想要的移动不匹配。我们希望当鼠标滚轮向上滚动时，摄像机向下朝向舞台移动——这意味着我们需要减小 Y 轴位置。我们希望当滚轮向下滚动时，摄像机向上移动——增加 Y 轴位置。默认情况下，效果是相反的。同样，我们可以通过使用“-”符号反转或“翻转”Y 值来修复这个问题。

你将在以下代码中看到这一点，你需要将此代码写**入 Zooming 方法中**：

```
//获取滚轮增量 Y 值并翻转它：
float scrollDelta = -Input.mouseScrollDelta.y;
//如果有任何增量，
if (scrollDelta != 0)
{
//...将其应用到 Y 轴位置：
targetPosition.y += scrollDelta * scrollSensitivity;
}
```

与运算符相关的情况一样，如果我们从 Y 轴减去“scrollDelta”而不是加上它，将“+=”改为“-=”，也能达到同样的“翻转”效果。我们如何实现并不重要，只要确保它被完成即可！

有了这些，我们现在所有的移动选项都已启动并运行：方向键、右键鼠标拖拽以及使用滚轮进行缩放。所有这些都通过我们的边界变量进行了限制，确保玩家始终在舞台视野内，并且我们使用一些可配置的平滑处理来增加那种奢华的体验感。

## 总结

本章实现了玩家摄像机的移动功能，既练习了我们之前已经使用过的一些概念，也教给我们一些新技巧，主要与检测鼠标输入有关。以下是需要记住的要点：

*   **“Mathf.Clamp”** 方法接受三个数字参数（int 或 float）：要限制的值、最小值和最大值。它会返回该值，但会将其限制在永远不会低于最小值或高于最大值的范围内。

*   **“Input.GetMouseButton”** 方法在给定鼠标按钮在本帧被按住时返回 true。它接受一个 int 值来标识所查询的鼠标按钮：0 是鼠标左键，1 是鼠标右键，2 是鼠标中键。

*   **Input.GetAxis(“Mouse X”)** 返回本帧鼠标的 X 轴移动量：光标向**右**移动时为**正**，向**左**移动时为**负**。

*   **Input.GetAxis(“Mouse Y”)** 返回本帧鼠标的 Y 轴移动量：光标向**上**移动时为**正**，向**下**移动时为**负**。

*   **“Input.mouseScrollDelta”** 属性返回一个 Vector2（一个只有 X 和 Y 值的向量），表示本帧发生的鼠标滚动。**X 轴**代表**左右**移动，并非所有鼠标都支持；**Y 轴**代表**前后**滚动——所有鼠标滚轮都应支持的标准滚动。

解决了这些问题，我们就可以在接下来的章节中专注于炮塔、投射物和敌人的核心机制了。



