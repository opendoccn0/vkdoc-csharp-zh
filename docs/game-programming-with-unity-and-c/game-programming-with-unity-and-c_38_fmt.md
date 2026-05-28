# 34. 更多炮塔类型

终于，是时候实现我们最后三种炮塔类型了：`加农炮塔`，为此我们需要实现一个弧形飞行的弹丸；`热板`，会出奇地简单；以及`路障`，甚至会更简单。

## 弧形弹道

我们的加农炮塔的弹丸在飞向目标时，会呈向下弯曲的轨迹。这算不上什么华丽的特效，但能为我们所谓的炮弹增添一丝重量感。

弹丸将利用其“速度”值来决定它在 X 轴和 Z 轴上（即从炮塔向外）飞向目标的速度。其 Y 轴将单独处理，遵循一条从生成位置（加农炮塔的炮管）到地面的曲线，其时间跨度与到达 X 轴和 Z 轴目标位置所需的时间相同。

让我们创建一个新的 `ArcingProjectile` 脚本，它将继承自 `Projectile`：

```csharp
public class ArcingProjectile : Projectile
{
    public Transform trans;
    [Tooltip("用于检测爆炸影响敌人的层级遮罩。")]
    public LayerMask enemyLayerMask;
    [Tooltip("爆炸半径。")]
    public float explosionRadius = 25;
    [Tooltip("曲线，应在 1 秒内从 0 值变化到 1 值。定义弹丸的轨迹。")]
    public AnimationCurve curve;
    //我们瞄准要移动到的位置。Y 值始终为 0。
    private Vector3 targetPosition;
    //我们生成时的位置。
    private Vector3 initialPosition;
    //从初始位置到目标位置的总距离，不包括 Y 轴。
    private float xzDistanceToTravel;
    //我们生成时的 Time.time。
    private float spawnTime;
    private float FractionOfDistanceTraveled
    {
        get
        {
            float timeSinceSpawn = Time.time - spawnTime;
            float timeToReachDestination = xzDistanceToTravel / speed;
            return timeSinceSpawn / timeToReachDestination;
        }
    }
}
```

注释和工具提示已经解释得很清楚了，我只说明一下新内容。

`AnimationCurve` 是一个内置类，它将模拟弹丸到达目标所经过的曲线。Unity 有一个特殊的小弹出编辑器，让我们可以在 Inspector 中使用可视化工具自行设置曲线。然后，我们可以在代码中引用我们的 `AnimationCurve`，并调用其 `Evaluate` 方法，传入一个浮点参数。该浮点数代表时间，范围从曲线的起点到终点，方法返回曲线在该点的值。稍后你会看到曲线的样子，我们也会更详细地讲解它的工作原理。我们将用它来模拟弹丸的弧形轨迹。

`FractionOfDistanceTraveled` 成员是一种简写方式，用于获取一个从 0 到 1 的值，表示我们到目前为止已经走完了到目标距离的多少。“timeSinceSpawn”是弹丸生成后经过的秒数。“timeToReachDestination”是我们需要行进的总距离（仅 X 轴和 Z 轴）除以每秒移动的单位数，结果就是到达目标位置所需的秒数。因此，我们用弹丸生成后经过的时间除以预计到达目的地所需的时间，这样在弹丸刚生成时得到值 0，到达目的地时上升到 1。

我们将重写 `Projectile` 基类中受保护的抽象方法 `OnSetup`。我们让 `Projectile` 在设置好其“speed”、“damage”和“targetEnemy”变量后调用此方法。我们将用它来设置我们将用于完成任务的私有变量：

```csharp
protected override void OnSetup()
{
    //将初始位置设置为我们当前的位置，目标位置设置为目标敌人的位置：
    initialPosition = trans.position;
    targetPosition = targetEnemy.trans.position;
    //确保目标位置的 Y 值始终为 0：
    targetPosition.y = 0;
    //计算我们在 X 轴和 Z 轴上需要行进的总距离：
    xzDistanceToTravel = Vector3.Distance(new Vector3(trans.position.x, targetPosition.y, trans.position.z), targetPosition);
    //记录我们生成时的 Time.time：
    spawnTime = Time.time;
}
```

