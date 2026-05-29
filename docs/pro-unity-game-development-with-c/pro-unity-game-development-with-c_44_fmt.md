# 019 protected Transform ThisTransform = null;

021 //对玩家 Transform 的引用

022 protected Transform PlayerTransform = null;

024 //敌人必须与玩家保持的总距离（以 Unity 单位计），超过此距离则开始追击（进入追击状态）

025 public float ChaseDistance = 10.0f;

027 //敌人必须与玩家保持的总距离，达到此距离则开始攻击

028 public float AttackDistance = 0.1f;

030 //------------------------------------------------

[www.it-ebooks.info](http://www.it-ebooks.info/)

**234**

**第 7 章：敌人**

031 void Start()

032 {

033     //获取玩家控制器组件

034     GameObject PlayerObject = GameObject.Find("Player");

035     PC = PlayerObject.GetComponentInChildren<PlayerController>();

036

037     //获取玩家 Transform

038     PlayerTransform = PC.transform;

040

041     //获取敌人 Transform

042     ThisTransform = transform;

044

045     //设置默认状态

046     ChangeState(ActiveState);

047 }

048 //------------------------------------------------

049 //更改 AI 状态

050 public void ChangeState(ENEMY_STATE State)

051 {

052     //停止所有 AI 处理

053     StopAllCoroutines();

055

056     //设置新状态

057     ActiveState = State;

059

060     //激活新状态

061     switch(ActiveState)

062     {

063         case ENEMY_STATE.ATTACK:

064             StartCoroutine(AI_Attack());

066

067             //通知游戏对象 - 以便处理状态变更

068             SendMessage("Attack", SendMessageOptions.DontRequireReceiver);

069             return;

070

071         case ENEMY_STATE.CHASE:

072             StartCoroutine(AI_Chase());

073

074             //通知游戏对象 - 以便处理状态变更

075             SendMessage("Chase", SendMessageOptions.DontRequireReceiver);

076             return;

077

078         case ENEMY_STATE.PATROL:

079             StartCoroutine(AI_Patrol());

080

081             //通知游戏对象 - 以便处理状态变更

082             SendMessage("Patrol", SendMessageOptions.DontRequireReceiver);

083             return;

084     }

085 }

086 //------------------------------------------------

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 7 章：敌人**

**235**

087 //AI 函数，用于处理敌人的巡逻行为

088 //可退出此状态并进入追击状态

089 IEnumerator AI_Patrol()

090 {

091     //在巡逻状态下无限循环

092     while(ActiveState == ENEMY_STATE.PATROL)

093     {

094         //检查是否应进入追击状态

095         if(Vector3.Distance(ThisTransform.position, PlayerTransform.position) < ChaseDistance)

096         {

097             //退出巡逻并进入追击状态

098             ChangeState(ENEMY_STATE.CHASE);

099             yield break;

100         }

101

102         yield return null;

103     }

104 }

105 //------------------------------------------------

106 //AI 函数，用于处理敌人的追击行为

107 //可退出此状态并进入攻击状态

108 IEnumerator AI_Chase()

109 {

110     //在追击状态下无限循环

111     while(ActiveState == ENEMY_STATE.CHASE)

112     {

113         //检查距离和状态退出条件

114         float DistanceFromPlayer = Vector3.Distance(ThisTransform.position, PlayerTransform.position);

115

116         //如果在攻击范围内，则切换到攻击状态

117         if(DistanceFromPlayer < AttackDistance) {ChangeState(ENEMY_STATE.ATTACK); yield break;}

118

119         //如果在追击范围外，则恢复到巡逻状态

120         if(DistanceFromPlayer > ChaseDistance) {ChangeState(ENEMY_STATE.PATROL); yield break;}

121

122         //等待下一帧

123         yield return null;

124     }

125 }

126 //------------------------------------------------

127 //AI 函数，用于处理敌人的攻击行为

128 //可退出此状态并进入巡逻或追击状态

129 IEnumerator AI_Attack()

130 {

131     //在攻击状态下无限循环

132     while(ActiveState == ENEMY_STATE.ATTACK)

133     {

134         //检查距离和状态退出条件

135         float DistanceFromPlayer = Vector3.Distance(ThisTransform.position, PlayerTransform.position);

136

137         //如果在追击范围外，则恢复到巡逻状态

138         if(DistanceFromPlayer > ChaseDistance) {ChangeState(ENEMY_STATE.PATROL); yield break;}

139

140         //如果在攻击范围外，则切换到追击状态

141         if(DistanceFromPlayer > AttackDistance) {ChangeState(ENEMY_STATE.CHASE); yield break;}

142

143         yield return null;

144     }

145 }

146 //------------------------------------------------

147 }

