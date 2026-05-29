# 第 9 章：处理持久化数据

## 297

- **第 03 行。** 在游戏状态序列化之前，`SaveGamePrepare` 事件会在 `PlayerController` 上被调用。这是 `PlayerController` 向 `LoadSaveManager` 确认其当前状态的机会。它通过在 `LoadSaveManager.GameStateData` 对象中获取可序列化的 Player 数据对象的引用，并填充 Player 变换数据来实现这一点。

- **第 87 行。** `LoadGameComplete` 事件稍微复杂一些。该函数由 `NotificationsManager` 在从 XML 文件加载游戏数据后自动调用，因此它为 Player 提供了一个机会，将数据从序列化类恢复回 `PlayerController` 对象。它首先恢复 Player 的现金和已收集的武器。对于武器的情况，它还确保如果武器已被收集（而不是使用拳头/徒手武器），则从关卡中移除该武器的强化道具，防止玩家重复收集枪械武器及其弹药。最后，它恢复 Player 的生命值和 Player 变换数据。

### 完成 Enemy 类

正如我们需要更新 `PlayerController` 类以响应加载和保存游戏事件一样，我们也需要更新 `Enemy` 基类，使所有敌人能够加载和保存它们的数据。`Enemy.cs` 类中新增的函数列在清单 9-8 中；这些函数支持加载和保存功能。如果你想查看完整的类清单（不包括加载和保存部分），请参见第 7 章。请记住，CMOD 的所有源代码都包含在项目文件中，并且完整的 CMOD Unity 项目也包含在本章的文件中。

*清单 9-8. 完成 Enemy 类*

```
01 //------------------------------------------------
02 //保存游戏时调用的函数
03 public void SaveGamePrepare(Component Sender)
04 {
05     //为此敌人创建敌人数据
06     LoadSaveManager.GameStateData.DataEnemy ThisEnemy =
new LoadSaveManager.GameStateData.DataEnemy();
08     //填充当前敌人的数据
09     ThisEnemy.EnemyID = EnemyID;
10     ThisEnemy.Health = Health;
11     ThisEnemy.PosRotScale.X = ThisTransform.position.x;
12     ThisEnemy.PosRotScale.Y = ThisTransform.position.y;
13     ThisEnemy.PosRotScale.Z = ThisTransform.position.z;
14     ThisEnemy.PosRotScale.RotX = ThisTransform.localEulerAngles.x;
15     ThisEnemy.PosRotScale.RotY = ThisTransform.localEulerAngles.y;
16     ThisEnemy.PosRotScale.RotZ = ThisTransform.localEulerAngles.z;
17     ThisEnemy.PosRotScale.ScaleX = ThisTransform.localScale.x;
18     ThisEnemy.PosRotScale.ScaleY = ThisTransform.localScale.y;
19     ThisEnemy.PosRotScale.ScaleZ = ThisTransform.localScale.z;
21     //将敌人添加到游戏状态
22     GameManager.StateManager.GameState.Enemies.Add(ThisEnemy);
23 }
24 //------------------------------------------------
25 //加载完成时调用的函数
26 public void LoadGameComplete(Component Sender)
27 {
28     //遍历敌人并查找匹配的 ID
29     List<LoadSaveManager.GameStateData.DataEnemy> Enemies =
GameManager.StateManager.GameState.Enemies;
31     //引用此敌人
32     LoadSaveManager.GameStateData.DataEnemy ThisEnemy = null;
34     for(int i=0; i<Enemies.Count; i++)
35     {
36         if(Enemies[i].EnemyID == EnemyID)
37         {
38             //找到敌人。现在跳出循环
39             ThisEnemy = Enemies[i];
40             break;
41         }
42     }
44     //如果到达此处且未找到敌人，则说明保存时它已被销毁。所以现在销毁它
45     if(ThisEnemy==null){DestroyImmediate(gameObject);return;}
47     //否则加载敌人数据
48     EnemyID = ThisEnemy.EnemyID;
49     Health = ThisEnemy.Health;
51     //设置位置
52     ThisTransform.localScale = new Vector3(PlayerData.PosRotScale.ScaleX, PlayerData.PosRotScale.ScaleY, PlayerData.PosRotScale.ScaleZ);
53 }
```

