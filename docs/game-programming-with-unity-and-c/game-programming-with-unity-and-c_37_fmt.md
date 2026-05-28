# 33. 敌人逻辑

寻路正在自动进行，以生成地面敌人绕过塔的路径；我们有了箭塔，也有了基础的 `Enemy` 脚本类来构建 `GroundEnemy` 和 `FlyingEnemy` 脚本。接下来，让我们让播放按钮启动敌人生成，然后实现两种敌人类型。地面敌人将跟随寻路生成的路径，而飞行敌人则简单地从生成点导航至泄漏点。

## 游戏模式设置

点击“播放”按钮将启动关卡并开始生成敌人。我们会逐个生成敌人，直到达到指定数量。敌人要么被防御塔消灭，要么通过抵达泄漏点而漏掉。无论哪种方式，它们都会被销毁。一旦所有敌人生成完毕且游戏中没有剩余敌人，关卡即告完成。如果玩家生命值归零，则游戏失败，此时会弹出一个覆盖屏幕的面板，告知玩家他们有多令人失望。如果玩家还有生命值，则只需返回建造模式，给予玩家一些金币作为胜利奖励，并将当前关卡数增加 1。

现在，让我们在 `Game` 脚本中一次性声明所有相关逻辑的变量。在建造模式相关变量的下方，新建一个标题，并添加以下变量：

```
//Play Mode:
[Header("Play Mode")]
[Tooltip("Reference to the Build Button Panel to deactivate it when play mode starts.")]
public GameObject buildButtonPanel;
[Tooltip("Reference to the Game Lost Panel.")]
public GameObject gameLostPanel;
[Tooltip("Reference to the Text component for the info text in the Game Lost Panel.")]
public TextMeshProUGUI gameLostPanelInfoText;
[Tooltip("Reference to the Play Button GameObject to deactivate it in play mode.")]
public GameObject playButton;
[Tooltip("Reference to the Enemy Holder Transform.")]
public Transform enemyHolder;
[Tooltip("Reference to the ground enemy prefab.")]
public Enemy groundEnemyPrefab;
[Tooltip("Reference to the flying enemy prefab.")]
public Enemy flyingEnemyPrefab;
[Tooltip("Time in seconds between each enemy spawning.")]
public float enemySpawnRate = .35f;
[Tooltip("Determines how often flying enemy levels occur.  For example if this is set to 4, every 4th level is a flying level.")]
public int flyingLevelInterval = 4;
[Tooltip("Number of enemies spawned each level.")]
public int enemiesPerLevel = 15;
[Tooltip("Gold given to the player at the end of each level.")]
public int goldRewardPerLevel = 12;
//The current level.
public static int level = 1;
//Number of enemies spawned so far for this level.
private int enemiesSpawnedThisLevel = 0;
//Player's number of remaining lives; once it hits 0, the game is over:
public static int remainingLives = 40;
```

第一组变量都是对各种对象的引用，我们现在需要设置它们：

*   `buildButtonPanel` 应设置为 Canvas 中的“建造按钮面板”，以便我们在进入游戏模式或建造模式时相应地启用或禁用它。

*   `gameLostPanel` 是一个 UI 面板，当玩家生命值耗尽时，它会覆盖在屏幕上。我们稍后会创建它。

*   `gameLostPanelInfoText` 是“游戏失败面板”中的一个文本元素，用于显示玩家剩余的生命值（以便了解失败程度）以及在哪一关失败。当玩家失败时，我们需要设置该文本以显示正确的信息。

*   `playButton` 指向“播放”按钮。与 `buildButtonPanel` 类似，我们会在游戏模式下禁用它以隐藏它，并在建造模式重新开始时重新激活它。

*   `enemyHolder` 应设置为一个名为“Enemy Holder”的新空游戏对象。我们将用它作为所有敌人的父对象。我们可以通过其子对象的数量来判断所有敌人是否已被消灭以及关卡是否结束。

*   `groundEnemyPrefab` 和 `flyingEnemyPrefab` 将在我们创建好对应的敌人预制体后进行设置，并在生成敌人时使用它们来实例化敌人。

