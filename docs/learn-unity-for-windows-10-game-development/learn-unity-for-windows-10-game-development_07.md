# 7. 创建环境

既然你对一个倾斜棋盘式的“蛇梯棋”类型游戏有了初步构想，那么你的游戏需要某种路径来为玩家提供目标，并为弹珠赋予使命。好的传送门会让弹珠沿着路径前进更远，而坏的传送门则会将其送回起点。至于路径本身，由于典型的休闲游戏旨在让玩家反复游玩，因此路径要么在运行时生成，要么至少从一组可能的路径中随机选取。由于为全自动路径创建逻辑和代码超出了本书的范围，你将通过创建一个编辑系统来达成折中方案，该系统能让你快速设计路径，并以高效的小尺寸进行存储。

对于路径本身，你将使用六边形瓦片（或称单元格）。六条边允许路径向六个方向延伸，包括一些漂亮的斜向，这比简单的方形网格更有趣。在倾斜棋盘上试图精确地保持在路径上会过于困难，因此你还需要设计一种方法来追踪最后激活的瓦片，让玩家在滚离路径时不会受到惩罚。当弹珠按顺序滚过路径瓦片时，该瓦片会显示为已激活状态。只有当上一个瓦片已被激活时，弹珠才能激活下一个路径瓦片。

## 生成路径

当今休闲游戏的关键在于，它们必须能让人反复游玩且乐在其中。这意味着每次玩家启动这个小小的倾斜棋盘游戏时，游戏体验都应略有不同。道具和敌人会增加大量随机性，但路径配置也会对此有所帮助。如果你在网上搜索迷宫和路径生成器，会发现大量资料。Asset Store 中有几个在售的迷宫生成器，可以改编后用于此游戏。手动编写一个自动路径生成器并不太难，但会有些耗时。

最好的开始方式是制作一个可视化模型，模拟那些会导致生成失败（即路径生成中断）的场景。见图 7-1。

![A323847_1_En_7_Fig1_HTML.jpg](img/A323847_1_En_7_Fig1_HTML.jpg)

图 7-1.

路径生成场景

第一个导致路径生成中断的测试是当没有单元格时，如图 7-1 左侧的情况。在右侧，当为下一个路径单元格的位置找到了一个现有单元格时，会检查其相邻的路径单元格。如果没有相邻的路径单元格（父方向不被检查），则该位置有效。然而，从该单元格出发，除了一个方向外，其他所有方向都会阻止路径保持线性。如果你好奇的话，左上方向会产生歧义，因为有两个路径单元格从同一个单元格出发。确定了两个最明显的失败案例后，路径单元格生成的大致流程如下：

1.  为棋盘创建一个编号单元格的网格，并将其放入一个数组中。
2.  找到一个随机的起始单元格，并选择一个随机方向前进。
3.  沿该方向发射一条射线，以确定该位置是否有单元格。
4.  如果该位置没有单元格，则将射线旋转 60 度，再次发射，直到找到有效位置。
5.  找到有效的单元格位置后，检查该单元格的相邻单元格，确保它们都不是路径单元格。
6.  如果没有相邻的路径单元格，则接受该位置作为下一个路径单元格。如果有相邻的路径单元格，则将射线旋转 60 度，再次发射，直到找到有效位置。
7.  转到步骤 5 并重复，直到获得足够数量的路径单元格。如果无法获得足够长的路径所需的单元格，则尝试一条新路径。

如你所见，这个流程不太适合用编号步骤列表来呈现。在这种情况下，以流程图形式进行可视化表示会更有用（图 7-2）。它允许你在编写第一行代码之前，对流程进行细化和推敲细节。

![A323847_1_En_7_Fig2_HTML.jpg](img/A323847_1_En_7_Fig2_HTML.jpg)

图 7-2.

路径生成流程图

遵循此流程，你很快会发现大多数有效路径并不十分有趣，因为它们常常沿着边界“爬行”。你可以将沿三条边界的单元格都设置为不可用，但这会排除一些不错的方案。理想情况下，你应该随机决定是否包含边界单元格，但这会使代码复杂化。为了让项目持续推进，你将存储几个方案，并在运行时从中选择。如果你担心需要太多方案，别担心，你将添加一些功能，允许你轻松地手动创建和存储路径。存储这些方案占用的空间非常小，因为你只需按网格位置存储路径单元格的列表。



### 认识单元格

在着手创建路径之前，你需要确定如何标识一个已激活的单元格。最直观的方式是改变单元格上的材质。然而，在运行时切换材质通常成本较高，因此为移动平台设计更高效的方案是明智之举。如果每个单元格包含三种版本的踏脚石或瓦片对象，你就可以根据需要开启或关闭每个对象的渲染器。管理额外几何体所需的开销并不会造成太大负担，尤其是当你只有两种单元格类型：路径和非路径时。最终，所有瓦片都将使用带有图集纹理的同一材质，从而将绘制调用保持在最低限度。

通常，在创建迷宫时，每个方块（或其他形状）被称为一个单元格。在本游戏中，六边形形状类似于一个单元格，但几乎像瓦片一样扁平。“瓦片”一词也常指可以拼接的地形或其他地面部分，因此用于指代这些对象非常贴切。这两个术语都将用于指代这些对象。

这里棘手之处在于，你需要利用预制体来构建路径网格，但 Unity 可以轻松容纳数百个同名对象，因此你需要一种方法来单独标识它们。

1.  打开 TipBoard 项目。
2.  从 File 菜单中，创建一个新场景，然后将其保存为 Grid Layout。
3.  添加一个 Directional Light，并将其旋转设置为 90,0,0，使其指向地面。
4.  在 Chapter 7 Assets 文件夹中找到 BoardTiles.unitypackage，通过右键菜单（或 Assets 菜单）选择 Import Package ➤ Custom Package 将其加载到项目中。
5.  在 Import Unity Package 对话框中点击 Import。你会发现项目中新增了一个 Game Assets 文件夹，其中包含 Cell Base、Cell Path 及其材质和纹理。Cell Path 包含三个对象：父对象、Cell Dormant 和 Cell Activated。
6.  将 Cell Base 和 Cell Path 资源拖入 Hierarchy 视图。
7.  按 Ctrl+D（Mac 为 Cmd+D）复制 Cell Path 对象，并将其向右移动。
8.  在第一个 Cell Path 对象上，停用 Cell Activated 子对象。
9.  在第二个 Cell Path 对象上，停用 Cell Dormant 子对象。

