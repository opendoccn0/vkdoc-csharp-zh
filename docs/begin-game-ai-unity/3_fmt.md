# 三、路径和路点

在上一章中，我们看到了如何创建一个3D对象，并使它在空间中向特定的点移动。如您所料，这些代码在复杂的环境中无法工作；例如，如果你把小立方体放入迷宫，它将永远无法到达目标坐标。这类问题属于寻路范畴，其重点是在图中寻找最优路径。寻路可以用来解决几乎所有的问题，只要它是一个图形问题。

在这一章中，我们将会看到我们如何使用称为图形和搜索算法的基本数学工具来解决寻路问题。我们将介绍理论和基本概念，然后我们将深入研究一些最有趣的Unity和C#技术的实现。

## 3.1 图表

一个**图**是一组用于表示概念间**关系**的**节点**（或顶点）和**边**。基本上，节点代表概念，而边代表连接这些概念的关系。这些关系可以是单向或双向的。当一个图由单向边组成时，称之为**有向**，而当它由双向边组成时，称之为**无向**（图3-1）。

![img/491049_1_En_3_Fig1_HTML.jpg](img/491049_1_En_3_Fig1_HTML.jpg)
图3-1 无向图和有向图的比较

我们能想到的最简单的例子就是地图，节点代表地点，边代表街道。例如，在图3-2中，你可以看到英国主要火车路线的地图，其中节点是车站，边是连接车站的铁轨。

图3-2中地图的边缘代表动词*is-connected-to*。比如图3-2中伦敦和多佛的关系，可以表示为`London` `is-connected-to` `Dover`。

![img/491049_1_En_3_Fig2_HTML.jpg](img/491049_1_En_3_Fig2_HTML.jpg)
图3-2 英国主要铁路的地图是一张无向图

英国的火车路线图是一张无向图。事实上，这两个车站是双向连接的，这意味着你可以从伦敦到多佛，再从多佛回到伦敦。

道路和铁路不是唯一可以用图表建模的东西。例如，家谱是一个有向图，描述了同一家庭成员之间的父母关系。在这种情况下，边所代表的概念是`generated`。在图3-3中，你可以看到我家谱的一部分作为例子。连接我和我父母的边可以表示为`Dad` `generated` `Me`和`Mom` `generated` `Me`。有向图和无向图的区别在于连接是单向的，所以不能以相反的顺序遍历。

![img/491049_1_En_3_Fig3_HTML.jpg](img/491049_1_En_3_Fig3_HTML.jpg)
图3-3 家谱是一个有向图

你必须记住的最重要的概念是，每个被建模为图的问题都可以通过在图中找到一条路径来解决。

比如我们再挑图3-2（英国铁路）。假设你在爱丁堡有一个朋友，你刚到伦敦。你想去看你的朋友，所以你决定坐火车。从伦敦到爱丁堡你应该走哪条路？为了回答你的问题，你看一下地图，发现有许多路径可以选择，最短的路径是前往约克，然后是纽卡斯尔，最后是爱丁堡。原来你在这里！你在图中找到了一条路径，你解决了问题！但是我们怎样才能教会NPC人做同样的事情呢？

现在我们知道了什么是图，让我们看看如何用它来表示地图，然后我们会发现如何编写一个NPC来智能地遍历地图以到达一个任意选择的点。

## 3.2 路点

在空间中表示地点和坐标的传统方式是使用**路点**。路点是旅行路线上标记特定位置的点。可能是标注重要的地标，主要路线的变化等等。它们被所有的导航系统使用，从制图到基于GPS的导航系统，甚至是最简单的地图，比如藏宝图（图3-4）。

将图形搜索算法应用到航路点系统非常容易，因为它们实际上是图形！这就是为什么我们的寻路算法的第一个实现将基于航路点系统。这不是目前在游戏中最常用的创建地图的方式，但它是一个非常有趣的起点，因为它可以帮助你更好地理解更复杂或现代的技术是如何工作的，以及图形和搜索算法是如何工作的。

![img/491049_1_En_3_Fig4_HTML.jpg](img/491049_1_En_3_Fig4_HTML.jpg)
图3-4 航路点广泛用于制图，甚至是非常简单的地图

### 简单的路径

先说简单的吧！我们将建立一条由路点组成的路径，并指导我们的代理走过这条路径。

创建一个新的3D项目，在默认场景中，右键单击层次，选择创建➤3D对象➤平面，将平面定位在坐标X=10, Y=0, Z=0，所有轴的比例值为10，如图3-5所示。

![img/491049_1_En_3_Fig5_HTML.jpg](img/491049_1_En_3_Fig5_HTML.jpg)
图3-5 平面的坐标值和比例值

现在我们需要创建更多的对象。首先，我们将创建代表代理的对象。因此，再次右键单击层次窗口，选择创建➤三维物体➤立方体，并将其重命名为代理，并将其放置在平面的任何地方；唯一重要的是，它正好放在平面上，所以看起来像是在平面上运动。您可以使用图3-6中的设置作为参考。

![img/491049_1_En_3_Fig6_HTML.jpg](img/491049_1_En_3_Fig6_HTML.jpg)
图3-6 代理的坐标值和比例值

现在，我们需要创建实际的路点来标记我们的代理将遵循的路径。