其余变量在其工具提示中已有说明。我们可以调整每次生成敌人的间隔时间、飞行关卡出现前需要经过的地面关卡数量、每个关卡生成的敌人数以及玩家在关卡结束时获得的金币数量。此外，我们还有一个用于当前关卡和剩余生命值的静态变量，以及一个用于追踪已生成敌人数量以便知道何时停止生成的私有变量。

现在，让我们创建“游戏失败面板”，以便在需要时随时可用：

*   将一个 Panel 预制体实例添加为 Canvas 的子对象。将其命名为 `“Game Lost Panel”`。它应自动覆盖整个 Canvas。如果没有，请打开锚点预设下拉菜单，按住 Alt 键，然后点击右下角的“拉伸”选项。

*   在“Game Lost Panel”中添加一个子 UI ➤ Text ➤ TextMeshPro 元素。它应居中于面板。将其命名为 `“Game Over Text”`。将其**宽度**设置为 **340**，**高度**设置为 **50**。在 TextMeshPro 组件中，将文本内容设置为 `“Game Over”`，**字号**设置为 **48**，设置为**粗体**，**对齐方式**设置为**居中**和**垂直居中**，并将**顶点颜色**的十六进制值设置为 `FFA800`。

*   在“Game Lost Panel”中添加另一个子 TextMeshPro 游戏对象。将其命名为 `“Info Text”`。将其 **Y 坐标**设置为 **-160**，**宽度**设置为 **340**，**高度**设置为 **180**。设置**字号**为 **24**，**对齐方式**设置为**居中**和**顶部对齐**，并将**顶点颜色**的十六进制值设置为 `FFC044`。清空文本内容；我们稍后通过脚本设置。

完成后，默认禁用“游戏失败面板”，并将对该面板和“Info Text”的引用拖放到 Game 变量中。确保“游戏失败面板”是层级视图中 `Canvas` 的**最底层子对象**，因为我们希望它绘制在所有其他元素之上。

再次确认，你已经设置好了“Enemy Holder”（一个没有父对象的空游戏对象），并在 Game 脚本中设置了对其的引用，同时将“Build Button Panel”和“Play Button”设置为其对应的引用。

现在，让我们为 Update 方法声明游戏模式逻辑。我们将采用与 `BuildModeLogic` 方法类似的方式。调整 Game 脚本的 `Update` 方法，添加一个“else”分支，当不是建造模式时调用 `PlayModeLogic`：

```
void Update()
{
//Run build mode logic if we're in build mode:
if (mode == Mode.Build)
BuildModeLogic();
else
PlayModeLogic();
}
```

在 Game 脚本中所有与建造模式相关的方法下方，声明 `PlayModeLogic`：

# 游戏模式逻辑

```csharp
public void PlayModeLogic()
{
    //If no enemies are left and all enemies have already spawned
    if (enemyHolder.childCount == 0 && enemiesSpawnedThisLevel >= enemiesPerLevel)
    {
        //Return to build mode if we haven't lost yet:
        if (remainingLives > 0)
            GoToBuildMode();
        //Or if we have lost...
        else
        {
            //Update game lost panel text with information:
            gameLostPanelInfoText.text = "You had " + remainingLives + " lives by the end and made it to level " + level + ".";
            //Activate the game lost panel:
            gameLostPanel.SetActive(true);
        }
    }
}
```

为了检测关卡是否结束，我们使用 `Enemy Holder`，检查其 `Transform.childCount` 成员，该成员告诉我们它有多少个子对象。如果它没有子对象，并且我们已经生成了该关卡计划生成的所有敌人，我们就认为关卡已完成。

如果我们还没有耗尽生命值，则运行 `GoToBuildMode` 切换回建造模式。我们稍后会声明这个方法。

如果我们已经耗尽了生命值，“游戏失败面板”将铺满屏幕，阻止我们看到任何东西或点击任何按钮，从而破坏我们的乐趣。