这三个单元格对象（或瓦片）应能帮助玩家识别游戏目标（图 7-3）。

![A323847_1_En_7_Fig3_HTML.jpg](img/A323847_1_En_7_Fig3_HTML.jpg)

图 7-3.

三种单元格对象配置

### 准备资源

当你计划多次使用某个对象时，应立即为其创建预制体。随着场景的发展，你可以向预制体添加内容，场景中的实例会自动更新以接收新更改。请按照以下步骤创建预制体：

1.  删除显示 Cell Activated 子对象的 Cell Path 对象。
2.  选择另一个 Cell Path 对象，并激活其 Cell Activated 子对象。在运行时停用一个对象很容易，但重新激活它则不然，因为它处于非活动状态，无法通过 `GameObject.Find()` 访问。在你的游戏中，你将通过启用和禁用 Mesh Renderer 来控制可见性。
3.  在 Inspector 中禁用 Cell Activated 子对象的 Mesh Renderer。为了追踪弹珠，路径瓦片必须具有碰撞体。Sphere Collider 是最经济的，并且与单元格的六边形形状紧密贴合。
4.  从 Component 菜单中选择 Physics，然后为 Cell Path 对象添加一个 Sphere Collider。
5.  将碰撞体的 Radius 设置为 0.85。保持碰撞体小于六边形，可以防止玩家轻微擦过角落而激活瓦片。
6.  将碰撞体设置为 Is Trigger。
7.  右键点击 Sphere Collider 的组件标签，选择 Copy Component。
8.  将 Cell Path 对象拖入 Prefabs 文件夹。这样就创建了一个 Cell Path 的预制体。
9.  在 Hierarchy 视图中选择 Cell Base 对象。
10. 将光标悬停在任意组件标签上，右键点击，选择 Paste Component As New。
11. 将 Cell Base 对象拖入 Prefabs 文件夹。
12. 在 Prefabs 文件夹中，对于 Cell Base 和 Cell Dormant 对象，禁用 Mesh Renderer 的 Cast Shadows 参数。阴影在任何时候都成本高昂，应尽可能关闭。激活版本的单元格使用 Unlit 着色器，因此不会接收阴影。它的两个阴影参数都可以关闭。
13. 在 Cell Activated 的 Mesh Renderer 组件中关闭两个阴影参数。Cell Path 的预制体已安全创建，你可以将其从场景中删除。你将使用 Cell Base 对象进行一些布局练习，因此它可以暂时留在场景中。
14. 检查场景中的对象，确保其阴影参数已更新以匹配预制体。
15. 在 Hierarchy 视图中选择 Cell Path 对象，并将其从场景中删除。

让我们看看使用 Cell Base 创建网格有多简单：

1.  在 Hierarchy 视图中选择 Cell Base 对象。
2.  使用 Ctrl+D（Mac 为 Cmd+D），将对象复制大约三到四次。如预期，在 Hierarchy 视图中，所有克隆体都具有相同的名称。
3.  从底部向上选择新的单元格，在 x 方向上将它们分开，使得 Hierarchy 视图列表中的第一个对象位于 Scene 视图的左侧，最后一个对象位于右侧（图 7-4）。

![A323847_1_En_7_Fig4_HTML.jpg](img/A323847_1_En_7_Fig4_HTML.jpg)

图 7-4.

基础瓦片网格 与旧版 Unity 不同，Hierarchy 视图不再按字母顺序显示，而是按对象添加到场景的顺序显示。这对于网格布局等任务非常有用，因为你可能有许多同名对象，但需要按特定顺序处理它们。利用 Unity 的顶点吸附功能，对齐对象出奇地简单。
4.  选择第二个单元格。
5.  按住键盘上的 V 键，将光标移动到六边形的左下角（图 7-5）。

![A323847_1_En_7_Fig5_HTML.jpg](img/A323847_1_En_7_Fig5_HTML.jpg)

图 7-5.



使用顶点吸附功能，操作手柄会吸附到左下角。  
6.  按住鼠标按钮并拖动单元格，使其与左侧相邻的单元格对齐。  
7.  继续按住 V 键，选中中间的六边形并将其向左移动，使其吸附到第二个单元格。  
8.  对剩余单元格重复此操作，并检查确保顶部顶点已吸附在一起。到目前为止一切顺利。你可能会认为网格布局会非常轻松（双关语）。但问题出现在复制多个对象时，它们在层级视图中的顺序可能出乎意料。  
9.  选中所有单元格对象，使用 Ctrl+D（Mac 为 Cmd+D）进行复制。  
10.  保持选中状态，将它们拖到第一行下方，然后使用顶点吸附功能将其放置到位。  
11.  点击新行中最左侧的第一个单元格。

在层级视图中，该单元格显示在列表末尾（图 7-6）。只要记住创建顺序的规则，通常不会引发问题；但如果你希望以更符合逻辑的方式（至少对习惯从左到右阅读的人来说）解析列表，就需要进行大量重新排列。

![A323847_1_En_7_Fig6_HTML.jpg](img/A323847_1_En_7_Fig6_HTML.jpg)

图 7-6.  
复制对象的意外列表顺序

虽然顺序对本实验无关紧要，但对最终网格布局至关重要。此外，当你创建完整网格的预制体时，顺序可能再次改变。幸运的是，鉴于最终布局中包含了大量瓦片，在下一节中你将使用随导入的 Unity 包中其他对象一同提供的预制网格。

1.  删除场景视图中的现有单元格对象。  
2.  在预制体文件夹中找到 Game Grid 预制体。  
3.  将其拖入层级视图。  
4.  将场景视图设置为顶部等距视图。  
5.  选中主摄像机。  
6.  从 GameObject 菜单中选择 Align with View。  
7.  调整摄像机位置，直到在游戏视图中获得良好的单元格网格视图（图 7-7）。

![A323847_1_En_7_Fig7_HTML.jpg](img/A323847_1_En_7_Fig7_HTML.jpg)