我们将使用简单的3D球体制作航路点，因此让我们通过右键单击层次并选择3D对象➤球体来创建一些3D球体。按照你喜欢的顺序放置球体。比如图3-7，你可以看到我把它们放在了一个圆圈里。

![img/491049_1_En_3_Fig7_HTML.jpg](img/491049_1_En_3_Fig7_HTML.jpg)
图3-7 航路点正在创建一个圆形路径

现在我们已经设置好了，我们只需要创建代码来让代理走路标路径。

计划是创建一个包含所有路点的数组，并遍历这些路点，以允许代理按照它们在数组中的排序顺序一个接一个地走向它们。一旦代理到达最后一个航路点，它将从第一个航路点重新开始。我们将使用我们在第二章中学到的知识来实现代理的动作。

创建一个新的C#脚本（右键单击“资源”面板➤创建➤C#脚本），将其重命名为`WalkWP.cs`，并将其分配给代理对象（立方体）；你可以通过简单地将脚本拖放到游戏对象上来实现。和往常一样，我会给你看代码，然后我会解释每一行和整体逻辑。

```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class WalkWP : MonoBehaviour
{
    public GameObject[] path;
    private Vector3 goal;
    private float speed = 4.0f;
    private float accuracy = 0.5f;
    private float rotSpeed = 4f;
    private int curNode = 0;

    void Update()
    {
        goal = new Vector3(path[curNode].transform.position.x,
                           this.transform.position.y, path[curNode].transform.position.z);
        Vector3 direction = goal - this.transform.position;

        if (direction.magnitude > accuracy)
        {
            this.transform.rotation = Quaternion.Slerp(this.transform.rotation, Quaternion.LookRotation(direction), Time.deltaTime * rotSpeed);
            this.transform.Translate(0, 0, speed * Time.deltaTime);
        }
        else
        {
            if (curNode < path.Length - 1)
            {
                curNode++;
            }
            else
            {
                curNode = 0;
            }
        }
    }
}
```

# 创建路点系统与迷宫导航

## 路点系统代码解析

在**第 7 行**，我们声明一个数组来保存路点，这样我们就可以遍历它们。将它声明为公共变量将允许我们从检查器中填充它。

在**第 9 行**，我们声明了包含代理需要达到的当前目标的变量。每次代理到达当前目标时，该目标将随路径数组中的下一个航路点更新。

在**第 10–12 行**处，我们声明并设置与代理的移动相关的值，如它的移动速度（第 10 行）、它的旋转速度（第 12 行）和精确度（第 11 行），精确度是代理从目标停止的距离。

在**第 13 行**，我们声明 `curNode`，它将保存数组路径中的索引，该索引指向我们认为是代理当前目标的当前路点。

在更新函数中，有我们需要利用我们的路点路径的所有逻辑。

在**第 17 行**，我们用我们从路径数组中选取的当前航路点更新目标，而在**第 18 行**，我们设置代理的方向指向新目标。

在**第 21 行**，我们根据精度值检查代理是否足够接近目标，如果不是，我们旋转代理面向目标（第 23 行），然后我们将它向前移动速度值（第 24 行）。

从**第 21 行**到**第 36 行**，有逻辑更新指向路径数组中当前航路点的数组索引。如果代理足够接近目标，我们希望更新索引，因此在下一次迭代中，我们可以用下一个航路点更新目标。因此，正如我们所说的，我们检查索引 `curNode` 的值是否仍然在数组的边界内（第 28 行），如果是，我们将它加 1（第 30 行），这样在下一次迭代中，我们可以将目标设置为路径中的下一个路点；否则，我们将索引设置为零，这样我们可以从数组中的第一个路点重新开始。

## Unity 编辑器中的路径设置

现在回到 Unity 编辑器，从层次结构中选择对象代理，在检查器中，你会看到我们刚刚在脚本文件中创建的路径数组，如图 3-8 所示。

![img/491049_1_En_3_Fig8_HTML.jpg](img/491049_1_En_3_Fig8_HTML.jpg)

**图 3-8** 路径数组为空（大小= 0）

要填充数组，您需要将路点游戏对象（球体）拖放到检查器中的数组名称上。为此，您必须选择对象代理并锁定其检查器页面，这样当您选择另一个对象时，它就不会被替换。要锁定检查器页面，您可以点按“检查器”标签标题上的小挂锁。一旦点击，挂锁图标将变成关闭的挂锁（图 3-9 ）。您可以通过再次点按挂锁来再次解锁。

![img/491049_1_En_3_Fig9_HTML.jpg](img/491049_1_En_3_Fig9_HTML.jpg)

**图 3-9** 挂锁是关闭的；这意味着当选择另一个对象时，当前的检查器页面不会被替换

锁定检查器页面后，从层级或 3D 场景窗口中选择所有的路点对象（球体），拖动它们，并将其放在检查器中的路径数组上，以用它们填充路径数组（图 3-10 ）。

![img/491049_1_En_3_Fig10_HTML.jpg](img/491049_1_En_3_Fig10_HTML.jpg)

**图 3-10** 路径数组现在填充了所有的路点

现在一切都设置好了，我们只需要测试它。保存并运行游戏！你会看到代理人走来走去，一个接一个地跟随所有的路点。现在所有的逻辑都正常工作了，您可以重新安排路点的位置，为代理创建不同的路径。

## 迷宫！