- **第 25 行和第 28 行**。这里我们为*追击*和*攻击*行为定义了一些距离（以*Unity 单位*计量）。在追击时，`ChaseDistance` 对于判断敌人是否应切换到巡逻或攻击状态至关重要。在攻击时，`AttackDistance` 则决定敌人是否应切换回追击状态。

- **第 48 行**。`ChangeState` 函数负责将状态机从一个状态切换到另一个状态。当检测到系统中的状态变更条件时（例如敌人进入与玩家的 `AttackDistance` 范围），必须调用 `ChangeState` 函数来改变状态。

- **第 56 行、第 84 行和第 103 行**。协程 `AI_Patrol`、`AI_Chase` 和 `AI_Attack` 是循环例程，只要敌人处于相应状态，它们就会*持续*重复。本质上，这些函数处理了某个状态的所有基于帧的功能。

**注意** 目前这些状态并未执行所有必要的行为。例如，追击状态还不会让敌人真正追击玩家。这将在后续章节中实现。

## 准备实现状态

在上一节中，我们编写了控制敌人有限状态机（FSM）的主要逻辑。这包括其所有状态（巡逻、追击和攻击），所有这些状态都通过类中的特定协程进行控制。最后，我们实现了一个函数（`ChangeState`），用于在游戏过程中出现适当条件时在状态之间切换；通常，这些条件与敌我双方在任何时刻的距离有关。这些功能共同构成了敌人有限状态机的核心，但到目前为止，这些状态尚未“充实”。各个状态可以处理状态切换，使我们能够立即从一个状态切换到另一个状态，但没有任何一个状态能让敌人*实际执行*其他操作。追击状态不会让敌人追击玩家，巡逻状态不会让敌人巡逻，攻击状态也不会让敌人攻击。所以现在是时候实现这些功能了。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-239_1.jpg)

**第 7 章：敌人**

**237**

我们来考虑一下巡逻状态。在巡逻状态下，敌人应该*看起来*在四处移动，并且“有所行动”。实际上，这意味着敌人类别应在内部*在关卡中生成一个随机位置*，然后移动到那里。当到达目的地后，敌人应在其他地方生成一个新位置，然后移动到那里，以此类推，只要巡逻状态处于激活状态。现在，为了实现这一点，我们需要利用*寻路*和*导航*。在考虑这一点之前，让我们先为敌人角色添加一个 `NavMeshAgent` 组件。

这样做*表明*我们的敌人将能够在关卡中智能地移动。要添加 `NavMeshAgent` 组件，请在场景中选择 `Enemy_Drone`，然后从应用程序菜单中选择**组件** ➤ **导航** ➤ **导航网格代理**（参见图 7-12）。

*目前*，组件设置可以保留为默认值。

***图 7-12.** 为敌人无人机添加 NavMeshAgent 组件*

## NavMeshAgent 组件与导航

`NavMeshAgent` 组件是必需的，因为敌人要在关卡中移动，需要使用寻路和导航系统。这是为什么呢？请看图 7-13。假设敌人（位于位置 A）处于巡逻状态，决定移动到新目的地（位置 B）。图 7-13 中的蓝色箭头指示了它从 A 到 B 应走的路线。作为人类，我们能够清晰地看到并规划出所示路线，因为我们了解世界的某些常识：例如，我们知道不能穿墙。为此，我们规划出一条符合环境的路线，确保只沿可行路径移动。但问题在于，敌人无人机对此一无所知！它会非常乐意地选择直线路径，幽灵般地穿过所有墙壁和障碍物到达目的地。而 Unity 对此完全不会加以阻止。因此，我们需要让敌人在移动时表现得智能，并考虑*避障*。为了解决这个问题，我们将使用 Unity 的 NavMesh 系统。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-240_1.jpg)

**238**

**第 7 章：敌人**

***图 7-13.** 敌人角色的示例路线需要避障*

在第 2 章中，我们构建了 CMOD 的主要环境，其中包括生成一种称为 *NavMesh* 的内部网格结构。为此，我们使用了导航窗口（可通过菜单 **Window** ➤ **Navigation** 打开）。当此窗口处于激活状态*且*在视口的 NavMesh Display 实用工具窗口中启用了 Show NavMesh 复选框时，场景的 NavMesh 将显示在地面层级，如图 7-14 所示。NavMesh 以蓝色高亮显示，代表 Unity 视为可行走的场景总表面积。也就是说，蓝色区域标明了可以发生移动和运动的区域。对于场景中的大多数对象，NavMesh 是完全无效的。它仅适用于附加了 `NavMeshAgent` 组件的对象。附加了此组件的对象将成为寻路和导航系统的一部分；这些对象会与导航网格关联，并响应智能导航。接下来，让我们通过依次实现 FSM 的每个状态来了解具体方法。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-241_1.jpg)

**第 7 章：敌人**

**239**

***图 7-14.** 导航网格标明了关卡中的可行走空间*

