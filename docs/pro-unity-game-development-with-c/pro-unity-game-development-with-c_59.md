# 使用 `PlayerPrefs` 持久化数据

在 Unity 中，跨平台保存持久化数据最简单快捷的方法之一，就是使用 `PlayerPrefs` 类。该类对本地文件系统进行了抽象，因此我们无需担心文件名或特定的文件系统路径。相反，我们可以将其视为一个键值对数据库。我们使用整数、浮点数和字符串值向数据库写入数据，例如游戏的亮度、游戏是否应以全屏模式运行、玩家姓名等。然后，在跨游戏会话期间，我们只需查询名称恰当的键，即可读回这些值。在此过程中，Unity 会在内部处理所有关于数据如何写入和读取持久化存储的细节。更多关于 `PlayerPrefs` 的信息，请参阅 [Unity 在线文档 https://docs.unity3d.com/Documentation/ScriptReference/PlayerPrefs.html](https://docs.unity3d.com/Documentation/ScriptReference/PlayerPrefs.html)。请参考清单 9-1，其中展示了如何使用 `PlayerPrefs` 类将一些示例数据写入持久化存储。

*清单 9-1. 使用 PlayerPrefs 类保存数据*

```
PlayerPrefs.SetString("PlayerName", "John Smith");
PlayerPrefs.SetInt("LastLevel", 10);
PlayerPrefs.SetFloat("Brightness", 0.7f);
PlayerPrefs.Save();
```

- `PlayerPrefs` 是一个静态类，这意味着它可以在 C# 脚本文件的任何位置被访问；其作用域是全局的。
- `PlayerPrefs` 类会在应用程序正常退出时自动保存并提交所有更改，因此理论上，最后对 `Save` 方法的调用是可选的。但是，如果应用程序意外终止（例如意外崩溃），`Save` 函数将不会被自动调用。因此，在对 `PlayerPrefs` 进行更改后调用 `Save` 方法通常是一种良好的实践。

保存的数据也可以在任何游戏会话期间，通过 `PlayerPrefs` 类的 `GetString`、`GetInt` 和 `GetFloat` 方法随时检索（参见清单 9-2）。

*清单 9-2. 使用 PlayerPrefs 类加载数据*

```
string Name = PlayerPrefs.GetString("PlayerName");
int LastLevel = PlayerPrefs.GetInt("LastLevel");
float Brightness = PlayerPrefs.GetFloat("Brightness");
```

使用 `PlayerPrefs` 保存和加载数据确实如清单 9-1 和 9-2 所示那样简单。

由此可能会产生一个问题：数据究竟存储在本地文件系统的哪个位置？答案是：这取决于用户的操作系统。对于 Windows 用户，`PlayerPrefs` 数据存储在系统注册表中；对于其他系统，则存储在本地文件的不同位置。Unity 在线文档提供了更多相关信息。然而，本章不会进一步使用 `PlayerPrefs` 类来存储 CMOD 数据。这是因为 `PlayerPrefs` 旨在仅存储用户偏好数据——即用于保存亮度设置、玩家姓名、游戏难度、全屏与窗口模式等较小、零散的数据片段。对于 CMOD，我们需要存储比这多得多的数据：具体来说，是几乎所有可移动对象（包括玩家和敌人）的变换数据。为了实现这一点，我们必须放弃 `PlayerPrefs`，转而采用自定义的基于文件的解决方案。

**注意** 当将数据保存到持久化存储时，Unity 通常会使用项目设置中的*公司名称*和*产品名称*值来为你的数据生成一个唯一的存储位置。因此，在保存游戏状态之前，请务必在“玩家设置”对话框中设置有意义的公司名称和产品名称，该对话框可通过从应用程序菜单中选择 **编辑** ➤ **项目设置** ➤ **玩家** 来访问（参见图 9-1）。

***图 9-1.** 从“玩家设置”对话框配置公司名称和产品名称*

## 基于文件的持久化

在 Unity 中存储持久化数据的第二种也是最灵活的方法，是借助 Mono 框架将数据保存到本地存储的文件中。使用此方法，主要有两种途径：数据可以保存到*二进制专有文件*，或者保存到*人类可读的基于文本的文件*（如 XML）。两者都代表了基于文件的持久化存储形式。区别在于玩家是否可以打开保存的文件并查看和编辑内容。游戏开发中的传统方法是使用专有文件，主要是为了防止玩家通过将数据更改为无效值（有意或无意）来破坏游戏。同时，这也是为了防止作弊，当玩家调整数据（故意给自己增加额外生命、更多血量或更多物品）时可能会发生作弊行为。

Unity 允许通过使用 `BinaryFormatter` 类来保存到这种格式。但在本书中，我们实际上会选择更开放、人类可读的 XML 路径来创建存档游戏。这主要有两个原因：首先，人类可读的 XML 文件不仅允许我们轻松调试存档功能，还能调试整个游戏。它让我们能够看到对象的数值，这些数值整合在一个 XML 文件中；我们还可以更改这些数值，并在游戏中看到相应的变化。

其次，开放的存档文件也允许其他开发者和第三方轻松地为游戏编写扩展或插件，添加他们自己的数据，而不会破坏已有的 XML 结构。这意味着我们可以快速建立一个潜在的“模组制作者”或“修改者”社区。因此，在本章中，我们将避免使用二进制格式路径，而选择基于 XML 的存档文件。在创建你自己的游戏时，你需要判断哪种方法适合你。如果你对使用 `BinaryFormatter` 保存游戏感兴趣，可以在 [`unity3d.com/learn/tutorials/modules/beginner/live-training-archive/persistence-data-saving-loading`](https://unity3d.com/learn/tutorials/modules/beginner/live-training-archive/persistence-data-saving-loading) 找到 Unity 视频教程。

**注意** 基于文件的保存对于许多部署类型都适用，但对于网页播放器游戏和网络托管游戏，由于安全限制，持久化数据会变得更加棘手。有几种主要选项可用：1) 游戏数据可以保存在服务器端数据库中。2) 游戏数据可以存储在 cookie 文件中。3) 数据可以存储在一个单一的 XML 字符串中，该字符串可以作为查询传递给网页播放器。关于基于 Web 部署保存数据的更多细节超出了本书的范围。