我们看到了如何创建一个路点系统来构建一条路径，以便代理可以沿着这些点移动。我们现在将进行下一步，创建一些更复杂的东西。我们将使用棋盘游戏的原理来表示 3D 空间：在一个网格中划分 3D 空间，每个方格都是一个航点。就像在跳棋这样的棋盘游戏中一样（图 3-11 ），我们的代理只能在这些路点/方格之间移动。瓷砖可以是可行走的或不可行走的，这取决于我们的游戏规则；我们的目标是教代理如何在迷宫中移动并到达目标——这将是我们指定的瓷砖。

![img/491049_1_En_3_Fig11_HTML.jpg](img/491049_1_En_3_Fig11_HTML.jpg)

**图 3-11** 跳棋板。棋盘游戏中的棋盘可以很容易地用图形来表示

**注意**：使用网格并不是创建航点系统的唯一方法，也不是最好的方法。这只是其中一种方法，我个人认为这是最简单和最直接的方法之一，对于学习目的来说至关重要。用航点系统来表现你的世界的最佳方式取决于你在游戏或应用中需要做什么。软件工程不是关于绝对的答案或背诵公式，而是关于使用科学原理来设计和实现问题的适当解决方案。

在代码中，这将被表示为一个 2D 矩阵，其中每个元素都是一个路点。我们将通过实现一个名为 `Node` 的自定义类来存储与每个路点相关的信息（记住路点代表与节点相同的概念）。

让我们从创建一个新的 3D 项目开始，在默认场景中，让我们修改 `Main Camera` 对象的视点。我们希望它直接面对地板，这样我们就可以从顶部看到场景。为此，从 `Hierarchy` 窗口选择 `Main Camera`，并将其在 `Inspector` 中的 `Position` 更改为 `X = 15, Y = 35, Z = 15`，将其 `Rotation` 更改为 `X = 90, Y = 0, Z = 0`。

通过右击 `Hierarchy` 窗口并选择 `3D Object` ➤ `Plane`，创建一个 3D 项目并在场景中创建新的 3D 平面。

选择新创建的飞机，在检查器中将其 `Position` 更改为 `X = 10, Y = 0, Z = 0`，将其 `Scale` 更改为 `X = 10, Y = 10, Z = 10`，如图 3-12 所示。这只是一个静态的空白平面，作为地图的基础。

![img/491049_1_En_3_Fig12_HTML.jpg](img/491049_1_En_3_Fig12_HTML.jpg)

**图 3-12** 在检查器中看到的平面对象的属性

现在，通过右键单击层次窗口并选择 `3D Object` ➤ `Cube`，为代理创建一个新对象。将这个立方体称为“代理”，并将其位置更改为 `X = 0, Y = 0, Z = 0`（图 3-13 ）。

![img/491049_1_En_3_Fig13_HTML.jpg](img/491049_1_En_3_Fig13_HTML.jpg)

**图 3-13** 检查器中显示的对象代理的属性

最后，我们需要创建一个对象，用图形表示 3D 世界中的一个路点。当然，只要我们有这些点的坐标，就不需要视觉表现，但是视觉化屏幕上发生的事情会让我们更容易理解正在发生的事情。所以创建一个新的平面，右击层次窗口，选择 `3D Object` ➤ `Plane`，并将其命名为航路点。然后，如图 3-14 所示，将其 `Position` 属性改为 `X = 0, Y = 0, Z = 0`，将其 `Scale` 值改为 `X = 0.4, Y = 1, and Z = 0.4`。

![img/491049_1_En_3_Fig14_HTML.jpg](img/491049_1_En_3_Fig14_HTML.jpg)

**图 3-14** 在检查器中看到的航路点对象的属性

现在拖动 `Waypoint` 对象并放到 `Assets` 窗口中。该操作会将对象变成一个 `prefab`，这是一个可重复使用的对象。我们将需要它作为一个预置来为地图生成所有的路点。你现在可以从 `Hierarchy` 窗口中删除该对象，因为它现在已经在 `Assets` 窗口中了。

我们还需要不同的材料来应用到路点上，将它们标记为可行走或不可行走，并标记出最终目标点。因此，通过右击 `Assets` 窗口并选择 `Create` ➤ `Material` 并在 `Inspector` 窗口中更改它们的颜色值，创建三种不同颜色的三个 `Materials`。称它们为 `GoalMat`、`PointMat`、`WallMat`。`waypoint` 的默认材质应该是 `PointMat`，所以将其拖放到对象 `Waypoint` 上；该操作将把材料应用到 `prefab`。

好了，现在场景和物体都设置好了，我们可以专注于代码了。右键单击 `Assets` 窗口，选择 `Create` ➤ `C# Script`，调用新脚本 `GridWP.cs`，双击它在你喜欢的编辑器中打开。

正如我们所说的，我们需要一个 `Node` 类来表示路点，我们可以在这里创建它，在 `GridWP.cs` 里面，所以让我们开始吧！

