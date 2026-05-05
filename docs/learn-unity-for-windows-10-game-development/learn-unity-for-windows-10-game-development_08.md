# 8. 整合资源与功能

在游戏潜在功能与游戏棋盘准备就绪，可以进行进一步测试后，你的下一个挑战是将它们合并，并配合一些新的游戏棋子，锁定基本的游戏玩法。

## 合并环境与功能

现在是时候看看功能与棋盘环境如何协同工作了：

1.  打开 Board Test 场景。
2.  将 Start Location A、Marble、Directional Light 和 Main Camera 拖入 Board Group。
3.  从组中删除 Ramp。
4.  将 Board Group 拖入 Prefabs 文件夹，制作成预制体。
5.  打开 Grid Layout 场景（不要保存 Board Test 场景）。
6.  删除主摄像机、Directional Light 和 Sphere。
7.  将场景保存为 Board Level。
8.  将 Board Group 预制体拖入层级视图。
9.  调整其高度，直到瓦片刚好露出，大约为-3.03（图 8-1）。

    ![A323847_1_En_8_Fig1_HTML.jpg](img/A323847_1_En_8_Fig1_HTML.jpg)

    图 8-1.
    网格与棋盘对象合并
10. 将 Marble、Main Camera、Directional Light 和 Start Location A 从 Board Group 中取出，确认断开预制体连接。

阴影有助于定义形状，并让我们在 3D 空间中保持方向感。现在，棋盘上有了网格图形，且大部分动作都发生在棋盘表面附近，因此光照投射阴影就不再那么重要了。由于阴影计算非常耗费资源，如果游戏在没有阴影的情况下也能正常运行，关闭它们总是一个好主意。

1.  将 Directional Light 的阴影类型设置为无阴影。如你在第 5 章所见，任何必须随倾斜棋盘移动的对象都必须添加到其组中。
2.  在层级视图中，将 Game Grid 和 Path Manager 对象拖到 Board Group 上。在上一章中，你使用了一个大理石替代品来检查路径碰撞。条件是碰撞对象的标签被设置为`Player`。现在让我们为真实的大理石对象设置相同的标签。
3.  选择 Marble。
4.  将 Marble 的标签设置为`Player`。如果传送门和热点被禁用，在大理石上测试路径会更容易。
5.  选择传送门和热点并禁用它们。
6.  点击播放，然后通过从路径起点滚动大理石到终点来进行测试（图 8-2）。

    ![A323847_1_En_8_Fig2_HTML.jpg](img/A323847_1_En_8_Fig2_HTML.jpg)

    图 8-2.
    通过倾斜棋盘沿路径滚动大理石

在这个阶段，操作既困难又乏味，但这将构成这个小游戏的基础。在下一节中，你将学习如何帮助或阻碍大理石沿路径前进。

### 优化传送门功能

在重新投入传送门代码之前，让我们先决定它应该如何工作。目前，它会将大理石传送到指定位置，或者如果提供了多个目的地，则随机选择一个。为了发放奖励和设置障碍，你将实现一个生命值系统，该系统将决定大理石在不同条件下会发生什么。这样，你就能控制穿越传送门所带来的影响。



#### 追踪生命值

生命值将在 0 到 20 之间变化。每次弹珠与传送门的碰撞体相交时，都会增加或减少点数，并保持在 20 点范围内。由于“好”传送门和“坏”传送门的代码非常相似，其区别就在于生命值本身。负数表示坏传送门，正数则表示好传送门。

除了增加或减少生命值外，当生命值高于或低于特定阈值时，玩家还会获得奖励或受到惩罚。这样一来，当生命值降至危险低位时，玩家可以选择恢复点数；或者利用高生命值来获取优势。生命值极端情况下的功能是让路径进度沿路径向前或向后移动。向前移动时，弹珠将被传送到新激活的路径进度位置。向后惩罚时，弹珠将被发送到已加载到脚本中的随机位置之一。

1.  打开 `MarbleManager` 脚本。
2.  添加 `health` 变量：

```
    public int health = 10; // 初始生命值设为中间值 10
    ```

值为 10 时，弹珠从良好的中间值开始。当你实现路径位置调整时，它们仅在生命值非常高或非常低时才会生效。
3.  保存脚本。`PortalHopper` 脚本位于“好”和“坏”两种触发对象上。你可以在条件语句中检查正负值，以告知游戏如何响应碰撞；或者创建一个变量作为标志。最经济的方式是使用一个简单的布尔值，其中 `true` 表示好，`false` 表示坏。缺点是变量名和复选框可能不够清晰。如果你是设置者，可能会记住这些赋值，但在工作室环境中，可能由其他人负责。你经常会在其他各种代码中看到枚举的使用，因此现在是熟悉其设置方式的好时机。
4.  打开 `PortalHopper` 脚本。
5.  在与常规变量相同的区域，定义枚举：

```
    public enum HealthType {
    Good = 0, // 增加生命值和/或路径瓦片
    Bad = 1 // 减少生命值和/或路径瓦片
    }
    ```

`HealthType` 是你正在定义的自定义类型，而 `Good` 和 `Bad` 是它可以拥有的两个值。它们通过元素编号进行分配。要使用该枚举，你需要创建一个 `HealthType` 类型的变量，命名为 `healthType`，然后使用点表示法来初始化该值。枚举本质上是自定义变量类型，可以像其他任何变量一样标记为 `public`、`internal` 或 `private`。
6.  创建使用该枚举的变量并赋值：

```
    // 要使用的枚举
    public HealthType healthType = HealthType.Good;
    ```

现在，枚举最棒的部分来了——它们在 Inspector 中的显示方式。
7.  保存脚本。
8.  选择一个传送门对象，找到新的 Health Type 参数。
9.  点击下拉菜单。

两个可能的值，Good 和 Bad，可供作者选择（图 8-3）。

![A323847_1_En_8_Fig3_HTML.jpg](img/A323847_1_En_8_Fig3_HTML.jpg)

图 8-3.

由枚举在 Inspector 中创建的下拉列表

接下来，你将添加一个基础值，用于增加或减少弹珠的生命值，以及一个调整量，该调整量在设置范围、改变难度时会派上用场。

