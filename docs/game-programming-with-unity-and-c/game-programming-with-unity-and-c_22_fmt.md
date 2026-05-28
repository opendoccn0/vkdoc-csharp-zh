# 19. 游荡危险物

在本章中，我们将实现一种名为“游荡者”的障碍物类型。它们看起来像我们在上一章中实现的“巡逻者”，但不会沿着设定的一系列点反复移动，而是被限制在一个矩形区域内，并会周期性地游荡到该区域内的一个新位置。我们可以在同一区域放置多个游荡者，它们会各自独立行动，每隔一段时间就寻找一个新的移动地点。我们将使用一点随机数生成功能，让它们在再次移动前等待一段介于最小和最大秒数之间的时间，我们可以在检视面板中配置这个时间范围。

为了避免因突然移动而以令人沮丧的方式杀死玩家，我们将让游荡者先转向它们下一步要移动的方向，稍作等待，然后再移动。这给了玩家一点反应时间。

## 漫游区域

漫游者脚本将用于创建限定在盒子内的障碍物，它们会在盒子内随机选择一个新的目标点并移动过去。当它们选择新目标点时，我们称之为**重新定位**。每次重新定位时，它们会转向新目标点，等待一段时间，然后开始移动。一旦到达目标点，它们就会站在原地，等待下一次重新定位。

与往常一样，它们会使用危险脚本在接触时消灭玩家。

首先，我们需要定义它们被限制在其中的盒子。

我们将创建一个脚本来模拟这些盒子之一，称为漫游区域。继续创建一个名为 `WanderRegion` 的新脚本，同时再创建一个 `Wanderer` 脚本。`Wanderer` 是附着在障碍物本身上的脚本，负责移动并充当危险源。

先打开 `WanderRegion`，让我们开始编写它。

`WanderRegion` 做两件事：

*   定义一个矩形空间，`Wanderer` 将附着到该空间上，并为它们提供一种在该空间内获取随机点的方法。

*   将所有 `Wanderer` 障碍物作为其子对象包含在内。在 `Start` 方法中，它会找到所有这些子对象，并为它们提供对自身（区域）的引用。`Wanderer` 将在需要重新定位时使用此引用来获取新目标点。

为了可视化这个区域，并了解其大小以便在其中找到点，我们将使用一个扁平立方体。我们不会给它添加碰撞器——它只是一个彩色立方体，几乎像地面上的一个平板，让玩家知道漫游区域的边界。这样，他们就能知道自己何时处于危险之中。

让我们先进行设置：

*   创建一个新的空游戏对象，并将其命名为 **“Wander Region”**。始终保持其 Y 位置为 0。

*   在 `Wander Region` 下添加一个立方体作为子对象，并将其命名为 **“Region”**。将其缩放设置为 `(25, .2, 25)`，并像往常一样，通过将其局部 Y 位置设置为 `0.1`（其缩放值的一半），使其很好地放置在地板上。

*   将 `Region` 的局部 X 和 Z 位置设置为 `0`。

*   在检查器中，从 `Region` 上移除 `Box Collider` 组件。通过右键单击其标题（显示 `Box Collider` 的位置）并单击“Remove Component”来完成此操作。

*   我将创建一个名为“Wander Region”的材质，使用十六进制值 `6C9179` 的深绿色，并将其应用于 `Region` 立方体。

现在我们有了一个颜色与地板略有不同的立方体。由于它没有碰撞器，任何经过它的物体都会穿过它。它只是用来指示区域，我们还将使用其局部缩放来在区域内查找随机点。

最后，你的漫游区域应该看起来像图 19-1 所示。没什么好看的，对吧？

![](img/486227_2_En_19_Fig1_HTML.jpg)

一个双色漫游区域的示意图。外部区域是较浅色调的矩形。内部漫游区域是较深色调的梯形。

图 19-1

我们的漫游区域

让我们开始编写代码——将其放在 `WanderRegion` 脚本类中：