图 7-7.  
游戏视图中的基础瓦片或单元格网格  
8.  选中其中一个单元格。虽然创建 Game Grid 子对象时使用了 Cell Base 预制体，但当你为原始 Cell Base 预制体添加碰撞体后，这些子对象并未更新。在撰写本文时，尚不支持创建预制体的预制体。幸运的是，你可以同时为多个对象添加组件。  
9.  在项目视图中选中 Cell Base 预制体，将光标悬停在 Sphere Collider 组件的标签上，然后选择 Copy Component。  
10.  在预制体文件夹中打开 Game Grid，并选中其所有 Cell Base 子对象。  
11.  将光标置于检查器窗口中某个组件标签上，右键单击，然后选择 Paste Component as New。  
12.  在层级视图中选中一个 Cell Base 对象，确保它已接收碰撞体组件。

碰撞体会出现在层级视图中每个 Base Cell 对象上。

你可以继续推进并设置实际游戏的网格，但稍加努力，还可以添加更多代码，并利用它生成一些路径数据。

### 制作路径

首先需要考虑的是需要使用多少个路径单元格或瓦片。正如之前多次提到的，使用 Instantiate 和 Destroy 在场景中添加和移除预制体对移动设备来说成本过高。对于路径，你将使用一个现有对象数组，这些对象会根据需要激活并定位。这还能让你调整游戏难度。

为了能够手动设计路径，流程如下：

1.  构建一个基础单元格数组和一个路径单元格数组。  
2.  选择一个基础单元格作为路径起点，并记录其元素编号。  
3.  取出下一个可用的路径单元格，将其移动到基础单元格的位置。  
4.  激活它。  
5.  将基础位置添加到一个用于记录路径的数组中。  
6.  如果选中了最后添加的路径单元格，则反转该过程。

处理运行时需要激活和停用的对象时，你需要一种在它们未激活时也能找到它们的方法。为此，你将在 `Awake` 函数中创建数组。`Awake` 函数在 `Start` 函数之前执行，你将在 `Start` 函数中初始化对象的激活状态。让我们为每个路径单元格的父对象创建一个脚本。由于子对象会继承父对象的变换，你需要确保父对象的位置均为 (0,0,0)。

1.  创建一个新的空游戏对象，命名为 Path Manager。  
2.  将其位置设置为 (0,0,0)。  
3.  在 Game Scripts 文件夹中创建一个新的 C# 脚本，命名为 PathCells。  
4.  添加以下变量：

```
    public Renderer activatedCell;
    public Renderer dormantCell;
    ```

在此游戏版本中，你只有两个子对象来表示瓦片的状态。在更复杂的版本中，你可能需要跟踪多个状态，因此你将使用 `GetComponentsInChildren` 查找子对象。由于所有路径单元格都相同，你知道元素 0 是激活的瓦片，元素 1 是休眠的瓦片。单元格变量设置为 `public`，以便你可以直接从其他脚本更改其参数。  
5.  在 `Start` 函数上方添加一个 `Awake` 函数，如下所示：

```
    void Awake () {
    // 创建子对象的临时数组
    Renderer[] child = gameObject.GetComponentsInChildren();
    // 识别并分配子对象
    activatedCell = child[0];
    dormantCell = child[1];
    }
    ```

6.  保存脚本。  
7.  将脚本拖到项目视图中预制体文件夹内的 Cell Path 预制体上。  
8.  将 Cell Path 预制体拖入场景视图，将其 Y 位置设置为 0，然后拖到 Game Grid 的右侧。快速检查基础单元格会发现它们的位置略低于 0，因此路径瓦片在视觉上会稍高一些。  
9.  将 Cell Path 对象拖到层级视图中的 Path Manager 对象上。  
10.  选中 Cell Path 对象，复制它直到拥有 35 个对象。

PathCells 脚本目前尚未执行任何操作，但最终它将把单元格的位置存储到路径单元格数组中，同时存储包含单元格子对象的数组。你接下来创建的脚本将帮助你在地图网格上创建路径。

1.  创建另一个新的 C# 脚本，命名为 PathCellManager。  
2.  将其添加到 Path Manager 对象。  
3.  打开脚本，添加路径单元格数组的变量：

```
    public PathCells[] allPathCells;
    ```

4.  创建一个 `Awake` 函数并创建数组：

```
    void Awake () {
    // 使用子对象数量设置数组大小
    allPathCells = new PathCells[transform.childCount];
    // 查找所有包含 PathCells 组件的子对象，并将其放入数组
    allPathCells = gameObject.GetComponentsInChildren();
    }
    ```


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


`Awake` 函数在 `Start` 函数之前被评估。传统上会将 `Awake` 函数放在 `Start` 函数之上，但顺序不影响任何内容。Unity 数组的大小不可调整，因此您要么像之前那样在 Inspector 中设置大小，要么像本例中这样，在变量声明后设置大小。`GetComponentsInChildren` 函数也会搜索子对象的子对象，因此搜索 Transform 组件会返回所有 Cell Path 对象及其每个子对象。由于您将通过 Cell Path 对象的 `PathCells` 脚本/组件来联系它们，因此您指定 `PathCells` 作为要搜索的组件类型。`childCount` 仅返回一个对象拥有的子对象数量，不包括孙对象，因此它不需要任何调整。
5.  保存脚本。
6.  点击 Play 并检查 Path Manager 对象，查看它为 All Path Cells 数组生成的 Cell Path 对象列表。安全存储 Cell Path 对象后，您可以在 `Start` 函数中处理它们的活动状态。
7.  停止 Play 模式。
8.  在 `Start` 函数中，添加以下代码：

```
    // 停用 Cell Path 对象
    foreach (PathCells cells in allPathCells) {
    cells.gameObject.SetActive(false);
    }
    ```

`foreach` 循环遍历数组，并在本例中执行活动状态的更改。由于这些对象已添加到内存中的数组，您将能够重新激活它们。
9.  保存脚本。
10. 点击 Play 并检查 Cell Path 对象是否已停用。让我们继续并预先定义将处理路径选择的函数。
11. 预先定义这两个函数：

```
    public void AddPathCell(int elementNum, Transform location) {
    }
    // FIXME 仅用于路径设计 *********
    public void RemovePathCell(int elementNum) {
    }
    ```

当您在本章中创建各种脚本时，某些代码将仅在游戏设置过程中使用。到了发布的时候，为了效率并防止玩家引发问题，您需要禁用它。通过添加以 `FIXME` 开头的注释，您将能够在发布前快速定位并进行更改。
12. 保存脚本。

与 Cell Path 对象一样，Cell Base 对象将与其父对象通信，因此它们需要一个脚本来管理数据和其他功能：

