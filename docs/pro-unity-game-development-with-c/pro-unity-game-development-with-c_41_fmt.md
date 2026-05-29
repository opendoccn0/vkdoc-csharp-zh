# 第 7 章：敌人

**225**

- **清单 7-1. 第 07 行**。基类`Enemy`定义了一个`Health`变量，该变量对所有敌人通用。派生类可利用此变量追踪敌人的生命值。

- **清单 7-2. 第 08 行**。`Enemy_Drone`类实现了一个`Damage`事件，每当玩家用武器（无论是拳头还是枪械）击中敌人时，该事件都会被调用。

- **清单 7-2. 第 11–23 行**。此处，敌人的生命值会根据函数参数`Damage`指定的武器伤害值减少。此外，如果敌人生命值降至 0 或以下，则使用`DestroyImmediate`函数销毁敌人对象，并更新`NotificationsManager`以移除所有冗余监听器。

让我们对这段代码进行测试运行，以确认其按预期工作。在编辑器中运行游戏，选择场景中的无人机对象。当你用武器攻击敌人时，在对象检查器中观察其`Health`变量。每次成功击中，敌人的生命值都会根据你的武器伤害值减少。枪械造成的伤害最大。恭喜！

我们现在已经在对象之间建立了一个重要的连接；具体来说，就是玩家、武器、敌人和`NotificationsManager`（见图 7-9）。

***图 7-9.** 用武器伤害敌人！*

## 改进伤害反馈

目前玩家可以对敌人造成伤害，但我们（作为开发者）只能通过对象检查器中变量值的实时预览来确认此行为在运行时是否真正按预期工作。目前*对于玩家*来说，没有任何视觉或图形提示表明敌人已受到伤害。有些人可能认为这没什么大不了的——毕竟功能实现了，这还不够吗？然而，这种轻视可能为时过早。许多学术研究已经

[www.it-ebooks.info](http://www.it-ebooks.info/)

**226**

**第 7 章：敌人**

探讨了软件（尤其是游戏）中图形和声音反馈对情绪的影响。似乎有可能，即使是最微小的反馈元素（例如达成成就时播放的“叮”声或“嗖”声）的累积效应，也能在游戏中带来更有回报感和满足感的体验，从而加深玩家与游戏之间的情感联系。

但即使没有这些研究和理论，我猜我们大多数人都曾亲身体验过，每当游戏认可我们的成功或正确操作时，那种情感上的回报和满足感。至少，我知道我有过！因此，让我们为 CMOD 中的敌人伤害事件添加一些视觉反馈，让敌人在受到伤害时闪烁红色。为此，我将创建一个新类`PingPongSpriteColor`，其工作原理与第 4 章为强化道具对象创建的`PingPong`移动脚本类似，但此脚本将在精灵材质颜色之间来回切换，使我们能够在指定时间内将精灵从一种颜色过渡到另一种颜色。清单 7-3 列出了该类的完整代码。

*清单 7-3. PingPongSpriteColor.cs：材质颜色之间的过渡*

```
01 //为游戏对象中的所有子精灵渲染器设置颜色
02 //------------------------------------------------
03 using UnityEngine;
04 using System.Collections;
05 //------------------------------------------------
06 public class PingPongSpriteColor : MonoBehaviour
07 {
08     //起始（从）颜色
09     public Color Source = Color.white;
10     //目标（到）颜色
11     public Color Dest = Color.white;
12     //此动画的自定义 ID
13     public int AnimationID = 0;
14     //从起始颜色过渡到目标颜色的总时间（秒）
15     public float TransitionTime = 1.0f;
16     //需要设置颜色的精灵渲染器列表
17     private SpriteRenderer[] SpriteRenderers = null;
18     //------------------------------------------------
19     //初始化
20     void Start ()
21     {
22         //获取所有子精灵渲染器
23         SpriteRenderers = GetComponentsInChildren<SpriteRenderer>();
24     }
25     //------------------------------------------------
26     public void PlayColorAnimation(int AnimID = 0)
27     {
28         //如果动画 ID 不匹配，则退出——不应播放此动画
29         if(AnimationID != AnimID) return;
30         //停止所有正在运行的协程
31         StopAllCoroutines();
32         //开始新序列
33         StartCoroutine(PlayLerpColors());
34     }
35     //------------------------------------------------
36     //开始动画
37     private IEnumerator PlayLerpColors()
38     {
39         //颜色插值
40         yield return StartCoroutine(LerpColor(Source, Dest));
41         yield return StartCoroutine(LerpColor(Dest, Source));
42     }
43     //------------------------------------------------
44     //随时间从颜色 X 插值到颜色 Y 的函数
45     private IEnumerator LerpColor(Color X, Color Y)
46     {
47         //记录已用时间
48         float ElapsedTime = 0.0f;
49         //在过渡时间内循环
50         while(ElapsedTime <= TransitionTime)
51         {
52             //更新已用时间
53             ElapsedTime += Time.deltaTime;
54             //设置精灵渲染器颜色
55             foreach(SpriteRenderer SR in SpriteRenderers)
56                 SR.color = Color.Lerp(X, Y, Mathf.Clamp(ElapsedTime/TransitionTime, 0.0f, 1.0f));
57             //等待下一帧
58             yield return null;
59         }
60         //设置目标颜色
61         foreach(SpriteRenderer SR in SpriteRenderers)
62             SR.color = Y;
63     }
64     //------------------------------------------------
65 } //发送敌人被摧毁的通知
```

**注意** 在清单 7-3 中，使用了协程在颜色数据结构之间创建来回切换效果。

然而，还有其他方法可以实现类似的来回切换行为。例如，请参阅在线 Unity 文档：[`docs.unity3d.com/Documentation/ScriptReference/Mathf.PingPong.html`](https://docs.unity3d.com/Documentation/ScriptReference/Mathf.PingPong.html)。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-230_1.jpg)

**228**

**第 7 章：敌人**