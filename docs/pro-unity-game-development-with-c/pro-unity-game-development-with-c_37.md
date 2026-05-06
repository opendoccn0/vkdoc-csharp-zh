# 排版后的内容

**第 10 行.** `DefaultSprite` 公共变量引用一个 `SpriteRenderer` 组件，用作武器的默认空闲状态。该值应在运行代码前，通过 Unity 编辑器中的对象检查器指定。简而言之，当武器已装备但未开火时，`DefaultSprite` 将显示在屏幕底部中间。

**第 46 行.** 注意，游戏输入是通过 `Input.GetButton` 函数使用虚拟按钮读取的，而不是直接通过 `Input.GetKeyDown` 从键盘读取。这允许在不破坏代码的情况下更改输入映射——这是一种为玩家提供可自定义控制的绝佳技术。

**第 51 行.** `Fire` 行为被编码为一个协程，用于在恢复延迟后将 `CanFire` 变量重置为 `true`。

**第 59 行.** 通过向 `GameObject` 发送消息 `SendMessage` 来启动拳击动画。这允许使用 `SpriteAnimator` 组件播放动画，而 `Weapon` 类无需知道 `SpriteAnimator` 的数据类型或接口细节！`SendMessage` 有时是建立类之间关系和交互的好方法。但它确实存在性能影响，这将在最后一章中讨论。

## 物理与伤害处理

在清单 6-5 中，`Weapon` 类（`Weapon_Punch.cs`）响应游戏输入，并在每次发动攻击时对攻击范围内的敌人造成伤害。检测敌人是否被击中的具体细节由物理系统处理，涵盖第 62–82 行。这些内容在清单 6-6 中重现，值得进一步讨论。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**200**

**第 6 章：武器**

*清单 6-6. 检测敌人命中*

```
062 //Calculate hit
064 //Get ray from screen center target
065 Ray R = Camera.main.ScreenPointToRay(new Vector3(Screen.width/2, Screen.height/2,0));
067 //Test for ray collision
068 RaycastHit hit;
070 if(Physics.Raycast(R.origin, R.direction, out hit, Range))
071 {
072     //Target hit - check if target is enemy
073     if(hit.collider.gameObject.CompareTag("enemy"))
074     {
075         //Play collection sound, if audio source is available
076         if(SFX){SFX.PlayOneShot(WeaponAudio, 1.0f);}
078         //Send damage message (deal damage to enemy)
079         hit.collider.gameObject.SendMessage("Damage",Damage, SendMessageOptions.DontRequireReceiver);
080     }
081 }
```

碰撞检测和伤害处理从构建一条射线开始。射线是一种数学结构，代表一条从屏幕投射到场景空间前方的假想直线。在我们的例子中，射线将充当从武器尖端（假定为屏幕中心）向外投射的假想光束。第 65 行使用 Unity 相机函数 `ScreenPointToRay` 构建一条从屏幕中心开始、向前投射、远离相机并进入场景的射线。

**注意** 有关 `ScreenPointToRay` 的更多信息，请参阅在线 Unity 文档：
[`docs.unity3d.com/Documentation/ScriptReference/Camera.ScreenPointToRay.html`](http://docs.unity3d.com/Documentation/ScriptReference/Camera.ScreenPointToRay.html)

在构建射线并将其投射到场景中后，使用 `Physics.Raycast` 函数访问与射线相交的第一个可碰撞 `GameObject`。该对象是距离我们最近的可碰撞对象。

**注意** 有关 `Physics.Raycast` 的更多信息，请参阅在线 Unity 文档：
[`docs.unity3d.com/Documentation/ScriptReference/Physics.Raycast.html`](http://docs.unity3d.com/Documentation/ScriptReference/Physics.Raycast.html)

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-204_1.jpg)

**第 6 章：武器**

**201**

最后，第 73 行通过使用其标签（敌人实现将在下一章中讨论）验证最近命中的对象是否为敌人。注意，第 79 行使用 `SendMessage` 函数对敌人施加伤害，这在武器类和敌人类之间创建了一定程度的独立性，因为武器类不需要了解敌人数据类型或接口细节。我们只需向敌人对象发送一个 `SendMessage` 命令。

现在，请尝试测试这个组件（参见图 6-17，了解我使用的组件设置）。你应该拥有一个功能正常的拳击武器。尽管本章目前只介绍了拳击武器，但枪械武器可以使用几乎相同的方法创建。拳击和枪械之间的关键区别在于有限的弹药、武器范围和造成的伤害。

***图 6-17.** BLAM！拳击武器在行动！*

## 武器切换与多态性

一旦玩家收集了多个武器，他就需要能够按需切换或循环使用它们。这需要对武器类和 `PlayerController` 类进行一些代码更改，我们将看到一个面向对象特性——多态性——在起作用。`PlayerController` 需要维护一个已收集武器的列表，并且一次只让其中一个武器对玩家处于激活状态。武器本身也需要在它们成为激活武器或被停用时收到通知。然而，在进一步操作之前，本节假设你已经配置了拳头/拳击和枪械武器，并设置了它们的精灵以在正交相机中渲染（参见图 6-18 了解我正在使用的 `GameObject` 设置）。请记住，你始终可以加载本书文件中包含的 Start 或 End 项目来跟随操作（位于 `Chapter06/Start` 和 `Chapter06/End` 目录下）。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-205_1.jpg)