1.  创建一个新的 C# 脚本并将其命名为 BaseCells。
2.  在 Project 视图中选择 Game Grid 预制体上的第一个 Cell Base 对象，并将新脚本拖到它上面。如果您检查其他 Cell Base 对象，您会发现它并未添加到其余对象上。正如您在添加 Sphere Collider 时发现的那样，您可以一次性选择它们并快速添加。
3.  选择 Game Grid 预制体上其余的 Cell Base 对象。
4.  从 Component 菜单中，选择 Scripts，然后选择 BaseCells 脚本。接下来，您将为 Cell Base 对象创建一个数组。再次，您将使用 `GetComponentsInChildren` 来识别这些对象。这次，您将搜索 BaseCells 组件。当然，管理基础单元的最佳位置是它们的父对象 Game Grid。
5.  创建一个新的 C# 脚本并将其命名为 GridManager。
6.  将其拖到 Hierarchy 视图中的 Game Grid 对象上。
7.  打开脚本并为 Cell Base 对象的数组添加变量：

```
    public BaseCells [] allBaseCells;
    ```

8.  创建一个 `Awake` 函数并创建数组：

```
    void Awake () {
    // 使用子对象数量设置数组大小
    allBaseCells = new BaseCells [transform.childCount];
    // 查找所有子对象并将它们放入数组
    allBaseCells = gameObject.GetComponentsInChildren();
    }
    ```

现在您已经生成了数组，您可以通过遍历新数组并将元素编号发送给各个 Cell Base 对象来为它们分配元素编号。
9.  在 `Awake` 函数中，数组填充完毕后，添加以下代码：

```
    // 通知 Cell Base 对象它们的元素编号
    for (int x = 0; x < allBaseCells.Length; x++) {
    allBaseCells[x].elementNum = x;
    }
    ```

10. 保存脚本。

在测试之前，Cell Base 对象需要一个变量来存储它们的元素编号。稍后，当被选中时，它们必须联系 PathCellManager 脚本来标识它们的元素编号。它们已经有一个碰撞器，因此它们已准备好接收选择事件。Cell Base 对象上的碰撞器仅用于路径设计过程，在发布前必须移除。

让我们回到 BaseCells 脚本并添加一些代码，以消除控制台报告的错误：

1.  打开 BaseCells 脚本。
2.  添加以下变量：

```
    public PathCellManager pathCellManager; // Path Manager 对象上的组件
    public int elementNum; // 分配给此单元对象的元素编号
    ```

在资源管理不那么重要的桌面应用程序中，您会使用 `GameObject.Find` 来定位 Path Manager 对象，然后使用 `GetComponent` 来识别 PathCellManager 组件。问题是 `GameObject.Find` 必须遍历整个场景才能找到该对象。虽然在 `Start` 函数中一次性使用可能不是问题，但在本例中，有超过 100 个对象都要查找同一个对象并遍历场景。通过从相反的方向处理任务，您应该会高效得多。
3.  保存 BaseCells 脚本。关于缺少变量的错误消失了。
4.  切换到 GridManager 脚本，添加以下变量：

```
    public PathCellManager pathCellManager;
    ```

5.  在 `Awake` 函数中，在 `allBaseCells[x].elementNum = x` 这一行下面，添加以下代码：

```
    allBaseCells[x].pathCellManager = pathCellManager;
    ```

现在您可以手动分配 Path Manager 对象一次，它将自动分配给 100 多个 Cell Path 对象。
6.  保存脚本。
7.  在 Hierarchy 视图中选择 Game Grid 对象，并将 Path Manager 对象拖到其 Grid Manager 组件的 Path Cell Manager 参数上。
8.  点击 Play，然后检查几个 Cell Base 对象，查看 Path Manager 对象是否已正确分配（图 7-8）。

![A323847_1_En_7_Fig8_HTML.jpg](img/A323847_1_En_7_Fig8_HTML.jpg)

图 7-8.

运行时找到的 Path Manager 及其 PathCellManager 组件 解决了这个小问题后，让我们回到 BaseCells 脚本。Cell Base 对象在被选中时必须将其元素编号发送回 PathCellManager，因此您需要一个 `OnMouseDown` 函数。如果您担心多平台问题，您现在设置的功能仅用于游戏设置。
9.  在 Base Cells 脚本中，创建一个 `OnMouseDown` 函数来接收选择：

```
    //FIXME 仅用于路径设计 *************
    void OnMouseDown () {
    pathCellManager.AddPathCell(elementNum, transform);
    gameObject.SetActive(false);
    }
    ```

除了 GridManager 将分配的元素编号外，为了节省时间，被选中的对象还将在被停用前发送其位置。
10. 保存脚本。
11. 点击 Play 并尝试在 Game 视图中选择基础单元来创建路径。单元在被选中时会消失（图 7-9）。

![A323847_1_En_7_Fig9_HTML.jpg](img/A323847_1_En_7_Fig9_HTML.jpg)

图 7-9.

当基础瓦片被选中并停用时，路径显现出来



现在，你将了解如何用“路径单元”对象填充最近空出的位置。你需要将一个路径单元对象带到指定位置，然后激活它。这里的技巧是要留意哪些路径单元对象已经被使用过。为此，你需要跟踪下一个待用元素的编号。路径单元对象也应该在其对象池中跟踪自己的元素编号。让我们回到 `PathCells` 脚本中，添加一些代码：

1.  在 `PathCells` 脚本中，添加以下变量：

```
    PathCellManager pathCellManager;
    public int pathElement; // 该对象在路径数组中的元素编号
    public int baseElement; // 它将要替换的单元格的元素编号
    ```

2.  保存脚本。  
3.  打开 `PathCellManager` 脚本。  
4.  添加以下变量来跟踪下一个可用的路径单元对象：

```
    public int nextInLine; // 路径对象池中下一个可用的元素编号
    ```

`Start` 函数中已经有一个 `foreach` 循环，用于遍历路径单元格并停用它们。与其将其改为 `for` 循环，不如添加一个局部变量作为计数器，该计数器本质上就是元素编号。  
5.  在 `Start` 函数中，`foreach` 行上方，添加以下局部变量：

```
    int x = 0; // 计数器
    ```

6.  在 `foreach` 循环内部，`SetActive` 行上方，添加以下代码：

```
    allPathCells[x].pathElement = x++; // 将其元素编号分配给它，然后递增 x
    ```

这里的 `x` 在赋值之后才会递增，因此以这种方式使用是安全的。  
7.  保存脚本。  
8.  点击“播放”并在层级视图中检查路径单元对象，查看它们是否存储了各自的路径元素编号。