1.  继续在 `PortalHopper` 脚本中，添加以下变量：

```
    public int healthPoints = 2; // 要扣除或给予的点数
    internal int adjustment = 4; // 平均路径调整量
    ```

如果你想知道为什么不能直接将生命值翻倍来获得路径调整量，那么使用第二个变量可以让你在路径长度较短或较长时拥有更多控制权。注意 `internal` 的使用；`adjustment` 变量将对其他脚本可用，但不会暴露在 Inspector 中。
2.  在 `Start` 函数中，添加以下内容：

```
    // 设置生命值和路径调整量
    if (healthType == HealthType.Good) { // 好的游戏部件
    if (healthPoints > 4) adjustment = 5;
    else if (healthPoints < 2) adjustment = 3;
    else adjustment = 4;
    }
    else { // 坏的游戏部件
    if (healthPoints > 4) adjustment = -3;
    else if (healthPoints < 2) adjustment = -5;
    else adjustment = -4;
    healthPoints = healthPoints * -1; // 坏的生命值为负数
    }
    ```

在这个代码块中，你根据脚本所在对象的传送门类型以及生命值赋值本身，来调整生命值和路径调整量。这使得路径调整量与碰撞所获得或损失的生命值大致一致。
3.  在 `OnTriggerEnter` 函数的顶部，紧接在 return 行下方，从弹珠获取当前生命值：

```
    int health = marbleManager.health;
    ```

你已经通过首次创建 `PortalHopper` 脚本时创建的 `marbleManager` 变量与 `MarbleManager` 建立了联系，因此获取其 `health` 值很容易。
4.  接下来，为好的传送门（即正的 `healthPoints` 值）编写条件语句块：

```
    if (healthPoints > 0) { // 生命值为正
    // 调整生命值，使其不超过 20
    health += healthPoints; // 增加生命值
    if (health > 20) health = 20;
    }
    ```

由于生命值上限应为 20，你将先进行加法，然后在必要时限制该值。
5.  在其正下方，为坏的传送门添加代码：

```
    else { // 生命值为负
    // 调整生命值，使其不低于 0
    health += healthPoints; // 减少生命值
    if (health < 0) health = 0;
    }
    marbleManager.health = health; // 将调整后的值赋给弹珠的生命值
    ```

请注意，你也在添加负的 `healthPoints` 来更新弹珠的生命值。在这种情况下，点数已经是负数，因此 `+=` 执行的是减法操作。
6.  在 `marbleManager.health = health` 行下方，添加一个 `print` 语句来跟踪生命值：

```
    print (marbleManager.health);
    ```

7.  暂时将 `PortalJump` 代码保留在 `OnTriggerEnter` 函数的底部。
8.  保存脚本。
9.  激活场景中的传送门对象。
10. 找到坏传送门，并在下拉列表中将它的 Health Type 设置为 Bad。
11. 添加或移除足够多的传送门，使其拥有三个好传送门和三个坏传送门。暂时不必担心为好传送门创建额外的目的地，因为它们最终会出现在路径上。
12. 为了便于此时测试，将一个好传送门设置在棋盘的一个角落附近，将一个坏传送门设置在另一个角落附近。
13. 将好传送门的 Health Points 设置为 3。
14. 点击 Play，让弹珠滚入各个传送门，并在控制台或状态行中观察生命值的变化。检查以确保它不会超过 20 或低于 0。

随着生命值顺利变化，现在是时候处理可能伴随生命值变化而进行的路径调整了。



#### 调整路径进度

虽然调整路径进度听起来工作量很大，但你在创建游戏中使用的路径时已经做过类似的事情。路径瓦片通过 `PathCellManager` 脚本进行管理。让我们从执行调整的函数开始。你将传入用于调整的基础瓦片数量，可以是正数或负数，这样它就能知道往哪个方向移动。

1.  打开 `PathCellManager` 脚本。在调用现有函数之前，你需要更改 `lastActivated` 变量的保护级别，以便 `PortalHopper` 脚本可以访问它。你可能还记得，`Internal` 级别使其可访问，但在检查器中不可见。
2.  按如下方式更改 `lastActivated` 变量的保护级别：

```
    internal int lastActivated = -1; // 最后访问的顺序瓦片
    ```

3.  保存脚本。回到 `PortalHopper` 脚本，你将添加调用该函数的代码。有了路径调整功能后，你将根据当前生命值来区分响应。
4.  打开 `PortalHopper` 脚本。
5.  添加新变量以标识 `PathCellManager`：

```
    public PathCellManager pathCellManager;
    ```

在 `PathCellManager` 中，你已防止路径调整在路径上过度向前或向后移动。这次，你还要添加一项检查，如果玩家尚未开始路径，则阻止任何路径调整。
6.  在 `OnTriggerEnter` 函数中的 `int health =` 行下方添加以下局部变量：

```
    int currentTile = pathCellManager.lastActivated; // 当前瓦片
    ```

7.  将 `if (healthPoints > 0)` 子句的内容替换如下：

```
    // 弹珠足够强壮，可以获得路径瓦片
    if (health >= 12 && currentTile > 0){ // 弹珠足够强壮，可以获得路径瓦片
    // 增加路径
    pathCellManager.PathAdjuster(adjustment);
    }
    else { // 不够强壮，无法获得路径提升，仅增加生命值
    // 增加生命值，不超过 20
    health += healthPoints; // 增加生命值
    if (health > 20) health = 20;
    }
    ```

因此，现在如果生命值足够高（大于 11）且玩家已让弹珠在路径上开始移动，路径位置将通过调用新的 `PathAdjuster` 函数并传入要添加的基础瓦片数量来增加。调整路径时不增加生命值，否则就像重复获益。如果生命值不足以进行路径调整，则执行 `else` 子句，增加生命值。
8.  接下来，替换 `else { // health points are negative` 子句的内容，其中 `healthPoints` 为负数，表示坏传送门：

```
    // 弹珠非常虚弱，受到打击
    if (health < 5 && currentTile > 0){
    // 跳转到其中一个生成点
    marbleManager.PortalJump (delay,destination[Random.Range (0,destination.Length)]);
    // 减少路径
    pathCellManager.PathAdjuster(adjustment);
    }
    else { // 足够强壮，可以抵抗路径打击
    // 减少生命值，不低于 0
    health += healthPoints; // 减少生命值
    if (health < 0) health = 0;
    }
    ```