**202**

**第 6 章：武器**

***图 6-18.** 准备创建武器切换功能。注意，我隐藏了枪械的所有精灵渲染器，以防止同时显示多个帧。`PlayerController` 和 `Weapon` 类负责处理哪些精灵应该显示以及何时显示*

为了实现 `PlayerController` 的武器切换，请考虑清单 6-7 中修订后的控制器类，更改部分以粗体突出显示。请记住，`PlayerController` 类是在前一章中首次创建的。以下是注释。

*清单 6-7. PlayerController.cs：实现了武器切换的修订版 PlayerController 类*

```
001 //------------------------------------------------
002 using UnityEngine;
003 using System.Collections;
004 using System.Collections.Generic;
005 //------------------------------------------------
006 public class PlayerController : MonoBehaviour
007 {
008     //------------------------------------------------
009     //Amount of cash player should collect to complete level
010     public float CashTotal = 1400.0f;
012     //Amount of cash for this player
013     private float cash = 0.0f;
015     //Reference to transform
016     private Transform ThisTransform = null;
018     //Respawn time in seconds after dying
019     public float RespawnTime = 2.0f;
021     //Player health
022     public int health = 100;
024     //Get Mecanim animator component in children
025     private Animator AnimComp = null;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 6 章：武器**

**203**

```
027     //Private damage texture
028     private Texture2D DamageTexture = null;
030     //Screen coordinates
031     private Rect ScreenRect;
033     //Show damage texture?
034     private bool ShowDamage = false;
036     //Damage texture interval (amount of time in seconds to show texture)
037     private float DamageInterval = 0.2f;
039     //Default player weapon (Punch)
040     public Weapon DefaultWeapon = null;
042     //Currently active weapon
043     public Weapon ActiveWeapon = null;
044 //------------------------------------------------
045 //Called when object is created
```


```csharp
void Start()
{
    //注册控制器以监听武器过期事件
    GameManager.Notifications.AddListener(this, "AmmoExpired");

    //激活默认武器
    DefaultWeapon.gameObject.SendMessage("Equip", DefaultWeapon.Type);

    //设置当前激活的武器
    ActiveWeapon = DefaultWeapon;

    //获取第一人称胶囊体并使其不可见
    MeshRenderer Capsule = GetComponentInChildren<MeshRenderer>();
    Capsule.enabled = false;

    //获取动画控制器
    AnimComp = GetComponentInChildren<Animator>();

    //创建伤害纹理
    DamageTexture = new Texture2D(1,1);
    DamageTexture.SetPixel(0,0,new Color(255,0,0,0.5f));
    DamageTexture.Apply();

    //获取缓存的变换组件
    ThisTransform = transform;
}

//------------------------------------------------
//用于设置和获取现金的访问器
public float Cash
{
    //返回现金值
    get{return cash;}

    //设置现金并进行验证（如需）
    set
    {
        //设置现金
        cash = value;

        //检查收集上限——若达到上限则发送通知
        if(cash >= CashTotal)
            GameManager.Notifications.PostNotification(this, "CashCollected");
    }
}

//------------------------------------------------
//用于设置和获取生命值的访问器
public int Health
{
    //返回生命值
    get{return health;}

    //设置生命值并进行验证（如需）
    set
    {
        health = value;

        //玩家死亡功能
        if(health <= 0) gameObject.SendMessage("Die",SendMessageOptions.DontRequireReceiver);
    }
}