## 巡逻状态

在巡逻状态下，敌人会在场景中游荡，从其当前位置移动到关卡中随机选择的另一个目的地。要实现这一点，需要对 Enemy 类进行一些修改。让我们看看对 `AI_Patrol` 协程的一些更改，如清单 7-7 所示。其后附有详细注释。

*清单 7-7. 更新巡逻状态协程*

```
01 //------------------------------------------------
02 //AI 函数，处理敌人的巡逻行为
03 //可以退出此状态并进入追逐状态
04 IEnumerator AI_Patrol()
05 {
06     //停止代理 - NavMeshAgent – 声明为类的成员。参见代码 7-9
07     Agent.Stop();
09     //在巡逻状态下无限循环
10     while(ActiveState == ENEMY_STATE.PATROL)
11     {
12         //在地图上获取随机目的地
13         Vector3 randomPosition = Random.insideUnitSphere * PatrolDistance;
15         //作为当前位置的偏移量添加
16         randomPosition += ThisTransform.position;
18         //获取最近的合法位置
19         NavMeshHit hit;
20         NavMesh.SamplePosition(randomPosition, out hit, PatrolDistance, 1);
22         //设置目的地
23         Agent.SetDestination(hit.position);
25         //设置对象与目的地之间的距离范围，以判定为“已到达”
26         float ArrivalDistance = 2.0f;
28         //设置生成新路径前的超时时间（5 秒）
29         float TimeOut = 5.0f;
31         //已用时间
32         float ElapsedTime = 0;
34         //等待直到敌人到达目的地或超时，然后获取新位置
35         while(Vector3.Distance(ThisTransform.position, hit.position) > ArrivalDistance && ElapsedTime < TimeOut)
36         {
37             //更新已用时间
38             ElapsedTime += Time.deltaTime;
40             //检查是否应进入追逐状态
41             if(Vector3.Distance(ThisTransform.position, PlayerTransform.position) < ChaseDistance)
42             {
43                 //退出巡逻并进入追逐状态
44                 //ChangeState(ENEMY_STATE.CHASE);
45                 //yield break;
46             }
48             yield return null;
49         }
50     }
51 }
52 //------------------------------------------------
```

**第 07 行**。此协程首先调用成员代理中的`Stop`函数。该成员代理是作为*受保护的*`NavMeshAgent agent`新添加到类中的。它是对附加到游戏对象上的`NavMeshAgent`组件的引用。该组件的实例在类的`Start`事件中获取。`NavMeshAgent`的`Stop`函数仅用于终止任何未完成的导航和移动操作（如果存在的话）。

**注意** 有关`NavMeshAgent`组件的更多信息，请参阅 Unity 在线文档：[`docs.unity3d.com/Documentation/ScriptReference/NavMeshAgent.html`](https://docs.unity3d.com/Documentation/ScriptReference/NavMeshAgent.html)。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 7 章：敌人**

**241**

**第 13 行**。这里我们在敌人角色周围绘制一个假想的圆形或区域，并在场景内随机选取其中的一个点。此过程旨在选择一个随机的新位置作为移动的目的地。

**第 19 和 20 行**。在关卡内随机选取一个位置的问题在于，我们不知道这个位置会在哪里。这带来了风险。例如，敌人可能正站在墙壁附近，而我们随机选取了一个*墙壁后面*的点，这个位置可能*永远无法到达*，因为它位于导航网格和关卡区域之外。在这种情况下，目的地确实是*随机的*，但在所有可能的情况下都是不可达的。为了避免这个问题，我们可以在移动前使用`NavMesh.SamplePosition`函数来验证随机目的地。如果原始目的地无效，此函数将为我们提供导航网格上*距离指定目的地最近的合法位置*。

**第 23 行**。这里我们在脚本中设置代理的目的地。当我们这样做时，`NavMeshAgent`将自动移动到那里，避开障碍物并遵循 NavMesh 的拓扑结构。

**第 26–51 行**。能够将`NavMeshAgent`发送到目的地固然很好。但是，我们如何知道它何时到达呢？知道这一点很重要，因为当它到达时，我们需要选择另一个随机的新目的地继续移动。目前，在 Unity 中没有直接回答此查询的函数；我们必须编写自己的功能来确定是否到达目的地。我们在第 35 行执行此操作。您可能会想，为什么不能简单地将敌人位置与目的地直接比较来判断是否到达，例如`enemy.position == destination.position`。原因与计算机上的浮点数精度有关，这是由于舍入问题和大量数字存储导致的。实际上，两个对象在场景中（肉眼看来）可能位于同一位置，即使它们的世界坐标（以浮点数表示）在数学上存在微小差异。这使得在判断相等性时进行直接比较变得困难，因此，两个看似在同一位置的对象，其实际位置可能略有不同。