为了设置 `xzDistanceToTravel`，我们使用了一个简单的 `Vector3.Distance` 调用，但由于我们不希望弹丸的 Y 位置参与计算，我们只是创建了一个新的 `Vector3`，赋予它来自 `Transform` 的 X 和 Z 值，但将其 Y 位置设为 0。由于 `targetPosition` 的 Y 值在此之前已设置为 0，我们知道它们在 Y 轴上是相等的，这意味着它不会影响它们之间的距离。

保存代码并前往 Unity 编辑器。让我们设置一个将承载该脚本的弹丸，并顺便看看这个 `AnimationCurve` 成员：

*   创建一个球体并将其命名为 `Cannon`。将其缩放设置为 (4, 4, 4)，并将其放入 `Projectile` 层级。
*   移除 `Sphere Collider` 组件，并添加一个 `ArcingProjectile` 脚本组件。将“trans”引用设置为 `Transform` 组件。对于 Enemy Layer Mask，**只**勾选 `Enemy` 层级，其他保持不勾选。
*   如果你愿意，可以为 `Cannon` 创建一个材质，但我将使用 `Arrow` 材质，使其颜色与我们的箭矢保持一致。

当你在 Inspector 中点击 `ArcingProjectile` 脚本中的“curve”字段时，会弹出一个曲线编辑器。在这个编辑器中，可以看到一个类似图表的图形，曲线将在这里绘制——尽管默认情况下根本没有曲线。编辑器底部的按钮是预设，点击它们可以用曲线填充图表。点击左起第三个预设，使你的曲线编辑器看起来像图 34-1。

![img/486227_2_En_34_Fig1_HTML.png](img/486227_2_En_34_Fig1_HTML.png)

一个曲线编辑器窗口的截图，底部有 5 个预设按钮。屏幕中央有一条亮色调的凹形递增曲线，背景中有坐标轴。

图 34-1

选择了第三个预设的曲线编辑器

水平轴（从左到右）代表**时间**，垂直轴（从上到下）代表**值**。每个轴底部都有数字值，显示该点在轴上的时间或值。

左下角是 0 值和 0 时间。右上角是 1 值和 1 时间。

要使用曲线，我们只需传入一个时间，然后得到该时间对应的值。用人话来说，这相当于把你的手指放在底部轴上的某个位置，比如 0.5 标记处（曲线的一半位置）。然后，手指向上移动，直到碰到曲线的绿线。之后，手指再水平向左移动，直到碰到垂直轴。无论该点的值是多少，那就是你的结果。

这就是 `AnimationCurve.Evaluate` 方法的作用：我们给它一个浮点参数作为时间，它返回对应的值。

不过，“时间”不必是 1 秒——通过使用我们的 `FractionOfDistanceTraveled` 属性，我们根据实际速度和到目的地的距离，在到达目的地的整个过程中，轻松地实现了从 0（曲线左侧）到 1（曲线右侧）的过渡。

`AnimationCurve` 不仅仅有底部预设中那些相对简单的曲线——你还可以通过添加**关键帧**来制作更复杂的曲线。在曲线编辑器中，在曲线附近某处右键单击，选择“Add Key”，即可在该位置曲线内添加一个额外的点。你可以拖动这些关键帧中的任何一个，曲线将按从左到右的顺序依次穿过每个关键帧。每个关键帧还有两个**切线**从它伸出，当通过点击选中关键帧时，这些切线是可见的。你可以像拖动关键帧一样，通过点击并拖动它们来移动它们，但它们附着在关键帧上，并影响曲线在关键帧两侧的斜率，从而让你拥有更多控制权。

您可以右键点击关键帧进行删除，通过浮点数输入框显式编辑其时间和数值，甚至改变关键帧及其切线的工作方式。利用多个关键帧和设置，您可以创建更具体的曲线来匹配任何使用场景——图 34-2 展示了一个较为复杂的曲线示例。

![img/486227_2_En_34_Fig2_HTML.jpg](img/486227_2_En_34_Fig2_HTML.jpg)

