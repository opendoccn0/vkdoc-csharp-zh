# 39. 墙壁跳跃

在上一章实现了玩家移动、重力和跳跃之后，我们将继续赋予玩家从附近墙壁上蹬踏以进行额外空中跳跃的能力。

设计墙壁跳跃机制有多种方式。你可能只允许玩家在与当前速度方向相反的方向上进行墙壁跳跃，以强化他们“蹬踏墙壁”并改变动量的概念。

我们的系统会稍微宽松一些。我们只需检测玩家附近与墙壁的碰撞，如果检测到任何墙壁，就允许进行墙壁跳跃。如果玩家没有按下任何 WASD 移动键，墙壁跳跃将垂直向上；如果按下了移动键，则还会沿其按下的本地方向蹬踏。例如，假设附近有可跳跃的墙壁，按下 S 键将向后墙壁跳跃，按下 D 键将向玩家右侧墙壁跳跃，以此类推。

## 变量

首先，让我们声明与墙壁跳跃相关的变量。所有内容都将放在`Player`脚本中。在现有变量下方声明这些变量：

*   `wallJumpPower` 是墙壁跳跃发生时我们将应用于 X 轴和 Z 轴的速度。仅当跳跃指令首次发出时按下了任何 WASD 键时，才会应用此速度。

*   `wallJumpAir` 是向上的速度，无论是否按下 WASD 键，都会始终应用。

*   `wallDetectionRange` 表示玩家进行墙壁跳跃时，墙壁与玩家之间的最大检测距离。任何距离玩家超过此值的墙壁都不会被检测为可跳跃墙壁。

*   `wallJumpCooldown` 是应用于墙壁跳跃的短暂冷却时间，使玩家每 0.3 秒只能执行一次。这是一个公共变量，因此如果你想进一步限制玩家的移动，可以随时在检视面板中更改它。

*   `wallDetectionLayerMask` 将在我们检测玩家附近墙壁时使用。这些是玩家可以跳跃的层级。任何不在此遮罩中的层级上的碰撞器都不会被视为附近的墙壁。

*   `lastWallJumpTime` 将在我们执行墙壁跳跃时设置为当前的 `Time.time`。它将用于检查墙壁跳跃是否处于冷却状态。

*   `WallJumpIsOffCooldown` 是一个简写属性，用于检查墙壁跳跃是否已冷却完毕并可用（`true`），或者是否处于冷却状态且不可用（`false`）。

```
[Header("Wall Jumping")]
[Tooltip("墙壁跳跃提供的向外速度。")]
public float wallJumpPower = 40;
[Tooltip("墙壁跳跃提供的向上速度。")]
public float wallJumpAir = 56;
[Tooltip("玩家侧面可检测到墙壁进行墙壁跳跃的最大距离。")]
public float wallDetectionRange = 2.4f;
[Tooltip("墙壁跳跃的冷却时间，以秒为单位。")]
public float wallJumpCooldown = .3f;
[Tooltip("仅包含在此遮罩中的层级才会被视为可跳跃的墙壁。")]
public LayerMask wallDetectionLayerMask;
//我们上次执行墙壁跳跃时的 Time.time。
private float lastWallJumpTime;
//如果墙壁跳跃未处于冷却状态，则返回 true；如果处于冷却状态，则返回 false。
private bool WallJumpIsOffCooldown
{
    get
    {
        //当前时间必须大于上次墙壁跳跃时间加上墙壁跳跃冷却时间：
        return Time.time > lastWallJumpTime + wallJumpCooldown;
    }
}
```

编写完这些变量后，请务必保存脚本，并在检视面板中为你的 `Player` 设置层级遮罩。我们将其设置为仅包含 `Default` 层级，不包含其他任何层级。请记住，如果不这样做，层级遮罩将默认设置为“Nothing”，这意味着我们将无法从任何物体上进行墙壁跳跃。

在检视面板中，我们新的墙壁跳跃变量完成后将如图 39-1 所示。

![](img/486227_2_En_39_Fig1_HTML.jpg)

一张截图显示了墙壁跳跃下的一组设置。变量包括墙壁跳跃力量、墙壁跳跃空气、墙壁检测范围、墙壁跳跃冷却时间和墙壁检测层级遮罩。

图 39-1

检视面板中 `Player` 脚本的墙壁跳跃变量

## 检测墙壁

在允许执行蹬墙跳之前，我们需要知道附近是否有墙壁。为了检测附近是否有墙壁，我们将调用 `Physics.OverlapBox` 方法。该方法接收一些参数，用于在世界空间中定义一个不可见的盒子。它会检测是否有任何碰撞器位于此盒子内部或与其接触，将它们全部收集到一个 `Collider[]` 数组中，然后返回该数组。

我们在第二个项目中实现加农炮塔时，曾使用过一个类似的方法 `Physics.OverlapSphere`。这个方法与之类似，但它检测的是盒子形状的碰撞，而非球体形状。

我们只需要知道是否至少有一个碰撞器被返回。我们实际上不需要处理返回的数组，只需检查其 `Length` 成员是否大于 0。为此，我们可以定义一个 `WallIsNearby` 方法，该方法使用 `OverlapBox` 执行检测，如果返回的数组长度大于 0 则返回 `true`，否则返回 `false`。