完成一些“文书工作”后，让我们来看看如何激活路径单元对象并将其移动到空出的基础单元位置。拾取操作会将你带到 `PathCellManager` 脚本，被拾取的单元格刚刚将其位置和元素编号发送给了 `AddPathCell` 函数。首要任务应该是确保你没有用完所有的路径单元对象：

1.  打开 `PathCellManager` 脚本。  
2.  在 `AddPathCell` 函数中，添加以下代码：

```
    if (nextInLine >= allPathCells.Length) return;
    ```

3.  现在添加管理路径单元的代码：

```
    //激活下一个路径单元
    PathCells cell = allPathCells[nextInLine]; // 将其赋值给一个临时变量以便处理
    cell.gameObject.SetActive(true);
    ```

这里你访问了数组中的下一个路径单元对象，将其赋值给一个临时变量，然后激活它。  
4.  添加以下代码：

```
    //变换其位置
    cell.transform.position = location.position;
    ```

使用传入函数的基础单元对象的 `location`（它正在替换该基础单元），将其移动到新位置。  
5.  现在添加以下代码：

```
    // 将基础单元的元素编号存储在此路径单元中
    cell.baseElement = elementNum;
    ```

存储基础单元对象的元素编号，以便在路径单元对象从路径中移除时能够识别并重新激活它。  
6.  最后，添加剩余的代码：

```
    // 递增 nextInLine
    nextInLine++;
    // 停用基础单元
    location.gameObject.SetActive(false);
    ```

最后一部分在检查到有有效的路径单元对象可以替换基础单元后，在此处停用基础单元，这样你就可以在 `PathCells` 脚本中将其注释掉（该脚本中没有进行检查）。  
7.  保存脚本。  
8.  在 `BaseCells` 脚本中，注释掉 `gameObject.SetActive(false)` 这一行，因为现在它由 `PathCellManager` 脚本处理。  
9.  保存脚本。  
10. 点击“播放”并尝试创建一条路径。

### 标记路径起始瓦片

你可能在想，如果能有一种快速识别起始瓦片的方法就好了。因为 `allPathCells` 数组中元素 0 的瓦片总是第一个被使用的，你可以简单地为其分配一个不同的材质：

1.  在 Game Assets ➤ Materials 文件夹中找到 Cell Dormant 材质。  
2.  复制它，并将追加的 1 替换为 Start。  
3.  将其主色调改为浅绿色以作区分。

你可能认为事情应该很简单。你可能认为可以更改第一个路径单元的 Cell Dormant 材质，一切就都好了，但对象的加载顺序可能不遵循层级列表中的顺序。在路径列表生成后，为第一个路径单元分配一个不同的材质是一种安全的方法：

1.  在 `PathCellManager` 脚本中，添加一个变量来保存起始材质：

    ```
    public Material startMaterial;
    ```

2.  在 `Start` 函数的底部，添加以下代码：

    ```
    allPathCells[0].dormantCell.material = startMaterial;// 分配起始瓦片材质
    ```

3.  保存脚本。  
4.  在层级视图中选择 Path Manager 对象，并将新的 Cell Dormant Start 材质分配给它 Start Material 参数。  
5.  点击“播放”并创建一条路径。起始瓦片会被清晰标记（图 7-10）。

    ![A323847_1_En_7_Fig10_HTML.jpg](img/A323847_1_En_7_Fig10_HTML.jpg)

    图 7-10.

    起始瓦片被清晰标记

### 编写撤销功能脚本

当然，你现在可能在想，如果改变主意时能够撤销一个路径单元会很方便。这个功能工作量较小，因为你不需要把路径单元放回去，只需停用它即可。下次使用该单元时，它会被移动到下一个位置。现在，你将编写撤销功能的脚本。

1.  回到 `PathCells` 脚本，在 `Start` 函数中赋值 `pathCellManager` 组件：

    ```
    pathCellManager = transform.parent.GetComponent();
    ```

    通过使用 `transform.parent` 向上遍历组件层级，你可以获取组件的父级，然后从那里向下获取任何兄弟组件。  
2.  添加以下函数：

    ```
    //FIXME 仅用于路径设计 *************
    void OnMouseDown () {
    pathCellManager.RemovePathCell(baseElement);
    }
    ```

    这里，被关闭的基础单元对象的元素编号被发送回去进行处理。  
3.  保存脚本。  
4.  打开 `PathCellsManager` 脚本。  
5.  在 `RemovePathCell` 函数中，添加以下代码：

    ```
    // 停用当前路径单元
    PathCells cell = allPathCells[nextInLine - 1];
    cell.gameObject.SetActive(false);
    // 使用元素编号参数重新激活此位置的基础单元
    gridManager.allBaseCells[elementNum].gameObject.SetActive(true);
    // 递减 nextInLine
    nextInLine--;
    ```

    你需要先识别游戏网格的 `GridManager` 组件，然后才能测试代码，因为它持有基础单元对象的数组。  
6.  继续在 `PathCellsManager` 脚本中，添加以下变量：

    ```
    public GridManager gridManager;
    ```

7.  保存脚本。  
8.  在层级视图中选择 Path Manager 对象，并将 Game Grid 对象拖拽到其 Base Cell 组件的 Grid Manager 参数上。  
9.  点击“播放”并测试撤销功能。  

只要你按照正确的顺序创建和撤销路径，该功能就足够了。

提示

要创建有效的路径，请仅按正确顺序添加和移除瓦片。

显然，有很多方法可以让这个小路径设计器更可靠，例如添加对象池耗尽警告，以及强制你只能按顺序创建路径。如果你想花时间让代码更健壮，可以在阅读完本章最后一节（该节限制玩家不能按错误顺序激活瓦片）之后，再回过头来优化它。



### 保存路径

目前，你添加的功能已能按预期工作——你可以创建路径，这些路径能生成一个按顺序排列的单元格基座元素列表。但关键问题是，如何保存它们？答案是：将其保存为预制件。为此，你需要创建一个对象，其唯一用途就是按正确顺序保存路径单元格元素数组：