一张曲线编辑器窗口的截图，底部有 5 个预设按钮。屏幕中央是一条亮色递增曲线，背景中带有坐标轴。曲线在起点和终点之间波动，并在波动过程中标注了 3 个中间点。

图 34-2

一条包含多个关键帧的曲线，形成更复杂的线条

不过，这并非我们追求的效果——我只是想让您了解 `AnimationCurve` 能实现什么。我们在图 34-1 中选择的第三个预设，正是我们曲线所需的形态。我们将使用 `Evaluate` 的返回值作为插值比例，对投射物的 Y 值进行 `Slerp` 插值，使其朝向目标位置的 Y 值（即地面高度 0）。该值将从 0（曲线左下角）开始，随时间推移逐渐升至 1。

好的，分配好曲线后，请将 `Cannon` 制作为预制体并从场景中移除。现在，让我们为 `ArcingProjectile` 声明 `Update` 方法，并具体了解这个 `Slerp` 调用如何运作：

```
void Update()
{
    //首先，沿 X 轴和 Z 轴移动。
    //获取当前位置并将 Y 轴归零：
    Vector3 currentPosition = trans.position;
    currentPosition.y = 0;
    //以每秒'speed'的速度将当前位置移向目标位置：
    currentPosition = Vector3.MoveTowards(currentPosition, targetPosition, speed * Time.deltaTime);
    //现在设置 currentPosition 的 Y 轴：
    currentPosition.y = Mathf.Lerp(initialPosition.y, targetPosition.y, curve.Evaluate(FractionOfDistanceTraveled));
    //将位置应用到我们的 Transform 上：
    trans.position = currentPosition;
    //如果到达目标位置则爆炸：
    if (currentPosition == targetPosition)
        Explode();
}
```

首先，我们将 `Transform` 的位置存入一个新的 `Vector3`。修改完成后，再将该值赋回 `Transform`。我们将 Y 轴位置设为 0，然后使用 `MoveTowards` 仅沿 X 轴和 Z 轴向目标位置移动。

接着处理 Y 轴。在每一帧中，我们将 Y 轴位置设置为 `Slerp` 调用的结果：从初始 Y 位置（首次生成时）开始，向目标 Y 位置（地面）移动。因此，我们希望插值比例（第三个参数）从 0（当前位置）开始，并在到达目标位置的过程中升至 1（地面位置）。但如果直接传入 `FractionOfDistanceTraveled`，曲线将不会弯曲，而是形成一条直线。因此，我们将该值传入 `curve.Evaluate` 方法。随着时间从 0 到 1 覆盖投射物的整个路径，效果完美呈现：曲线以独特方式将 `Slerp` 值从 0 提升至 1。

但在测试之前，我们需要声明 `Explode` 方法，用于对半径范围内的敌人造成伤害：

```
private void Explode()
{
    //获取爆炸半径内的敌人碰撞体：
    Collider[] enemyColliders = Physics.OverlapSphere(trans.position, explosionRadius, enemyLayerMask.value);
    //遍历敌人碰撞体：
    for (int i = 0; i < enemyColliders.Length; i++)
    {
        Enemy enemy = enemyColliders[i].GetComponent<Enemy>();
        //如果找到 Enemy 组件：
        if (enemy != null)
        {
            float distToEnemy = Vector3.Distance(trans.position, enemy.trans.position);
            float damageToDeal = damage * (1 - Mathf.Clamp(distToEnemy / explosionRadius, 0f, 1f));
            enemy.TakeDamage(damageToDeal);
        }
    }
    Destroy(gameObject);
}
```

这里我们使用了一个新方法：`Physics.OverlapSphere`。该方法用于检测球体范围内的碰撞体：第一个参数指定球心位置，第二个参数指定半径大小，第三个参数使用层级遮罩——我们在此处使用 `enemyLayerMask` 确保只检测 `Enemy` 实例。它返回一个包含所有被球体触碰到的碰撞体的数组。

然后我们遍历这些碰撞体，获取其 `Enemy` 脚本组件，并计算投射物到敌人的距离。利用该距离，我们可以计算出一个 0 到 1 之间的值，表示敌人距离爆炸中心有多远：0 表示正好在投射物中心，1 表示在爆炸边缘。这其实就是 `distToEnemy / explosionRadius`。