如果处理得当，这可以在 `WallIsNearby` 方法中用一行代码完成，但你的第一反应可能是用多行代码来实现。我会给出几个代码示例，你暂时无需将其写入玩家脚本，仅用于演示要点。

以下代码示例展示了其中一种实现方式，为了暂时避免额外干扰，`OverlapBox` 调用的参数被省略了：

```
private bool WallIsNearby()
{
    Collider[] colliders = Physics.OverlapBox();
    if (colliders.Length > 0)
        return true;
    else
        return false;
}
```

相当简洁明了，对吧？将返回的数组存储在一个局部变量中，然后检查 `Length` 成员以决定返回 `true` 还是 `false`。这并非错误，只是用了比必要更多的代码行数。

以下是在该方法中用一行代码实现相同功能的方式：

```
private bool WallIsNearby()
{
    return Physics.OverlapBox().Length > 0;
}
```

如你所见，我们调用了 `OverlapBox`，但在访问返回的数组之前并没有将其存储在局部变量中。我们只是在 `OverlapBox` 方法调用的右括号 `)` 之后，直接访问返回的数组。通过这种方式，我们可以获取数组的 `Length` 成员，并使用 `>` 运算符得到一个布尔值：如果数组中有任何成员则为 `true`，否则为 `false`。

这样就得到了一个简单的表达式，可以直接返回，无需任何变量。

解决了这个问题后，让我们来编写实际的方法，包括用于定义 `OverlapBox` 的参数。为了让方法调用看起来更易读，我会将每个参数放在单独的一行代码中。

让我们在 `Player` 脚本中声明它，放在我们刚刚声明的所有蹬墙跳变量下方：

```
private bool WallIsNearby()
{
    return Physics.OverlapBox(
        trans.position + Vector3.up * (charController.height * .5f),
        Vector3.one * wallDetectionRange,
        modelHolder.rotation,
        wallDetectionLayerMask.value).Length > 0;
}
```

当方法调用有大量参数，或者参数庞大且难以处理时，你可能会看到这种写法。每个参数后面都带有逗号以与下一个参数分隔，但我们在逗号后还添加了换行符，将参数分散开来，使每个参数更易于阅读。

我们来逐一了解这些参数。

**第一个**参数是一个 `Vector3`，表示盒子**中心**的**世界位置**。我们从根 `Transform` 的位置开始，该位置位于地板水平面，即胶囊模型的底部。我们添加一个垂直向上的向量，其长度为 `CharacterController` 高度设置的一半，我们在 Inspector 中将该高度设置为 6。因此，盒子的中心实际上位于玩家高度的一半处。

**第二个**参数是盒子的**“半范围”**。这是一个 `Vector3`，表示盒子尺寸的一半。X 是宽度，Y 是高度，Z 是长度。它被指定为“半范围”而非盒子的完整尺寸。

对于这个参数，我们使用 `Vector3.one`，它是 `new Vector3(1, 1, 1)` 的简写形式。我们将其乘以 `wallDetectionRange`。这实际上等同于输入以下代码：

```
new Vector3(wallDetectionRange, wallDetectionRange, wallDetectionRange)
```

只是写法更简短一些。最终，这个参数表示盒子的每一侧距离中心都是 `wallDetectionRange`。因此，如果你从一侧测量到对侧，盒子的总尺寸是 `wallDetectionRange` 的两倍（这就是为什么它被称为“半范围”而不是“尺寸”）。

**第三个**参数是一个四元数，用于表示盒子的**旋转**。我们为盒子指定`Quaternion.identity`作为其旋转，这表示“无旋转”。它将沿着世界的前方向指向前方，就像你在场景中新建了一个立方体一样。

最后，**第四个**参数是我们的**层级遮罩**值，它让我们能够定义哪些层级构成可以蹬墙跳的墙壁。其工作原理与`Raycast`方法相同。

在`OverlapBox`调用之后，我们访问返回的数组并询问其`Length`是否大于0，如前所述。这意味着只要检测到至少一个碰撞器，我们的`WallIsNearby`方法就会返回`true`；如果没有检测到碰撞器，则返回`false`。

## 执行蹬墙跳

一切准备就绪后，让我们添加一个额外的方法来检测空格键是否被按下，并在条件满足时执行蹬墙跳。

我们将在之前声明的现有更新逻辑方法中，**在重力与跳跃之间**添加一个蹬墙跳方法：