1.  创建一个新的空游戏对象，命名为 Path List。
2.  创建一个新的 C# 脚本，命名为 PathLister。
3.  将其添加到 Path List 对象上。为了存储数字，这次你将尝试一些不同的方法。你将使用列表（List）而不是数组（Array）。列表可以根据需要动态增长或缩小，让你能使用任意数量的路径单元格。简单的关卡可以使用较少、不那么复杂的路径，而较难的关卡则可以使用更多的路径瓦片和复杂的图案。关于列表，首先要知道的是，它们并不包含在脚本顶部的常规引用中。
4.  在脚本顶部，紧挨着常规引用下方，按照图 7-11 所示添加以下代码：

![A323847_1_En_7_Fig11_HTML.jpg](img/A323847_1_En_7_Fig11_HTML.jpg)

图 7-11.

为列表引用 System.Collections.Generic

```
    using System.Collections.Generic; // 列表需要此引用
    // 此脚本仅用于路径设计 ***************
    ```

5.  在类声明下方添加以下变量：

```
    public List pathList;
    public int lastIn = 0;
    ```

注意语法：类型跟在 `List` 后面。
6.  并添加一个变量来保存可选的纹理：

```
    // 此路径的可选纹理图像
    public Texture thumbnail ;
    ```

7.  添加两个管理列表的小函数：

```
    public void AddToList (int newNum) {
    pathList.Add(newNum);
    lastIn++;
    }
    public void RemoveFromList () {
    lastIn--;
    pathList.RemoveAt(lastIn);
    }
    ```

使用列表时，元素通过 `Add` 方法添加到列表末尾。通过跟踪最后一个元素的编号（即 `lastIn` 变量），你可以使用 `RemoveAt` 从列表中移除该元素。注意使用 `++` 和 `--` 来递增和递减 `lastIn` 的值。
8.  保存脚本。

提供给列表的元素编号将来自 PathCellManager 脚本：

1.  打开 PathCellManager 脚本。
2.  添加一个变量来保存对列表的访问：

```
    public PathLister pathLister;
    ```

3.  在 `AddPathCell` 函数的底部，添加以下代码：

```
    //FIXME 添加到路径列表，仅用于设计 **************
    pathLister.AddToList (elementNum);
    ```

4.  在 `RemovePathCell` 函数的底部，添加以下代码：

```
    //FIXME 从路径列表移除，仅用于设计 **************
    pathLister.RemoveFromList ();
    ```

5.  保存脚本。
6.  在层级视图中选择 Path Manager 对象，然后将 Path List 对象拖拽到其新的 Path Lister 参数上。
7.  点击 Play，并在开始创建路径之前选择 Path List 对象。
8.  展开 Path List 参数以查看添加和移除操作。

当你设计路径时，单元格基座元素会被添加或移除。

现在，是时候创建预制件了。让我们先创建一个文件夹来存储你的创作，以便在实际游戏中使用：

1.  在 Prefabs 文件夹中，创建一个新文件夹并命名为 Paths。
2.  再次点击 Play，并创建一个值得保存的路径。
3.  在 Play 模式下，将 Path List 对象拖拽到新的 Paths 文件夹中。提示：你可能想为每个路径截个图，并将其缩小为缩略图大小以便参考，这样就不会重复创建相同的路径了。你可以将其添加到 Prefab 的 Path 文件夹中的 Path List 对象上。
4.  停止 Play 模式。
5.  检查新预制件中的列表。元素编号保持不变。
6.  重复此过程。当你将新创建的预制件拖入文件夹时，它们的名称甚至会自动递增编号。
7.  重复操作，直到你至少拥有四个路径列表。

图 7-12 展示了几种可能的配置。

![A323847_1_En_7_Fig12_HTML.jpg](img/A323847_1_En_7_Fig12_HTML.jpg)

图 7-12.

几种可能的路径

### 加载路径

重用路径模板应该相当简单，因为你已经拥有了大部分代码。现在，你将把该功能添加到 PathCellManager 脚本中：

1.  在 PathCellManager 脚本中，添加以下代码：

    ```
    using System.Collections.Generic; // 列表需要此引用
    ```

2.  添加以下变量：

    ```
    public PathLister[] paths; // 包含路径列表的预制件数组
    int pathLength; // 所选路径的长度
    ```

3.  保存脚本。
4.  选择 Path Manager，并将其 Paths 数组的 Size 设置为你创建的路径数量。
5.  将路径预制件拖拽到对应的元素槽中。
6.  回到 PathCellManager 脚本，创建加载路径的函数：

    ```
    void LoadPath () {
    // 随机选择一条路径
    int num = Random.Range(0, paths.Length);
    // 遍历列表，并处理每个路径单元格对象
    foreach(int x in paths[num].pathList){
    AddPathCell(x,gridManager.allBaseCells[x].transform);
    }
    pathLength = paths[num].lastIn;
    }
    ```

    最后一行存储了所选列表的长度（即其 `lastIn` 参数），这样你就能知道何时到达路径的终点。`allPathCells` 数组保存了所有可用的路径单元格对象，因此它无法告诉你当前路径使用了多少个。`transform.childCount` 方法返回的是子对象的数量，而非活动子对象的数量，所以它也无济于事。
7.  在 `Start` 函数的底部调用该函数：

    ```
    // 加载预制的路径，设计更多路径时请注释掉此行
    LoadPath(); // 设计路径时请注释掉此行
    ```

8.  保存脚本。
9.  多次点击 Play，查看预制件路径被加载的情况。

由于选择的随机数是真正随机的，你可能会遇到重复的路径。游戏最终会有足够多的内容，这应该不会成为问题，但你或许希望研究一下如何更好地控制随机生成的数字。

## 激活路径

有了快速创建和重用路径的方法，现在是时候添加最后的路径功能了。玩家必须沿着路径滚动弹珠，到达终点瓦片。当弹珠与瓦片的碰撞器相交时，该瓦片应该“亮起”，或以其他方式指示已到达该检查点。为了让玩家保持在路径上，瓦片只有在按顺序被触发时才会亮起。此外，传送门可以让弹珠在路径上向前或向后跳跃。这需要对路径状态进行全面的管理。你已经有了一个很好的路径单元格对象列表可供使用，因此你将编写代码来导航这个列表。



### 更改瓦片

首先要处理的游戏功能是瓦片被激活时的视觉反馈。激活时，你需要开启“已激活单元格”子对象的网格渲染器，并关闭“休眠单元格”子对象的网格渲染器。由于父对象已包含管理自身的代码，因此值得提前获取子对象的网格渲染器组件以便快速访问。你将通过 `PathCellManager` 脚本来切换状态，因为它包含了路径单元格对象的数组。