## 切换到游戏模式

现在，让我们声明一个 `GoToPlayMode` 方法，用于定义从建造模式切换到游戏模式时发生的逻辑：

```csharp
void GoToPlayMode()
{
    mode = Mode.Play;
    //停用建造按钮面板和播放按钮：
    buildButtonPanel.SetActive(false);
    playButton.SetActive(false);
    //停用高亮器：
    highlighter.gameObject.SetActive(false);
}
```

我们不希望在游戏模式下显示高亮器或建造按钮面板，因此只需将它们停用即可。

## 切换回建造模式

现在，让我们从游戏模式切换回建造模式，我们已经编写了脚本，当关卡结束且我们仍有生命值时，就会发生这种切换：

```csharp
void GoToBuildMode()
{
    mode = Mode.Build;
    //激活建造按钮面板和播放按钮：
    buildButtonPanel.SetActive(true);
    playButton.SetActive(true);
    //重置已生成的敌人：
    enemiesSpawnedThisLevel = 0;
    //提升关卡：
    level += 1;
    gold += goldRewardPerLevel;
}
```

我们重新激活了建造按钮面板和播放按钮。当我们再次将鼠标悬停在舞台上时，高亮器会自动重新激活，就像在建造模式下一样，所以我们无需担心。我们还需要确保重置当前关卡中已生成的敌人数量，然后给予玩家金币奖励，并提升关卡编号。

## 开始关卡

现在，声明一个 `StartLevel` 方法，我们将把它连接到播放按钮的 `OnClick` 事件上：

```csharp
public void StartLevel()
{
    //切换到游戏模式：
    GoToPlayMode();
    //重复调用 SpawnEnemy：
    InvokeRepeating("SpawnEnemy", .5f, enemySpawnRate);
}
```

这只有两行代码，但第二行对我们来说是新的。我们来谈谈它的作用。为了重复生成敌人，我们将使用这种新的调用形式：`InvokeRepeating` 方法。这个方法会以给定的频率持续调用一个方法。你可能还记得，`Invoke` 方法只是通过一个以字符串形式给出的名称来调用脚本上的函数，并为我们提供一个第二个参数，让我们在实际调用之前等待指定的秒数。

`InvokeRepeating` 类似，但它需要三个参数：

*   要调用的方法的**方法名称**，以字符串形式提供。

*   初始**等待时间**（以秒为单位）。在我们调用 `InvokeRepeating` 之后，第一次调用需要经过这么长时间才会发生。

*   **间隔时间**（以秒为单位）。第一次调用发生后，这是后续每次调用之间的时间间隔。

`InvokeRepeating` 会持续调用我们的方法，直到我们通过调用 `CancelInvoke` 方法来取消它。我们可以简单地写一行代码，只包含“`CancelInvoke();`”来取消脚本中所有正在进行的调用，或者我们可以给 `CancelInvoke` 调用一个字符串参数，指定我们想要停止调用的单个方法的名称。当我们根据已经声明的 `enemiesPerLevel` 变量生成了最后一个所需的敌人后，就会执行此操作。

这意味着我们必须声明 `SpawnEnemy` 方法，但在此之前，让我们确保点击播放按钮时能调用 `StartLevel` 方法。我们之前为箭塔建造按钮做过类似操作：在层级面板中找到**播放按钮游戏对象**（与所有 UI 元素一样，它是 `Canvas` 的子对象），选中它并在检查器中查看其**按钮**组件，向下滚动到 **OnClick** 事件，点击那个加号形状的按钮来为此事件创建一个新的操作。

将层级面板中的 **Game 游戏对象**拖放到当前设置为“无”的字段上。点击 **“无函数”** 下拉菜单，选择 **Game ➤ `StartLevel()`**。这样就完成了——现在播放按钮将允许我们开始游戏。

如果在 `Game` 的变量和方法列表中看不到 `StartLevel`，请确保已将 `StartLevel` 方法声明为 `public`，并且在声明后已在代码编辑器中保存了脚本。

## 生成敌人