如果要增加的生命值为负数，且生命值小于 5，则减少路径，但不会额外扣除生命值。弹珠也会被传送到其中一个生成点。如果生命值更强，则仅扣除生命值。
9.  从 `OnTriggerEnter` 函数底部删除原始的 `marbleManager.PortalJump, int num = Random.Range` 和 `Transform tempDestination` 行。
10. 保存脚本。
11. 确保你未处于播放模式。
12. 选择六个传送门对象，并将路径管理器对象分配给“单元格路径管理器”参数。
13. 点击播放并测试新功能。记得在弹珠沿路径开始前后进行测试。

完成的路径会根据生命值和传送门类型进行增加或减少。

然而，到目前为止，弹珠在路径增加后尚未被传送到新的路径位置。你已有执行变换的方法，但缺少目标位置。为此，你需要联系 `PathCellManager` 脚本。

1.  打开 `PathCellManager` 脚本。
2.  添加以下函数：

```
    public Transform GetCurrentTile () {
    return allPathCells[lastActivated].transform;
    }
    ```

3.  保存脚本。
4.  再次打开 `PortalHopper` 脚本。
5.  在 `if (health > 12` 子句中的 `pathCellManager.PathAdjuster` 行下方，添加以下内容：

```
    // 将弹珠跳转到新的当前瓦片；
    marbleManager.PortalJump (delay,pathCellManager.GetCurrentTile());
    ```

在这一行中，你通过调用在 `PathCellManager` 脚本中创建的新函数来获取当前瓦片的变换，然后立即将其传递给 `MarbleManager` 的 `PortalJump` 函数。
6.  保存脚本。
7.  点击播放并通过滚过足够多的好传送门来触发路径增加行为进行测试。这次，弹珠会被传送到新分配的路径进度瓦片。
8.  停止播放模式。由于好传送门会将弹珠发送到动态位置，你不再需要好的掉落点。
9.  从层级视图中删除原始的“传送门掉落好”对象。你也不再需要用于设置路径调整脚本的热键。
10. 打开 `PathCellManager` 脚本。
11. 删除或注释掉 `Update` 函数的内容。
12. 保存脚本。

虽然游戏玩法更有趣了，但仍然过于可预测，无法真正吸引玩家。激活热点会让事情变得更具挑战性：

1.  选择三个热点对象。
2.  激活它们。你可能还记得，热点会暂时提高弹珠的速度，使其快速加速。如果小心接近，玩家可能一次激活多个瓦片。如果在沿路径导航时被击中，热点很容易将弹珠弹出轨道，打断弹珠的进度。
3.  点击播放并测试。

速度和可预测性的变化确实有助于游戏，但它明显缺乏危险元素。在下一节中，你将使传送门对象在视觉和位置上变得动态。

## 引入动态元素

为了改善游戏玩法和视觉吸引力，你将用动画资源替换代理传送门对象。动画将由 Mecanim 手动控制，两种类型的传送门将使用不同的放置方案，因此每个对象都将有自己的脚本来控制其动态行为。



### 游戏元素

在第 4 章中，你导入并开始设置了一些新资源。你已经调整了它们的导入设置，设置了初步动画，并调整了材质。你制作的预制件应该已经准备好放入场景中。对于这个游戏，你将使用蓝色软糖作为好传送门，薄荷糖作为坏传送门，香蕉皮作为能量增强道具。

现在也是用图集化纹理 `CellTiles` 更新单元格瓦片纹理的好时机。只有一个问题。因为新纹理包含了所有四个单元格瓦片纹理，映射会出错。如果你无法使用 DCC 应用程序来更改映射，那么当纹理被仔细地制成图集时，你或许可以更改材质的平铺和偏移。你已经为每个材质准备了单独的材质，那么让我们开始将新纹理放入每个材质中。

在开始更新材质之前，让我们快速查看一下游戏的统计数据，看看绘制调用是如何增加的：

1.  点击“播放”并在“游戏”视图中切换出“统计信息”报告。绘制调用达到了 210！让我们看看能做些什么。在“播放”模式下材质更改是永久性的，所以你可以让游戏保持运行。
2.  从“游戏资源”文件夹中，以“单列布局”同时打开“材质”和“模型纹理”文件夹，这样你就可以同时看到两者的缩略图。
3.  选择每个“单元格”材质，并将 `CellTiles` 纹理拖入纹理缩略图。棋盘看起来像一块漂亮的拼布被子。别慌！
4.  在所有四个材质中将 x 和 y 的“平铺”设置为 0.5。绘制调用仍保持在 210。让我们更改一些材质。“单元格已激活”材质使用“无光照”着色器。对于其他三个材质，你可以使用“移动/漫反射”着色器。
5.  将“移动/漫反射”着色器分配给其他三个单元格材质。绘制调用下降到了几乎一半！移除与纹理混合的颜色在这个场景中节省了大量资源。
6.  根据图 8-4 设置偏移量。

![A323847_1_En_8_Fig4_HTML.jpg](img/A323847_1_En_8_Fig4_HTML.jpg)

图 8-4.

四个单元格材质使用相同的纹理，但偏移量不同
7.  返回 Unity 编辑器，点击“播放”并滚动鼠标悬停在一两个瓦片上，检查新纹理。

现在让我们看看新的游戏棋子在新更新的棋盘上效果如何。你已经停用了热点和目标对象；接下来是传送门，这样你就能清楚地看到棋盘了。

1.  停用六个传送门对象。绘制调用下降到八次！显然，那里有些东西很耗费资源。
2.  选择所有六个传送门对象并关闭它们的“光照”组件。谜题解开了！“光照”组件是罪魁祸首。幸运的是，新的游戏对象将对游戏产生足够的视觉效果。
3.  停止“播放”模式并从传送门对象中移除“光照”组件。
4.  在“预制件”文件夹中选择“传送门好”对象并移除其“光照”组件。绘制调用保持在八次。当你重新激活网格渲染器时，你会获得更多的绘制调用，但每个对象只会增加一次。让我们引入新对象。
5.  再次停用六个传送门对象。
6.  将“弹跳器”、“旋转器”和“香蕉皮”预制件拖入“场景”视图。
7.  将它们放置在一个瓦片上，并确保它们都正好位于棋盘上方（图 8-5）。