1.  打开 `PathCellManager` 脚本。
2.  添加以下函数：

```
    public void ToggleTileState (PathCells cell) {
    // 获取渲染器组件的当前状态
    if (cell.activatedCell.renderer.enabled) {
    cell.activatedCell.renderer.enabled = false;
    cell.dormantCell.renderer.enabled = true;
    }
    else {
    cell.activatedCell.renderer.enabled = true;
    cell.dormantCell.renderer.enabled = false;
    }
    }
    ```

在此函数中，你传入想要更改的单元格/瓦片，检查休眠子对象上网格渲染器的状态，然后相应地切换两个单元格的网格渲染器状态。接下来，我们设置一种简单的方法来测试与碰撞体的交互。
3.  保存脚本。
4.  回到 `PathCells` 脚本，添加以下内容：

```
    void OnTriggerEnter (Collider collider) {
    if (collider.tag != "Player") return;
    pathCellManager.ToggleTileState(this);
    }
    ```

如果你想知道为什么不直接从单元格切换瓦片，请记住路径本身是由 `PathCellManager` 脚本管理的，并且它最终将拥有控制权。因此，参数 `this` 将单元格（更准确地说，是其 `PathCells` 脚本）传回给 `PathCellManager` 脚本。你可能还注意到，这里没有检查碰撞体的对象名称，而是再次检查其标签。正如你之前发现的，Unity 提供了多种方法来识别（或在此例中过滤）对象以进行特殊处理。标签让你可以自由地检查多个相关对象。
5.  保存脚本。

现在，你需要一种快速测试新代码的方法。最简单的方法是在运行时在场景视图中拖动一个对象。这样，你就不必添加碰撞地面、担心驱动它或其他小问题。

1.  在层级视图中双击其中一个基础单元格，将视图聚焦到该单元格。
2.  创建一个新的球体对象，并将其标签设置为 `Player`。
3.  添加一个刚体组件，并取消勾选“使用重力”复选框。
4.  确保球体与游戏瓦片相交，然后将视图设置为顶视等轴测图，并将其拖离网格。
5.  点击“播放”并选中球体。
6.  沿着路径拖动球体，观察瓦片在激活和休眠状态之间切换。

下一步是找出刚刚被切换的是哪个瓦片，并将信息报告回 `PathCellManager`。单元格已经知道自己在路径瓦片（或单元格）列表中的顺序，并且通信已经传回 `PathCellManager`，因此你只需向 `ToggleTileState` 函数添加一个额外参数即可。

1.  在 `PathCellManager` 脚本中，按如下方式修改 `ToggleTileState` 函数：

```
    public void ToggleTileState (PathCells cell, int pathPosition) {
    ```

2.  在函数顶部添加一条 `print` 语句来检查编号：

```
    print (pathPosition);
    ```

3.  保存脚本。由于更改了函数中的参数，你需要在每个调用该函数的地方进行相应修改。
4.  在 `PathCells` 脚本中，将 `pathCellManager.ToggleTileState` 行修改为以下内容：

```
    pathCellManager.ToggleTileState(this,pathElement);
    ```

5.  保存脚本。
6.  点击“播放”，使用球体按路径顺序切换瓦片。无论你从路径的哪一端开始，控制台中的打印输出都应该是顺序的。
7.  注释掉或删除 `print` 语句。
8.  保存脚本。

### 设置顺序进度

既然你已经有了知道自己在路径上位置的方法，就可以稍微改变规则了。仔细想想，只要你记住上一个激活瓦片的编号，如果下一个瓦片是 +1，你就可以继续前进。那么，第一个任务就是保存当前的路径位置。`PathCellManager` 脚本负责路径监控，所以这就是你要开始的地方。

1.  打开 `PathCellManager` 脚本。
2.  添加以下变量：

    ```
    int lastActivated = -1; // 最后访问的顺序瓦片
    ```

    注意初始化为 -1。这样第一个瓦片（元素 0）将是有效的。
3.  在 `ToggleTileState` 函数的顶部，添加以下内容：

    ```
    //在处理前检查有效位置
    if (pathPosition != (lastActivated + 1)) return;
    ```

4.  在函数的底部，添加以下内容：

    ```
    lastActivated++; // 递增位置
    ```

5.  保存脚本。
6.  点击“播放”并使用球体进行测试。

这一次，单元格只会在从起点到终点被触发时才会激活。



### 处理外部影响

路径功能的最后一部分将根据某些外部影响（例如传送门）来增加或减少最后激活的路径位置。两者的机制相同，但位置会根据输入的数字向正方向或负方向移动。更新路径的机制与 `ToggleTileState` 函数中的类似。正如你可能已经猜到的，此功能也将在 PathCellsManager 脚本中处理：

1.  打开 PathCellsManager 脚本。
2.  在 `Update` 函数中添加以下内容以便于测试：

    ```
    // 这仅用于测试 ***************
    if(Input.GetKeyDown("up")) PathAdjuster(4);
    if(Input.GetKeyDown("down")) PathAdjuster(-4);
    ```

3.  现在开始编写 `PathAdjuster` 函数：

    ```
    public void PathAdjuster (int tiles) {
    if(lastActivated == -1) return;
    ```

    在玩家将弹珠滚上路径之前，不允许进行任何路径调整。`tiles` 参数是调整的基础量。
4.  接下来，对调整量进行一点随机化：

    ```
    // 随机化基础量
    int newAdj = Random.Range(tiles - 1, tiles + 1);
    ```

5.  开始 `for` 循环：

    ```
    for (int x = 0; x < Mathf.Abs(newAdj); x++) {
    ```

    这有点棘手。你想要循环执行代码 `newAdj` 次，但当 `newAdj` 为负数时，该数量已经小于结束条件。这里的解决方案是使用该数字的绝对值（去掉任何负号）。`Mathf` 类将让你能够访问各种通常不可用的数学函数。
6.  在脚本参考中搜索 `Mathf`，看看还有哪些其他有趣的函数可用。
7.  添加执行工作的代码：

    ```
    // 向前，如果它是正数
    if(newAdj >= 0) {
    lastActivated++;
    // 获取要激活的新瓦片
    PathCells cell = allPathCells[lastActivated];
    cell.activatedCell.renderer.enabled = true;
    cell.dormantCell.renderer.enabled = false;
    }
    else { // 向后，如果它是负数
    // 获取最后激活的瓦片
    PathCells cell = allPathCells[lastActivated];
    cell.activatedCell.renderer.enabled = false;
    cell.dormantCell.renderer.enabled = true;
    lastActivated--;
    }
    ```