启动游戏模式固然很好，但它所做的只是在控制台窗口中给我们显示消息，告诉我们甚至从未声明正在调用的方法。让我们开始吧。

我们的 `SpawnEnemy` 方法将根据关卡，使用一个我们尚未使用过的运算符来生成地面敌人预制体或飞行敌人预制体：**“%”** 符号，称为**模运算符**。这个运算符接收两侧的数字值，并返回两个数字相除的余数。如果两个数字能整除，它将返回 0。如果不能，它将返回无法被整除的余数。

例如，在 `15 % 5` 中，15 可以被 5 整除 3 次，余数为 0。然而，如果是 `15 % 6`，15 可以被 6 整除 2 次，余数为 3。

让我们看看它的实际应用，并声明我们正在调用的方法：

```csharp
void SpawnEnemy()
{
    Enemy enemy = null;
    //如果这是一个飞行关卡
    if (level % flyingLevelInterval == 0)
        enemy = Instantiate(flyingEnemyPrefab, spawnPoint.position + Vector3.up * 18, Quaternion.LookRotation(Vector3.back));
    else
        enemy = Instantiate(groundEnemyPrefab, spawnPoint.position, Quaternion.LookRotation(Vector3.back));
    //使敌人成为敌人持有者的子对象：
    enemy.trans.SetParent(enemyHolder);
    //计数已生成的敌人：
    enemiesSpawnedThisLevel += 1;
    //如果已生成所有敌人，则停止调用：
    if (enemiesSpawnedThisLevel >= enemiesPerLevel)
        CancelInvoke("SpawnEnemy");
}
```

我们为计划生成的敌人声明一个空变量，然后生成一个地面或飞行敌人预制体，并将新敌人赋值给该变量。你可能还记得，`Instantiate` 方法按顺序接受参数：要生成的预制体、生成位置和生成时的旋转。我们的飞行敌人生成在生成点上方，沿全局向上方向偏移 18 个单位，这样它们实际上就在空中。我们还确保让敌人面向全局向后方向，这会将它们指向漏点方向（在游戏中从玩家视角看是正下方）。

我们用来判断“这是飞行关卡吗？”的表达式是 `level % flyingLevelInterval`。默认情况下，`flyingLevelInterval` 为 4，所以让我们观察随着 `level` 值增加时的行为。

对于关卡 1、2 和 3，模运算符左侧的数字小于右侧的值（4），因此根本无法整除。在这种情况下，返回左侧的值。结果是 1、2 和 3。我们不在空中关卡，因为结果不是 0。

一旦我们到达关卡 4，左侧的数字现在等于右侧的值，因此数值可以整除，余数为 0。这意味着这是一个飞行关卡。

然后关卡变为 5、6 和 7。对于这些关卡，右侧的值（4）仍然只能被整除一次，然后余数就太小无法再除，因此返回余数。再次得到 1、2 和 3。然后我们到达 8，右侧的值现在被整除两次，再次得到 0——又一个飞行关卡。

# 飞行关卡生成

因此，飞行关卡将出现在第 4、8、12、16 关，以此类推，只需在关卡是 4（或`flyingLevelInterval`设置的任何值）的倍数时自动生成不同的预制体即可。

除此之外，该方法还会将新敌人设为`Enemy Holder`的子对象，这样我们就能追踪还有多少敌人存活。然后我们将已生成的敌人计数加 1，如果已达到目标生成数量，则通过`CancelInvoke`调用取消重复调用。

现在我们需要编写`GroundEnemy`和`FlyingEnemy`的代码，使它们能正常运行。

## 敌人生命值设置

在此之前，让我们改变它们设置生命值的方式。在基础的`Enemy`脚本中，我们将在它们的`maxHealth`下声明一个`healthGainPerLevel`变量：

```csharp
public float healthGainPerLevel;
```

我们将修改`Enemy`的`Start`方法，将最大生命值设置为预制体中给定的基础值，再加上每级增加的生命值（当然，这个值需要乘以当前等级）：