![A323847_1_En_8_Fig5_HTML.jpg](img/A323847_1_En_8_Fig5_HTML.jpg)

图 8-5.

新单元格纹理上的三个替代新游戏棋子
8.  将这三个对象拖到“棋盘组对象”上。
9.  选择一个“传送门坏”对象，右键单击其“传送门料斗”组件，然后选择“复制组件”。
10. 选择“旋转器”对象，右键单击其任意组件标签，然后选择“粘贴为新组件”。
11. 从一个“传送门好”对象复制“传送门料斗”组件，并将其粘贴到“弹跳器”对象上。
12. 选择一个“热点”对象，复制其“热点增强器”组件，并将其粘贴到“香蕉皮”上。

游戏棋子还需要一个碰撞器来捕获 `OnTriggerEnter` 事件。同样，“球体碰撞器”是碰撞器中资源消耗最少的。为了确保对象能获得良好的交叉检测，你将使用一个比对象网格稍小的碰撞器。这样，弹珠就不能仅仅擦过边缘就触发事件。为导入的资源添加一个干净的碰撞器的最简单方法是从现有的传送门对象中复制一个。

1.  选择一个传送门对象。
2.  复制其“球体碰撞器”组件。
3.  选择三个游戏棋子并将“球体碰撞器”组件粘贴到它们身上。
4.  将碰撞器的“半径”设置为：软糖和薄荷糖为 0.65，香蕉皮为 0.9。
5.  点击“播放”，让弹珠滚过它们并检查控制台中的生命值，确保新的传送门对象工作方式与原始对象相同。
6.  删除旧的传送门对象。

停止“播放”模式。新的游戏棋子是带有动画导入的，并且你设置了动画剪辑，但到目前为止，运行时场景中还没有任何东西在播放动画。

#### 激活 Mecanim 动画

使用 Mecanim，要在游戏中看到动画播放，你必须为每个对象设置动画控制器。

1.  在“项目”视图中创建一个新文件夹，并将其命名为 `Mecanim`。
2.  选中新文件夹后，从右键菜单中选择“创建动画控制器”。
3.  将其命名为 `Spinner Controller`。
4.  复制它以创建另外两个动画控制器。
5.  将一个命名为 `Popper Controller`，另一个命名为 `Booster Controller`。
6.  选择 `Spinner` 对象，并将 `Spinner Controller` 拖入“动画器”组件的“控制器”参数中。
7.  对另外两个对象重复此操作，为每个对象添加相应的控制器。
8.  选择 `Spinner` 对象，并双击控制器的 `Spinner Controller`。

“动画器”视图作为选项卡在“场景”视图旁边打开，所选控制器显示在右下角，并有一个默认的“任何状态”存在。

“任何状态”用于需要中断任何当前活动状态的情况，例如角色“死亡”。对于循环动画，你将把对象的动画剪辑添加为其唯一的常规状态。

1.  将 `Spinner` 的 `Spin` 剪辑从“项目”视图拖入“动画器”视图。该剪辑在视图中显示为橙色，即默认状态（图 8-6）。它会采用剪辑的名称，但可以在“检查器”中更改。

    ![A323847_1_En_8_Fig6_HTML.jpg](img/A323847_1_En_8_Fig6_HTML.jpg)

    图 8-6.

    `Spin` 剪辑成为动画器中的默认状态
2.  点击“播放”。`Spinner` 对象在视口中愉快地旋转。
3.  停止“播放”模式，并对 `Popper` 重复此过程。
4.  对于 `Banana Peel`，只将 `B Idle` 剪辑拖入“动画器”视图。
5.  点击“播放”并观看导入的动画播放。进度条在“动画器”视图中的 `B Idle` 状态上循环，显示动画在其时间轴上的进度。你最终将引入其他非循环动画，并通过脚本触发它们。
6.  停止“播放”模式，并将每个新的游戏棋子拖入“预制件”文件夹。

新的游戏资源已准备好进行一些辅助动画。

提示

你可能会想停用游戏棋子“动画器”组件中的“应用根运动”，但绝不能这样做。根运动指的是根对象上的任何变换，因此你会丢失 `Spinner` 的旋转和 `Popper` 的缩放动画！



### 颠覆玩法

为了让视觉效果和游戏玩法都更有趣，你将让两种传送门展现出不同的动态行为。软糖（现在称为“爆裂者”）会在棋盘上随机弹出，并避开路径作为着陆点。薄荷糖（又称“旋转者”）则会旋转着穿过棋盘，前往随机选择的路点。

#### 漂移旋转者

薄荷旋转者被允许穿过所有物体，因此设置起来会更简单。让我们从设置它们的路点开始。大部分路点将位于游戏网格的外围，但少数几个会位于网格内部，以便在途中偶尔改变方向。为了防止旋转者在外围跳跃，你将为其可前往的路点设置一个最小距离。

1.  将场景视图聚焦到爆裂者对象上。
2.  创建一个空的游戏对象，并将其命名为 Waypoint。
3.  保持其 Y 位置不变，将其 X 和 Z 位置设置为 0，并将视图聚焦到它。
4.  在检查器中，点击对象图标的展开箭头以打开图标下拉菜单。
5.  选择“其他”并选择 Waypoint 纹理。
6.  将新的 Waypoint 拖入预制件文件夹。

由于路点不需要任何脚本，你需要找到一种方法来识别它们，以便收集它们并将它们放入一个数组中。

1.  点击标签下拉菜单，选择“添加标签”。
2.  在元素 1 中创建一个新标签，并将其命名为 Waypoint。
3.  在项目视图中选择 Waypoint 预制件，并为其分配 Waypoint 标签。
4.  创建一个新的空游戏对象，并将其命名为 Waypoint Group。
5.  将 Waypoint 对象拖入 Waypoint Group。
6.  将 Waypoint Group 拖入 Board Group。
7.  复制 Waypoint 对象，再制作 14 个副本。
8.  按照图 8-7 所示排列它们。

