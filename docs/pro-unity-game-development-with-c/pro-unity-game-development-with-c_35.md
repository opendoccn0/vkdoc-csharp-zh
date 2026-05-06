# 第 6 章：武器

### 动画、帧与预制件

在进一步细化派生枪械类以实现每种武器的扩展和专门功能之前，我们先绕道了解一下动画。这最初可能看起来像是一次不合时宜的绕道。但动画对于我们的两个武器类将发挥重要作用，因为每次使用武器时，两者都必须显示开火或攻击动画。请参考图 6-1 和图 6-2，它们不仅展示了每种武器，还展示了开火时应播放的动画帧。

当玩家按下开火按钮时，我们希望当前激活的武器循环播放其动画帧，并在完成后返回到原始的、中立的帧。为了实现这一点，需要编写一个新类。具体来说，这个类将接收场景中的一个精灵对象数组（每个精灵代表动画序列中的*单帧*），并按顺序隐藏和显示所有相关精灵（帧），以逐帧播放完整的动画。请查看清单 6-4 中的类，名为 `SpriteShowAnimator.cs`。其后附有注释。

*清单 6-4 SpriteShowAnimator.cs：用于显示精灵动画的类*

```
01 //此类维护一个精灵对象集合，作为动画的帧
02 //它根据一组播放设置来显示和隐藏这些帧
```


```csharp
03 //--------------------------------------------------------------
04 using UnityEngine;
05 using System.Collections;
06 //--------------------------------------------------------------
07 public class SpriteShowAnimator : MonoBehaviour
08 {
09 //--------------------------------------------------------------
10 //播放类型 - 单次播放或循环播放
11 public enum ANIMATOR_PLAYBACK_TYPE {PLAYONCE = 0, PLAYLOOP = 1};
13 //此动画的播放类型
14 public ANIMATOR_PLAYBACK_TYPE PlaybackType = ANIMATOR_PLAYBACK_TYPE.PLAYONCE;
15
16 //此动画的每秒帧数
17 public int FPS = 5;
19 //动画的自定义 ID - 与 PlaySpriteAnimation 函数配合使用
20 public int AnimationID = 0;
22 //动画帧
23 public SpriteRenderer[] Sprites = null;
25 //是否自动播放？
26 public bool AutoPlay = false;
28 //播放时是否先隐藏所有精灵渲染器？还是保持默认状态
29 public bool HideSpritesOnStart = true;
31 //指示动画当前是否正在播放的布尔值
32 bool IsPlaying = false;
33 //--------------------------------------------------------------
34 void Start()
35 {
36 //是否在启动时自动播放？
37 if(AutoPlay){StartCoroutine(PlaySpriteAnimation(AnimationID));}
38 }
39 //--------------------------------------------------------------
40 //运行动画的函数
41 public IEnumerator PlaySpriteAnimation(int AnimID = 0)
42 {
43 //检查此动画是否应启动。可通过 SendMessage 或 BroadcastMessage 调用
44 if(AnimID!= AnimationID) yield break;
46 //是否隐藏所有精灵渲染器？
47 if(HideSpritesOnStart)
48 {
49 foreach(SpriteRenderer SR in Sprites)
50 SR.enabled = false;
51 }
53 //设置播放状态
54 IsPlaying = true;
56 //计算延迟时间
57 float DelayTime = 1.0f/FPS;
59 //至少运行一次动画
60 do
61 {
62 foreach(SpriteRenderer SR in Sprites)
63 {
64 SR.enabled = !SR.enabled;
65 yield return new WaitForSeconds(DelayTime);
66 SR.enabled = !SR.enabled;
67 }
68 }
69 while(PlaybackType == ANIMATOR_PLAYBACK_TYPE.PLAYLOOP);
71 //停止动画
72 StopSpriteAnimation(AnimationID);
73 }
74 //--------------------------------------------------------------
75 //停止动画的函数
76 public void StopSpriteAnimation(int AnimID = 0)
77 {
78 //检查此动画是否能够且应该被停止
79 if((AnimID!= AnimationID) || (!IsPlaying)) return;
81 //停止所有协程（动画将不再播放）
82 StopAllCoroutines();
84 //设置播放状态为 false
85 IsPlaying = false;
87 //向游戏对象发送精灵动画停止事件
88 gameObject.SendMessage("SpriteAnimationStopped", AnimID, SendMessageOptions.DontRequireReceiver);
89 }
90 //--------------------------------------------------------------
91 }
```

