# 20. 冲刺

为了让玩家的移动更有趣，我们将实现一个选项，让玩家能够快速“冲刺”到他们移动的方向——或者更具体地说，是他们用移动键按下的方向。例如，如果他们同时按住 W 和 D，就会向右前方对角线冲刺。

冲刺时，玩家将停止正常移动，转而由冲刺移动控制。冲刺完成后，我们将控制权交还给正常移动，并将移动速度设置为冲刺方向的满速。这样，冲刺结束后他们会继续沿冲刺方向移动，而不是立即停止。如果他们不再按住任何移动键，动量会像往常一样平滑衰减。



## 冲刺变量

让我们设置变量来开始实现冲刺功能。请将这些变量写在 **Player 脚本中现有变量的下方**：

```
//冲刺
[Header("Dashing")]
[Tooltip("执行冲刺时移动的总单位数。")]
public float dashDistance = 17;
[Tooltip("执行冲刺所需的时间，以秒为单位。")]
public float dashTime = .15f;
[Tooltip("冲刺结束后再次使用前所需的冷却时间。")]
public float dashCooldown = 1.8f;
private bool CanDashNow
{
get
{
return Time.time > dashBeginTime + dashTime + dashCooldown;
}
}
private bool IsDashing
{
get
{
return Time.time < dashBeginTime + dashTime;
}
}
private Vector3 dashDirection;
private float dashBeginTime = Mathf.NegativeInfinity;
```

如你所见，我们实际上只需要在 Inspector 中暴露的变量是冲刺距离、冲刺时间和冲刺冷却时间。冲刺将在 **“dashTime”** 秒内沿移动方向移动 **“dashDistance”** 个单位。冲刺结束后，在 **“dashCooldown”** 秒内无法再次冲刺。

在公共变量下方，我们有一些有用的属性，可以将数学计算分解为通俗易懂的语言：

*   **CanDashNow** 用于判断冲刺是否处于冷却状态。每次冲刺时，我们会将私有浮点变量 **“dashBeginTime”** 设置为当前的 **“Time.time”**。为了检查当前是否可以冲刺，我们只需检查当前的 **“Time.time”** 是否大于开始冲刺的时间加上冲刺冷却时间，并且我们也将冲刺时间本身考虑在内，这样冷却时间会在冲刺结束后才开始计算。

*   **IsDashing** 如果当前正在冲刺则返回 true，否则返回 false。这是通过检查当前的 “Time.time” 是否小于冲刺开始时的 “Time.time” 加上冲刺时间本身来实现的。一旦 “Time.time” 超过这个值，冲刺就会自动停止，因为这个属性不再返回 true。这意味着我们开始冲刺所需要做的只是设置冲刺开始时间。这是一种简洁优雅的处理方式，而不是声明一个布尔变量并在冲刺开始和结束时手动将其设置为 true 或 false。

然后我们有 **“dashDirection”** —— 我们当前冲刺的方向，每次冲刺开始时都会重新设置它 —— 以及前面提到的 **“dashBeginTime”**，它默认被设置为 **“Mathf.NegativeInfinity”**。这是一个内置的快捷方式，用于获取可能的最小数值。

这只是一个安全措施：如果我们在游戏开始时简单地将 “dashBeginTime” 设置为 0，那么从技术上讲，游戏一开始我们就会执行一次冲刺。通过将开始时间设置为一个非常低的值，我们确保即使（由于某种原因）我们有一个持续时间极长的冲刺，也不会在游戏开始时立即进行冲刺。

实际上，我们可能用类似 -5（负五）这样的值也能应付过去，因为什么时候我们会有一个持续五秒或更长时间的冲刺呢？但是，嘿，安全总比后悔好，而且现在你知道了 Mathf 类中存在这个静态变量。它还有一个对应的正值 **“Mathf.Infinity”**，如果你需要一个无限大的数值的话。

至于冲刺方向，它的 X 轴和 Z 轴将被设置为 0、1 或 -1。当我们移动时，我们会将每秒移动量乘以这个方向。例如，如果我们只按住 D 键或右箭头键，“dashDirection” 将是 (1, 0, 0)。将其乘以一个浮点值只是一种简单的方法，可以将移动仅应用于相应的轴：另外两个轴是 0，因此不会发生移动。