```
[Header("References")]
public Transform region;

public Vector3 GetRandomPointWithin()
{
    float x = transform.position.x + Random.Range(region.localScale.x * -.5f, region.localScale.x * .5f);
    float z = transform.position.z + Random.Range(region.localScale.z * -.5f, region.localScale.z * .5f);
    return new Vector3(x, 0, z);
}

void Awake()
{
    //获取我们子对象中的所有 Wanderer 脚本：
    var wanderers = gameObject.GetComponentsInChildren<Wanderer>();
    //遍历 Wanderer：
    for (int i = 0; i < wanderers.Length; i++)
    {
        //将它们的 .region 引用设置为 'this' 脚本实例：
        wanderers[i].region = this;
    }
}
```

我们从熟悉的“References”标题开始，只有一个微不足道的变量：对我们 `Region` 立方体 `Transform` 的引用。

然后，我们声明了 `GetRandomPointWithin` 方法。这个方法将由 `Wanderer` 调用。它使用随机数生成来获取盒子内的某个点。

我们用来生成随机数的方法叫做 `Random.Range`。

这很简单：给它一个最小值和一个最大值。它会返回两者之间的某个随机值。

我们引用 `Region` 立方体的 `Transform`，并使用 `.localScale` 成员，它将返回我们在检查器中查看 `Region` 缩放时看到的值。这就是我们希望包含 `Wanderer` 的区域大小。由于 `Region` 以 `Wanderer` 为中心，我们使用负半缩放和正半缩放之间的随机值，并将其加到我们自己的位置上。这样我们就得到了 `Region` 立方体内的任意一点。

我们只关心 X 和 Z 轴，因为 `Wanderer` 在整个游戏过程中应保持 Y 位置为 0（就像几乎所有其他物体一样）。这就是为什么在返回点时，我们创建一个新的 `Vector3`，传入 X 和 Z 值，但 Y 值设为 0。

关于这一点有一个注意事项：它不支持旋转我们的 `Region`。如果你旋转 `Region`，`Wanderer` 仍然会前往以 `Wanderer Region` 为中心的矩形内的随机点。有一些方法可以解决这个问题，但为了避免事情过于复杂，我们就不深入讨论了。只需记住保持你的 `Region` 旋转为 `(0, 0, 0)`；否则，你的 `Wanderer` 有时会走到盒子外面。

继续看 `Awake` 事件，我们在上一章刚刚学习了数组和 `GetComponentsInChildren` 方法，所以我们编写的 `Start` 方法相当熟悉。回想一下，“this”关键字可用于引用代码正在运行的对象实例——在本例中，是 `WanderRegion` 实例。因此，我们实际上所做的就是通过引用它们的 `Wanderer` 脚本，找到所有作为 `Region` 子对象的 `Wanderer`，遍历这些脚本实例，并为每个实例提供对此 `WanderRegion` 的引用。

我们实际上还没有在 `Wanderer` 脚本中声明 `.region` 变量，所以编译器会报错。没关系。我们稍后会声明它。

我们在 `void Awake()` 中执行此操作，因为正如我们之前所学，`Awake` 发生在 `Start` 之前。这样，我们可以预期当调用 `Wanderer` 自己的 `Start` 方法时，它们的 `.region` 已经设置好了。这是因为我们将在 `Wanderer` 的 `Start` 方法中告诉它们设置一个新目标，你将在后续内容中看到。

现在我们已经设置好了 `WanderRegion` 脚本，是时候将其放在 `Wander Region` 游戏对象上，设置其对 `Region` 的引用，然后为其创建预制体，这样我们就可以随时在场景中放置一个新的 `Wander Region`。

## 漫游者设置

在编写脚本之前，让我们先设置好 `Wanderer` 游戏对象。

`Wanderer` 的层级结构将与 `Patroller` 非常相似。我们也将使用相同的模型。按照以下步骤设置你的 `Wanderer`：

*   创建一个名为 **“Wanderer”** 的空游戏对象。

*   附加一个 `Hazard` 脚本和一个运动学刚体。

*   从上一章制作的 `Patroller` 中复制粘贴 `Model Base` 及其子对象 `Model Top`。将 `Model Base` 设为 `Wanderer` 的子对象，并将其局部位置设置为 `(0, 1.5, 0)`。保持其缩放不变。如果你删除了 `Patroller`，只需在场景中放置一个预制体实例，然后从中复制 `Model Base`。