```markdown
```cs
1.   public class GridWP : MonoBehaviour
2.   {
3.
4.       public class Node
5.       {
6.           private int depth;
7.           private bool walkable;
8.
9.           private GameObject waypoint = new GameObject();
10.           private List<Node> neighbors = new List<Node>();
11.
12.           public int Depth { get => depth; set => depth = value; }
13.           public bool Walkable { get => walkable; set => walkable = value; }
14.
15.           public GameObject Waypoint { get => waypoint; set => waypoint = value; }
16.
17.           public List<Node> Neighbors { get => neighbors; set => neighbors = value; }
18.
19.           public Node()
20.           {
21.               this.depth = -1;
22.               this.walkable = true;
23.           }
24.
25.           public Node(bool walkable)
26.           {
27.               this.depth = -1;
28.               this.walkable = walkable;
29.           }
30.
31.           public override bool Equals(System.Object obj)
32.           {
33.               if (obj == null) return false;
34.               Node n = obj as Node;
35.               if ((System.Object)n == null)
36.               {
37.                   return false;
38.               }
39.               if (this.waypoint.transform.position.x == n.Waypoint.transform.position.x &&
40.                   this.waypoint.transform.position.z == n.Waypoint.transform.position.z)
41.               {
42.                   return true;
43.               }
44.               return false;
45.           }
46.       }
47.   }
```

在第 6 行，我们声明了一个变量，它表示当前节点相对于开始节点在图中位置的深度。我们将在图搜索算法的实现中使用这些信息来重建最短路径。

在第 7 行，我们声明了一个`walkable`变量，它将告诉我们这个节点是否是可行走的。

在第 9 行，我们声明了一个`GameObject`变量，该变量将用于存储我们在`Unity Editor`中创建的`Waypoint prefab`的实例。对`GameObject`的引用将允许我们轻松地做一些事情，比如根据材料的特性在路点上应用材料，并获得 3D 空间中的坐标。

在第 10 行，我们声明了一个`Nodes`的`List`，它将包含对当前节点的邻居的所有节点的引用。对于单词邻居，我指的是直接连接到当前节点的任何节点。在这种情况下，节点代表网格中的瓦片，如果它们在网格中在四个基本方向之一上相邻，则它们是连接的:上、下、左、右；我们不考虑对角线运动。

第 12–16 行只是在第 4–8 行中定义的类属性的获取器和设置器。

在第 18–22 行中，我们定义了基本的类构造函数方法，该方法采用零参数并用预定义的值设置属性。我们默认将`depth`设置为负值(第 21 行),因为这是一种我们在运行算法时无法获得的值，因为目标节点和起始节点之间的距离只能是正值。我们还将`walkable`属性设置为 true，因为我们希望新节点在默认情况下是可行走的(第 22 行)。

在第 24–28 行，我们定义了另一个构造函数来快速地将一个节点在创建过程中设置为不可行走。这个构造函数与前一个构造函数之间唯一不同的是，它使用一个布尔参数(第 26 行)来初始化`walkable`属性(第 29 行)。

在第 30–44 行，我们覆盖了节点类的 Equal 方法，以定义我们自己比较节点的方式。事实上，Equal 是用来比较两个对象的方法，这两个对象是同一个类的实例；通过覆盖它，我们可以重新定义它们应该被比较的方式。在这种情况下，我们说如果两个节点包含相同的 X 和 Z 坐标，则它们是等价的。我们将在搜索算法中使用这种方法来检查我们是否到达了目标节点。

现在我们有了`Node`类，我们需要更多的变量来声明为`GridWP`的属性。让我们列出它们并快速描述它们:

```cs
1.   public Node[,] grid;
2.   List<Node> path = new List<Node>();
3.   int curNode = 0;
4.
5.   public GameObject prefabWaypoint;
6.   public Material goalMat;
7.   public Material wallMat;
8.
9.   Vector3 goal;
10.   float speed = 4.0f;
11.   float accuracy = 0.5f;
12.   float rotSpeed = 4f;
13.
14.   int spacing = 5;
15.
16.   Node startNode;
17.   Node endNode;
```

在第 1 行，我们定义了一个矩阵，用于存储我们所有的路点。这个矩阵将空间表示为棋盘游戏中的平铺棋盘，正如我们在上一节中所说的。

在第 2 行，我们声明了一个节点列表，我们将使用它来表示代理到达列表中每个路点/节点所走的最终路径。将使用第 3 行定义的计数器遍历列表。

在第 5–7 行，我们声明了公共字段，这些字段将包含我们的`Waypoint prefab`以及代表目标和不可行走节点的不同材料，而在第 14 行，我们定义了一个整数变量，我们将使用它作为偏移量，在 3D 场景中的点之间放置一些空间。对于每个节点，我们将创建一个`Waypoint prefab`的实例，以便可以在 3D 空间中直观地表示该节点。

在第 9–12 行，我们声明了一些我们在上一节已经看到的变量。这些变量是目标、速度、准确性和旋转速度，它们将有助于实现代理在 3D 空间中的实际移动。代理如何向目标点移动的原理是相同的，但逻辑会有点不同，因为我们有一个构成路径的点的列表，而不仅仅是单个节点。第一次将目标设置为路径列表的第一个节点，当代理到达该节点时，它将更改为列表中的下一个节点。

最后，在第 16 行和第 17 行，我们定义了两个容器，我们将在其中放置对起始和最终节点的引用。

好了，我们声明完变量了；现在我们可以通过实现一些方法来关注实际的功能。

正如我们所说的，对于每个节点，我们都需要它的相邻节点的列表，并将其存储在`neighbors`属性中。所以我们写一个方法来计算这个列表。我们假设我们将收到一个对包含所有节点的矩阵的引用，以及我们想要计算其相邻节点的当前节点的坐标。

仅考虑四个基本方向来计算相邻节点:上、下、左、右–这意味着我们最多有四个相邻节点。

为了以我刚才解释的方式获得 2D 矩阵中的相邻节点，我们需要将行号和列号加 1 或减 1。例如，给定一个名为`M`的矩阵，我们可以得到一个元素在坐标`Mr，c`处的邻居，如下所示:

```cs
Up: M[r-1, c]
Right: M[r, c+1]
Down: M[r+1, c]
Left: M[r, c-1]
```

现在我们有了一个策略，让我们编写这个方法的代码。这将放在`GridWP`类内部，但在`Node`类外部。
```

