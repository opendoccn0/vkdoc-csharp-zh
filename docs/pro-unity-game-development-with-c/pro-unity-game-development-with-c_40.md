# 现在，让我们回到前一章（第 6 章）关于创建武器的内容，查看清单 6-8（第 78 行）。你会看到，当武器击中敌人对象时，它会使用`SendMessage`函数在被击中的`Enemy`对象上触发一个`Damage`事件（如果该事件存在）。`Damage`事件应处理所有接收伤害的功能。基于此，我们来考虑`Enemy`基类和`Enemy_Drone`派生类的初始实现，如清单 7-1 和 7-2 所示；注释紧随其后。

*清单 7-1. Enemy.cs：敌人对象的基类*

```
01 using UnityEngine;
02 using System.Collections;
04 public class Enemy : MonoBehaviour
05 {
06     //该敌人的当前生命值——由子类继承
07     public int Health = 100;
08 }
```

*清单 7-2. Enemy_Drone.cs：无人机对象的派生类*

```
01 using UnityEngine;
02 using System.Collections;
04 public class Enemy_Drone : Enemy
05 {
06     //------------------------------------------------
07     //受到攻击时触发的事件
08     public void Damage(int Damage = 0)
09     {
10         //减少生命值
11         Health -= Damage;
13         //检查是否死亡
14         if(Health <= 0)
15         {
16             //发送敌人被摧毁的通知
17             GameManager.Notifications.PostNotification(this, "EnemyDestroyed");
18 
19             //从场景中移除对象
20             DestroyImmediate(gameObject);
22             //清理旧监听器
23             GameManager.Notifications.RemoveRedundancies();
24         }
25     }
26     //------------------------------------------------
27 }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-227_1.jpg)

