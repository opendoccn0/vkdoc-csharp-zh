# 注意，每个标签的位置均以*屏幕相对坐标*指定。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-278_1.jpg)

**276**

**第 8 章：图形用户界面**

***图 8-13.** 配置玩家生命值与弹药状态的 GUI 标签*

此外，当你在检视面板中配置每个标签的内容、样式和位置数据时，你还会在“游戏”选项卡中看到实时预览。设置字体颜色、大小、文本和位置后，预览效果便会显现（见图 8-14）。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-279_1.jpg)

**第 8 章：图形用户界面**

**277**

***图 8-14.** 实时预览 GUI 标签*

目前，根 GUI 对象包含两个标签组件，分别显示弹药状态和生命值的默认静态文本。这些文本在游戏过程中始终保持不变。因此，我们需要在`GUIUpdateStats`类中编写额外功能，以便在每一帧更新标签文本，随着游戏进程显示最新的玩家生命值和弹药状态。该类的 C#代码如代码清单 8-7 所示。此类也应作为组件添加到根 GUI 对象中，与标签并列。

*代码清单 8-7\. GUIUpdateStats.cs：用于更新 GUI 文本以显示生命值与弹药状态的类*

```
01 //--------------------------------------------------------------
02 using UnityEngine;
03 using System.Collections;
04 //--------------------------------------------------------------
05 public class GUIUpdateStats : MonoBehaviour
06 {
07     //玩家引用
08     private PlayerController PC = null;
09 
10     //生命值标签组件
11     public GUILabel HealthLabel = null;
12 
13     //弹药标签组件
14     public GUILabel AmmoLabel = null;
15 
16     //--------------------------------------------------------------
17     void Start()
18     {
19         //获取玩家控制器组件
20         GameObject PlayerObject = GameObject.Find("Player");
21         PC = PlayerObject.GetComponentInChildren<PlayerController>();
22     }
23     //--------------------------------------------------------------
24     // 每帧调用一次 Update
25     void Update ()
26     {
27         //更新生命值和弹药字符串
28         AmmoLabel.LabelData.text = "弹药: " + ((PC.ActiveWeapon.Ammo < 0) ? "无" : PC.ActiveWeapon.Ammo.ToString());
29         HealthLabel.LabelData.text = "生命值: " + Mathf.Clamp(PC.Health,0,100).ToString();
30     }
31     //--------------------------------------------------------------
32 }
```

**第 29 行。** 在构建当前武器的弹药字符串时，使用了`Mathf.Clamp`实用函数。`Clamp`确保数值参数始终处于指定的最小值和最大值范围内，必要时会将数值四舍五入到最小值或最大值边界。

将`GUIUpdateStats`类添加到场景中的根 GUI 对象，然后使用检视面板为文本数据指定两个标签控件。具体操作是，将检视面板中现有的`GUILabel`组件直接拖放到`GUIUpdateStats`组件的`GUILabel`字段中（见图 8-15）。

***图 8-15.** 在`GUIUpdateStats`类中引用标签控件，用于在屏幕上渲染状态文本*

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-281_1.jpg)

**第 8 章：图形用户界面**

**279**

最后，运行游戏进行测试，看看标签和状态字段的实际效果！干得漂亮！你已经成功制作了一个带有实时状态指示器的游戏。如果你受到伤害，生命值指示器会相应减少以反映当前生命值。弹药指示器也会反映当前武器的弹药状态。如果你的武器是拳头（无弹药），那么弹药指示器将显示“无”（见图 8-16）。

***图 8-16.** 使用 HUD 生命值与弹药指示器测试运行游戏*

## 本章小结

太棒了。CMOD 现在看起来非常出色。我们几乎拥有了完成游戏所需的一切，并且可以考虑通过添加额外关卡、角色、武器、强化道具等来进一步扩展游戏。在本章中，我们通过创建一个基础但功能性的 GUI 界面，进一步打磨了游戏。我们部分依赖于较旧的 GUI 类，同时也考虑了 Unity 的一些较新功能，例如 2D 精灵，并探讨了如何创造性地应用它们来创建 GUI 图形，这些图形在整体性能上优于标准 GUI 功能。至此，你应该能够做到以下几点：

-   理解什么是 GUI

-   理解什么是 HUD

-   使用标签和 GUI 类在屏幕上渲染文本

-   理解分辨率和宽高比等概念

-   通过锚点理解相对定位的优势

-   为自己的 GUI 创建相对定位框架

-   理解与宽高比相关的尺寸和缩放问题

-   使用 2D 精灵和正交摄像机创建主菜单

-   使用碰撞器创建空心按钮对象

-   将 GUI 系统与`NotificationsManager`集成

-   理解与 GUI 类相关的`GUIStyle`和`GUIContent`类

[www.it-ebooks.info](http://www.it-ebooks.info/)