在签名中，我们声明该方法返回一个表示相邻节点列表的节点列表，并接受三个参数:标记为`m`的矩阵和我们要计算其相邻节点的矩阵中的坐标，标记为`I`和`j`(`第 1 行`)。

```cs
 1\.       List<Node> getAdjacentNodes(Node[,] m, int i, int j)
 2\.       {
 3\.           List<Node> l = new List<Node>();
 4.
 5\.           // node up
 6\.           if (i-1 >= 0)
 7\.               if (m[i-1, j].Walkable)
 8\.               {
 9\.                   l.Add(m[i - 1, j]);
 10\.               }
 11.
 12\.           // node down
 13\.           if (i+1 < m.GetLength(0))
 14\.               if (m[i + 1, j].Walkable)
 15\.               {
 16\.                   l.Add(m[i + 1, j]);
 17\.               }
 18.
 19\.           // node left
 20\.           if (j-1 >= 0)
 21\.               if (m[i, j - 1].Walkable)
 22\.               {
 23\.                   l.Add(m[i, j-1]);
 24\.               }
 25.
 26\.           // node right
 27\.           if (j+1 < m.GetLength(1))
 28\.               if (m[i, j + 1].Walkable)
 29\.               {
 30\.                   l.Add(m[i, j+1]);
 31\.               }
 32.
 33\.           return l;
 34\.       }
```

在`第 3 行`，我们开始创建一个临时列表来包含邻居，我们称之为`l`。

在挑选节点之前，我们需要做的第一件事是检查邻居节点的索引是否超出了矩阵的范围。事实上，例如，我们不能向矩阵请求元素`M[-1][c]`，因为矩阵的索引只能是正值，所以我们需要在访问矩阵之前检查索引是否有效，我们在`行第 6`、`13`、`20`和`27`中完成。

在检查索引是否有效之后，我们检查当前节点是否被标记为可行走，因为如果它不可行走，这意味着它没有连接到当前节点——事实上，正如我们前面所说，图中的节点只有在它们相关时才是连接的，在这种情况下，关系意味着两个节点之间有一条路径，所以如果两个节点中的一个不可行走，就不可能有路径；因此，它不是邻居。我们检查所有四个方向的`行 7`、`14`、`21`和`28` (如果之前的检查成功)。

最后，如果两次检查都成功，我们将节点添加到列表中的`第 9 行`、`第 16 行`、`第 23 行`和`第 30 行`，并在`第 33 行`返回列表。

既然与节点表示相关的所有属性和功能都已完成，我们需要初始化包含我们的路点的矩阵。我们将在`Start`方法中这样做。我们需要做的是初始化包含所有节点的矩阵，然后循环进入矩阵来初始化节点内部的`GameObject`,并计算每个节点的相邻节点列表。最后，我们将其中一个节点设置为目标，并将代理定位到起点。那么让我们把我们的`Start`方法写出来:

```cs
 1\.      void Start()
 2\.   {
 3\.       // create grid
 4\.       grid = new Node[,] {
 5\.           { new Node(),       new Node(),       new Node(false),       new Node(),     new Node(), new Node() },
 6\.           { new Node(),       new Node(false),  new Node(),       new Node(),     new Node(), new Node() },
 7\.           { new Node(),       new Node(false),  new Node(),       new Node(), new Node(), new Node() },
 8\.           { new Node(),       new Node(),       new Node(),       new Node(false), new Node(), new Node() },
 9\.           { new Node(),       new Node(),       new Node(),       new Node(),     new Node(false), new Node() },
10\.           { new Node(),       new Node(),       new Node(false),  new Node(),     new Node(false), new Node() },
11\.           { new Node(),       new Node(false),  new Node(false),  new Node(),     new Node(), new Node() }
12\.       };
13.
14\.       // initialize grid points
15\.       for (int i = 0; i < grid.GetLength(0); i++)
16\.       {
17\.           for (int j = 0; j < grid.GetLength(1); j++)
18\.           {
19\.               grid[i, j].Waypoint = Instantiate(prefabWaypoint, new Vector3(i * spacing, this.transform.position.y, j * spacing), Quaternion.identity);
20.
21\.               if (!grid[i, j].Walkable)
22\.               {
23\.                   grid[i, j].Waypoint.GetComponent<Renderer>().material = wallMat;
24\.               }
25\.               else
26\.               {
27\.                   grid[i, j].Neighbors = getAdjacentNodes(grid, i, j);
28\.               }
29\.           }
30\.       }
31.
32\.       startNode = grid[0, 0];
33\.       endNode = grid[6, 5];
34\.       startNode.Walkable = true;
35\.       endNode.Walkable = true;
36\.       endNode.Waypoint.GetComponent<Renderer>().material = goalMat;
37.
38\.       this.transform.position = new Vector3(startNode.Waypoint.transform.position.x, this.transform.position.y, startNode.Waypoint.transform.position.z);
39\.   }
```

