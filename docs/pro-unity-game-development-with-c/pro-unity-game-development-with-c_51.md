# 第 8 章：图形用户界面

*代码清单 8-3. `GUIOptions.cs`：主菜单的类*

```
01 //--------------------------------------------------------------
02 //Class for menu functionality
03 using UnityEngine;
04 using System.Collections;
05 //--------------------------------------------------------------
06 public class GUIOptions : MonoBehaviour
07 {
08     //Sprite Renderer for menu
09     private SpriteRenderer SR = null;
10 
11     //Collision objects for buttons
12     private BoxCollider[] Colliders = null;
13 
14     //--------------------------------------------------------------
15     // Use this for initialization
16     void Start ()
17     {
18         //Get sprite renderer
19         SR = GetComponent<SpriteRenderer>();
20 
21         //Get button colliders
22         Colliders = GetComponentsInChildren<BoxCollider>();
23 
24         //Add listeners
25         GameManager.Notifications.AddListener(this, "ShowOptions");
26         GameManager.Notifications.AddListener(this, "HideOptions");
27 
28         //Hide menu on startup
29         HideOptions(null);
30     }
31     //--------------------------------------------------------------
32     //Hide options event
33     public void HideOptions(Component Sender)
34     {
35         SetOptionsVisible(false);
36     }
37     //--------------------------------------------------------------
38     //Show options event
39     public void ShowOptions(Component Sender)
40     {
41         SetOptionsVisible();
42     }
43     //--------------------------------------------------------------
44     //Function to show/hide options
45     private void SetOptionsVisible(bool bShow = true)
46     {
47         //If enabling, then pause game - else resume
48         Time.timeScale = (bShow) ? 0.0f : 1.0f;
49 
50         //Enable/Disable input
51         GameManager.Instance.InputAllowed = !bShow;
52 
53         //Show/Hide menu graphics
54         SR.enabled = bShow;
55 
56         //Enable/Disable button colliders
57         foreach(BoxCollider B in Colliders)
58             B.enabled = bShow;
59     }
60     //--------------------------------------------------------------
61     //Watch escape key input
62     void Update()
63     {
64         //If escape key pressed
65         if(Input.GetKeyDown(KeyCode.Escape))
66             SetOptionsVisible(!SR.enabled);
67     }
68     //--------------------------------------------------------------
69 }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**265**

- **第 09 行。** 包含对`SpriteRenderer`组件的主要引用，用于将主菜单图形绘制到屏幕上。这将引用项目图集纹理中的一个精灵。对象引用在`Start`函数中获取，位于第 19 行。
- **第 12 行。** 包含一个碰撞器对象数组，将在本章后面用于表示菜单按钮的可点击区域。需要一个碰撞器数组的引用来在菜单隐藏时禁用碰撞器，以防止玩家在菜单关闭时点击按钮。
- **第 45–59 行。** `SetOptionsVisible`函数切换菜单的可见性。第 48 行使用原生`Time`类的`TimeScale`成员在菜单显示时暂停游戏。`TimeScale`值为 1 表示正常速度，值为 0.5 表示半速，0 表示暂停。

**注意** 关于`Time`类及其`TimeScale`成员的更多信息，可以在在线 Unity 文档中找到，网址为：`http://docs.unity3d.com/Documentation/ScriptReference/Time-timeScale.html`。

让我们对这个类以及上一节编写的`GUIObject`类进行测试。通过将两个组件添加到同一个菜单对象，我们可以创建一个通过按 Escape 键在屏幕上显示和隐藏的菜单。确保也为对象添加一个精灵组件，引用图集纹理中的菜单对象（`spr_Menu`）。您可以通过从应用程序菜单中选择**Component** ➤ **Rendering** ➤ **Sprite Renderer**来手动为对象添加精灵组件。然后，在对象检查器中，将`Sprite`字段设置为`spr_Menu`（见图 8-5）。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-268_1.jpg)

**266**