*   `Model Base` 的 `Box Collider` 组件上应已勾选 **Is Trigger**，如果没有，请确保勾选。

*   确保 `Wanderer` 及其所有子对象都在 **Hazard** 层中。

`Wanderer` 也需要是其所属 `Wander Region` 的子对象，所以不要忘记将其拖入其中。

## 漫游者脚本

我们已经拖延了足够久——是时候处理这个像漫游障碍物一样的脚本了。

让我们详细说明它们在编程层面上的行为。

在任何给定时刻，漫游者将处于空闲、旋转或移动三种状态之一：

*   在`空闲`状态下，它们只是站在原地等待。

*   在`旋转`状态下，它们不会移动，而是转向下一个目标位置。完成旋转后，它们会额外等待一段时间，让玩家有时间对最终旋转做出反应。然后，它们开始移动。

*   在`移动`状态下，它们朝着目标点（此时它们将正对着该点）移动，直到到达目标点，然后停下并再次进入空闲状态。

我们之前使用过枚举，例如用于输入检测的`KeyCode`、用于投射物脚本中`Translate`方法的`"Space.Local"`，以及上一章中用于隐藏巡逻点的`HideFlags`。现在，我们将声明自己的枚举，并用它来处理状态，赋予它我们之前列出的那三种状态。

这是一种常见的做法，用于处理需要在不同“模式”之间切换的对象，这些模式对应不同的行为。在我们的`Update`方法中，我们将使用“state”的当前值来决定漫游者在任何给定时刻应该做什么。

让我们开始吧，在`Wanderer`脚本类中声明我们的变量：

```csharp
private enum State
{
Idle,
Rotating,
Moving
}
private State state = State.Idle;
[HideInInspector] public WanderRegion region;
[Header("References")]
public Transform trans;
public Transform modelTrans;
[Header("Stats")]
public float movespeed = 18;
[Tooltip("重新定位前的最小等待时间。")]
public float minRetargetInterval = 4.4f;
[Tooltip("重新定位前的最大等待时间。")]
public float maxRetargetInterval = 6.2f;
[Tooltip("定位后旋转所花费的时间（秒），在开始移动之前。")]
public float rotationTime = .6f;
[Tooltip("旋转完成后到开始移动前的等待时间（秒）。")]
public float postRotationWaitTime = .3f;
private Vector3 currentTarget; //我们当前定位的目标位置
private Quaternion initialRotation; //我们首次重新定位时的旋转
private Quaternion targetRotation; //我们旨在达到的旋转
private float rotationStartTime; //开始旋转时的 Time.time
```

如你所见，我们使用`enum`关键字、枚举名称以及一个代码块来声明枚举，代码块中包含一个简单的、以逗号分隔的枚举条目列表。最后一个条目末尾不需要逗号。

由于`State`是在脚本类内部声明的私有枚举，我们只能从这个脚本类中访问它。因此，无需将其命名为“WandererState”或更具体的名称——我们知道这个类是唯一会使用它的类。

在枚举之后，以及一个用于存储枚举实例的变量之后，我们声明了`region`变量，我们的`WanderRegion`已经在尝试引用它了。这意味着，我们终于可以摆脱那个告诉我们变量不存在的编译器错误了。

我们需要这个变量是公共的，以便`WanderRegion`可以为我们设置它，但我们也不希望它通过Inspector设置——在`Wanderer`脚本中检测它们的全部意义就在于避免这种需要。因此，我们使用了在第10章中简要了解的`HideInInspector`特性。它正如其名：它使我们能够拥有不被序列化的公共变量（你会记得，*序列化*的变量会在Inspector中显示并可编辑）。这样，我们可以确保永远不会在Inspector中看到该字段并自行设置它，从而忘记我们的`Wanderer`会为我们设置它。

至此，“trans”、“modelTrans”和“movespeed”应该不言自明了。

重新定位间隔被定义为最小值和最大值的浮点数。我们将使用`Random.Range`来获取两者之间的一个时间，并使用`Invoke`在该时间后触发一次重新定位。

旋转时间将仅用于测量朝向目标点旋转的时段。

`postRotationWaitTime`是旋转完成后开始移动所需的时间。因此，一旦重新定位开始，在障碍物实际移动之前，需要经过这两个值的总和。