8.  结束 `for` 循环并关闭函数：

    ```
    }
    }
    ```

9.  保存脚本。
10. 测试：在场景视图中使用球体手动激活大约一半的路径，然后在游戏视图中单击以将焦点切换到它，接着按向上或向下箭头键，使激活的瓦片位置向后或向前跳跃。

功能已经实现，但你需要进行一些检查来处理路径的起点和终点。假设路径不能减少到第一个瓦片 `lastActivated` = 0 之前，并且不能直接跳到最后一个瓦片 `pathLength` - 2。

1.  在 `if(newAdj >= 0)` 条件语句的顶部，添加以下内容：

    ```
    if(lastActivated > pathLength-3) return;
    ```

2.  在 `else` 的顶部，添加以下内容：

    ```
    if(lastActivated < 1) return;
    ```

3.  保存脚本。
4.  点击播放并测试。新代码可以安全地防止路径出现越界错误，或允许玩家在不尝试路径的情况下完成游戏。
5.  停用测试球体。

### 添加新的游戏棋子

下一章将介绍上一章设计的功能，并将其与新的游戏棋子结合起来，以增强你的新棋盘环境。这些游戏棋子将极大地影响弹珠的进程，因此应该配得上你的新环境。让我们导入资源并进行初始设置：

1.  创建一个新场景并将其命名为 Ani Test。
2.  从第 7 章的资源文件夹中，将三个纹理文件 BambooFence、CellTiles.tiff 和 GamePieces.psd 拖入 Game Assets ➤ Model Textures 文件夹。这两个新纹理已被图集化，以包含多个对象的纹理（图 7-13）。

![A323847_1_En_7_Fig13_HTML.jpg](img/A323847_1_En_7_Fig13_HTML.jpg)

图 7-13.

新的图集化纹理
3.  将四个 .fbx 文件——Bamboo Wall、Banana Peel、Gumdrop 和 Peppermint——拖入 Game Assets 文件夹。这三个新的游戏棋子都使用相同的材质 GamePieces。
4.  在项目视图中选择 GamePieces 材质。
5.  将其主颜色设置为白色。提示 某些 DCC 应用程序不会像 Unity 那样将漫反射颜色与漫反射纹理贴图混合，因此导入时检查生成的材质的主颜色总是一个好主意。
6.  在检查器中查看新的游戏棋子（图 7-14）。

![A323847_1_En_7_Fig14_HTML.jpg](img/A323847_1_En_7_Fig14_HTML.jpg)

图 7-14.

新的香蕉皮、软糖和薄荷糖游戏棋子
你可能已经猜到，香蕉皮将作为加速触发器来加快弹珠的速度。软糖将成为好的传送门对象，而薄荷糖将成为坏的传送门对象。软糖和薄荷糖对象都有简单的变换动画。它们几乎不需要设置，但动画剪辑需要重命名。
7.  在项目视图中选择 Gumdrop 资源。在动画部分，将其剪辑重命名为 Squash。
8.  在剪辑名称下，点击 Clamp Range。创建 Gumdrop 的文件设置为 60 帧动画，但 Gumdrop 只动画了 30 帧——因此提示要 Clamp Range。
9.  将剪辑设置为循环时间，然后点击 Apply。
10. 对 Peppermint 重复此操作，将其剪辑命名为 Spin 并勾选循环时间。

香蕉皮对象更复杂。与你在第 4 章中设置的角色一样，它也有一个骨骼系统。这个不是人形的，因此你将保持其动画类型设置为 Generic。它的四个剪辑中有三个将是弹珠滚过香蕉皮时发生的随机动画，第四个将是标准的空闲动画。香蕉皮相对于其他游戏棋子来说有点大，因此你将首先设置其缩放比例：

1.  选择 Banana Peel 资源，在模型部分将其缩放因子设置为 0.008，然后点击 Apply。
2.  在装备部分，将其根节点设置为 Banana Peel。
3.  在动画部分，根据图 7-15 创建四个动画剪辑。

![A323847_1_En_7_Fig15_HTML.jpg](img/A323847_1_En_7_Fig15_HTML.jpg)

图 7-15.

香蕉皮动画剪辑
4.  仅将 B Idle 剪辑设置为循环时间，然后点击 Apply。要完成动画设置，你必须将对象放入场景并连接 Mecanim 功能。
5.  将三个新的游戏棋子拖入场景视图（图 7-16）。

![A323847_1_En_7_Fig16_HTML.jpg](img/A323847_1_En_7_Fig16_HTML.jpg)

图 7-16.

Ani Test 场景中的三个新游戏棋子
6.  将 Peppermint 重命名为 Spinner，将 Gumdrop 重命名为 Popper。
7.  将三个新的游戏棋子分别拖入 Prefabs 文件夹。
8.  保存场景并保存项目。

在下一章中，你将使用 Mecanim 激活动画，并在将新资源连接到现有功能并扩展其视觉吸引力时，添加一些意想不到的动画。



## 总结

在本章中，你引入了更多资源，并开始为游戏创建环境。从几个六边形瓦片（或称单元格）开始，你学习了如何使用顶点捕捉来加速场景中资源布局的流程。接着，你经历了创建代码的过程，这些代码通过使用网格渲染器来管理路径瓦片的可见性。通过进一步优化，你发现阴影投射开销很大，并学会了评估对象的阴影投射需求。

尽管你导入了一个完整的六边形网格，但你了解到目前 Unity 不支持预制体的嵌套，不过你可以通过选择多个对象来添加组件。在创建管理路径瓦片的代码时，你发现 Unity 中的常规数组大小是固定的。为了创建一个在路径编辑过程中可以动态增减的路径瓦片列表，你发现了列表（List），但发现它并非自动包含在内，必须引入`system.Collections.generic`才能使用。

在添加了管理路径设计与创建的代码后，你发现这些路径可以在运行时轻松保存为预制体，从而允许你在实际游戏中读取这些数据。现在有了随机选择的路径，你完成了路径管理代码，使其能够追踪玩家在路径上的当前位置，高亮已完成的瓦片，并允许外部来源控制玩家在路径上前进或后退。

最后，你引入了几个新资源，设置了它们的动画剪辑，并将它们保存为预制体，为将它们整合到游戏中做好准备。