如果我们按住 D 和 W，则会得到 (1, 0, 1)，同时将移动应用于 Z 轴，以此类推，适用于使用 WASD/方向键可以移动的所有不同方向。

## 冲刺方法

冲刺方法将很像我们的移动方法。它将处理所有与冲刺相关的逻辑，并将其封装在一个单独的私有方法中，该方法会在我们的 Update 方法中被调用。我们将把它声明在我们之前创建的移动方法下方。

逻辑将相当简单：

*   如果我们没有在冲刺，我们将检查空格键是否被按下。如果是这样……
*   通过检查按下了哪些移动键来确定冲刺方向。如果没有按住任何移动键，我们根本不执行冲刺。如果至少按住了一个键，我们就执行冲刺。
*   如果我们正在冲刺，我们将简单地使用 CharacterController 沿着冲刺方向移动，就像我们正常移动时一样。由于 “IsDashing” 属性会在冲刺时间结束后自动开始返回 false，我们不必担心如何结束冲刺。

让我们开始编写代码。记住，这将在我们的 Update 方法中被调用。请将这个冲刺方法放在 **Player 脚本中的移动方法正下方**：

```
private void Dashing()
{
//如果我们现在没有在冲刺：
if (!IsDashing)
{
//如果冲刺不在冷却中，并且空格键被按下：
if (CanDashNow && Input.GetKey(KeyCode.Space))
{
//找到我们通过移动键按下的方向：
Vector3 movementDir = Vector3.zero;
//如果按住 W 或上箭头，将 z 设置为 1：
if (Input.GetKey(KeyCode.W) || Input.GetKey(KeyCode.UpArrow))
movementDir.z = 1;
//否则如果按住 S 或下箭头，将 z 设置为 -1：
else if (Input.GetKey(KeyCode.S) || Input.GetKey(KeyCode.DownArrow))
movementDir.z = -1;
//如果按住 D 或右箭头，将 x 设置为 1：
if (Input.GetKey(KeyCode.D) || Input.GetKey(KeyCode.RightArrow))
movementDir.x = 1;
//否则如果按住 A 或左箭头，将 x 设置为 -1：
else if (Input.GetKey(KeyCode.A) || Input.GetKey(KeyCode.LeftArrow))
movementDir.x = -1;
//如果至少按住了一个移动键：
if (movementDir.x != 0 || movementDir.z != 0)
{
//开始冲刺：
dashDirection = movementDir;
dashBeginTime = Time.time;
movementVelocity = dashDirection * movespeed;
modelTrans.forward = dashDirection;
}
}
}
else //如果我们正在冲刺
{
characterController.Move(dashDirection.normalized * (dashDistance / dashTime) * Time.deltaTime);
}
}
```

其中大部分内容可能不言自明，因为你现在已经是专家了，并且已经处理过其中的大部分内容。让我们过一遍，我会指出你可能感到困惑的特殊之处。

我们声明一个 Vector3，并根据当前按下的移动键设置其 X 和 Z 值。然后，只有在至少按住了一个移动键时，我们才继续执行冲刺。所有这些都发生在我们确保玩家现在可以冲刺（并且刚刚按下空格键尝试冲刺）的 “if” 语句中。

然后我们通过设置方向（与我们刚刚拼凑出的移动方向相同）并标记冲刺开始的时间来启动冲刺。现在开始时间已经设置好，“IsDashing” 将开始返回 true，直到冲刺结束，因为 “Time.time” 大于开始时间加上冲刺时间。

接下来，我们设置移动速度。这并不是让我们移动的原因，它只是为了确保一旦我们的冲刺结束，我们不会立即停下来。我们会继续朝冲刺的方向移动，并且如果按住移动键可以继续移动，或者如果没有按住任何移动键，我们会像正常移动时一样逐渐停下来。这保持了运动的平滑性。

下一行 “modelTrans.forward = dashDirection;” 是一个新概念。**“.forward”** 属性是 Transform 的一个成员，允许我们获取或设置 Transform 的前向方向。当设置时，我们传递给它一个 Vector3 方向，它会立即旋转 Transform，使其正面（其正 Z 轴）朝向该方向。