//------------------------------------------------
//对玩家造成伤害的函数
public IEnumerator ApplyDamage(int Amount = 0)
{
    //减少生命值
    Health -= Amount;

    //发送伤害通知
    GameManager.Notifications.PostNotification(this, "PlayerDamaged");

    //显示伤害纹理
    ShowDamage = true;

    //等待间隔时间
    yield return new WaitForSeconds(DamageInterval);

    //隐藏伤害纹理
    ShowDamage = false;
}

//------------------------------------------------
//用于显示纹理的 OnGUI 函数
void OnGUI()
{
    if(ShowDamage){GUI.DrawTexture(ScreenRect,DamageTexture);}
}

//------------------------------------------------
//玩家死亡时调用的函数
public IEnumerator Die()
{
    //禁用输入
    GameManager.Instance.InputAllowed = false;

    //触发死亡动画（若可用）
    if(AnimComp) AnimComp.SetTrigger("ShowDeath");

    //等待重生时间
    yield return new WaitForSeconds(RespawnTime);

    //重新加载关卡
    Application.LoadLevel(Application.loadedLevel);
}

//------------------------------------------------
void Update()
{
    //在更新时构建屏幕矩形（以防屏幕尺寸变化）
    ScreenRect.x = ScreenRect.y = 0;
    ScreenRect.width = Screen.width;
    ScreenRect.height = Screen.height;

    if(Input.GetKeyDown(KeyCode.Period))
        EquipNextWeapon();
}

//------------------------------------------------
//装备下一个可用武器
public void EquipNextWeapon()
{
    //尚未找到武器
    bool bFoundWeapon = false;

    //循环直到找到武器
    while(!bFoundWeapon)
    {
        //获取下一个武器
        ActiveWeapon = ActiveWeapon.NextWeapon;

        //激活武器（若可能）
        ActiveWeapon.gameObject.SendMessage("Equip", ActiveWeapon.Type);

        //是否成功装备？
        bFoundWeapon = ActiveWeapon.IsEquipped;
    }
}