![A323847_1_En_8_Fig7_HTML.jpg](img/A323847_1_En_8_Fig7_HTML.jpg)

图 8-7.

路点位置

当旋转者足够接近一个路点时，它会联系该路点的父对象以获取新的方向。随机选择的路点距离不得小于 10 个单位。

1.  创建一个新的 C# 脚本，并将其命名为 WaypointManager。
2.  将其添加到 Waypoint Group 对象上。
3.  添加以下变量：

```
    public Transform[] allWayPoints;
    int wayLength; // 数组长度；
    float minDist = 10f; // 获取新目标的最短距离
    ```

你将再次将父对象的子对象放入数组中进行处理。但这次，通过搜索带有变换组件的子对象，父对象也会被包含在内。它会作为元素 0 出现，因此在遍历数组时你需要记住这一点。
4.  在 `Awake` 函数中将路点加载到数组中：

```
    void Awake () {
    wayLength = transform.childCount;
    // 设置数组大小
    allWayPoints = new Transform [wayLength];
    // 填充数组
    allWayPoints = gameObject.GetComponentsInChildren();
    }
    ```

5.  启动为旋转者设置目的地的函数：

```
    public void GetNewTarget(Traveler requestedBy)  {
    int num = Random.Range(1,wayLength); // 获取一个随机元素编号，排除父对象（0）
    Transform tempWayPoint = allWayPoints[num]; // 获取该元素编号处的对象
    ```

在这个函数中，你传入的是请求新目的地的对象。首先，你必须检查其当前位置与候选路点之间的距离。然后，你将直接为其分配新的目的地。
6.  检查该路点是否有效：

```
    while (Vector3.Distance(requestedBy.transform.position,tempWayPoint.transform.position) < minDist) {
    num = Random.Range(1,wayLength);
    tempWayPoint = allWayPoints[num];
    }
    requestedBy.currentTarget = tempWayPoint.transform;
    }
    ```

在这个 `while` 循环中，你正在检查请求新目的地的旋转者与随机选择的路点之间的距离。如果距离小于 `minDist`，则会选择一个新的随机路点并再次检查。当所选路点不小于 `minDist` 时，你将跳出 `while` 循环，并直接将有效的路点作为目标分配给请求新目的地的对象。
7.  保存脚本，忽略与缺失的 Traveler 相关的错误；你稍后将创建它。

现在，你将创建告诉旋转者向其当前目的地移动的脚本。

1.  创建一个新的 C# 脚本，并将其命名为 Traveler。
2.  将其添加到预制件文件夹中的 Spinner 对象上。提示 如果 Unity 因为缺失 Traveler 错误而不允许你将新脚本添加到 Spinner，请在脚本编辑器中从“构建”菜单执行“全部构建”，以确保它已找到新的 Traveler 脚本。
3.  添加以下变量：

```
    public WaypointManager waypointManager;
    internal Transform currentTarget;
    float speed = 8f;
    ```

4.  在 `Start` 函数中，添加以下内容：

```
    // 获取第一个目标
    waypointManager.GetNewTarget(this); // 为此对象请求一个有效目标
    transform.LookAt(currentTarget); // 旋转此对象以面向新目标
    speed = Random.Range(speed-2, speed); // 随机化速度，使所有对象略有不同
    ```

5.  在 `Update` 函数中，添加以下内容：

```
    // 将对象移向其目标
    float step = speed * Time.deltaTime;
    transform.position = Vector3.MoveTowards(transform.position, currentTarget.position, step);
    // 检查它离目标有多近
    float dist = Vector3.Distance(currentTarget.position, transform.position);
    print(dist);
    // 如果距离太近，请求一个新的目的地
    if(dist < 0.5f) waypointManager.GetNewTarget(this);
    ```

6.  保存脚本。控制台报告的错误应该会消失。
7.  在层级视图中选择 Spinner 对象，并将 Waypoint Group 拖入其 Waypoint Manager 参数中。
8.  点击播放，观察旋转者有意地在棋盘上移动。检查控制台以查看旋转者与其当前目标目的地之间的距离。
9.  停止播放模式。
10.  注释掉 `print` 语句并再次保存脚本。
11.  通过在检查器顶部使用“应用”来更新 Spinner 预制件。
12.  再复制两个 Spinner，并将它们分散在棋盘周围。为了完全正常运行，你需要重新激活坏的传送门目的地点。
13.  选择四个 Portal Destination Bad 对象并重新激活它们。

现在，当弹珠被横冲直撞的旋转者击中时，其命运将完全由随机目的地决定。



#### 弹跳怪

弹跳怪不会像旋转怪那样在棋盘上移动。它们会随机出现在某个单元格/瓦片位置，停留几秒钟，然后跳到别处。为了不让玩家通过滚过它们而过于轻松地获得生命值，你将把它们限制在非路径位置。这样一来，如果玩家想要拾取点数，就必须离开路径。你已经编写了传送对象的代码，并且对随机化数字也非常熟悉，因此这里的挑战在于将目标位置限制在非路径瓦片上。幸运的是，快速检查目标瓦片的激活状态就能解决问题。让我们从查找新基础瓦片位置的函数开始。

1.  打开 GridManager 脚本。
2.  添加以下函数：

```
    public Vector3 GetBaseLocation () {
    int cLength = allBaseCells.Length;
    Transform tempLoc = allBaseCells[Random.Range(0,cLength)].transform;
    while (!tempLoc.gameObject.activeSelf) {
    tempLoc = allBaseCells[Random.Range(0,cLength)].transform;
    }
    return tempLoc.transform.position;
    }
    ```

这个函数有点不同。它是 `public` 的，因此可以从其他地方调用，但它不返回 `void` 或空值，而是返回一个 `Vector3` 值。内部的代码相当简单：随机获取一个基础瓦片，直到找到一个激活的为止。如果它未激活，说明它已被路径瓦片替换，不能用作弹跳怪的位置。然后返回有效瓦片的位置，即 `Vector3` 值。
3.  保存脚本。现在你可以创建控制弹跳怪行为的脚本了。
4.  创建一个新的 C# 脚本，并将其命名为 Popper_Hopper。
5.  添加以下变量：

