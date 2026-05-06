# 位置值。因此，我们可以改用*误差范围*和*超时机制*。误差范围表示，如果敌人到达目的地*一定距离*（`ArrivalDistance`）内，我们就判定目的地已到达。*超时机制*作为一种*故障安全*特性，用于应对寻路过程中可能出现的任何不准确或失误（在实践中是可能发生的）。这意味着，如果自移动开始后*经过指定时间*（`TimeOut`），则选择一个新的目的地，如同敌人已到达一样（见图 7-15）。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-244_1.jpg)

**242**

**第 7 章：敌人**

***图 7-15.** 巡逻状态运行中！*

**注意** 如果你对寻路在实践中可能失败的原因感兴趣，并且喜欢数学，我建议你在网上搜索*欠约束问题*。

**第 43–45 行**。请注意，在此示例中，我已注释掉所有与状态变更功能相关的行。这纯粹是为了测试目的，以便在对清单 7-7 中的代码进行单元测试时，不会因任何状态变化而产生混淆。敌人将开始*并保持*在巡逻状态，使我们能够单独观察和测试该状态。稍后，在完成整个有限状态机时，我们将重新激活这些行。

**注意** 在游戏中尝试巡逻状态。请记住，此功能的相关脚本文件（如果你需要）包含在本书的配套文件中，位于`Chapter07`文件夹内的`Enemy.cs`和`Enemy_Drone.cs`文件中。

## 优化巡逻状态

巡逻状态现已可运行，我们的敌人角色能够在场景中移动，利用导航网格功能智能地前往随机目的地。但有一个问题：他在移动时没有动画。角色在场景中的*位置和旋转*方面发生了移动，但奔跑动画在移动过程中从未播放，因此敌人看起来就像是在场景中悬浮或滑动。真诡异！所以我们现在就来解决这个问题。为此，我们将回到`Enemy_Drone`类，并利用之前清单 7-6 中编写的`SendMessage`功能，其中`ChangeState`函数向敌人对象发送状态变更消息。我们将使用此消息来启动相关动画的播放（参见清单 7-8 中修改后的`Enemy_Drone`脚本）。

*清单 7-8. Enemy_Drone.cs：与导航集成*

