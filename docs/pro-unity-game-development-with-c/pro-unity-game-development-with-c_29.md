# 第 4 章：增强道具与单例模式

**141**

至此，我们已经创建了一个单例 `GameManager` 类，它公开了一个 `NotificationsManager` 属性，所有对象都可以通过它发送和接收应用程序范围的事件通知（如果需要的话）。现在，让我们在 CMOD 的实际环境中测试这些类。为了在 Unity 编辑器中准备这个过程，首先确保场景中创建了一个空的 `GameObject`。我将其命名为 *GameManager*。该对象应同时包含 `GameManager` 和 `NotificationsManager` 组件。请记住，由于 `RequiresComponent` 关键字的存在，你无需手动添加这两个组件。只需向对象添加一个 `GameManager` 组件，如果尚未存在 `NotificationsManager`，Unity 会自动添加一个。完成此操作后，我们的场景就配置好了，可以将 `GameManager` 用作全局可访问的单例。我们将在下一节中了解如何使用它。

### 完成现金增强道具

回到清单 4-12，我们编写了一个现金增强道具对象，使其直接响应 `OnTriggerEnter` 事件，以处理玩家碰撞。然而，我们还需要此事件与 `NotificationsManager` 集成，以通知所有监听对象，以防它们也需要在事件发生时做出响应。换句话说，`Powerup_Dollar` 的 `OnTriggerEnter` 事件需要修改，以便向 `NotificationsManager` 发布通知。在此上下文中，`NotificationsManager` 作为全局可访问的 `GameManager` 单例的静态成员变量进行访问。请考虑清单 4-17 中完成的 `Powerup_Dollar` 类，它发布了一个事件通知。

*清单 4-17. 完成的现金增强道具*

```csharp
01 //-------------------------------------------------------------
02 using UnityEngine;
03 using System.Collections;
04 //--------------------------------------------------------------
05 public class Powerup_Dollar : MonoBehaviour
06 {
```



```csharp
07 //给予玩家的现金数量
08 public float CashAmount = 100.0f;

10 //此对象的音频剪辑
11 public AudioClip Clip = null;

13 //用于播放声音的音频源
14 private AudioSource SFX = null;

15 //--------------------------------------------------------------
16 void Start()
17 {
18     //在场景中查找声音对象
19     GameObject SoundsObject = GameObject.FindGameObjectWithTag("sounds");
20
21     //如果没有声音对象，则退出
22     if(SoundsObject == null) return;
24
25     //获取用于音效的音频源组件
26     SFX = SoundsObject.GetComponent<AudioSource>();
27 }
28 //--------------------------------------------------------------
29 //与玩家碰撞时触发的事件
30 void OnTriggerEnter(Collider Other)
31 {
32     //碰撞对象是否为玩家？不能与敌人碰撞
33     if(!Other.CompareTag("player")) return;
34
35     //如果音频源可用，则播放收集音效
36     if(SFX){SFX.PlayOneShot(Clip, 1.0f);}
37
38     //从关卡中隐藏对象，使其无法被多次收集
39     gameObject.SetActive(false);
40
41     //获取 PlayerController 对象并更新现金
42     PlayerController PC = Other.gameObject.GetComponent<PlayerController>();
43
44     //如果碰撞对象上附加了 PC，则更新现金
45     if(PC) PC.Cash += CashAmount;
46
47     //发布道具收集通知，以便其他对象在需要时处理此事件
48     GameManager.Notifications.PostNotification(this, "PowerupCollected");
49 }
50 //--------------------------------------------------------------
```

**第 47 行。** 这一行展示了静态成员和单例模式的绝妙特性！这正是它们令人愉悦之处，因为从重要意义上讲，它们规避了变量作用域的考量。要在此处将`GameManager`和`NotificationsManager`作为全局对象访问，我们无需为`Powerup_Dollar`声明内部变量。也无需使用`GameObject.Find`在场景中查找游戏对象来获取其`GameManager`组件。更无需向`Powerup_Dollar`类添加`GameManager`公共变量或`NotificationsManager`公共变量来引用活动的单例。相反，我们只需使用约定俗成的写法`GameManager.Notifications`。这让我们可以直接访问静态成员`Notifications`。因此，仅用一行代码，我们就能始终访问附加到`GameManager`单例上的`NotificationsManager`。运用此逻辑，我们还可以通过`GameManager.Instance`属性访问`GameManager`的单例实例。这不仅适用于`Powerup_Dollar`类。在我们的项目中，*每一个*类和*每一行*代码中，都可以使用此技术访问`GameManager`单例实例。无需编写额外的代码行。关于此强大技术的更多内容将在后续章节中看到！