类似地，存在 **“.right”** 和 **“.up”** 的变体，用于设置 Transform 的右侧朝向和顶部朝向。反之，如果你想让底部、背面或左侧朝向特定方向，只需设置 **“.up”**、**“.forward”** 或 **“.right”**，但通过乘以 -1 来翻转你应用于该值的方向。也就是说，如果你想让左侧朝向某个方向，你只需让右侧朝向相反方向，对吧？这就是为什么只有 forward、right 和 up 这三个成员。

我们还有用于移动 CharacterController 的 **“else”** 部分，这与我们的常规移动非常相似。为了达到所需的距离，我们需要移动 **“dashDistance”** 除以 **“dashTime”** 的距离，并且一如既往地乘以 **“Time.deltaTime”** 以确保它每秒执行一次。

这里可能令人困惑的是 **“.normalized”** 成员的使用。我们之前见过它，比如在从一个点获取到另一个点的方向时。简单来说（别担心，我们会在后面的章节中更详细地解释），归一化向量就是“将其转换为一个方向”。它确保当你将一个 Vector3（你打算用作方向）乘以某个浮点值（例如 **“movespeed * Time.deltaTime”**）时，你每乘以 1 点就能得到 1 个单位的距离，而不会更多。

例如，如果你直接朝一个方向冲刺，比如向右，你会得到一个 **Vector3(1,0,0)** 作为你的方向。如果你朝右上方对角线冲刺，你会得到 **Vector3(1,0,1)**。当你将向量乘以移动量时，你是在同时向两个方向移动，这实际上会让你比只朝一个方向移动获得更远的距离。

归一化向量只是确保你从对角线冲刺中获得的距离与仅沿单个轴（正上、正下、正左或正右）冲刺获得的距离相同。

再次强调，我们将在最终的示例项目中深入探讨使用向量的具体细节，届时这些细节将直接应用，所以如果你对此还有更多疑问，不必过于担心。

## 最终润色

我们只需要再做几处修改就能完全实现冲刺功能。

首先，我们需要进入 **“private void Movement()”** 方法，并将所有移动代码包裹在一个 **“if (!IsDashing)”** 块中：

```
// 仅当不在冲刺状态时才移动：
if (!IsDashing)
{
//...其余移动代码放在这里
}
```

这可以防止在冲刺执行期间发生任何移动逻辑。

我们还需要在 Update 中添加 Dashing 方法的调用，使 Update 方法看起来像这样：

```
void Update()
{
Movement();
Dashing();
}
```

你会惊讶地发现，忘记这一步，然后测试代码，却纳闷为什么什么都没发生，是多么容易的事！

我们要添加的最后一个健壮性措施是确保我们一死亡，冲刺就立即结束。这样，如果我们把游戏的重生等待时间设置得很短，而冲刺持续时间很长，那么重生后冲刺就不会继续。

在 **“public void Die()”** 方法的 **“if (!dead)”** 块中的任意位置添加这一行：

```
dashBeginTime = Mathf.NegativeInfinity;
```

同样，我们将其设置为 **“Mathf.NegativeInfinity”** 而不是 0，只是为了更加保险。

这样应该就可以了。你现在可以在游戏中测试冲刺：只需按住任意移动键（至少需要一个键），然后按下空格键。

如果你愿意，你可以在 Inspector 中调整冲刺距离和时间，直到感觉满意为止。还记得我们在冲刺时移动 CharacterController 的代码吗？冲刺时每秒实际移动的距离是 **“dashDistance / dashTime”**。所以，如果你在调整时间和距离，并想将冲刺速度与你的移动速度进行比较，以确保你的冲刺比正常移动快得多，只需使用这个计算即可。

## 总结

本章为我们的玩家提供了一个额外的工具来躲避障碍物——快速冲刺。我们这个项目中玩家的移动现在已进入最终阶段，没有更多功能要添加了。

我们还学习了如何使用 Transform 的朝向属性 **“.up”**、**“.right”** 和 **“.forward”** 来将 Transform 的某一侧转向一个方向。