```csharp
protected virtual void Start()
{
    maxHealth += healthGainPerLevel * (Game.level - 1);
    health = maxHealth;
}
```

我们乘以“等级减 1”，这样在等级 1 时，最大生命值就是预制体中给定的基础值，只有之后赢得的等级才会增加敌人的生命值。

趁此机会，我们还可以声明一个稍后会用到的方法：一个用于基础`Enemy`类的`Leak`方法，当我们的子类到达漏出点时，会调用这个方法。

在`Enemy`脚本类中声明如下：

```csharp
public void Leak()
{
    Game.remainingLives -= 1;
    Destroy(gameObject);
}
```

我们通过引用静态变量来减少玩家的一条生命。同时，我们也销毁该敌人。

## 敌人移动

我们先实现`GroundEnemy`的移动，然后再处理`FlyingEnemy`。虽然我们之前已经创建了`GroundEnemy`脚本，但从未实现`Update`方法来让它移动。

首先，我们需要一些变量。我们在之前声明的`path`下方添加一些额外变量，使`GroundEnemy`脚本看起来像这样：

```csharp
public class GroundEnemy : Enemy
{
    public static NavMeshPath path;
    [Tooltip("沿路径每秒移动的单位数。")]
    public float movespeed = 22;
    private int currentCornerIndex = 0;
    private Vector3 currentCorner;
    private bool CurrentCornerIsFinal
    {
        get
        {
            return currentCornerIndex == (path.corners.Length - 1);
        }
    }
}
```

`NavMeshPath`将路径存储为一个名为`corners`的数组。数组中的每个“拐点”只是路径上一个点的`Vector3`。要让它们沿路径移动，我们只需让它们沿着这些点移动，从索引 0 到数组的最后一个索引。我们将存储一个整数来表示当前正在移动的目标拐点的索引，同时存储一个`Vector3`来表示当前拐点，这样就不必每次都从数组中获取。

我们还声明了一个简单的属性，用于快速判断当前拐点是否是`path.corners`数组中的最后一个。

现在，我们终于可以着手重写在`Enemy`类中声明的虚拟`Start`方法了。将以下`Start`方法声明添加到`GroundEnemy`中：

```csharp
protected override void Start()
{
    base.Start();
    currentCorner = path.corners[0];
}
```

`base`关键字指的是父类`Enemy`。然后我们可以调用其受保护的虚拟`Start`方法，确保父类中的代码在我们的实现之前运行。接着，我们的实现只需要一行代码：将当前拐点初始化为路径中的第一个拐点。

要重写父类型中的虚拟方法，只需使用`override`关键字。之后，如果你不想完全重写该方法并提供自己独立的实现，就可以在`base`（即父类型）上调用该方法。通常这样做是因为你声明虚拟方法是为了允许在父类型的功能基础上添加功能，而不是完全替换。

总之，我们使用`Start`方法的原因是将路径中的第一个拐点（始终是路径的起点，即生成点）设置为我们的`currentCorner`；否则，`currentCorner`将默认为`Vector3.zero`，这会导致我们的敌人总是先跑到舞台中央。

现在，我们将实现一个`Update`方法来移动并朝向当前拐点。一旦到达拐点，我们检查`CurrentCornerIsFinal`属性，判断是否刚到达数组中的最后一个拐点。如果是，则调用`Leak`。如果不是，则调用`GetNextCorner`，我们也将声明这个方法：

```csharp
private void GetNextCorner()
{
    //增加拐点索引：
    currentCornerIndex += 1;
    //将 currentCorner 设置为更新索引后的拐点：
    currentCorner = path.corners[currentCornerIndex];
}

void Update()
{
    //如果不是第一个拐点，
    if (currentCornerIndex != 0)
        //从我们的位置指向当前拐点位置：
        trans.forward = (currentCorner - trans.position).normalized;
    //向当前拐点移动：
    trans.position = Vector3.MoveTowards(trans.position, currentCorner, movespeed * Time.deltaTime);
    //每当到达一个拐点时，
    if (trans.position == currentCorner)
    {
        //如果是最后一个拐点（位于路径终点）
        if (CurrentCornerIsFinal)
            Leak();
        else
            GetNextCorner();
    }
}
```