私有变量在其注释中已基本解释清楚，我们将在使用它们时进一步详细说明。每当发生重新定位时，这些变量中的每一个都会被重新设置；它们都存储着我们正确执行重新定位所需的数据。

### 处理状态

剩下的部分会有点意思。我们将使用方法调用和状态变化来创建一个在空闲、旋转和移动之间循环的循环。

首先，让我们在`Wanderer`脚本中，就在变量下方声明一些方法：

```csharp
void Retarget()
{
//将当前目标设置为区域内的一个新随机点：
currentTarget = region.GetRandomPointWithin();
//标记初始旋转：
initialRotation = modelTrans.rotation;
//标记看向目标所需的旋转：
targetRotation = Quaternion.LookRotation((currentTarget - trans.position).normalized);
//开始旋转：
state = State.Rotating;
rotationStartTime = Time.time;
//在旋转结束后 'postRotationWaitTime' 秒后开始移动：
Invoke("BeginMoving", rotationTime + postRotationWaitTime);
}
void BeginMoving()
{
//确保我们正对着 targetRotation：
modelTrans.rotation = targetRotation;
//将状态设置为 Moving：
state = State.Moving;
}
```

在这里，我们声明了一个`Retarget`方法来处理新目标的分配。在方法内部，我们调用了在`WanderRegion`脚本中声明的方法来获取一个新的随机点，并将其赋值给我们的私有变量`currentTarget`。我们保存当前的旋转，并使用与上一章相同的`(to – from).normalized`公式来获取从当前位置到目标位置的方向，然后将其传入方便的`Quaternion.LookRotation`方法，将其从`Vector3`方向转换为`Quaternion`旋转。这将是我们目标旋转，我们将在`rotationTime`期间达到它。

为了启动旋转，我们标记了开始时间，并将状态设置为`Rotating`。现在我们的状态是`Rotating`，我们将不再移动；我们将静止不动，转向下一个点（我们接下来将实现这一点）。

之后，我们调用就在此方法下方声明的方法，名为`BeginMoving`。它将在`rotationTime`和`postRotationWaitTime`都经过后发生。

`BeginMoving`方法只有几行代码：将状态设置为`Moving`，并确保我们精确地指向目标旋转，以防在帧间时间较长的不稳定情况下出现问题。

有了这些，我们只需要确保在`Start()`方法中启动这个过程。我们只需要调用`Retarget()`：

```csharp
void Start()
{
//在开始时，立即调用 Retarget()。
Retarget();
}
```

### 响应状态变化

现在我们只需要逐帧逻辑，根据“state”的当前值来移动或旋转漫游者。为此，我们需要一个`Update`方法：

```
void Update()
{
    if (state == State.Moving)
    {
        //按增量向目标移动：
        trans.position = Vector3.MoveTowards(trans.position, currentTarget, movespeed * Time.deltaTime);
        //到达目标点后变为空闲状态，并调用下一次重设目标：
        if (trans.position == currentTarget)
        {
            state = State.Idle;
            Invoke("Retarget", Random.Range(minRetargetInterval, maxRetargetInterval));
        }
    }
    else if (state == State.Rotating)
    {
        //测量到目前为止旋转所花费的时间（秒）：
        float timeSpentRotating = Time.time - rotationStartTime;
        //从初始旋转向目标旋转进行插值：
        modelTrans.rotation = Quaternion.Slerp(initialRotation, targetRotation, timeSpentRotating / rotationTime);
    }
}
```

既然你现在已经是编程专家了，移动部分已是老生常谈。我们在上一章对巡逻者做了同样的事情：使用`Vector3.MoveTowards`以每秒`movespeed`的速度（第三个参数）将根变换（第一个参数）移向目标点（第二个参数）。

之后，我们通过变为空闲状态来确保到达目标点后停止移动——同样，`MoveTowards`不会超出目标点，但既然知道已经到达，我们不妨省去一些不必要的计算，停止调用它。同时，我们利用这个时机再次调用`Retarget`方法。我们使用`Random.Range`在重设目标间隔内获取一个随机时间。

模型的旋转则有所不同——值得注意的是，我们使用`Slerp`的方式与之前不同。

