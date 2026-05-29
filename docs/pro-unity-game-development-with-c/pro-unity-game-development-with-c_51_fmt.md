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
24         GameManager.Notifications.AddListener(this, "ShowOptions");
25         GameManager.Notifications.AddListener(this, "HideOptions");
26 
27         //Hide menu on startup
28         HideOptions(null);
29     }
30     //--------------------------------------------------------------
31     //Hide options event
32     public void HideOptions(Component Sender)
33     {
34         SetOptionsVisible(false);
35     }
36     //--------------------------------------------------------------
37     //Show options event
38     public void ShowOptions(Component Sender)
39     {
40         SetOptionsVisible();
41     }
42     //--------------------------------------------------------------
43     //Function to show/hide options
44     private void SetOptionsVisible(bool bShow = true)
45     {
46         //If enabling, then pause game - else resume
47         Time.timeScale = (bShow) ? 0.0f : 1.0f;
48 
49         //Enable/Disable input
50         GameManager.Instance.InputAllowed = !bShow;
51 
52         //Show/Hide menu graphics
53         SR.enabled = bShow;
54 
55         //Enable/Disable button colliders
56         foreach(BoxCollider B in Colliders)
57             B.enabled = bShow;
58     }
59     //--------------------------------------------------------------
60     //Watch escape key input
61     void Update()
62     {
63         //If escape key pressed
64         if(Input.GetKeyDown(KeyCode.Escape))
65             SetOptionsVisible(!SR.enabled);
66     }
67     //--------------------------------------------------------------
68 }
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