-   **第 23 行。** 公共数组成员 `Sprites` 引用了场景中一组 `SpriteRenderer` 组件，它们共同代表动画的所有帧。数组中 `SpriteRenderer` 的顺序很重要；该顺序定义了动画的方向和流程，第一个元素对应第一帧，最后一个元素对应最后一帧。请注意此动画类的工作方式：它接受场景中一组预先实例化的 `SpriteRenderer`，并在动画播放期间*显示*或*隐藏*它们——仅显示当前活动帧，同时隐藏所有其他帧。此动画类*不会*编辑或调整精灵的 UV。

-   **第 17 行。** `FPS` 公共成员定义了动画速度。具体来说，它定义了在动画播放期间*每秒*应处理（或显示）的 `SpriteRenderer` 数组中精灵的数量。

-   **第 41 行。** 应调用 `PlaySpriteAnimation` 协程来启动动画播放。如果成员 `PlaybackType` 设置为 `PLAYLOOP`，则除非调用 `StopSpriteAnimation`，否则协程将无限重复。

现在，让我们通过在场景中组装一个新的武器预制体对象来测试这个动画类，从拳头/拳击武器开始。为此，我将从图集纹理中拖拽四个拳击精灵帧到场景中（每个帧都是拳头/拳击武器的独特动画帧），确保所有精灵都位于完全相同的世界位置，彼此重叠。

这些精灵分别是 `Spr_Punch_01`、`Spr_Punch_02`、`Spr_Punch_03` 和 `Spr_Punch_04`。重叠它们的位置对于保持动画的帧一致性很重要。精灵重叠在外观上无关紧要，因为任何时候只会显示一个精灵（见图 6-3）。与场景其他部分相比，这些精灵可能会显得巨大。暂时不用担心这个问题；我们稍后会修复。

**图 6-3.** 将拳击精灵帧添加到场景中；准备创建拳击武器预制体

现在，将所有帧对象作为子对象放入一个新的空游戏对象（`Weapon_Punch`）下。为此对象添加 `SpriteShowAnimator` 组件，并按图 6-4 所示定义动画。为了测试目的，我暂时将 `播放类型` 设置为循环，以便在场景视口中观察精灵动画无限循环播放，而不是仅播放一次。对于最终的武器预制体，播放类型将设置为 `单次播放`，因为每次攻击动画应只播放一次。测试此配置以查看动画效果。

**图 6-4.** 播放攻击动画

**注意** 请记住，本章中的所有代码都包含在本书的配套文件中，位于 `Chapter06/AssetsToImport/`。

## 摄像机：层与渲染

如果你查看图 6-3 和图 6-4，可能会发现玩家武器存在一个潜在问题。具体来说，玩家武器（无论是拳头/拳击还是枪械）应（1）始终出现在屏幕中下方，并且（2）以一致且可信的大小出现（参见图 6-5 示例）。目前，图 6-3 和图 6-4 显示了武器精灵相对于场景的大小。如果现在运行场景，武器在屏幕上的位置也不合适。让我们先解决第二个问题。

**图 6-5.** 武器应以一致的大小出现在屏幕底部中间

无论第一人称控制器在游戏过程中在场景中移动或看向何处，枪械精灵都应始终跟随，对齐到屏幕底部中间，这正是我们期望玩家手持武器的位置。实现此功能有多种方法：例如，你可以使用 `GameObject` 父子关系来创建变换依赖关系。但在本章中，我们将使用分层摄像机技术，即从默认的第一人称摄像机渲染所有场景几何体，而武器则从第二个正交摄像机渲染，并叠加在原始渲染之上。首先，我将稍微调整场景层级结构，以便更清晰地组织。