我们只在不是第一个拐点时才朝向它，因为第一个拐点位于生成点位置，也就是我们当前所在的位置。试图朝向一个与我们位置完全相同的点可能会导致奇怪的翻转行为，因此我们通过`Update`调用中的第一个`if`来避免这种情况。

现在我们的`GroundEnemy`脚本已经可以运行了，接下来让我们实现`GroundEnemy`。如果你之前还有那个`Test Enemy`预制体，请跳过以下列表，直接将`Test Enemy`的一个实例拖入场景，将其重命名为“Ground Enemy”，从`Test Enemy`上移除`Enemy`脚本，然后继续添加下面的`GroundEnemy`脚本。

如果你需要从头开始创建，请按以下步骤操作：

*   创建一个名为“Ground Enemy”的空游戏对象。将其层级更改为`Enemy`。

*   添加一个`Box Collider`，尺寸为 (5, 8, 5)，中心点为 (0, 4, 0)。不要勾选`Is Trigger`复选框。

*   添加一个`kinematic`刚体。

*   添加一个`Cube`子对象，其尺寸和位置与盒碰撞体相同：缩放为 (5, 8, 5)，中心点为 (0, 4, 0)。

*   我制作了一个名为“Enemy”的材质，应用于`Cube`，并为其指定了十六进制颜色值 D0582D——一种深橙色。

现在，在根对象上添加一个`GroundEnemy`脚本实例。我将它的最大生命值设为 12，每级生命值增长设为 2，移动速度设为 22。像往常一样，将`trans`引用指向`Ground Enemy`的`Transform`，然后将`projectileSeekPoint`引用指向子对象`Cube`的`Transform`，这样追踪弹丸就能击中其中心，而不是脚部。

然后，为`Ground Enemy`创建一个预制体。如果你是从旧的`Test Enemy`制作预制体，当 Unity 询问你是要创建一个新的原始预制体还是创建一个新的预制体变体时，请选择创建新的原始预制体。

另外，别忘了在`Game`脚本的`groundEnemyPrefab`变量中引用`Ground Enemy`预制体，这样它才能生成敌人。

此时，你应该能够运行游戏的前三个关卡，看到地面敌人行动了。不过，由于没有飞行敌人，你在第四关会遇到错误，并且不会有任何敌人生成。

那么，接下来让我们实现飞行敌人。它们会比地面敌人更简单，因为它们只是从生成点直线飞向漏出点。

创建一个`FlyingEnemy`脚本，然后编写代码：

# 飞行敌人

```csharp
public class FlyingEnemy : Enemy
{
    [Tooltip("每秒移动的单位数。")]
    public float movespeed;
    private Vector3 targetPosition;

    protected override void Start()
    {
        base.Start();
        //将目标位置设置为路径中的最后一个拐点：
        targetPosition = GroundEnemy.path.corners[GroundEnemy.path.corners.Length - 1];
        //但将 Y 坐标设置为我们在开始时给定的值：
        targetPosition.y = trans.position.y;
    }

    void Update()
    {
        //向目标位置移动：
        trans.position = Vector3.MoveTowards(trans.position, targetPosition, movespeed * Time.deltaTime);
        //如果到达目标位置，则漏出：
        if (trans.position == targetPosition)
            Leak();
    }
}
```

这构成了一个类似但更简化的脚本。它只是在 `Start` 时一次性将 `GroundEnemy.path` 中的最后一个拐点设置为 `targetPosition`。它覆盖了 `targetPosition.y`（通常在地面高度），将其设置为 `Game` 脚本生成 `FlyingEnemy` 时的 Y 坐标。这样，当我们的 `Update` 方法向 `targetPosition` 移动时，我们的 Y 坐标保持不变。

一旦到达目标位置，它就会调用 `Leak`。

设置预制体与地面敌人类似，但我们会添加第二个立方体作为看起来有点粗糙的“翅膀”：