在`第 4–12 行`，我们用任意数量的节点初始化一个叫做`grid`的矩阵。在这个阶段，我们通过使用`Node`类的初始化器来决定哪些是可行走的，哪些是不可行走的。

在`第 15–30 行`中，我们循环遍历矩阵，在这样做的时候，我们创建了一个`prefabWaypoint`的实例，并将其与当前节点相关联，该节点存储在矩阵中的当前坐标处(`第 19 行`)。

在`第 21–28 行`，我们检查节点是否是可行走的:如果是，我们计算相邻节点并将它们存储在邻居列表中(`第 27 行`)；如果不是，我们将`wallMat`材质设置为我们刚刚关联到节点的`prefabWaypoint`(`第 23 行`)。

一旦我们初始化了网格和所有的节点，我们在`行 32–33`设置开始和结束节点；我们确保在第 34–36 行处两者都是可行走的，并且我们将`goalMat`材质应用到`endNode`的关联`prefabWaypoint`实例。

最后，我们在`线 38` 处设置代理的位置为任意起点。

现在网格已经设置好了，我们可以看看它是什么样子的。回到`Unity Editor`，将`GridWP`脚本拖放到`Hierarchy`窗口中的`Agent`上。

现在通过在`Hierarchy`窗口中左键单击选择`Agent`，您将看到附加的脚本和我们刚刚创建的公共字段:`Prefab Waypoint`、`Goal Mat`和`Wall Mat`。从`Assets`窗口中拖动`Waypoint prefab`并将其放在`Inspector`中`GridWP`脚本的`Prefab Point`字段上。然后拖动`GoalMat`物料并将其放到`Goal Mat`区域。最后，拖动`WallMat`物料并将其放到`Wall Mat`区域。

现在脚本已经设置好，您可以按下`Play`按钮了！我们刚刚在代码中创建的网格将被渲染到屏幕上，可行走的、不可行走的和目标瓷砖用正确的材料高亮显示，如图 3-15 所示。

![img/491049_1_En_3_Fig15_HTML.jpg](img/491049_1_En_3_Fig15_HTML.jpg)

图 3-15 在 3D 场景中以物理方式表示的网格，不同的材料标记了路点/图块的不同特征

为了结束脚本的一般设置，并开始讨论寻路算法，我们只需要添加一些功能，让代理四处走动并一个接一个地向路径列表中的节点移动。这部分代码将非常类似于我们在上一节中为更简单的路点示例所做的代码。

我们可以在 `Update` 方法中实现这个功能，因为我们希望在游戏中不断地做出这些决定。因此，像往常一样，让我们看看代码并解释它的作用:

```cs
 1\.   void LateUpdate()
 2\.   {
 3\.       // calculate the shortest path when the return key is pressed
 4\.       if (Input.GetKeyDown(KeyCode.Return))
 5\.       {
 6\.           this.transform.position = new Vector3(startNode.Waypoint.transform.position.x, this.transform.position.y, startNode.Waypoint.transform.position.z);
 7\.           curNode = 0;
 8\.           path.add(grid[0,1]);
 9\.           path.add(endNode);
 10\.       }
 11.
 12\.       // if there's no path, do nothing
 13\.       if (path.Count == 0) return;
 14.
 15\.       // set the goal position
 16\.       goal = new Vector3(path[curNode].Waypoint.transform.position.x, this.transform.position.y, path[curNode].Waypoint.transform.position.z);
 17.
 18\.       // set the direction
 19\.       Vector3 direction = goal - this.transform.position;
 20.
 21\.       // move toward the goal or increase the counter to set another goal in the next iteration
 22\.       if (direction.magnitude > accuracy)
 23\.       {
 24\.           this.transform.rotation = Quaternion.Slerp(this.transform.rotation, Quaternion.LookRotation(direction), Time.deltaTime * rotSpeed);
 25\.           this.transform.Translate(0, 0, speed * Time.deltaTime);
 26\.       }
 27\.       else
 28\.       {
 29\.           if (curNode < path.Count - 1)
 30\.           {
 31\.               curNode++;
 32\.           }
 33\.       }
 34\.   }
```

当用户按下回车键(`第 4 行`)时，代码将代理的位置重置为网格的起始位置(`第 6 行`)，将 `curNode` 变量重置为 0(`第 7 行`)，并将几个任意选择的节点添加到 `path` 变量(`第 8–9 行`)。这只是为了测试，看看一切都工作正常，我们可以开始实现一个算法，以节点列表的形式返回一个路径，并确保它将被代理正确解释。

在`第 13 行`，我们检查路径是否为空，如果是，我们什么都不做，只是从方法返回。如果路径不为空，我们将第一个目标设置为列表中的第一个节点(`第 16 行`)，并且像我们在上一章中所做的那样，我们设置方向(`第 19 行`)，然后如果代理还没有到达目标，我们将它移向它(`第 22–26 行`)；否则，我们增加 `curNode` 计数器，这样在下一次迭代中，目标将被设置为列表中的下一个节点(`第 27–33 行`)。