然而，我们希望中心位置的敌人承受全额伤害，距离越远伤害越低，因此需要通过 `1 - 该值` 来“翻转”数值。这样就得到了伤害乘数。为安全起见，我们使用 `Mathf.Clamp` 将数值限制在 0 到 1 之间——因为我们处理的是敌人的中心点，如果其碰撞体仅边缘被波及，实际距离可能超出 `radius` 变量。这个 `Clamp` 调用正是为了处理这些特殊情况。

接着，我们使用最初编写基础 `Enemy` 类时声明的 `TakeDamage` 方法对敌人造成伤害。对每个被触碰的敌人执行此操作后，销毁投射物。

## 加农炮塔

让我们准备好加农炮塔预制件，以便测试我们的 `ArcingProjectile` 脚本：

*   创建一个空的游戏对象。将其命名为“加农炮塔”，并放置在 `Tower` 层级中。为了确保它能阻挡地面敌人的移动，为其添加一个 `NavMeshObstacle` 组件，尺寸设置为 (10, 6, 10)，中心点设置为 (0, 3, 0)。务必勾选“Carve”复选框。

*   添加一个名为“Base”的立方体子对象。将其缩放为 (10, 6, 10)，并将局部位置设置为 (0, 3, 0)。

*   为根级加农炮塔游戏对象添加一个球体子对象。将其命名为“Dome”。将其位置设置为 (0, 6, 0)，缩放为 (7, 7, 7)。

*   为根级加农炮塔游戏对象添加一个圆柱体子对象。将其命名为“Barrel”，并使其 X 轴旋转 90 度以指向前方。将其位置设置为 (0, 7.5, 3)，缩放为 (2, 1, 2)。现在将其设为 `Dome` 的子对象，这样当 `Dome` 旋转时，它也会随之旋转。

*   添加一个空的游戏对象作为 `Barrel` 的子对象。将其命名为“弹丸生成点”，并将其位置设置为 (0, 1, 0)，使其位于炮管末端。为了使其前向轴指向炮管外部，将其 X 轴旋转设置为 270。

*   你可以移除 `Base`、`Dome` 和 `Barrel` 上的碰撞体，因为由于 `NavMeshObstacle` 组件，敌人无论如何都会绕过我们的炮塔导航。

*   打开你的箭塔预制件，找到我们为其制作的 `Targeter`。使用 `Ctrl+C` 或右键单击并选择上下文菜单中的“复制”来复制它。返回场景并粘贴 `Targeter`，将其设为根级加农炮塔游戏对象的子对象，并将其局部位置设置为 (0, 0, 0)。

*   为根级加农炮塔游戏对象添加一个 `FiringTower` 脚本组件。设置引用。`Targeter` 应引用我们自己的 `Targeter` 子对象，“aimer” 应为 `Dome`，“projectilePrefab” 应为我们之前创建的加农炮预制件。你知道如何处理 “trans” 和 “projectileSpawnPoint” 的引用。

*   将金币花费设置为 8，射程设置为 30，开火间隔设置为 0.75，伤害设置为 9，弹丸速度设置为 80。

*   为所有独立部件应用炮塔材质——或者，如果你希望加农炮塔与其他炮塔颜色不同，可以创建一个新材质。

*   从根级加农炮塔游戏对象创建一个预制件，然后将其从场景中移除。

完成后，你的加农炮塔应该看起来像图 34-3 所示。

![](img/486227_2_En_34_Fig3_HTML.jpg)

一个加农炮塔的透视图 3D 模型。一个立方体块顶部有一个小半球，半球前方有一个圆柱形凸起。

图 34-3

我们的加农炮塔

并且你的加农炮塔的 `FiringTower` 脚本应该看起来像图 34-4 所示。

![](img/486227_2_En_34_Fig4_HTML.jpg)

飞行塔脚本窗口的截图。金币花费为 8，退款系数为 0.5，射程为 30，已选择目标器，`trans` 为加农炮塔变换，`aimer` 为穹顶变换，开火间隔为 0.72，弹丸预制件为加农弧线弹丸，伤害为 9，弹丸速度为 80。