回想一下，`Slerp`接受一个旋转，将其向另一个旋转移动两者差值的一部分，并返回结果。

示例如下：

*   如果该部分为 0，则没有变化，因此我们直接返回第一个旋转。

*   如果该部分为 0.5，则返回两个旋转之间的中间旋转。

*   如果设为 1，则旋转完全移动到目标，因此我们直接返回目标旋转（第二个参数）。

到目前为止，我们只使用过这种方式：将某个变换的**当前**旋转作为第一个参数传入，然后通过`Slerp`将其向目标旋转插值，以获得比每秒使用固定旋转值或直接跳转旋转更平滑的旋转效果。

但这并非唯一的方法。我们正在制作游戏，希望以一种更有趣的方式实现这种机制。我们让漫游者向目标旋转，以确保玩家能看到这一过程，从而对旋转做出反应并避开。因此，我们希望旋转在固定时间内一致地完成。我们之前使用的方法并不能真正实现这一点。

为了解决这个问题，我们每次调用`Slerp`方法时都使用相同的两个旋转，并持续将结果应用到变换上。之前，我们将当前旋转向目标旋转进行`Slerp`插值。在每一帧中，当前旋转都更接近目标旋转，因此随着时间的推移，实际旋转的量会越来越小。现在，我们改为记录漫游者开始旋转时的初始旋转，然后将这个初始旋转向目标旋转进行`Slerp`插值。

棘手之处在于确定作为第三个参数传入的部分。我们之前已经设置了所需的变量。我们知道旋转所需的时间（`rotationTime`）以及旋转开始的时间（`rotationStartTime`）。

因此，我们希望传入`Slerp`的部分在开始旋转时为 0，然后在旋转持续时间内上升到 1。换句话说，从初始旋转开始，在持续时间内变化到目标旋转。

我们通过获取“到目前为止旋转所花费的时间”来实现这一点。这其实就是“当前时间 - 开始时间”。例如，如果我们在 16.2 开始，当前时间是 16.6，那么到目前为止旋转花费了 16.6 - 16.2 = 0.4 秒。

然后，我们只需将其转换为总时间的一部分（0 到 1 之间的值）。

每当需要问“值 X 是值 Y 的几分之几？”时，只需计算`X / Y`。用一个更易懂的例子来说，假设我们在编写一个 RPG 游戏，想知道玩家角色的当前生命值占最大生命值的百分比。

要得到这个值，只需计算`currentHealth / maxHealth`。这是一个分数，即 0 到 1 之间的值，但你可以轻松地将其转换为百分比：乘以 100，然后在末尾加上 % 符号。

我们在这里做的几乎是同样的事情。我们将“到目前为止的旋转时间”除以“期望的总旋转时间”，从而将其转换为一个从 0 开始并在`rotationTime`内上升到 1 的值。

这就涵盖了所有内容——现在我们应该拥有可运行的漫游者了。我们只需设置脚本即可。

将`Wanderer`脚本附加到根漫游者游戏对象上，像往常一样设置其`trans`，并将`modelTrans`设置为模型基座的变换。

确保漫游者是漫游区域的子对象，且该区域有足够大的盒子供其活动，然后点击播放，观察它的行动。

一如既往，别忘了**将你的漫游者制作成预制件**，以便将来放置更多。

## 总结

本章让另一种新障碍动了起来。我们学习了一些基本的随机数生成方法，以及利用`Quaternion.Slerp`方法的新方式。我们还创建了自己的枚举。

*   `Random.Range`方法接受两个`int`或`float`参数，并返回两者之间的一个随机值。**如果你传入两个`int`值作为参数**，请注意第二个参数（最大值）是*排他*的——它永远不会被返回。如果这不是你想要的，只需将其加 1 即可。

*   当需要确定自某个事件发生以来经过的时间时，可以在事件首次发生时将一个`float`变量设置为`Time.time`。之后，使用`Time.time - floatVariable`来获取自事件发生以来经过的时间（以秒为单位）。

*   要计算`float`值`X`是`float`值`Y`的几分之几，只需计算`X / Y`。如果`X`是`Y`的一半，则返回 0.5；如果`X`是`Y`的 75%，则返回 0.75，以此类推。