## 使用 XML 保存

CMOD 的存档游戏将以 XML 格式保存。XML 代表**可扩展标记语言**，它使用基于文本的分层结构来保存数据。还有其他可用的基于文本的格式，这些格式在当今的游戏中越来越受欢迎。其中之一是 JSON（JavaScript 对象表示法），它具有比 XML 更简洁、更精简的语法，使其成为通过网络传输基于文本数据的特别有吸引力的选择。但目前（截至版本 4.3），Unity 或 Mono 框架本身并不支持 JSON。这意味着你必须依赖自定义的解析器或第三方解析器来读写 JSON 文件。对于 CMOD 以及本书整体而言，我坚持使用 Unity 开箱即用的原生工具和类。因此，我将选择 XML 文件格式，它功能强大、用途广泛且历史悠久。

**注意** 一个免费可用的用于解析 JSON 数据的第三方类可以在 [`wiki.unity3d.com/index.php/SimpleJSON`](http://wiki.unity3d.com/index.php/SimpleJSON) 找到。



[com/index.php/SimpleJSON.](http://wiki.unity3d.com/index.php/SimpleJSON) 使用第三方代码时，请务必仔细阅读源文件中的注释和摘要。

现在，让我们来看看用于 CMOD 的存档游戏 XML 文件结构。总之，我们需要保存几个数据项，以提供完整的加载和保存功能。具体来说，对于玩家，我们需要保存*变换*（位置、旋转和缩放数据）、*收集的金钱*、*收集的武器*（如果有）和*生命值*。对于敌人，我们将存储*变换*、*唯一 ID*（用于识别敌人类型）和*生命值*。这些数据可以合并到一个 XML 文件中，如清单 9-3 所示（为简洁起见，此示例仅包含一个敌人和玩家数据——尽管“实际”文件会包含更多敌人）。

*清单 9-3\. CMOD 存档游戏的示例 XML 数据*

```xml
<?xml version="1.0" encoding="Windows-1252"?>
<GameData xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <Enemies>
    <DataEnemy>
      <PosRotScale>
        <X>1.94054472</X>
        <Y>0.019997187</Y>
        <Z>-8.58917</Z>
        <RotX>0</RotX>
        <RotY>129.9697</RotY>
        <RotZ>0</RotZ>
        <ScaleX>1</ScaleX>
        <ScaleY>1</ScaleY>
        <ScaleZ>1</ScaleZ>
      </PosRotScale>
      <EnemyID>3</EnemyID>
      <Health>100</Health>
    </DataEnemy>
    <DataEnemy>
      <PosRotScale>
        <X>8.632575</X>
        <Y>0.019997187</Y>
        <Z>-13.2708778</Z>
        <RotX>0</RotX>
        <RotY>137.86232</RotY>
        <RotZ>0</RotZ>
        <ScaleX>1</ScaleX>
        <ScaleY>1</ScaleY>
        <ScaleZ>1</ScaleZ>
      </PosRotScale>
      <EnemyID>0</EnemyID>
      <Health>200</Health>
    </DataEnemy>
  </Enemies>
  <Player>
    <PosRotScale>
      <X>12.1057281</X>
      <Y>1.05</Y>
      <Z>-17.1096153</Z>
      <RotX>0</RotX>
      <RotY>39.75003</RotY>
      <RotZ>0</RotZ>
      <ScaleX>1</ScaleX>
      <ScaleY>1</ScaleY>
      <ScaleZ>1</ScaleZ>
    </PosRotScale>
    <CollectedCash>200</CollectedCash>
    <CollectedGun>true</CollectedGun>
    <Health>50</Health>
  </Player>
</GameData>
```

你可以在任何文本编辑器（包括 MonoDevelop）中查看 XML 文件。此外，为了提高可读性，MonoDevelop 支持 XML 的语法高亮和代码折叠。要确保在 MonoDevelop 中为 XML 文件启用这些功能，请从 MonoDevelop 应用程序菜单中选择**工具** ➤ **选项**，然后从选项对话框中选择“常规”选项卡。接下来，启用“代码折叠”选项（见图 9-2）。图 9-3 显示了在 MonoDevelop 中加载的 XML 文件，并带有代码折叠和语法高亮功能。

![图 9-2](img/index-288_1.png)
![图 9-3](img/index-288_2.jpg)

**图 9-2.** 在 MonoDevelop 中启用代码折叠以查看 XML 文件

**图 9-3.** 在 MonoDevelop 中编辑 XML 文件

## XML 入门：序列化

在 Unity 中使用 Mono Framework 类将数据保存到 XML 主要有两种方法。

一种方法（手动方法）是通过循环和迭代，在代码中逐个节点地创建 XML 文件，并在创建节点时保存每个数据元素，使用诸如 `XmlDocument` 之类的类。

另一种方法（此处使用）是通过 `XMLSerializer` 类使用*序列化*。通过使用序列化，你可以有效地将内存中的类进行流式处理或快照，将其转换为基于文本的 XML 版本，然后将其写入持久化文件——该文件可以在后续游戏会话中访问，以自动重建已保存的类。因此，通过将所有存档游戏数据合并到一个类中，我们可以快速有效地创建游戏存档状态。这种方法可以为我们省去大量编码和额外工作，*但*它仅适用于*特定*数据类型（并非所有数据类型）。这意味着，在我们处理序列化本身之前，需要编写一些新的自定义类和结构来保存所有游戏数据，但只能使用序列化支持的数据类型。然后，在保存之前，我们需要用有效的游戏数据填充此类，以确保保存所有适当的数据。清单 9-4 列出了在文件 `LoadSaveManager.cs` 中创建的一个新的 `LoadSaveManager` 类。此文件包含新的可序列化类和结构，这些类和结构可以保存到 XML 文件中。

*清单 9-4\. 启动 LoadSaveManager 类*

```csharp
01 //Loads and Saves game state data to and from xml file
02 //-----------------------------------------------
03 using UnityEngine;
04 using System.Collections;
05 using System.Collections.Generic;
06 using System.Xml;
07 using System.Xml.Serialization;
08 using System.IO;
09 //-----------------------------------------------
10 public class LoadSaveManager : MonoBehaviour
11 {
12     //Save game data
13     [XmlRoot("GameData")]
14     public class GameStateData
15     {
16         //-----------------------------------------------
17         public struct DataTransform
18         {
19             public float X;
20             public float Y;
21             public float Z;
22             public float RotX;
23             public float RotY;
24             public float RotZ;
25             public float ScaleX;
26             public float ScaleY;
27             public float ScaleZ;
28         }
29         //-----------------------------------------------
30         //Data for enemy
31         public class DataEnemy
32         {
33             //Enemy Transform Data
34             public DataTransform PosRotScale;
35             //Enemy ID
36             public int EnemyID;
37             //Health
38             public int Health;
39         }
40         //-----------------------------------------------
41         //Data for player
42         public class DataPlayer
43         {
44             //Transform Data
45             public DataTransform PosRotScale;
46             //Collected cash
47             public float CollectedCash;
48             //Has Collected Gun 01?
49             public bool CollectedGun;
50             //Health
51             public int Health;
52         }
53         //-----------------------------------------------
54         //Instance variables
55         public List<DataEnemy> Enemies = new List<DataEnemy>();
56         public DataPlayer Player = new DataPlayer();
57     }
58     //Game data to save/load
59     public GameStateData GameState = new GameStateData();
60     //-----------------------------------------------
61 }
62 //-----------------------------------------------
```

-   **第 01–69 行。** 此处，总共定义了一系列用于保存游戏数据的类。这包括 `DataTransform`、`DataEnemy` 和 `DataPlayer` 类。
-   **第 17–27 行。** `DataTransform` 类使用可序列化的数据类型（例如 `float`）为游戏对象定义了一个完整的变换，以保存通常仅出现在游戏对象变换组件中的数据，而该组件是不可序列化的。
-   **第 31–55 行。** 玩家和敌人类都使用 `DataTransform` 来存储它们的变换数据。
-   **第 65 行。** `GameStateData` 类使用可序列化类型整合了场景中的所有玩家和敌人数据。此类的一个实例（`GameState`）被声明为 `LoadSaveManager` 类的公共成员，稍后将被序列化为 XML 文件。

## 从 XML 文件加载和保存



## `LoadSaveManager` 类

`LoadSaveManager`类是一个管理类，因为它负责监督从 XML 文件加载和保存到 XML 文件的总体过程。该类有一个关键成员，即`GameState`，它整合了所有可序列化的游戏数据，这些数据将被保存到文件或从文件加载。实际上，`GameState`成员将代表内存中的游戏状态，我们稍后会看到。那么问题来了：这个类如何保存到 XML 并从 XML 加载？为了实现这一点，`LoadSaveManager`类需要添加两个新函数。这些函数列在清单 9-5 中。后面是注释。

*清单 9-5. 向`LoadSaveManager`类添加加载和保存功能*

```
01 //-----------------------------------------------
02 //Saves game data to XML file
03 public void Save(string FileName = "GameData.xml")
04 {
05     //Clear existing enemy data
06     GameState.Enemies.Clear();
07 
08     //Call save start notification
09     GameManager.Notifications.PostNotification(this, "SaveGamePrepare");
10 
11     //Now save game data
12     XmlSerializer Serializer = new XmlSerializer(typeof(GameStateData));
13     FileStream Stream = new FileStream(FileName, FileMode.Create);
14     Serializer.Serialize(Stream, GameState);
15     Stream.Close();
16 
17     //Call save end notification
18     GameManager.Notifications.PostNotification(this, "SaveGameComplete");
19 }
20 //-----------------------------------------------
21 //Load game data from XML file
22 public void Load(string FileName = "GameData.xml")
23 {
24     //Call load start notification
25     GameManager.Notifications.PostNotification(this, "LoadGamePrepare");
26 
27     XmlSerializer Serializer = new XmlSerializer(typeof(GameStateData));
28     FileStream Stream = new FileStream(FileName, FileMode.Open);
29     GameState = Serializer.Deserialize(Stream) as GameStateData;
30     Stream.Close();
31 
32     //Call load end notification
33     GameManager.Notifications.PostNotification(this, "LoadGameComplete");
34 }
35 //-----------------------------------------------
```

- **第 03 行.** `Save`函数提供了一个默认函数参数，使其成为可选的。这意味着这里有两种有效的调用方式，即`Save()`和`Save("MyFileName")`。前一种调用将使用默认字符串`"GameData.xml"`作为参数。
- **第 05–15 行.** `Save`函数首先清除内部数组中的任何`Enemy`数据，以防之前保存过游戏。然后，实例化`XMLSerializer`类，在构造函数中传递一个有效的`GameStateData`实例，指明要序列化的类。第 14 行的调用实际上将类中的数据序列化到文件流中。最后，数据被提交到文件，并通过第 15 行的`Stream.Close`调用关闭文件。
- **第 22–34 行.** `Load`函数本质上是`Save`函数的逆操作。这次实例化一个`XMLSerializer`来将 XML 文件流反序列化回`GameStateData`类，从而允许从文件重建游戏状态数据。
- **第 01–35 行.** 请注意，在整个加载和保存过程中，`NotificationsManager`通过事件调用进行更新。这将在以后变得重要，因为其他类（例如`Player`和`Enemies`）将响应这些事件，从`GameStateData`对象加载它们的数据。

## 完成`GameManager`类

`LoadSaveManager`类现在已经完成。但仅凭它自己无法实现任何功能，因为它的功能都没有集成到主游戏逻辑或机制中。现在是时候将`LoadSaveManager`连接到`GameManager`，让它们开始协同工作了。首先，将`LoadSaveManager`脚本从 Project 面板拖放到场景中的`GameManager`对象上，以向该对象添加一个`LoadSaveManager`组件（见图 9-4）。

![图 9-4](img/index-293_1.jpg)



### 图 9-4. 在场景中的 `GameManager` 对象上添加 `LoadSaveManager` 组件

接下来，我们将修改本书第 4 章首次编写的 `GameManager` 类。请参考代码清单 9-6，其中列出了 `GameManager` 类的完整最终实现，并集成了游戏存档与读档功能。后续附有注释。

#### 代码清单 9-6. 完成 `GameManager` 类

```
001 //GameManager
002 //Singleton and persistent object to manage game state
003 //For high level control over game
004 //--------------------------------------------------------------
005 using UnityEngine;
006 using System.Collections;
007 //Game Manager requires other manager components
008 [RequireComponent (typeof (NotificationsManager))] //Component for sending and receiving notifications
009 //--------------------------------------------------------------
010 public class GameManager : MonoBehaviour
011 {
012     //--------------------------------------------------------------
013     //public properties
014     //C# property to retrieve currently active instance of object, if any
015     public static GameManager Instance
016     {
017         get
018         {
019             if (instance == null) instance = new GameObject ("GameManager").AddComponent<GameManager>(); //create game manager object if required
020             return instance;
021         }
022     }
023     //--------------------------------------------------------------
024     //C# property to retrieve notifications manager
025     public static NotificationsManager Notifications
026     {
027         get
028         {
029             if(notifications == null) notifications = instance.GetComponent<NotificationsManager>();
030             return notifications;
031         }
032     }
033     //--------------------------------------------------------------
034     //C# property to retrieve save/load manager
035     public static LoadSaveManager StateManager
036     {
037         get
038         {
039             if(statemanager == null) statemanager = instance.GetComponent<LoadSaveManager>();
040             return statemanager;
041         }
042     }
043     //--------------------------------------------------------------
044     //C# property to retrieve and set input allowed status
045     public bool InputAllowed
046     {
047         get{return bInputAllowed;}
048         set
049         {
050             //Set Input
051             bInputAllowed = value;
052             //Post notification about input status changed
053             Notifications.PostNotification(this, "InputChanged");
054         }
055     }
056     //--------------------------------------------------------------
057     //Private variables
058     //--------------------------------------------------------------
059     //Internal reference to single active instance of object - for singleton behaviour
060     private static GameManager instance = null;
061     //Internal reference to notifications object
062     private static NotificationsManager notifications = null;
063     //Internal reference to Saveload Game Manager
064     private static LoadSaveManager statemanager = null;
065     //Should load from save game state on level load, or just restart level from defaults
066     private static bool bShouldLoad = false;
067     //public variables
068     //--------------------------------------------------------------
069     //Can game accept user input?
070     private bool bInputAllowed = true;
071     //--------------------------------------------------------------
072     // Called before Start on object creation
073     void Awake ()
074     {
075         //Check if there is an existing instance of this object
076         if((instance) && (instance.GetInstanceID() != GetInstanceID()))
077             DestroyImmediate(gameObject); //Delete duplicate
078         else
079         {
080             instance = this; //Make this object the only instance
081             DontDestroyOnLoad (gameObject); //Set as do not destroy
082         }
083     }
084     //--------------------------------------------------------------
085     // Use this for initialization
086     void Start ()
087     {
088         //Add cash collected listener to listen for win condition
089         Notifications.AddListener(this, "CashCollected");
090         //Add game menu listeners
091         Notifications.AddListener(this, "RestartGame");
092         Notifications.AddListener(this, "ExitGame");
093         Notifications.AddListener(this, "SaveGame");
094         Notifications.AddListener(this, "LoadGame");
095         //If we need to load level
096         if(bShouldLoad)
097         {
098             StateManager.Load(Application.persistentDataPath + "/SaveGame.xml");
099             bShouldLoad=false; //Reset load flag
100         }
101     }
102     //--------------------------------------------------------------
103     //Function called when all cash is collected in level
104     public void CashCollected(Component Sender)
105     {
106         //Disable input
107         InputAllowed = false;
108         //Pause game
109         Time.timeScale = 0;
110         //Show level complete sign
111         GameObject MissionCompleteObject = GameObject.Find ("spr_mission_complete");
112         MissionCompleteObject.GetComponent<SpriteRenderer>().enabled=true;
113     }
114     //--------------------------------------------------------------
115     //Restart Game
116     public void RestartGame()
117     {
118         //Load first level
119         Application.LoadLevel(0);
120     }
121     //--------------------------------------------------------------
122     //Exit Game
123     public void ExitGame()
124     {
125         Application.Quit();
126     }
127     //--------------------------------------------------------------
128     //Save Game
129     public void SaveGame()
130     {
131         //Call save game functionality
132         StateManager.Save(Application.persistentDataPath + "/SaveGame.xml");
133     }
134     //--------------------------------------------------------------
135     //Load Game
136     public void LoadGame()
137     {
138         //Set load on restart
139         bShouldLoad=true;
140         //Restart Level
141         RestartGame();
142     }
143     //--------------------------------------------------------------
144 }
```

-   **第 39 行和第 68 行。** `LoadSaveManager` 被添加为 `GameManager` 类的私有成员和公共属性。因此，通过 `GameManager`，所有其他类都可以访问当前的游戏状态，并且可以直接通过 `GameManager` 中稍后实现的 `SaveGame` 和 `LoadGame` 函数来加载和保存游戏。

-   **第 87 行。** `GameManager` 创建时将 `DontDestroyOnLoad` 属性设置为 `true`，这意味着该对象将在场景切换以及当前场景重新加载时持续存在。这与第 146 行的 `LoadGame` 函数相配合，该函数首先将关卡*重置*为默认状态，然后从 XML 文件加载。

-   **第 106 行和第 142 行。** 这里，`LoadGame` 和 `SaveGame` 函数都直接调用了 `LoadSaveManager`。请注意，这两个调用都使用 `Application.persistentDataPath` 成员在系统上构建了一个有效路径。此文件夹的位置因计算机和操作系统而异。但它始终指向文件系统上一个可以持久存储数据的有效位置。因此，在保存持久化数据时，最好使用这个系统变量，以确保数据被正确保存，并且你的代码能在多个平台上运行。

**注意** 关于 `Application.persistentDataPath` 的更多信息，请参阅 Unity 在线文档：[`docs.unity3d.com/Documentation/ScriptReference/Application-persistentDataPath.html`](https://docs.unity3d.com/Documentation/ScriptReference/Application-persistentDataPath.html)。

### 完成 `PlayerController` 类



`GameManager`现在支持`LoadGame`和`SaveGame`函数。每当主菜单等对象通过`NotificationsManager`调用这些函数时，`GameManager`将隐式调用相应的加载和保存行为。实际上，如果你现在运行`CMOD`并测试此代码，点击主菜单上的保存游戏按钮应立即生成一个保存游戏 XML 文件——一个填充了 XML 数据的文件。该文件将保存在`persistentDataPath`中，根据你的系统配置，该路径可能是系统上众多文件夹之一。

你可以通过使用`Debug.Log`函数在 Play 模式下将`persistentDataPath`变量打印到控制台，轻松找到该文件夹在计算机上的位置。然而，如果你检查生成的 XML 文件，会发现它只填充了*默认*的 XML 数据，而不是任何与游戏状态相关的数据。这是因为`Enemies`对象和`Player`对象都从未填充`LoadSaveManager.GameStateData`变量。这些类应在接收到`SaveGamePrepare`事件调用（用于保存游戏数据）和`LoadGameComplete`事件调用（用于加载游戏数据）时有效采取行动。这些事件由`LoadSaveManager`生成，如清单 9-5 所示。

因此，我们现在首先修改`PlayerController`类，使其以与`LoadSaveManager`有效集成的方式响应加载和保存事件。请参见清单 9-7，其中为`PlayerController`类添加了两个新的事件函数。为简洁清晰起见，此处未显示类的其余部分（`PlayerController`在第 5 章中定义）。记得在`Start`事件中将该类注册为`NotificationsManager`中这两个事件的监听器。如果你需要复习，第 3 章提供了关于`NotificationsManager`的更多信息。

*清单 9-7. 完成`PlayerController`类*

```
01 //------------------------------------------------
02 //Function called when saving game
03 public void SaveGamePrepare(Component Sender)
04 {
05     //Get Player Data Object
06     LoadSaveManager.GameStateData.DataPlayer PlayerData = GameManager.StateManager.GameState.Player;
07     //Fill in player data for save game
08     PlayerData.CollectedCash = Cash;
09     PlayerData.CollectedGun = CollectWeapon.Collected;
10     PlayerData.Health = Health;
11     PlayerData.PosRotScale.X = ThisTransform.position.x;
12     PlayerData.PosRotScale.Y = ThisTransform.position.y;
13     PlayerData.PosRotScale.Z = ThisTransform.position.z;
14     PlayerData.PosRotScale.RotX = ThisTransform.localEulerAngles.x;
15     PlayerData.PosRotScale.RotY = ThisTransform.localEulerAngles.y;
16     PlayerData.PosRotScale.RotZ = ThisTransform.localEulerAngles.z;
17     PlayerData.PosRotScale.ScaleX = ThisTransform.localScale.x;
18     PlayerData.PosRotScale.ScaleY = ThisTransform.localScale.y;
19     PlayerData.PosRotScale.ScaleZ = ThisTransform.localScale.z;
20 }
21 //------------------------------------------------
22 //Function called when loading is complete
23 public void LoadGameComplete(Component Sender)
24 {
25     //Get Player Data Object
26     LoadSaveManager.GameStateData.DataPlayer PlayerData = GameManager.StateManager.GameState.Player;
27     //Load data back to Player
28     Cash = PlayerData.CollectedCash;
29     //Give player weapon, activate and destroy weapon power-up
30     if(PlayerData.CollectedGun)
31     {
32         //Find weapon powerup in level
33         GameObject WeaponPowerUp = GameObject.Find("spr_upgrade_weapon");
34         //Send OnTriggerEnter message
35         WeaponPowerUp.SendMessage("OnTriggerEnter", GetComponent<Collider>(), SendMessageOptions.DontRequireReceiver);
36     }
37     Health = PlayerData.Health;
38     //Set position
39     ThisTransform.position = new Vector3(PlayerData.PosRotScale.X, PlayerData.PosRotScale.Y, PlayerData.PosRotScale.Z);
40     //Set rotation
41     ThisTransform.localRotation = Quaternion.Euler(PlayerData.PosRotScale.RotX, PlayerData.PosRotScale.RotY, PlayerData.PosRotScale.RotZ);
42     //Set scale
43 }
```