图 34-4

检查器中我们的加农炮塔的 `FiringTower` 脚本

最后一步：我们的加农炮塔的建造按钮需要设置其 `OnClick` 事件，以便我们可以建造炮塔进行测试。

你知道该怎么做。找到隐藏在 `Canvas` 中（在建造按钮面板内）的加农炮塔建造按钮游戏对象，并在检查器中为其按钮组件设置两个事件，每个事件都指向 `Game` 游戏对象。一个调用 `Game.OnBuildButtonClicked`，并将加农炮塔预制件作为参数提供。另一个调用 `Game.SetSelectedBuildButton`，并将同一游戏对象（建造按钮）的 `Image` 组件作为其参数提供。完成后，`OnClick` 事件应该看起来像图 34-5 所示。

![](img/486227_2_En_34_Fig5_HTML.jpg)

点击窗口的截图。顶部的事件有：运行时仅、游戏、`Game.OnBuildButtonClicked` 以及加农炮塔、`FiringTower`。底部的事件有：运行时仅、游戏、`Game.OnSetSelectedBuildButton` 以及加农炮塔按钮、`Image`。

图 34-5

检查器中的 `OnClick` 事件，位于我们加农炮塔建造按钮的 `Button` 组件底部

至此，你现在应该能够进入游戏，选择加农炮塔建造按钮，并放置一些加农炮塔。一旦你开始游戏关卡，你会看到加农炮塔开火。特别是当你从场景视图的某个角度观察时，你可以看到弹丸是如何弯曲射向地面，而不是直线飞向目标。

如果你想非常近距离地观察以查看 `AnimationCurve` 的效果，可以点击 Unity 编辑器中播放按钮旁边的暂停按钮，将摄像机定位在场景视图中，然后使用暂停按钮旁边的“步进”按钮（快捷键 `Ctrl+Alt+P`）一次向前“步进”一帧。按住快捷键可以快速连续播放帧。

由于我们使用 `AnimationCurve` 来定义加农炮弹丸的弧线，如果你愿意，你甚至可以将曲线更改为具有更多向上弧度的曲线。

只剩下最后一步了。我们的加农炮塔仍然可以攻击飞行敌人。我们不希望这样。只有箭塔应该向飞行敌人开火。

为了实现这一点，我们将进入我们的 `FiringTower` 脚本。首先，在脚本中添加一个变量，指定炮塔是否可以攻击飞行敌人：

```
[Tooltip("炮塔能否攻击飞行敌人？")]
public bool canAttackFlying = true;
```

在 `FiringTower` 的 `Update` 方法中，找到这个代码块：

```
else //如果敌人存活且在射程内，
{
//瞄准目标：
AimAtTarget();
//检查是否再次开火的时间到了：
if (Time.time > lastFireTime + fireInterval)
{
Fire();
}
}
```

并将其更新为：

```
else //如果敌人存活且在射程内，
{
//如果我们能攻击飞行敌人，或者敌人是地面敌人：
if (canAttackFlying || targetedEnemy is GroundEnemy)
{
//瞄准目标：
AimAtTarget();
//检查是否再次开火的时间到了：
if (Time.time > lastFireTime + fireInterval)
{
Fire();
}
}
}
```

我们添加了一个“if”条件，检查炮塔是否可以攻击飞行敌人，如果不能，则检查目标敌人是否为 `GroundEnemy`。

现在，我们只需要在加农炮塔预制件中取消勾选 `canAttackFlying` 字段，这样它们就无法攻击飞行敌人了。

至此，我们的加农炮塔就完成了！

## 热板

接下来要介绍两种塔类型。我保证这一种很简单。创建一个名为 `HotPlate` 的脚本，并为其添加以下代码：