//------------------------------------------------
//弹药耗尽时调用的事件
public void AmmoExpired(Component Sender)
{
    //当前武器的弹药已耗尽，装备下一个
    EquipNextWeapon();
}
```


**185 //------------------------------------------------**

186 }

**第 40 行和第 43 行。** 这段代码中有一些重要特性。首先，请注意`PlayerController`支持两种武器类型之间的切换，但它从未直接引用任何派生类，无论是`Weapon_Punch`还是`Weapon_Gun`。它使用超类`Weapon`来引用武器对象。

**第 160–185 行。** 这是武器切换核心功能所在的位置。当玩家按下键盘上的句点（`.`）键，并且携带了多个符合条件的武器时，当前激活的武器会切换到下一个。这是通过编码在`Weapon`类中的`NextWeapon`变量实现的。该值应在对象检查器中为所有武器指定，从而允许任何武器引用循环中的下一个武器。就我们的目的而言，拳击武器将枪械指定为其下一个武器。此外，因为我们希望武器在循环中轮转，所以枪械又将拳击武器指定为其下一个武器。但请再次注意（第 169 行和第 175 行），`EquipNextWeapon`函数操作的是`Weapon`超类，而不是其任何派生类。

清单 6-7 的两条注释都指向了*多态性*的作用。简而言之，当多个类通过*继承*从一个共同的祖先类派生时（例如武器类从`Weapon`派生），你仍然可以通过仅使用对其基类或祖先类的引用来循环遍历并操作这些类（见第 166–176 行）。这意味着`PlayerController`可以仅使用基类型`Weapon`来维护一个包含不同武器类型的完整数组。由于*多态性*，C#只通过它们的祖先类看到这些类之间的*共同点*，将它们视为本质上相似且可互换的，而忽略它们通过派生实现的差异。这的实际价值在于，许多不同的对象，无论其类型如何，只要在它们的继承链中共享一个共同的祖先类，就可以被同等对待。

这样就可以循环遍历并迭代存储在单一类型数组中的多种类型的对象。

**注意** 有关多态性的更多信息，请参阅 MSDN C#文档：[`msdn.microsoft.com/en-us/library/ms173152.aspx`](http://msdn.microsoft.com/en-us/library/ms173152.aspx)。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 6 章：武器**

**207**

完成拳击和枪械武器

`PlayerController`已经充分准备并修改以支持武器切换。现在是时候更新两个武器类本身以支持此行为。这样做是必要的，因为`PlayerController.EquipNextWeapon`方法调用了`Weapon`类中的`Equip`函数，以便为玩家装备武器（第 172 行）。此方法并非在`Weapon`类本身上调用，而是通过使用`SendMessage`函数来调用，从而允许派生类进行响应。并且每次装备新武器时都会调用它，使其有机会执行任何初始化代码，例如显示默认的闲置精灵。清单 6-8 列出了完整的`Weapon_Punch`代码，新增内容以粗体突出显示。

*清单 6-8. Weapon_Punch.cs：完整的拳击武器*

```
001 //------------------------------------------------
002 using UnityEngine;
003 using System.Collections;
004 //------------------------------------------------
005 //继承自 Weapon 类
006 public class Weapon_Punch : Weapon
007 {
008 //------------------------------------------------
009 //武器处于激活状态且未攻击时显示的默认精灵
010 public SpriteRenderer DefaultSprite = null;
012 //攻击时播放的音效
013 public AudioClip WeaponAudio = null;
015 //用于播放声音的音频源
016 private AudioSource SFX = null;
018 //此武器所有子精灵渲染器的引用
019 private SpriteRenderer[] WeaponSprites = null;
020 //------------------------------------------------
021 void Start()
022 {
```



```csharp
//在场景中查找声音对象
GameObject SoundsObject = GameObject.FindGameObjectWithTag("sounds");

//如果没有声音对象，则退出
if(SoundsObject == null) return;

//获取用于音效的音频源组件
SFX = SoundsObject.GetComponent<AudioSource>();

//获取武器的所有子精灵渲染器
WeaponSprites = gameObject.GetComponentsInChildren<SpriteRenderer>();

//为武器切换事件注册该武器
GameManager.Notifications.AddListener(this, "WeaponChange");
```

```
//--------------------------------------------------------------
// Update 每帧调用一次
void Update ()
{
    //如果未装备则退出
    if(!IsEquipped) return;

    //如果无法接受输入，则退出
    if(!GameManager.Instance.InputAllowed) return;

    //检测开火按钮输入
    if(Input.GetButton("Fire1") && CanFire)
        StartCoroutine(Fire());
}
//------------------------------------------------
//开火协程
public IEnumerator Fire()
{
    //如果可以开火
    if(!CanFire || !IsEquipped) yield break;

    //将重新开火设为 false
    CanFire = false;

    //播放开火动画
    gameObject.SendMessage("PlaySpriteAnimation", 0,
        SendMessageOptions.DontRequireReceiver);

    //计算命中

    //从屏幕中心目标获取射线
    Ray R = Camera.main.ScreenPointToRay(new Vector3(Screen.width/2, Screen.height/2,0));

    //检测射线碰撞
    RaycastHit hit;

    if(Physics.Raycast(R.origin, R.direction, out hit, Range))
    {
        //命中目标 - 检查目标是否为敌人
        if(hit.collider.gameObject.CompareTag("enemy"))
        {
            //如果音频源可用，播放收集音效
            if(SFX){SFX.PlayOneShot(WeaponAudio, 1.0f);}

            //发送伤害消息（对敌人造成伤害）
            hit.collider.gameObject.SendMessage("Damage",Damage, SendMessageOptions.DontRequireReceiver);
        }
    }

    //等待恢复时间，然后重新启用 CanFire
    yield return new WaitForSeconds(RecoveryDelay);

    //重新启用 CanFire
    CanFire = true;
}
//------------------------------------------------
//动画播放完成时调用
public void SpriteAnimationStopped()
{
    //如果未装备则退出
    if(!IsEquipped) return;

    //显示默认精灵
    DefaultSprite.enabled = true;
}
//------------------------------------------------
//装备武器
public bool Equip(WEAPON_TYPE WeaponType)
{
    //如果不是此类型，则退出且不装备
    if((WeaponType != Type) || (!Collected) || (Ammo == 0) || (IsEquipped)) return false;

    //是此武器，因此装备
    IsEquipped = true;

    //显示默认精灵
    DefaultSprite.enabled = true;

    //激活 Can Fire
    CanFire = true;

    //发送武器切换事件
    GameManager.Notifications.PostNotification(this, "WeaponChange");

    //武器已装备
    return true;
}
//------------------------------------------------
//武器切换事件 - 当玩家切换武器时调用
public void WeaponChange(Component Sender)
{
    //玩家是否切换到了此武器？
    if(Sender.GetInstanceID() == GetInstanceID()) return;

    //已切换到其他武器，隐藏此武器
    StopAllCoroutines();
    gameObject.SendMessage("StopSpriteAnimation", 0,
        SendMessageOptions.DontRequireReceiver);

    //取消装备状态
    IsEquipped = false;

    foreach(SpriteRenderer SR in WeaponSprites)
        SR.enabled = false;
}
//------------------------------------------------
```

**第 36 行。** 此武器类注册了一个 `WeaponChange` 事件。当该事件发生时，`NotificationsManager` 将调用 `WeaponChange` 函数（第 126 行），该函数通常会在玩家切换到其他武器导致当前武器停用时，隐藏当前武器的精灵。


 **第 104 行。** 当武器为玩家激活时——即成为当前选中的武器时，`PlayerController`类会调用`EquipWeapon`函数。请注意，该函数还在第 119 行触发了一个`WeaponChange`事件。

我们再来看一下`Weapon_Gun`类，如代码清单 6-9 所示。注意，它的实现与代码清单 6-8 中的拳击武器*非常相似*。它只是额外添加了处理有限弹药和过期弹药的代码。事实上，`Weapon_Gun`类与`Weapon_Punch`类如此相似，以至于人们甚至可能想再增加一层类继承，在`Weapon`及其派生类`Weapon_Gun`和`Weapon_Punch`之间创建一个新的基类。这个类将定义`Weapon_Punch`和`Weapon_Gun`更通用的行为，但又不会“污染”原始的`Weapon`类。关于类继承以及功能归属的决策，对于为游戏设计一个稳固的类框架至关重要。

*代码清单 6-9. Weapon_Gun.cs：完整的枪械武器*

```
001 //------------------------------------------------
002 using UnityEngine;
003 using System.Collections;
004 //------------------------------------------------
005 public class Weapon_Gun : Weapon
006 {
007     //------------------------------------------------
008     //武器激活且未攻击时显示的默认精灵
009     public SpriteRenderer DefaultSprite = null;
010 
011     //攻击时播放的音效
012     public AudioClip WeaponAudio = null;
013 
014     //用于播放音效的音频源
015     private AudioSource SFX = null;
016 
017     //此武器所有子精灵渲染器的引用
018     private SpriteRenderer[] WeaponSprites = null;
019 
020     //------------------------------------------------
021     // 用于初始化
022     void Start ()
023     {
024         //在场景中查找音效对象
025         GameObject SoundsObject = GameObject.FindGameObjectWithTag("sounds");
026 
027         //如果没有音效对象，则退出
028         if(SoundsObject == null) return;
029 
030         //获取用于特效的音频源组件
031         SFX = SoundsObject.GetComponent<AudioSource>();
032 
033         //获取武器的所有子精灵渲染器
034         WeaponSprites = gameObject.GetComponentsInChildren<SpriteRenderer>();
035 
036         //注册武器以接收武器切换事件
037         GameManager.Notifications.AddListener(this, "WeaponChange");
038     }
039     //------------------------------------------------
040     // 每帧调用一次 Update
041     void Update ()
042     {
043         //如果未装备则退出
044         if(!IsEquipped) return;
045 
046         //如果无法接收输入，则退出
047         if(!GameManager.Instance.InputAllowed) return;
048 
049         //检查开火按钮输入
050         if(Input.GetButton("Fire1") && CanFire)
051             StartCoroutine(Fire());
052     }
053     //------------------------------------------------
054     //用于开火的协程
055     public IEnumerator Fire()
056     {
057         //如果可以开火
058         if(!CanFire || !IsEquipped || Ammo <= 0) yield break;
059 
060         //将重新开火设为 false
061         CanFire = false;
062 
063         //播放开火动画
064         gameObject.SendMessage("PlaySpriteAnimation", 0,
065             SendMessageOptions.DontRequireReceiver);
066 
067         //如果音频源可用，则播放收集音效
068         if(SFX){SFX.PlayOneShot(WeaponAudio, 1.0f);}
069 
070         //计算命中
071 
072         //从屏幕中心目标获取射线
073         Ray R = Camera.main.ScreenPointToRay(new Vector3(Screen.width/2, Screen.height/2,0));
074 
075         //测试射线碰撞
076         RaycastHit hit;
077 
078         if(Physics.Raycast(R.origin, R.direction, out hit, Range))
079         {
080             //命中目标 - 检查目标是否为敌人
081             if(hit.collider.gameObject.CompareTag("enemy"))
082             {
083                 //发送伤害消息（对敌人造成伤害）
084                 hit.collider.gameObject.SendMessage("Damage",Damage, SendMessageOptions.DontRequireReceiver);
085             }
086         }
087 
088         //减少弹药
089         --Ammo;
090 
091         //检查剩余弹药 - 发布弹药耗尽通知
092         if(Ammo <= 0) GameManager.Notifications.PostNotification(this, "AmmoExpired");
093 
094         //等待恢复，然后重新启用 CanFire
095     }
096 }
```



```csharp
094 yield return new WaitForSeconds(RecoveryDelay);

096 //重新启用 CanFire
097 CanFire = true;
098 }
099 //------------------------------------------------
100 //动画播放完成时调用
101 public void SpriteAnimationStopped()
102 {
103     //如果未装备则退出
104     if(!IsEquipped) return;
106     //显示默认精灵
107     DefaultSprite.enabled = true;
108 }
109 //------------------------------------------------
110 //装备武器
111 public bool Equip(WEAPON_TYPE WeaponType)
112 {
113     //如果不是此类型，则退出且不装备
114     if((WeaponType != Type) || (!Collected) || (Ammo == 0) || (IsEquipped)) return false;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 6 章：武器**

**213**

```csharp
116 //是此武器，因此装备
117 IsEquipped = true;
119 //显示默认精灵
120 DefaultSprite.enabled = true;
122 //激活开火能力
123 CanFire = true;
125 //发送武器变更事件
126 GameManager.Notifications.PostNotification(this, "WeaponChange");
127
128 //武器已装备
129 return true;
130 }
131 //------------------------------------------------
132 //武器变更事件——当玩家切换武器时调用
133 public void WeaponChange(Component Sender)
134 {
135     //玩家是否切换到了此武器？
136     if(Sender.GetInstanceID() == GetInstanceID()) return;
138     //已切换到其他武器，隐藏此武器
139     StopAllCoroutines();
140     gameObject.SendMessage("StopSpriteAnimation", 0, SendMessageOptions.DontRequireReceiver);
142     //取消装备状态
143     IsEquipped = false;
145     foreach(SpriteRenderer SR in WeaponSprites)
146         SR.enabled = false;
147 }
148 //------------------------------------------------
149 }
```

在继续之前，请务必将两种武器类都实现到你的项目中，并回顾一下我们已经走了多远。图 6-19 展示了已完成的项目，并成功运行了武器功能！请记住，本章的完整项目可以在本书的配套文件中找到，路径为 `Chapter06/End`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-217_1.jpg)

**214**

**第 6 章：武器**

***图 6-19.** 截至目前，CMOD 已具备完整的武器功能*

**注意** 这里需要考虑一个问题，关于拳击和枪械两种武器，涉及多个类之间的代码重复。这些类在此处重复了一些功能，尤其是在 `Fire` 方法中。通常，除非必要，否则不推荐代码重复，因为它会导致源文件冗长，并增加出错的可能性。

解决此问题的一种方法是将一些通用功能移到基类中，让两个类都继承这些行为。但这样做会对武器的功能施加更多限制，并使基类在功能上变得“臃肿”。此外，我们可能希望以后添加不共享此行为且工作方式完全不同的新武器。你可以通过引入更多类和继承层级，或以不同方式重写函数来解决这个问题。

简而言之，在继承、继承层级和代码重复（在不可避免的情况下）之间找到适当的平衡，是为项目创建合适类层次结构的一部分。

别忘了创建一个武器强化道具，让玩家在拾取时获得武器（如果不确定如何操作，请参阅本书配套文件）。或者，在对象检查器中启用 `Weapon_Gun.Collected` 公共成员，以便在关卡启动时自动将枪械分配给玩家。别忘了将枪械弹药设置为 0 或以上，而不是 -1；枪械不能无限开火！有关如何创建可拾取强化道具的更多信息，请参阅第 4 章。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 6 章：武器**

**215**

## 结论

在本章中，我们实现了一个完整的武器系统。这包括拳击和枪械武器的完整实现，以及在收集两种武器后切换武器的系统。到现在为止，你的扳机指可能已经痒痒了，想射杀一些坏蛋并测试伤害代码。我们将在下一章探索智能敌人时看到实际效果。

到现在为止，你应该能够做到以下几点：

- 创建武器预制件
- 理解面向对象和继承
- 理解如何创建基类和派生类
- 从公共抽象基类编写武器代码
- 创建基本精灵动画
- 创建正交摄像机
- 理解如何控制摄像机深度和渲染
- 理解如何通过正交尺寸实现像素完美
- 使用多态创建武器循环
- 理解如何使用 `SendMessage` 实现对象独立性
- 创建与事件系统良好配合的类

[www.it-ebooks.info](http://www.it-ebooks.info/)