```csharp
Agent.Warp(new Vector3(ThisEnemy.PosRotScale.X, ThisEnemy.PosRotScale.Y, ThisEnemy.PosRotScale.Z));

//设置旋转
ThisTransform.localRotation = Quaternion.Euler(ThisEnemy.PosRotScale.RotX, ThisEnemy.PosRotScale.RotY, ThisEnemy.PosRotScale.RotZ);

//设置缩放
ThisTransform.localScale = new Vector3(ThisEnemy.PosRotScale.ScaleX, ThisEnemy.PosRotScale.ScaleY, ThisEnemy.PosRotScale.ScaleZ);
```

**第 03–22 行。** 与`Player`类一样，`Enemy`类填充所需的`Enemy`数据，然后使用`List.Add`函数将`Enemy`数据作为可序列化对象添加到`GameStateData`类中。

**提示** 列表和动态数组在第 3 章讨论事件处理时已经介绍过。

**第 26–60 行。** `Load`函数在`GameStateData`的敌人列表中搜索所有`Enemies`，通过 ID 号找到匹配的`Enemy`条目，以重新加载相应的`Enemy`数据。因此，此功能依赖于场景中每个`Enemy`拥有唯一的 ID。如果两个`Enemies`的 ID 匹配，则在恢复`Enemies`时会产生混淆。请注意，为了恢复场景中`Enemy`的位置，使用了`Agent.Warp`函数，而不是用于`Player`的`transform.position`。这样做与任何依赖寻路的代理保持一致，而不同于`Player`这样的非代理对象，其位置是“自由的”，不受导航或物理约束。第 7 章更详细地介绍了寻路。关于`Warp`函数的更多信息，请参阅在线 Unity 文档：[`docs.unity3d.com/Documentation/ScriptReference/NavMeshAgent.Warp.html`](https://docs.unity3d.com/Documentation/ScriptReference/NavMeshAgent.Warp.html)。

## 测试保存和加载功能

现在我们已经具备了足够的内容，可以在 CMOD 中无缝地实现游戏的加载和保存。总之，我们创建了一个与`GameManager`类集成的`LoadSaveManager`，并修改了`PlayerController`和`Enemy`类，使其通过`NotificationsManager`直接响应加载和保存事件。现在让我们在 Unity 中进行测试。只需按下编辑器工具栏上的播放按钮，在游戏中进行一些更改，然后使用键盘上的 Escape 键显示主菜单。最后，点击保存并退出游戏（见图 9-5）。

**图 9-5.** 从主菜单保存游戏

在 Unity 中恢复游戏之前，请跳转到系统上的`Application.persistentDataPath`文件夹，您应该会找到保存游戏的 XML 文件，这是保存操作的结果。

在 MonoDevelop 中打开该文件，确保在“选项”对话框中启用了代码折叠，并检查文件内容，以确保数据按预期保存（见图 9-6）。

以这种方式检查文件是一种很好的调试实践——这是检查保存数据、查找错误和问题的绝佳方法。如果您以后想要调整或更改文件中的数据，这也是您需要做的。

**图 9-6.** 验证保存的游戏数据

**注意** 如果您发现测试后数据未能按预期加载或保存，请确保将您的敌人对象注册到通知管理器，以接收加载和保存事件通知（更多详情请参阅配套源代码）；例如：

```csharp
//添加保存游戏的监听器
GameManager.Notifications.AddListener(this, "SaveGamePrepare");
GameManager.Notifications.AddListener(this, "LoadGameComplete");
```

现在返回 Unity 中的 CMOD，并使用主菜单恢复游戏。见图 9-7。瞧！

干得漂亮！我们已经创建了加载和保存功能。

**图 9-7.** 从主菜单恢复游戏

## 总结

太棒了！您现在已经完成了 CMOD。它包含了我们在前面章节中计划的一切：一个可供探索的完整环境、一个事件处理系统、可收集的强化道具、一个第一人称控制器、武器、智能敌人、一个 GUI 系统，以及现在的加载和保存功能。在实现这些功能的过程中，我们看到了许多 C#脚本特性。但在进入下一章为本课程画上圆满句号之前，让我们回顾一下本章涵盖的内容。到现在为止，您应该能够做到以下几点：

- 理解什么是持久化数据

- 使用`PlayerPrefs`类存储基本的用户偏好和设置

- 理解`PlayerPrefs`的局限性

- 了解持久化存储的替代方案，例如存储到文件

- 理解二进制/专有文件与基于文本的文件之间的区别

- 了解游戏中常见的基于文本的文件格式，如 XML 和 JSON

- 理解序列化

- 使用 XML 序列化创建`LoadSaveManager`

- 创建具有可序列化数据类型的类

- 将现有游戏与新的存档框架集成

- 理解`Application.PersistentDataPath`变量