```
public class HotPlate : TargetingTower
{
    public float damagePerSecond = 10;
    void Update()
    {
        //如果我们有任何目标：
        if (targeter.TargetsAreAvailable)
        {
            //遍历它们：
            for (int i = 0; i < targeter.enemies.Count; i++)
            {
                //快速引用当前敌人：
                Enemy enemy = targeter.enemies[i];
                //只灼烧地面敌人：
                if (enemy is GroundEnemy)
                    enemy.TakeDamage(damagePerSecond * Time.deltaTime);
            }
        }
    }
}
```

你会注意到该脚本继承自 `TargetingTower`，这意味着它已经设置好了 `Targeter` 碰撞器，并会追踪其中的敌人——我们只需要给它一个“范围”来匹配热板的大小，然后在我们的 `Update` 方法中，“灼烧”所有被锁定的敌人，造成每秒的持续伤害。由于 `Targeter` 也会发现飞行敌人，我们需要确保只灼烧 `GroundEnemy` 类型的敌人。

让我们设置预制体和建造按钮：

*   创建一个名为 **“Hot Plate”** 的空游戏对象。将其放入 **Tower** 层，并添加一个 `HotPlate` 脚本。将金币成本设为 12，范围设为 5。其每秒伤害也应为 10。我们将范围设为 5 的原因是，如果你还记得，我们设置的范围字段意味着“距离塔中心多远”。因此，它需要是板子尺寸的一半，而不是完整尺寸！板子的大小将与所有塔相同，即在 X 轴和 Z 轴上为 10 单位 x 10 单位。

*   为热板添加一个空的子游戏对象。将其命名为 **“Targeter”**，并放入 **Targeter** 层。为其添加一个**触发器**盒型碰撞器、一个 `Targeter` 脚本组件（其中“col”字段设置为对该盒型碰撞器的引用），以及一个**运动学**刚体。

*   添加一个立方体作为热板的子对象，位置设为 `(0, .2, 0)`，缩放设为 `(10, .4, 10)`。你可以删除该立方体的碰撞器。我还会为我的热板应用一个名为“Hot Plate”的新材质，使用十六进制值 `FF6034` 的亮橙色。

*   别忘了在 `HotPlate` 脚本中设置 `Targeter` 引用。

*   为热板创建一个预制体，然后将其从场景中删除。

然后，按照我们设置加农炮塔建造按钮的相同方式设置建造按钮——当然，要引用热板预制体。

就这样。我们的热板不会有 `NavMeshObstacle` 组件，因为它们的设计是让敌人从上面走过，而不是绕行。

## 路障

路障只是没有其他功能的塔。它们将是一个简单的立方体，顶部没有酷炫的炮塔：

*   创建一个名为 **“Barricade”** 的空游戏对象，并将其放入 **Tower** 层。

*   添加一个基础的 `Tower` 脚本，金币成本设为 2。

*   再次为其添加一个 `NavMeshObstacle` 组件，大小设为 `(10, 6, 10)`，中心设为 `(0, 3, 0)`，并勾选 **“Carve”** 复选框。

*   添加一个立方体子对象，并赋予其与 `NavMeshObstacle` 相同的位置 `(0, 3, 0)` 和缩放 `(10, 6, 10)`。你可以移除盒型碰撞器组件。

*   由于它们不会炸毁东西，我制作了一个名为“Barricade”的材质，并赋予其一种单调的棕色，十六进制值为 `A6843F`。

你懂的。制作一个预制体，从场景中删除实例，并设置建造按钮，就像前两种塔一样。

## 总结

至此，我们已经实现了所有四种塔类型，并将它们全部连接到对应的建造按钮上。我们学习了如何使用 `AnimationCurve`，以及如何使用 `Physics.OverlapSphere` 方法来检测所有与虚拟球体接触的碰撞器。

图 34-6 展示了一个包含所有四种塔类型的小型迷宫。

![img/486227_2_En_34_Fig6_HTML.jpg](img/486227_2_En_34_Fig6_HTML.jpg)

一张游戏屏幕截图，显示了三行水平和斜向的立方体路障，构成了一个迷宫。中央一行有一个箭塔和一个加农炮塔，它们向从顶部进入迷宫的单个地面敌人发射 T 形弹丸。左中位置有一个热板。

图 34-6

一个包含路障、箭塔、热板和加农炮塔的小型迷宫