```
    public GridManager gridManager; // 用于获取基础瓦片位置
    internal float targetTime; // 用于计时器
    internal float onTime = 5f; // 对象可见的时间
    internal float offTime = 1f; // 对象不可见的时间
    Animator animator; // 以便动画开始时间可以随机化
    ```

对于旋转怪来说，它们都用相同的动画旋转并没有问题。但对于弹跳怪，你会很快发现它们会同时上下挤压。为了解决这个视觉问题，你可以让动画片段在其时间轴的不同位置开始播放。
6.  在 `Start` 函数中添加以下代码：

```
    animator = gameObject.GetComponent();
    targetTime = Time.time + Random.Range(0f,onTime);
    animator.Play("Squash",0,Random.Range(0f,1f));
    ```

第一行识别了 Animator 组件。第二行通过分配第一次可见的时间来启动计时器。`Time.time` 是自游戏开始以来经过的时间（以秒为单位）。最后一行调整了动画片段/状态的开始时间。使用 Mechanim 时，你首先告诉它你想要哪个状态。因为你使用了拖放方法从动画片段创建状态，所以名称是相同的。下一个参数 0 表示状态所在的层。除非你在制作复杂的控制动画片段的状态机，否则你的片段会在第 0 层。再下一个参数是你希望从动画片段时间轴的哪个位置开始。片段长度被单位化，因此值 1 对应时间轴的 100%。当然，你是在指定时间轴上的一个随机位置来开始动画。接下来，你将创建计时器代码，用于关闭和打开弹跳怪，以及让它在棋盘上移动。
7.  在 `Update` 函数中，添加计时器代码：

```
    if (visible && Time.time > targetTime - offTime){
    visible = false;
    gameObject.GetComponent().enabled = false; //隐藏弹跳怪
    gameObject.GetComponent().enabled = false; //禁用碰撞体
    targetTime = Time.time + Random.Range(.5f,offTime); //设置一个新的可见时间
    }
    if (Time.time > targetTime){
    MoveIt(gridManager.GetBaseLocation());
    gameObject.GetComponent().enabled = true;//显示弹跳怪
    gameObject.GetComponent().enabled = true;//启用碰撞体
    visible = true;
    targetTime = Time.time + Random.Range(0.5f,onTime) + offTime;// 新的隐藏前时间
    }
    ```

第一个条件语句在弹跳怪跳跃之间将其隐藏。它首先检查是否已经隐藏，如果是，则不进行进一步计算。如果它是可见的并且可见时间已到，则隐藏弹跳怪，关闭碰撞体，并获取一个新的隐藏时间。在第二个条件语句中，如果时间到了，对象会被移动到一个新位置。该位置通过调用 GridManager 上的一个函数获得。接下来，对象再次变为可见，其碰撞体被启用，并为下一次隐藏时间设置计时器，同时再次将可见时间随机化一点，使其不那么可预测。
8.  接下来，创建 `MoveIt` 函数：

```
    void MoveIt (Vector3 location) {
    //变换它
    Vector3 newPos = new Vector3(transform.position.x,transform.position.y,transform.position.z);
    newPos = location;
    transform.position = newPos;
    }
    ```

这个函数使用 `gridManager.GetBaseLocation` 调用返回的位置来将弹跳怪移动到下一个位置。最后一个小的函数将为你提供一种方法，如果弹跳怪被弹珠击中，可以提前将其关闭。这将防止玩家从同一个弹跳怪身上重复获取生命值。
9.  添加以下函数：

```
    void ForceOff () {
    targetTime = Time.time; // 这会强制计时器重启
    }
    ```

将 `targetTime` 设置为 0 会强制循环重新开始。它并非关闭弹跳怪，而是将其在新位置开启。你稍后会调用这个函数，但目前它还没有连接到任何东西上。
10. 保存脚本。
11. 将脚本添加到弹跳怪预制体上，然后在层级视图中选择弹跳怪。
12. 将游戏网格对象拖拽到 Grid Manager 参数上。
13. 点击播放，观察弹跳怪在网格周围闪烁出现和消失。
14. 用弹珠滚过弹跳怪。

生命值会增加，但你可能无法判断是否是一次有效的碰撞。

你创建的最后一个函数将从 PortalHopper 中调用，那里会生成生命值。

1.  打开 PortalHopper 脚本。
2.  在 `OnTriggerEnter` 函数的底部，添加以下代码：

```
    // 如果这是弹跳怪，强制时间结束
    gameObject.SendMessage("ForceOff",SendMessageOptions.DontRequireReceiver);
    ```

这次，你使用 `SendMessage` 来调用该函数。快速查阅脚本参考文档会告诉你：“在此游戏对象上的每个 `MonoBehaviour` 上调用名为 `methodName` 的方法。”该函数（或方法）通过名称调用，因此是一个字符串。你可以使用一个可选参数，并且可以设置在没有找到该名称的函数时进行报告。好处是你不需要提供函数所在的组件/脚本。每个组件都会被搜索该函数。显然，你不会想在可能严重影响帧率的大规模搜索中使用 `SendMessage`，但在小规模场景下它非常有用。
3.  保存脚本。
4.  点击播放，滚过一些弹跳怪，观察它们在碰撞时消失。
5.  停止播放模式。
6.  再复制两个弹跳怪，总共三个。
7.  将弹跳怪随机放置在棋盘周围。
8.  点击播放，尝试不同的策略来完成路径。

弹跳怪提供了不同类型的挑战。与需要预测位置的旋转怪不同，面对弹跳怪，你必须决定是否能够安全、及时地在它们再次移动之前到达它们的位置。



#### 助推器

香蕉皮更像是一种中立游戏元素：通过精心规划，你可以一次穿过它来获得多个路径格子；但如果稍不留神，也可能被弹射到迎面而来的旋转器上。至少，它们能让弹珠迅速偏离轨道。棋盘上已经有足够多的移动元素，因此香蕉皮将保持静止，但每次至少应该从不同位置开始。为了简化操作，你将把它们编组，然后在 Start 函数中旋转整个组。

1.  将香蕉皮复制两次，这样你就有三个了，并旋转复制体以增加一些变化。
2.  将它们围绕棋盘排列，记住它们将作为一个组一起旋转。
3.  创建一个新的空游戏对象，命名为 Boosters。
4.  将其拖入 Board Group，然后将香蕉皮拖入 Boosters Group。
5.  创建一个新的 C# 脚本，命名为 Rotator。
6.  在其 Start 函数中添加以下代码：