```
01 //------------------------------------------------
02 using UnityEngine;
03 using System.Collections;
04 //------------------------------------------------
05 public class Enemy_Drone : Enemy
06 {
07 //------------------------------------------------
08 //行走动画精灵
09 public SpriteRenderer[] WalkSprites = null;
11 //攻击动画精灵
12 public SpriteRenderer[] AttackSprites = null;
14 //默认精灵（中立状态）
15 public SpriteRenderer DefaultSprite = null;
17 //------------------------------------------------
18 //受到攻击时触发的事件
19 public void Damage(int Damage = 0)
20 {
21 //减少生命值
22 Health -= Damage;
24 //播放受伤动画
25 gameObject.SendMessage("PlayColorAnimation",0,SendMessageOptions.
DontRequireReceiver);
27 //检查是否死亡
28 if(Health <= 0)
29 {
30 //发送敌人被摧毁通知
31 GameManager.Notifications.PostNotification(this, "EnemyDestroyed"); 32
33 //从场景中移除对象
34 DestroyImmediate(gameObject);
36 //清理旧监听器
37 GameManager.Notifications.RemoveRedundancies();
38 }
39 }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-246_1.jpg)

**244**

**第 7 章：敌人**

```
40 //------------------------------------------------
41 //处理巡逻状态
42 public void Patrol()
43 {
44 //隐藏攻击和默认精灵
45 foreach(SpriteRenderer SR in AttackSprites)
46 SR.enabled=false;
48 //隐藏默认精灵
49 DefaultSprite.enabled = false;
```



```csharp
51 //进入巡逻状态
52 SendMessage ("StopSpriteAnimation", ((int)ENEMY_STATE.PATROL), SendMessageOptions.DontRequireReceiver);
53 SendMessage ("StopSpriteAnimation", ((int)ENEMY_STATE.ATTACK), SendMessageOptions.DontRequireReceiver);
54 SendMessage("PlaySpriteAnimation", ((int)ENEMY_STATE.PATROL), SendMessageOptions.DontRequireReceiver);
55 }
56 //------------------------------------------------
57 }
58 //------------------------------------------------
```

现在`Enemy_Drone`集成了其基类中编码的寻路功能，至少对于*Patrol*状态是如此。进行测试运行，观察敌人奔跑时腿部运动（另见图 7-16）。

***图 7-16.** 敌人运动！*

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-247_1.jpg)

**第 7 章：敌人**

**245**

在观察敌人的整体运动和移动时，您可能希望调整其速度和寻路尺寸。也许当敌人移动时，其手臂、腿部或身体边缘有时会穿透墙壁或其他障碍物。这是因为寻路使用一个不可见的圆柱体对象来计算物体的位置和运动。其思路是调整圆柱体的大小和位置，使其充当包围体。这些设置可以通过`NavMeshAgent`组件控制（见图 7-17）。此处，我将代理速度设置为`2`（单位/秒），停止距离设置为`1.5`，圆柱体半径设置为`0.69`，圆柱体高度设置为`2.3`。

***图 7-17.** 调整敌人寻路圆柱体大小：这可以改善代理导航和行为*

[www.it-ebooks.info](http://www.it-ebooks.info/)

**246**

**第 7 章：敌人**

## 追逐与攻击状态

通过前面章节了解了创建 FSM 的基础知识后，现在让我们将所有内容整合起来。这里我们将最终完成敌人 Drone 角色，包含巡逻、追逐和攻击状态。请参阅清单 7-9 和 7-10，了解完整的`Enemy`类以及`Enemy_Drone`类的相关更改。准备好阅读更长的代码清单！关键代码添加和更改的注释如下。

*清单 7-9. 包含完整 FSM 的最终 Enemy.cs 类*

```csharp
001 //为敌人 AI 设置 FSM
002 //------------------------------------------------
003 using UnityEngine;
004 using System.Collections;
005 using System.Collections.Generic;
006 //------------------------------------------------
007 public class Enemy : MonoBehaviour
008 {
009     //敌人类型
010     public enum ENEMY_TYPE {Drone = 0, ToughGuy = 1, Boss=2};
011 
012     //此敌人的类型
013     public ENEMY_TYPE Type = ENEMY_TYPE.Drone;
014 
015     //此敌人的自定义 ID
016     public int EnemyID = 0;
017 
018     //此敌人的当前生命值
019     public int Health = 100;
020 
021     //攻击伤害 - 此敌人攻击时对玩家造成的伤害量
022     public int AttackDamage = 10;
023 
024     //发动攻击后的恢复延迟（秒）
025     public float RecoveryDelay = 1.0f;
026 
027     //敌人缓存的变换组件
028     protected Transform ThisTransform = null;
029 
030     //------------------------------------------------
031     //AI 属性
032 
033     //对 NavMesh Agent 组件的引用
034     protected NavMeshAgent Agent = null;
035 
036     //对玩家活跃的 PlayerController 组件的引用
037     protected PlayerController PC = null;
038 
039     //对玩家变换组件的引用
040     protected Transform PlayerTransform = null;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 7 章：敌人**

**247**

```csharp
042     //从当前位置开始，代理在巡逻时可漫游的总距离（Unity 单位）
043     public float PatrolDistance = 10.0f;
044 
045     //敌人必须与玩家保持的总距离（Unity 单位），超过此距离则开始追逐（进入追逐状态）
046     public float ChaseDistance = 10.0f;
047 
048     //敌人必须与玩家保持的总距离，达到此距离则开始攻击
049     public float AttackDistance = 0.1f;
050 
051     //FSM 的状态枚举
052     public enum ENEMY_STATE {PATROL = 0, CHASE = 1, ATTACK=2};
053 
054     //敌人的当前状态 - 默认为巡逻
```


```csharp
public ENEMY_STATE ActiveState = ENEMY_STATE.PATROL;

//------------------------------------------------
//对象启动时调用
protected virtual void Start()
{
    //获取导航代理组件
    Agent = GetComponent<NavMeshAgent>();

    //获取玩家控制器组件
    GameObject PlayerObject = GameObject.Find("Player");
    PC = PlayerObject.GetComponentInChildren<PlayerController>();

    //获取敌人变换组件
    PlayerTransform = PC.transform;

    //获取自身变换组件
    ThisTransform = transform;

    //设置默认状态
    ChangeState(ActiveState);
}
//------------------------------------------------
//更改 AI 状态
public void ChangeState(ENEMY_STATE State)
{
    //停止所有 AI 处理
    StopAllCoroutines();

    //设置新状态
    ActiveState = State;

    //激活新状态
    switch(ActiveState)
    {
        case ENEMY_STATE.ATTACK:
            StartCoroutine(AI_Attack());
            SendMessage("Attack", SendMessageOptions.DontRequireReceiver); //通知游戏对象
            return;

        case ENEMY_STATE.CHASE:
            StartCoroutine(AI_Chase());
            SendMessage("Chase", SendMessageOptions.DontRequireReceiver); //通知游戏对象
            return;

        case ENEMY_STATE.PATROL:
            StartCoroutine(AI_Patrol());
            SendMessage("Patrol", SendMessageOptions.DontRequireReceiver); //通知游戏对象
            return;
    }
}
//------------------------------------------------
//处理敌人巡逻行为的 AI 函数
//可退出此状态并进入追击状态
IEnumerator AI_Patrol()
{
    //停止代理
    Agent.Stop();

    //在巡逻状态下无限循环
    while(ActiveState == ENEMY_STATE.PATROL)
    {
        //在地图上获取随机目标点
        Vector3 randomPosition = Random.insideUnitSphere * PatrolDistance;

        //以当前位置为偏移量
        randomPosition += ThisTransform.position;

        //获取最近的有效位置
        NavMeshHit hit;
        NavMesh.SamplePosition(randomPosition, out hit, PatrolDistance, 1);

        //设置目标点
        Agent.SetDestination(hit.position);

        //设置判定为"到达"的对象与目标点之间的距离范围
        float ArrivalDistance = 2.0f;

        //生成新路径前的超时时间（5 秒）
        float TimeOut = 5.0f;

        //已用时间
        float ElapsedTime = 0;

        //等待敌人到达目标点或超时，然后获取新位置
        while(Vector3.Distance(ThisTransform.position, hit.position) > ArrivalDistance && ElapsedTime < TimeOut)
        {
            //更新已用时间
            ElapsedTime += Time.deltaTime;

            //检查是否应进入追击状态
            if(Vector3.Distance(ThisTransform.position, PlayerTransform.position) < ChaseDistance)
            {
                //退出巡逻并进入追击状态
                ChangeState(ENEMY_STATE.CHASE);
                yield break;
            }

            yield return null;
        }
    }
}
//------------------------------------------------
//处理敌人追击行为的 AI 函数
//可退出此状态并进入巡逻或攻击状态
IEnumerator AI_Chase()
{
    //停止代理
    Agent.Stop();

    //在追击状态下无限循环
    while(ActiveState == ENEMY_STATE.CHASE)
    {
        //将目标点设置为玩家
        Agent.SetDestination(PlayerTransform.position);

        //检查距离和状态退出条件
        float DistanceFromPlayer = Vector3.Distance(ThisTransform.position, PlayerTransform.position);

        //如果在攻击范围内，则切换到攻击状态
        if(DistanceFromPlayer < AttackDistance) {ChangeState(ENEMY_STATE.ATTACK); yield break;}

        //如果超出追击范围，则恢复到巡逻状态
        if(DistanceFromPlayer > ChaseDistance) {ChangeState(ENEMY_STATE.PATROL); yield break;}

        //等待下一帧
        yield return null;
    }
}
//------------------------------------------------
```


```csharp
// AI 函数，用于处理敌人的攻击行为
// 可退出此状态并进入巡逻或追逐状态
IEnumerator AI_Attack()
{
    // 停止代理
    Agent.Stop();

    // 已用时间 - 用于计算攻击间隔
    float ElapsedTime = RecoveryDelay;

    // 在追逐状态下无限循环
    while(ActiveState == ENEMY_STATE.ATTACK)
    {
        // 更新已用时间
        ElapsedTime += Time.deltaTime;

        // 检查距离和状态退出条件
        float DistanceFromPlayer = Vector3.Distance(ThisTransform.position, PlayerTransform.position);

        // 如果超出追逐范围，则恢复为巡逻状态
        if(DistanceFromPlayer > ChaseDistance) {ChangeState(ENEMY_STATE.PATROL); yield break;}

        // 如果在攻击范围内，则切换为攻击状态
        if(DistanceFromPlayer > AttackDistance) {ChangeState(ENEMY_STATE.CHASE); yield break;}

        // 发动攻击
        if(ElapsedTime >= RecoveryDelay)
        {
            // 重置已用时间
            ElapsedTime = 0;
            SendMessage("Strike",SendMessageOptions.DontRequireReceiver);
        }

        // 等待下一帧
        yield return null;
    }
}
```

-   **第 34 行和第 43 行**。请注意，在之前编写的代码清单中，为了访问 `NavMeshAgent` 组件并在场景中生成随机目的地（用于巡逻状态），我们声明了额外的成员变量。

-   **第 160–183 行**。`AI_Chase` 协程定义了追逐状态的行为。简而言之，该函数使用 `Agent.SetDestination` 函数将玩家指定为敌人的移动目的地，因为敌人必须*跟随*玩家。当玩家离开追逐距离，或者敌人足够近可以攻击时，状态将发生转换。敌人的确切攻击范围会因敌人类型而异。例如，使用枪械武器的敌人将拥有更长的攻击范围。

-   **第 187–221 行**。`AI_Attack` 协程处理敌人的攻击行为。从第 211 行到第 219 行，敌人在攻击模式下循环，并发动一次打击（或攻击），每次打击后允许其武器有一个恢复或重新装弹的延迟。每次攻击都会在对象上调用 `Strike` 函数（第 215 行），允许每种独特的敌人类型根据需要以不同的方式处理自己的攻击。通常，最佳实践是让基类尽可能抽象，允许派生类根据需要自定义功能。

*清单 7-10. 对 Enemy Drone 类的相关补充*

```csharp
// 处理追逐状态
public void Chase()
{
    // 与巡逻状态相同的动画
    Patrol();
}

// 进入攻击状态
public void Attack()
{
    // 隐藏默认和行走精灵
    foreach(SpriteRenderer SR in WalkSprites)
        SR.enabled=false;

    // 隐藏默认精灵
    DefaultSprite.enabled = false;

    // 进入攻击状态
    SendMessage ("StopSpriteAnimation", ((int)ENEMY_STATE.PATROL), SendMessageOptions.DontRequireReceiver);
    SendMessage ("StopSpriteAnimation", ((int)ENEMY_STATE.ATTACK), SendMessageOptions.DontRequireReceiver);
    SendMessage("PlaySpriteAnimation", ((int)ENEMY_STATE.ATTACK), SendMessageOptions.DontRequireReceiver);
}

// Strike - 每次敌人对玩家发动攻击时调用（造成伤害）
public void Strike()
{
    // 对玩家造成伤害
    PC.gameObject.SendMessage("ApplyDamage", AttackDamage, SendMessageOptions.DontRequireReceiver);
}
```

-   **第 26–30 行**。这里 `Enemy_Drone` 最值得注意的功能是关于攻击功能。在这里，从基类 `Enemy` 调用 `Strike` 函数来实现对玩家造成伤害。为此，敌人调用玩家身上的 `ApplyDamage` 函数，该函数既能造成伤害，又能播放红色闪烁动画（在第 5 章中使用程序化纹理创建）。

现在，让我们应用这些代码更改，并对 CMOD 进行一次测试运行，以查看敌人 Drone 角色的完整 FSM 的实际运行情况。按下播放键后，你将拥有一个能够巡逻、追逐和攻击的敌人！作为一名游戏玩家，在完整的 FSM 下很难完全观察到巡逻状态。这是因为，通常情况下，只要玩家进入敌人的视线，敌人就会看到并追逐玩家。所以，如果你能在游戏中看到敌人，他可能已经处于追逐或攻击状态——正朝你而来。但是，Unity 通过在*场景*视口（而非游戏视口）中观察视线之外的敌人移动，使得测试所有状态的功能变得容易。你可以并排放置视口，并根据需要进行调试（见图 7-18）。

**图 7-18.** 测试敌人 AI。使用场景和游戏视口之间的分屏视图，观察敌人在所有三种状态下的移动

**注意** 请务必在对象检查器中配置敌人组件的攻击、巡逻和追逐距离。对于 Drone，我使用了 `Chase` 为 10，`Patrol` 为 30，`Attack` 为 2。同时，请务必将 `NavMeshAgent` 组件的 `Stopping Distance` 设置为 1.5 或更小，以防止敌人穿过玩家，但又要留有足够的“接近度”以便发动攻击。

## 添加更多敌人类型

Drone 敌人的实现现已完成，这意味着我们可以将其“预制”化！也就是说，我们现在可以为这个敌人创建一个预制件，准备在关卡中需要额外 Drone 敌人的任何位置进行复制和放置。但是，CMOD 当然不仅仅只有 Drone 敌人；还有 Tough Guy 和 Mr. Big Cheese。它们是更强大、更凶猛的敌人。

然而，它们的实现只需要两个额外的类，每种敌人类型一个：`Enemy_ToughGuy` 和 `Enemy_Boss`。这两个类都将派生自基类 `Enemy`。这意味着 *Drone* 继承的所有核心 AI 功能和行为也将被 Tough Guy 和 Mr. Big Cheese 继承。

事实上，Tough Guy 和 Mr. Big Cheese 与 Drone 之间以及它们彼此之间唯一关键的区别在于它们的*伤害强度*、*生命值*和*攻击范围*。在其他所有方面，所有敌人都是相同的——尽管它们在玩家看来可能非常不同。这一点很重要，因为它表明，通过类继承和使用多样化的资源，可以在通用且共享的代码库之上创建出巨大多样性和差异性的表象。

鉴于敌人类型之间的相似性，此处不再列出 Tough Guy 和 Mr. Big Cheese 的源代码，但可以在第 7 章的书籍配套文件中找到，如果你需要关于如何实现额外敌人的进一步指导，请参考这些文件。请查看图 7-19，了解一个充满危险敌人的关卡。恭喜！你现在已经为 FPS 游戏 CMOD 实现了另一个关键的核心机制。

**图 7-19.** CMOD，已启动并运行多种敌人类型

## 总结