*   创建一个名为 `Flying Enemy` 的空游戏对象，并将其层级设置为 `Enemy`。

*   添加一个 `Box Collider`，尺寸为 (3, 3, 3)，添加一个 `kinematic` 刚体，并添加一个 `FlyingEnemy` 脚本。将 `trans` 引用和 `projectileSeekPoint` 都指向 `Flying Enemy`。我将最大生命值设为 8，每级生命值增长设为 3，移动速度设为 19。

*   添加一个名为 `Body` 的 `Cube` 子对象。移除其碰撞体，并将其缩放设置为 (3, 3, 3)。

*   再添加一个 `Cube` 作为 `Body` 的子对象。将其命名为 `Wings`，移除其碰撞体，并将其缩放设置为 (3, .15, 1)。

*   将 `Enemy` 材质应用于两个立方体，或者如果你想给飞行敌人涂上其他颜色，也可以制作一个新材质。

完成后，从 `Flying Enemy` 创建一个预制体，并从场景中删除该实例。你的敌人看起来应该像一架非常粗糙的飞机（或一个加号符号），如图 33-1 所示。

![img/486227_2_En_33_Fig1_HTML.jpg](img/486227_2_En_33_Fig1_HTML.jpg)

一个飞行敌人的 3D 模型，具有立方体身体和两侧延伸的两个薄而宽的立方体翅膀。

图 33-1 飞行敌人

现在，在 `Game` 脚本的 `flyingEnemyPrefab` 变量中引用 `Flying Enemy` 预制体，就在 `groundEnemyPrefab` 旁边。两个预制体都引用后，测试我们新实现的功能！图 33-2 展示了我们的地面敌人在炮塔周围导航。

![img/486227_2_En_33_Fig2_HTML.jpg](img/486227_2_En_33_Fig2_HTML.jpg)

游戏屏幕截图，底部有两排箭塔。由立方体代表的地面敌人从顶部导航，朝向两排箭塔之间的空隙。地面敌人排成一列移动。炮塔向敌人发射 T 形箭矢。

图 33-2 一个关卡，箭塔正在向地面敌人开火。可以看到地面敌人在箭塔周围移动。

图 33-3 展示了飞行敌人行动，飞越我们的箭塔。

![img/486227_2_En_33_Fig3_HTML.jpg](img/486227_2_En_33_Fig3_HTML.jpg)

游戏屏幕截图，底部有两排箭塔。带有翅膀的立方体代表的飞行敌人沿着中心飞过箭塔上方。炮塔向排成一列移动的敌人发射 T 形箭矢。

图 33-3 一个关卡，箭塔正在向飞行敌人开火。

最后，我们的失败条件：如果你让敌人漏出，直到失去默认设置的 40 条生命，你将看到如图 33-4 所示的“游戏结束”画面。它会等到所有敌人都消失后才结束游戏，以便用户可以看到他们需要多少条生命才能继续游戏。

![img/486227_2_En_33_Fig4_HTML.jpg](img/486227_2_En_33_Fig4_HTML.jpg)

游戏结束屏幕截图。中央大号字体显示“游戏结束”。下方小号字体显示“你最终剩余 -5 条生命，到达了第 3 关”。

图 33-4 游戏结束画面，显示在第 3 关以 -5 条生命失败。

# 总结

本章终于让我们的核心机制就位：两种敌人类型、从建造模式切换到游戏模式再切换回来的游戏循环、敌人“漏出”以消耗玩家生命（如果他们到达关卡终点），以及如果玩家失去所有生命则显示“游戏结束”画面。

需要记住的一些要点如下：

*   `InvokeRepeating` 可以在脚本中用于以给定的速率持续调用脚本方法，只有在调用 `CancelInvoke` 时才会停止。

*   `virtual` 方法可以被派生类型使用 `override` 关键字重写。

*   重写的方法必须使用 `base` 关键字来引用其基类型并调用同名方法。否则，基类型的方法实现将不会运行，导致重写完全替换该方法的功能。