```
    transform.Rotate(0f,Random.Range(0f,360f),0f);
    ```

7.  保存脚本并将其拖到 Boosters Group 上。
8.  多次点击 Play 来查看排列效果。

香蕉皮会随机出现在路径和基地格子上。

虽然香蕉皮不会在棋盘上移动，但你可以进一步丰富它们的功能。香蕉皮资源的动画片段被分割成了四个独立的片段。目前它被设置为使用第四个片段作为循环的待机片段。这样，当弹珠与香蕉皮相交时，你就有三个可能的命中片段可以触发。

1.  打开 HotSpotBooster 脚本。你需要一个数组来存储这些片段，并且必须通过 Animator 组件来访问动画状态。
2.  添加以下变量：

```
    public AnimationClip[] aniClip;
    internal Animator animator;
    ```

3.  在 `Start` 函数中，识别 Animator 组件：

```
    animator = GetComponent();
    ```

4.  在 `OnTriggerEnter` 函数中，在 `return` 行下方，添加以下代码：

```
    if (animator) {
    int num = Random.Range(0,aniClip.Length);
    animator.Play(aniClip[num].name,0,0);
    }
    ```

你之前已经使用过 `animator.Play`，当时你设置了弹射器，让它们的 Squash 片段在时间线上的随机位置开始播放。这次，你想让片段从头到尾完整播放，所以在随机选取一个片段后，你指定 0 作为层级，0 作为片段开始的位置。请注意，你使用的是片段的 name 字段，因为它默认被用作状态名称。如果你更改了状态的名称，则必须创建一个状态名称数组，并将其传入 `Play` 函数或方法。
5.  保存脚本。

接下来，你将在 Animator 中设置香蕉皮剩余的动画状态，并进一步了解 Unity 强大的 Mecanim 系统。

1.  选择一个香蕉皮对象，双击其 Animator 控制器以将其加载到 Animator 视图中。目前，它包含通用的 Any State 和默认状态 B Idle。
2.  在 Game Assets 文件夹中找到香蕉皮的片段，将 B1、B2 和 B3 拖入 Animator 窗口，将它们放置在 B Idle 状态上方（图 8-8）。

![A323847_1_En_8_Fig8_HTML.jpg](img/A323847_1_En_8_Fig8_HTML.jpg)

图 8-8.

Animator 视图中香蕉皮的四个状态 请记住，除了待机片段外，其他片段都没有设置为循环。如果你现在触发这些片段，它们会在播放完毕后直接停止动画。使用 Mecanim，你可以设置这些片段在播放完毕后自动恢复到待机片段。由于 Mecanim 最初是为控制角色动画而开发的，你需要防止状态之间的混合。你使用的这些片段已经在相同的中间状态开始和结束，因此无需混合。让我们开始为这三个新状态和待机状态之间创建过渡。
3.  选择 B1 状态，右键单击，然后选择 Make Transition。
4.  点击 B Idle 状态以连接新的过渡。
5.  点击新的过渡，在 Inspector 中查看它。从 B1 到 B Idle 的过渡条件默认自动设置为 Exit Time。
6.  通过将左侧时间标记移近右侧，并移动待机片段以匹配，来减少混合（图 8-9）。

![A323847_1_En_8_Fig9_HTML.jpg](img/A323847_1_En_8_Fig9_HTML.jpg)

图 8-9.

B1 和 B Idle 之间过渡的混合已减少 提示 将 B Idle 片段大幅向右移动，当你松开它时，它会自动弹回到调整后过渡的正确位置。
7.  对 B2 和 B3 片段重复此过程。新状态已准备好加载（图 8-10）。

![A323847_1_En_8_Fig10_HTML.jpg](img/A323847_1_En_8_Fig10_HTML.jpg)

图 8-10.

从一次性状态回到待机状态的过渡

请注意，没有从待机状态到其他片段状态的过渡。它们只能通过代码触发。

在 Animator 中设置好状态后，你可以继续将它们加载到 HotSpotBooster 中。

1.  在 Hierarchy 视图中选择三个香蕉皮对象。
2.  将 Ani Clips 数组的大小设置为 3，并将 B1、B2 和 B3 加载到新字段中。
3.  点击 Apply 以使用新参数更新其预制体。由于这些片段存在于 Project 视图中，它们会自动包含在预制体上。
4.  点击 Play 并让弹珠滚过香蕉皮。

这次，当弹珠滚过时，香蕉皮会做出反应。

除了一些特效之外，游戏的各个组件都已功能完备（图 8-11）。

![A323847_1_En_8_Fig11_HTML.jpg](img/A323847_1_En_8_Fig11_HTML.jpg)

图 8-11.

所有游戏元素均已就位



## 完成路径

至此，你已经能够让弹珠沿着路径滚动，并在沿途经历生命值的增减后，最终抵达路径终点瓦片。由于这是最显而易见的目标，你需要通过停止甚至隐藏其他游戏组件，并将棋盘恢复至直立位置，来告知玩家游戏已结束。路径进度由 `PathCellManager` 脚本追踪，因此从这里入手最为合理。

1.  打开 `PathCellManager` 脚本。`TogglePathTiles` 函数始终知道最后一个激活的瓦片位置。通过获取路径长度并减去 1（记住，路径数组从 0 开始），你就能得到终点瓦片的元素编号。当 `lastActivated` 变量的值等于该编号时，玩家就完成了路径。
2.  在 `ToggleTileState` 函数的底部添加以下代码：

```
    // 检查胜利者
    if(lastActivated >= pathLength - 1){
    ProcessWinner();
    }
    ```

现在，你将在 `ProcessWinner` 函数中填充路径完成时要执行的任务。
3.  开始编写 `ProcessWinner` 函数的框架：

```
    void ProcessWinner () {
    print("Winner");
    // 触发特效
    ```

4.  停止用户输入：

```
    //停止输入
    marbleManager.repressInput = true;
    ```

在棋盘重置时，你已经实现了此功能。
5.  将游戏棋盘放平：

