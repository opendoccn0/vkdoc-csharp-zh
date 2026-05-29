# 第 8 章：图形用户界面

### 清单 8-5. 修订后的 `GameManager` 类，用于响应菜单按钮按下

```
01 //GameManager
02 //用于对游戏进行高级控制
03 //--------------------------------------------------------------
04 using UnityEngine;
05 using System.Collections;
06 //Game Manager 需要其他管理器组件
07 [RequireComponent (typeof (NotificationsManager))] //用于发送和接收通知的组件
08 //--------------------------------------------------------------
09 public class GameManager : MonoBehaviour
10 {
11 //--------------------------------------------------------------
12 //[此处为其他 GameManager 代码...]
13 //--------------------------------------------------------------
14 // 用于初始化
15 void Start ()
16 {
17 //添加现金收集监听器以监听获胜条件
18 Notifications.AddListener(this, "CashCollected");
19 //为主菜单添加监听器
20 Notifications.AddListener(this, "RestartGame");
21 Notifications.AddListener(this, "ExitGame");
22 }
23 //--------------------------------------------------------------
24 //[此处为其他 GameManager 代码...]
25 //--------------------------------------------------------------
26 //重新开始游戏
27 public void RestartGame()
28 {
29 //加载第一个关卡
30 Application.LoadLevel(0);
31 }
32 //--------------------------------------------------------------
33 //退出游戏
34 public void ExitGame()
35 {
36 Application.Quit();
37 }
38 //--------------------------------------------------------------
39 }
```

- **第 31 行。** `Application.LoadLevel` 方法用于重新加载当前活动关卡，从而有效地重新开始游戏。

- **第 37 行。** 调用 `Application.Quit` 来终止游戏。第 37 行给出的代码仅在游戏作为独立应用程序运行时有效，在编辑器中无效。更多信息请参见下面的注释。

[www.it-ebooks.info](http://www.it-ebooks.info/)