## 从完成的道具创建预制件

场景中的现金道具在代码和游戏对象组件结构方面现已完成（见图 4-13）。该道具的最终代码见清单 4-17。然而，在此开发阶段，我们只有*一个*道具对象，而我们的场景和游戏设计需要更多道具。我们可以通过简单的对象复制（Ctrl+D）在*现有*场景中添加更多现金道具，但这些道具也应该出现在*其他*场景中，甚至可能出现在其他*游戏*中。为此，该道具应转换为预制件以实现无限复用。

**图 4-13.** 完成的现金道具

**注意：** 在创建现金道具的预制件之前。别忘了从项目面板中将一个音频剪辑附加到`Powerup_Dollar.Clip`成员上，如图 4-13 所示。

要从现金道具创建预制件，请从应用程序菜单中选择**资源** ➤ **创建** ➤ **预制件**（见图 4-14）。

**图 4-14.** 为道具创建预制件

创建完成后，将层级面板中的道具对象拖放到项目面板中新创建的预制件上。这样就完成了预制件的创建。现在，该预制件可以在同一场景以及不同场景和项目中复制使用（见图 4-15）。

**图 4-15.** 完成道具预制件

## 创建其他预制件

CMOD 不仅包含我们在本章中创建的现金道具，还包括弹药恢复、生命恢复和武器升级道具。尽管这些道具存在差异，但它们共享相同的基本机制。它们都是带有碰撞器的广告牌精灵，直接响应玩家碰撞，并与`GameManager`单例上的`NotificationsManager`交互。它们之间的主要区别不在于机制，而在于对碰撞的响应。现金道具增加玩家现金，而生命恢复影响玩家生命值，武器升级改变玩家武器，等等。它们的区别在于玩家碰撞发生时它们实际*执行*的操作，而非碰撞的基本检测和处理方式。

因此，此处无需探讨它们的具体实现细节，因为创建它们遵循与创建现金道具相同的基本流程。不过，这些类都包含在本书的配套项目文件中，如果您希望进一步探索并查看其源代码。具体来说，这些类是`Powerup_Ammo`（弹药恢复）、`Powerup_Burger`（生命恢复）和`Powerup_Weapon`（武器升级）。关于这些道具的更多信息可在第 1 章中找到，包括图 1-5、1-6、1-7 和 1-8。

## 结论

本章主要致力于创建现金道具对象，在此过程中，我们看到了许多关键的 C#和脚本概念。我们的道具背后所做的工作比初看起来要多得多。一旦你打开它们并探索其内部结构，就会发现它们依赖于物理、碰撞器、事件、单例、deltaTime、协程以及许多其他 Unity 约定。然而，走到这一步，我们已经具备了开始开发玩家角色的坚实基础。这将在下一章中讨论。在此阶段，您应该能够做到以下几点：

- 为您自己的项目创建基于 C#的道具
- 理解什么是广告牌及其工作原理
- 理解协程和 yield 语句
- 使用`deltaTime`创建与帧率无关的运动和动画
- 应用基本的向量运算和四元数旋转
- 使用 Unity 的`Time`类
- 理解单例设计模式
- 使用静态成员创建单例对象
- 理解 Unity 的`RequiresComponent`如何工作
- 通过单例将`NotificationsManager`集成到您自己的游戏中
- 为您的场景制作预制件

---

## 章节：玩家控制器

FPS 游戏（第一人称射击游戏）自然是从*第一人称视角*进行游玩的。这意味着游戏事件和游戏世界是通过主要游戏角色的眼睛看到的——仿佛*你*就是那个世界中的那个人。这种视角或许是当代电子游戏中最常见的类型之一。它被用于历史上一些著名且最畅销的游戏中，包括《使命召唤》、《光环》、《上古卷轴》等。CMOD 也将是一款 FPS 游戏。