```
void Movement() {...}
void VelocityLoss() {...}
void Gravity() {...}
void WallJumping()
{
    //如果处于空中且蹬墙跳未处于冷却状态：
    if (!grounded && WallJumpIsOffCooldown)
    {
        //如果按下空格键：
        if (Input.GetKeyDown(KeyCode.Space))
        {
            //确保附近有墙壁可供蹬踏：
            if (WallIsNearby())
            {
                //如果按下了任何移动键，通过将局部移动方向转换为世界空间，
                // 相对于模型持有者，并乘以蹬墙跳力度，来施加向外移动：
                if (localMovementDirection != Vector3.zero)
                    worldVelocity = modelHolder.TransformDirection(localMovementDirection) * wallJumpPower;
                //如果我们正在下落，所有向下的动量将被蹬墙跳的上升力取代：
                if (yVelocity <= 0)
                    yVelocity = wallJumpAir;
                //如果并非下落，则仅将蹬墙跳的上升力添加到现有速度上：
                else
                    yVelocity += wallJumpAir;
                //应用蹬墙跳冷却：
                lastWallJumpTime = Time.time;
            }
        }
    }
}
void Jumping() {...}
void ApplyVelocity() {...}
```

并且我们必须确保在`Update`方法中调用它。我们希望它在**跳跃方法之前**执行：

```
void Update()
{
    Movement();
    VelocityLoss();
    Gravity();
    WallJumping();
    Jumping();
    ApplyVelocity();
}
```

`WallJumping`方法中的前三个“if”块相当于“当处于空中且蹬墙跳未冷却，首次按下空格键，并且附近有墙壁时”。满足这些条件时，我们就执行蹬墙跳。

为了施加向外冲量，我们将局部移动方向（即按下了哪些WASD键）转换到世界空间，正如我们在上一章中学到的那样，然后将其乘以`wallJumpPower`。我们使用`=`运算符直接将`worldVelocity`设置为该值，而不是作为额外速度累加。这意味着如果你从墙上跳开，所有现有的向外速度都将被终止，并由蹬墙跳速度取代。

例如，这样玩家可以直接冲向一面墙，然后向相反方向蹬墙跳回。如果我们只是将蹬墙跳速度添加到世界速度上，那么尝试通过蹬墙跳向后移动的效果就不会那么好，因为它需要对抗现有的动量。两者很可能会相互抵消，除非你的`wallJumpPower`足够高。

如果你希望在发生蹬墙跳时保留现有的动量，你可以修改这行代码，使其包含当前世界速度的大小以及跳跃力度：

```
worldVelocity = modelHolder.TransformDirection(localMovementDirection) * (wallJumpPower + worldVelocity.magnitude);
```

这本质上是相同的，但不再是仅仅乘以`wallJumpPower`，而是乘以力度加上我们`worldVelocity`的当前大小。换句话说，无论速度之前移动得有多快，都会被加到蹬墙跳力度上，但所有速度都将沿着蹬墙跳的方向，而不是我们之前行进的方向。

如果你，比如说，被外力推动，这可以使蹬墙跳看起来更合理。与其让你所有的动量都被蹬墙跳力度取代（如果蹬墙跳力度小于你原有的动量，看起来会很别扭），不如让你现有的动量被重定向，并且蹬墙跳力度也作为额外速度添加进去。不过，通过这种方式在两堵墙之间来回蹬墙跳可能会“累积”大量速度，如果你高速飞向一堵墙，然后向相反方向蹬墙跳（现在速度甚至*更高*，因为`wallJumpPower`也被加进去了），看起来会相当别扭。

归根结底，这取决于你希望如何实现这个机制。就我们的目的而言，我将保留第一个示例，不涉及`worldVelocity.magnitude`。如果你认为第二种方式更有趣，那就继续替换那行代码吧。

在添加了向外速度之后，我们再添加上升速度。这有两种实现方式。如果我们正在下落，我们希望蹬墙跳抵消向下的动量，因此我们直接设置`yVelocity`而不是累加。这会覆盖我们已有的任何负速度。

否则，如果我们在上升过程中蹬墙跳，我们只需添加额外的上升速度，这样现有的上升动量得以保留，并且加上从“蹬离墙壁”获得的动量。

最后，我们设置上次执行蹬墙跳时的`Time.time`，这会通过我们的`WallJumpIsOffCooldown`属性自动使其进入冷却状态。

至此，你可以去测试新功能了。尝试创建一些立方体，让它们足够高，以便你可以跳上去并蹬墙跳开。你可以站在墙边，不按任何WASD键跳跃，在空中再次按下空格键，就会笔直向上。默认冷却时间足够短，你可以一直这样做，不断向上，直到越过任何高度的墙壁（不过，如果这种能力让你感到害怕，你可以提高冷却时间）。

你也可以将两个高立方体并排放置，然后在它们之间来回蹬墙跳。你可能想制作一些不同颜色的材质，应用到你的地板和立方体上，这样所有东西就不会混成一种颜色。

请记住，如果你忘记在Inspector中设置`wallDetectionLayerMask`变量，玩家周围的墙壁可能无法被检测到，从而阻止你执行蹬墙跳。同样，如果你没有更改玩家的层级，那么它可能仍然处于Default层级，导致玩家自身被视为墙壁，这样即使附近没有墙壁也能进行蹬墙跳。

## 总结

在本章中，我们学习了如何使用`Physics.OverlapBox`方法来检测盒状区域内的碰撞体。利用这一点，我们允许玩家在空中且附近有墙壁时按下空格键，从墙壁上蹬开以获得额外的空中跳跃，为移动增加了另一种选择，并使玩家能够轻松翻越墙壁。