```
    // 放平棋盘
    boardManager.StartBoardReset (4);
    ```

对于路径终点的棋盘重置，4 秒的重置时间会比较合适。
6.  停止游戏组件：

```
    // 停止游戏组件
    foreach (GameObject gp in allGamePieces) {
    gp.SetActive(false);
    }
    ```

你将在 `Awake` 函数中添加加载所有游戏组件的代码行。它们将通过标签进行识别。最简单的做法是停用它们，但一旦你能够访问，或许只想让它们停止移动。

1.  隐藏弹珠：

```
    // 隐藏弹珠
    marbleManager.gameObject.SetActive(false);
    ```

2.  显示菜单：

```
    // 显示菜单
    } // 关闭函数
    ```

在第 10 章中，你将处理游戏 GUI，因此现在只需添加占位注释。接下来，让我们看看如何创建游戏组件数组，以便处理这些对象。
3.  在脚本中添加以下变量：

```
    internal GameObject[] allGamePieces; // 存储游戏组件以便处理
    public MarbleManager marbleManager; // 用于关闭输入
    public BoardManager boardManager; // 用于将棋盘重新放平
    ```

4.  在 `Awake` 函数中，添加以下代码：

```
    //存储游戏组件对象
    allGamePieces = GameObject.FindGameObjectsWithTag("Game Piece");
    ```

5.  保存脚本。
6.  选择 Path Manager 对象，将 Board Group 对象拖拽到 Board Manager 参数上，将 Marble 拖拽到 Marble Manager 上。

当然，在测试之前，你需要先创建“Game Piece”标签。你不必使用标签的下拉菜单来访问它们；标签、排序图层和常规图层都在同一个位置。

1.  从编辑器右上角的 Layers 下拉菜单中，选择 Edit Layer。图层和标签位于同一位置，因此你可以通过 Layers 下拉菜单或任何对象的 Tag 下拉菜单来访问它们。
2.  打开 Tags 数组，在 Element 2 处添加 Game Piece。
3.  选择 Banana Peel、Spinner 和 Popper 预制体，并为每个预制体分配 Game Piece 标签。为了测试终点，你需要快速到达那里，以查看主要功能是否正常。
4.  选择九个游戏组件对象并停用它们。
5.  点击 Play，让弹珠沿着路径滚动，观察到达终点时的结果。棋盘重置，控制台中显示“Winner”消息，播放音效，并且玩家输入被禁用。接下来，让我们检查一下游戏组件。
6.  重新激活九个游戏组件。
7.  点击 Play 并测试，观察到达路径终点时的结果。游戏组件会按提示消失。只需再添加一点代码，你就可以通过禁用控制它们移动的脚本来让它们停止移动。由于 Poppers 和 Spinners 中的脚本不同，你可以通过在两个脚本中放置相同的函数来充分利用 `SendMessage`。该函数本身甚至不必有相同的内容，只需有相同的名称即可。Banana Peels 在游戏过程中没有控制其移动的脚本，但通过使用 `dontRequireReceiver`，不会抛出错误。
8.  在 `PathCellManager` 脚本中，注释掉 `gp.SetActive` 这一行。
9.  在其下方添加以下代码：

```
    gp.SendMessage("Freeze", SendMessageOptions.DontRequireReceiver);
    ```

10.  保存脚本。
11.  打开 Traveler 脚本并添加 `Freeze` 函数：

```
    public void Freeze () {
    this.enabled = false; // 禁用脚本
    }
    ```

12.  保存脚本。
13.  将相同的函数添加到 Popper_Hopper 脚本中。
14.  保存脚本。
15.  点击 Play 并测试，观察新的最终结果。这次，游戏对象停止移动，但继续各自的动画。你可以随意使用自己喜欢的终点方案。
16.  保存场景并保存项目。

无论采用哪种方式，结局都显得有些平淡。在下一章中，你将添加音效和特效。



## 总结

在本章中，你将第 6 章创建的功能与第 7 章创建的环境合并，并得以观察你的弹珠在棋盘上沿实际路径运行的效果。

为了激励玩家尝试这款小型倾斜棋盘游戏的技巧，你引入了一个生命值系统，其中“好”与“坏”传送门交互可以分别帮助或阻碍玩家沿路径前进。为了让检视面板更易读，你使用了枚举来区分两种交互类型的 Portal Hopper 脚本。

通过引入上一章开始制作的雏形游戏物件，你发现可以修改映射坐标来美化游戏瓦片，而无需在收到包含所有四种纹理的图集地图时返回 DCC 应用程序。

在用更有趣的物件替换代理对象之前，你查看了游戏中的绘制调用，并发现不仅漫反射着色器的颜色参数开销很大，而且之前使用的小型泛光灯也是主要的绘制调用消耗大户。考虑到交互需要对象包含碰撞体，你迅速从其中一个代理传送门对象复制了现有的碰撞体组件，并将其粘贴到新的游戏物件上。然而，在将物件导入场景后，你发现带有动画器组件的 Mecanim 动画需要更多工作才能让动画在场景中自动播放。你发现关键是为每个对象提供其自己的动画器控制器。这让你能够将动画剪辑作为状态引入。设置为默认状态的循环剪辑现在会在启动时自动播放动画。

接下来，你引入了一个路径点系统，借助 `transform.LookAt` 和 `MoveTowards` 方法，让旋转器在棋盘上随机来回移动。对于弹射器，你设置了一个计时器，允许你将对象随机重新定位到棋盘瓦片上。为了增加一点智能性，你通过检查随机选择的瓦片是否激活，将弹射器限制在基础瓦片上。

对于香蕉皮，你回到 Mecanim，设置了三种命中动画，使其在剪辑触发后自动将对象返回到循环的待机动画。通过脚本编写，你发现了如何让弹射器对象在动画时间线的不同点开始动画。同样的方法 `Animator.Play()` 允许你随意触发香蕉命中动画，让 Mecanim 处理返回待机状态的过程。

你的最后一个任务是阻止玩家完成路径的功能。在为此任务创建的函数中，你联系了多个脚本，以抑制玩家输入、将棋盘恢复到直立位置，并停止游戏物件执行其脚本功能，同时让它们继续播放导入的动画。