按下`Play`按钮保存脚本并运行游戏。网格将像往常一样创建，只要您按下 enter 按钮，代理将开始向`grid[0,1]`中的点移动，然后向`endNode`移动。

好了，我们有了我们的航路点系统！现在我们可以开始讨论算法了；我们先从一个最著名也是最重要的算法说起:**广度优先搜索**。

### 3.3 广度优先搜索

**广度优先搜索** (BFS)是最重要的图搜索算法之一，许多更复杂和广泛使用的算法都建立在它的基础上。

如果存在路径，BFS 保证总能找到连接图中两个给定节点的最短路径。听起来是一个非常有用的算法，对吗？让我们用一个例子来看看它是如何工作的！

假设你想组建一个摇滚乐队，你需要一个会打鼓的人。你会问你的朋友是否有人会打鼓，如果他们都不会，你可能会让他们告诉你他们是否认识会打鼓的人。你的朋友可能也会这样做:他们会问他们的朋友，然后让他们也检查他们的朋友。这个问题我们绝对可以用图来建模！

![img/491049_1_En_3_Fig16_HTML.jpg](img/491049_1_En_3_Fig16_HTML.jpg)

图 3-16 一群朋友也是一幅图！

在图 3-16 中，你可以看到一群朋友被建模成一个图，其边代表动词*是-朋友-与*。为了方便起见，你不喜欢太深入那个网络，因为与一个完全陌生的人相比，与你和你信任的人更亲近的人一起玩更好。所以如果你想在那个网络里找到一个打鼓的人，你需要一个一个的查你所有的朋友(一级人脉)，看他们有没有打鼓；如果他们没有，你再深入一层，一个一个查他们的朋友；如果他们的朋友都不打鼓，你再深入一点，查查你朋友的朋友；等等。如果你能成功找到，你最终会和那个打鼓的人联系上。

如果我们将这个朋友网络表示为一个图，那么你和打鼓的人之间的连接就是一个连接图中两个节点的路径，如果最后一个节点(鼓手)也是你在那个网络中可以拥有的最亲密的朋友，那么这个路径也是最短的一个(图 3-17 )。

![img/491049_1_En_3_Fig17_HTML.jpg](img/491049_1_En_3_Fig17_HTML.jpg)

图 3-17 我们可以通过将 BFS 应用于一群朋友来解决寻找鼓手的问题

通过为你的乐队寻找鼓手，你应用了广度优先搜索(BFS)。在 BFS，你从一个特定的节点开始，第一件事是检查它不是你正在寻找的节点，最后你检查它所有的相邻节点。如果在相邻节点中没有找到您要查找的内容，则检查您刚刚检查的节点的所有相邻节点...诸如此类。要重新创建连接起点和目标点的路径，您只需从目标节点往回走，并寻找邻居来重建最短路径。请记住，我们向节点添加了一个`depth`属性，该属性将被设置为一个值，该值表示我们发现该节点从起始位置遍历图形的深度。我们将使用该值来决定哪一个邻居是最短路径的一部分。

让我们从编写方法的签名开始:

```cs
List<Node> BFS(Node start, Node end)
```

`BFS` 方法将起始节点和结束节点作为参数，并返回一个节点列表，该列表是连接起始节点和目标节点的最终路径。

为了实现 BFS，我们需要跟踪我们想要访问的所有节点和我们已经访问过的所有节点，这样我们就不会检查一个节点两次。所以我们需要两种数据结构。

# BFS算法实现与解析

由于BFS首先检查所有邻居，然后深入检查邻居的所有邻居，所以最后添加到要访问的节点集合中的节点必须最后访问。这意味着对于我们需要访问的节点集合，有一个`FIFO`（先入先出）数据结构更方便。我们将用一个`队列`来实现这一点。

对于访问过的节点的集合，我们可以使用任何需要一个常量或线性时间来检查是否包含特定节点的集合。事实上，我们只需要这个集合来检查我们是否已经访问了一个节点，以确保我们没有检查两次。因为那些必需品，我决定带着一张清单去。

这些是我们在实现时必须考虑的唯一事项，因为我们已经讨论过算法的逻辑，所以让我们来看看BFS的完整代码。

```cs
List<Node> BFS(Node start, Node end)
{
    Queue<Node> toVisit = new Queue<Node>();
    List<Node> visited = new List<Node>();

    Node currentNode = start;
    currentNode.Depth = 0;
    toVisit.Enqueue(currentNode);

    List<Node> finalPath = new List<Node>();

    while(toVisit.Count > 0)
    {
        currentNode = toVisit.Dequeue();

        if (visited.Contains(currentNode))
            continue;

        visited.Add(currentNode);

        if (currentNode.Equals(end))
        {
            while (currentNode.Depth != 0)
            {
                foreach(Node n in currentNode.Neighbors)
                {
                    if (n.Depth == currentNode.Depth-1)
                    {
                        finalPath.Add(currentNode);
                        currentNode = n;
                        break;
                    }
                }
            }
            finalPath.Reverse();
            break;
        }
        else
        {
            foreach (Node n in currentNode.Neighbors)
            {
                if (!visited.Contains(n) && n.Walkable)
                {
                    n.Depth = currentNode.Depth+1;
                    toVisit.Enqueue(n);
                }
            }
        }
    }
    return finalPath;
}
```

在`第 3`行和`第 4`行，我们声明了我们在上一段谈到的两个数据结构：`toVisit`和`visited`。前者是所有仍待访问节点的集合，而后者是所有已访问节点的集合。

在`第 6–8`行，我们将起始节点存储在一个临时变量中，我们将使用该变量作为要访问的当前节点的引用（`第 7`行），然后我们在`第 8`行将其`depth`值设置为`0`（因为起始节点具有最低的`depth`值）。然后，我们将起始节点放入`toVisit`队列，这样我们就可以开始搜索了。

在`第 10`行，我们初始化路径列表，该列表最终应该包含连接起始节点和目标的最短路径。

`第 12–48`行包含BFS的主循环；让我们仔细看看！

在主循环中，我们将下一个要访问的节点分配给`currentNode`变量，将其从`toVisit`队列中取出（`第 14`行），然后我们检查这个节点是否已经被访问过（`第 16–17`行）；如果不是，我们通过将它添加到已访问列表中来开始访问（`第 19`行）。

在`第 21`行，我们检查当前节点是否也是目标节点。

如果当前节点不是目标节点（`第 39–49`行），我们循环遍历它的所有相邻节点，如果它们没有被访问并且是可行走的，我们将它们添加到要访问的节点队列中。

如果当前节点是实际的目标（`第 21`行），我们开始一个循环，寻找返回到起始节点（`第 23`行）的方法。对于从目标开始的每个节点，我们搜索它的所有相邻节点（`第 25`行），寻找深度值等于`currentNode.Depth-1`（`第 27`行）的节点——这意味着它是最短路径中的前一步。当我们找到那个节点时，我们将当前节点放入最终路径，然后我们将刚刚找到的新节点设置为`currentNode`的新值（`第 30`行），我们通过调用一个`break`（`第 31`行）退出`foreach`。我们对所有节点重复这个过程，直到我们到达起点（这意味着`currentNode.Depth`将等于`0`），然后我们反转路径并返回它（`第 36–37`行）。

最后，如果没有连接起始节点和目标节点的路径，则算法只返回一个空列表。

现在BFS已经准备好了，我们只需要在`Update`方法内部使用它，所以我们只需要在捕获用户按下的`enter`键后生成路径时修改这一部分。让我们看看更新方法现在应该是什么样子：

```cs
void LateUpdate()
{
    // calculate the shortest path when the return key is pressed
    if (Input.GetKeyDown(KeyCode.Return))
    {
        this.transform.position = new Vector3(startNode.Waypoint.transform.position.x, this.transform.position.y, startNode.Waypoint.transform.position.z);
        curNode = 0;
        path = BFS(startNode, endNode);
    }

    // if there's no path, do nothing
    if (path.Count == 0) return;

    // set the goal position
    goal = new Vector3(path[curNode].Waypoint.transform.position.x,
                       this.transform.position.y,
                       path[curNode].Waypoint.transform.position.z);

    // set the direction
    Vector3 direction = goal - this.transform.position;

    // move toward the goal or increase the counter to set another goal in the next iteration
    if (direction.magnitude > accuracy)
    {
        this.transform.rotation = Quaternion.Slerp(this.transform.rotation, Quaternion.LookRotation(direction), Time.deltaTime * rotSpeed);
        this.transform.Translate(0, 0, speed * Time.deltaTime);
    }
    else
    {
        if (curNode < path.Count - 1)
        {
            curNode++;
        }
    }
}
```

唯一改变的一行是**行 8**，它现在从`BFS`算法生成路径。如果有一条连接起点和目标的路径，它将被存储为路径列表内部的节点列表，然后由`Agent`遍历。如果没有连接这两个节点的路径，`path`将为空，代理将保持不动（第 11 行）。

万事俱备，你终于可以测试你的第一个基于航路点的寻路算法了！让我们保存代码并按下`Unity Editor`中的`Play`。只要按下`Enter`，`Agent`就会开始一步一步的走过所有的路点，直到最终到达目标路点（图 3-18）。

花点时间做实验，改变网格的大小和形状以及起点和目标的位置，并享受您的第一个智能代理能够在迷宫中找到最短的路径！

![img/491049_1_En_3_Fig18_HTML.jpg](img/491049_1_En_3_Fig18_HTML.jpg)

图 3-18

期末项目！代理找到了通往目标的最短路径！

在下一章，我们将探索另一种在视频游戏中广泛使用的解决寻路问题的技术。我们将介绍 NavMesh 的概念，谈一谈 A*，游戏界最流行的寻路算法。

## 3.4 练习

另一个非常重要和基本的算法是深度优先搜索（DFS）。在本节中，我将解释这个算法的理论，但是因为我们已经有了一个工作的航点系统，所以我将把 C# 实现留给您作为练习。

如果 BFS 搜索节点，同时查看所有可能的分支，DFS 算法会选择一条路并向下搜索到它的底部。如果没有找到目标，它返回并尝试另一个未访问的分支。

当你有一棵非常深的树时，DFS 会非常有用；在这种情况下，它能在 BFS 之前找到解决办法。对于非常宽而不是非常深的树，BFS 表现得更好，但主要区别是 BFS 总是找到最短的路径，而 DFS 只找到一条路径，不一定是最短的。

由于显而易见的原因，DFS 通常被实现为递归算法，但是根据树的大小和可用的资源，它也可以被实现为迭代算法。

尝试使用本章中创建的航路点系统实现 DFS！