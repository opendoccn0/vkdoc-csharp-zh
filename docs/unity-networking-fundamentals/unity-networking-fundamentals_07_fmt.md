# 6. 开发迷宫射击游戏

在本章中，你将学习如何创建一个多人游戏。本章将介绍创建多人游戏所需的关键步骤。该过程分为多个步骤。

在深入探讨多人游戏之前，让我们先了解一些多人游戏中常用的关键词。

## 大厅

大厅是任何建筑中的等候区域。与此概念类似，*大厅*是多人游戏的匹配区域。

## 匹配

房间分配或*匹配*过程可以通过使用匹配算法将玩家分配到不同的房间来处理。

最简单的方法之一是按照先到先得的原则进行分配，但还有许多更复杂的算法可以确保更好的匹配。这些算法类似于匹配算法，或约会网站使用的算法。其核心概念是将一个玩家与另一个水平相近的玩家进行匹配，以确保比赛公平。大多数在线多人游戏服务提供商使用多个关键绩效指标（KPI）来匹配玩家，例如网络速度、历史得分、游戏获胜记录等。将这些以及更多细节结合起来有助于创建排名，算法利用这个排名来创建一组适合一起游戏的玩家。

## 生成/重生

在游戏中出现或重新出现的过程，无论是在游戏开始时还是在游戏中死亡后。

## 生成点

游戏中玩家死亡后重生的房间或区域。

## 介绍 RPG 游戏

本节是一个动手实践的、循序渐进的教程，用于创建一个简单的多人游戏。

这个游戏是一个发生在迷宫环境中的 RPG 射击游戏的原始表现形式。为了简单易懂，我们以这种方式创建，并且可以扩展成一个完整的多人游戏。

### 游戏故事

游戏从一个迷宫开始，玩家处于某个起始位置。敌人也被放置在迷宫内。玩家的目标是到达迷宫的终点并收集宝藏以完成游戏。

### 游戏前置条件

要创建此游戏，你必须具备：

-   对 Unity 及在 Unity 中进行游戏开发有基本了解。

-   对使用 C# 进行面向对象编程有基本了解。

-   理解第 1 章至第 5 章所涵盖的内容。

-   已下载 Unity Hub 并至少安装一个 Unity Editor（建议使用 2020.3 或更高版本）。

-   系统中已安装 `Git Bash`，因为它在 Unity 多人游戏设置中会用到。

本教程项目使用了 Unity 提供的一个中级网络库。Unity 提供的这个中级网络库已预先编写好了大部分方法和通信系统。正如你在前几章所学到的，创建套接字连接是一个复杂的过程。

为多人游戏创建一整套系统可能会非常繁琐。

高级多人游戏库可以派上用场，因为它们包含了多个子系统的代码，例如：

-   网络管理

-   网络行为

-   消息处理

-   高级数据反序列化

-   对象管理

-   游戏状态同步

-   服务器类、客户端类、连接类等

### 第 1 节：创建项目并设置 Unity

要创建 Unity 项目，你需要打开 Unity Hub。本节假设你已经安装了 Unity Hub 和 Unity Editor。

打开 Unity Hub 并创建一个新项目。选择 **3D** 作为模板，然后创建一个 3D 项目，如图 6-1 所示。

![../images/504537_1_En_6_Chapter/504537_1_En_6_Fig1_HTML.jpg](img/504537_1_En_6_Fig1_HTML.jpg)

图 6-1

创建一个 3D 项目

创建项目后，通过选择 **Game Object** ➤ **3D** ➤ **Plane** 来创建一个平面。然后你将看到如图 6-2 所示的界面。

![../images/504537_1_En_6_Chapter/504537_1_En_6_Fig2_HTML.jpg](img/504537_1_En_6_Fig2_HTML.jpg)

图 6-2

创建一个平面

现在，使用简单的立方体图元创建一个简单的迷宫关卡。为此，请使用材质将迷宫设计纹理应用到 `Plane gameObject` 上。完成此操作后，你将得到如图 6-3 所示的视图。

![../images/504537_1_En_6_Chapter/504537_1_En_6_Fig3_HTML.jpg](img/504537_1_En_6_Fig3_HTML.jpg)

图 6-3

迷宫纹理

此步骤之后，你可以使用立方体来创建类似的游戏关卡。创建关卡有多种方法：

-   使用数字内容创作（DCC）工具

-   使用 Unity 内部的 ProBuilder

-   使用图元

在本示例中，我们将使用图元来创建关卡。（关于使用 ProBuilder 的详细信息，请参阅 Unity 的 ProBuilder 文档；关于 DCC 工具，请参阅 Unity 文档的资源导入部分。）

要创建一个立方体，请选择 **Game Object** ➤ **3D** ➤ **Cube**，然后使用移动 ![../images/504537_1_En_6_Chapter/504537_1_En_6_Figa_HTML.jpg](img/504537_1_En_6_Figa_HTML.jpg) 和缩放 ![../images/504537_1_En_6_Chapter/504537_1_En_6_Figb_HTML.jpg](img/504537_1_En_6_Figb_HTML.jpg) 工具来正确定位对象。

创建立方体后，你可以从平面上移除迷宫纹理并添加草地纹理；见图 6-4。

![../images/504537_1_En_6_Chapter/504537_1_En_6_Fig4_HTML.jpg](img/504537_1_En_6_Fig4_HTML.jpg)

图 6-4

带有草地纹理的迷宫

### 第 2 节：下载并安装 MLAPI

要安装 MLAPI，你需要在计算机上安装 `Git Bash`。如果尚未安装，请务必安装。安装后需要重启电脑。之后，你可以从同一位置继续。

要安装 MLAPI 包，你需要使用 Package Manager。选择 **Window** ➤ **Package Manager** 来访问它。在此 Package Manager 中，点击 **+** 按钮并选择 **Add Package from Git URL**。然后在提供的字段中输入 `https://github.com/Unity-Technologies/com.unity.multiplayer.mlapi.git?path=/com.unity.multiplayer.mlapi#release/0.1.0` 作为 Git URL。然后点击 **Add**。成功安装后，Package Manager 将如图 6-5 所示。

![../images/504537_1_En_6_Chapter/504537_1_En_6_Fig5_HTML.jpg](img/504537_1_En_6_Fig5_HTML.jpg)

图 6-5

Package Manager

### 第 3 节：使用 MLAPI 进行编程

在此步骤中，你需要将你的玩家添加到游戏中。由于你正在创建一款多人游戏，你还需要在此游戏中确定一些事项。在进一步操作之前，你需要做出一些决定并制定一些基本规则。

游戏决策：

-   游戏将有一个权威服务器来控制一切。

-   第一个启动游戏的玩家将在本地网络上托管游戏。其他人将作为客户端加入。

#### 第 3.1 节 添加网络管理器

要开始开发此多人游戏，你需要创建一个网络管理器，它将负责创建/生成玩家。你将创建一个空的游戏对象。你可以随意命名此对象，但为简单起见，我们将其称为 Network Manager。

现在选择 Network Manager，然后转到 Inspector 选项卡添加一些组件，使此 Network Manager 能够像真正的网络管理器一样工作。添加 MLAPI 组中可用的 Network Manager 组件；为此，请转到 Inspector 窗口并选择 **Add Component** ➤ **MLAPI** ➤ **Network Manager**。

此步骤之后，你需要配置网络传输。在此 Inspector 面板中，你将找到 **Select Transport** 选项，你需要在其中选择一个传输层。选择 **UNet Transport**。选择 UNet Transport 后，它将向 Network Manager 游戏对象添加另一个 UNet Transport 组件。不应删除 UNet Transport 对象，它应如图 6-6 所示。

![../images/504537_1_En_6_Chapter/504537_1_En_6_Fig6_HTML.jpg](img/504537_1_En_6_Fig6_HTML.jpg)

图 6-6

UNet Transport 对象

正确完成所有步骤后，Network Manager 的 Inspector 窗口应如图 6-7 所示。

![../images/504537_1_En_6_Chapter/504537_1_En_6_Fig7_HTML.jpg](img/504537_1_En_6_Fig7_HTML.jpg)

图 6-7

Network Manager 的 Inspector 窗口

#### 第 3.2 节

网络管理器准备就绪后，你可以使用任何预制件来创建你的玩家。让我们使用一个胶囊体作为玩家。要创建胶囊体，请选择 **Game Object** ➤ **3D** ➤ **Capsule**。

玩家准备就绪后，你需要添加一些 MLAPI 组件，以便能够正确使用它。为此，你将再次向此游戏对象添加一个网络对象组件。要添加该组件，请从 Inspector 窗口中选择玩家游戏对象，然后选择 **Add Component** ➤ **MLAPI** ➤ **Network Object**。之后，你的 Inspector 窗口应如图 6-8 所示。

![../images/504537_1_En_6_Chapter/504537_1_En_6_Fig8_HTML.jpg](img/504537_1_En_6_Fig8_HTML.jpg)

图 6-8 Inspector 窗口

### 玩家移动

为了为角色添加移动功能，你需要为玩家创建一个第一人称控制器。由于这是一个权威服务器，玩家的移动应由服务器授权。该移动功能应属于网络库的一部分。

要使移动功能成为网络的一部分，玩家预制体应添加另一个名为 `networkTransform` 的组件。

选择 **添加组件** ➤ **MLAPI** ➤ **网络变换**。

需要注意的是，玩家预制体将包含两个 MLAPI 组件——`NetworkObject` 和 `NetworkTransform`——以及一个用于玩家控制的 FPS 控制器。添加完所有这些组件后，检查器面板应如图 6-9 所示。

![../images/504537_1_En_6_Chapter/504537_1_En_6_Fig9_HTML.jpg](img/504537_1_En_6_Fig9_HTML.jpg)

**图 6-9** 更新后的检查器面板

现在你需要配置网络管理器，因为它将负责在游戏启动时创建玩家。服务器无法控制非网络管理器创建的对象。

为此，你必须先将玩家保存为预制体；将玩家从层级视图拖拽到项目窗口以创建预制体。创建预制体后，你可以安全地从层级视图中删除玩家。

### 第 3.3 节

为了让游戏管理器在此游戏中正常工作，你需要一个 UI 来启动游戏。你可以使用 Unity Canvas 创建名为**主机**和**客户端**的简单按钮。

要创建 Canvas，请选择 **GameObject** ➤ **UI** ➤ **Canvas**。要添加按钮和文本输入选项，请先选择 Canvas，然后选择 **Game Object** ➤ **UI** ➤ **Button**。按钮将作为 Canvas 的子组件创建。在此按钮内部，你将拥有一个文本组件。你可以通过从层级视图中选择文本组件来更改按钮的名称。在检查器窗口中，将按钮文本更改为 **HOST**，这将启动服务器（见图 6-10）。

![../images/504537_1_En_6_Chapter/504537_1_En_6_Fig10_HTML.jpg](img/504537_1_En_6_Fig10_HTML.jpg)

**图 6-10** 更改按钮文本

类似地，你可以创建一个**加入**按钮，客户端将使用它来加入服务器；见图 6-11。

![../images/504537_1_En_6_Chapter/504537_1_En_6_Fig11_HTML.jpg](img/504537_1_En_6_Fig11_HTML.jpg)

**图 6-11** 创建加入按钮

为了管理 UI 和连接，你可以创建一个空的游戏对象并将其命名为 `connectionManager`。在此连接管理器中，添加一个新的组件脚本以向此 UI 添加功能。通过选择 **添加组件** ➤ **新建脚本** ➤ **ConnectionManager** 来创建脚本。

### 第 3.4 节

要打开 `connectionManager` 脚本，请双击它。默认情况下，它应在代码编辑器中打开。如果没有，你可以通过选择 **编辑** ➤ **首选项** ➤ **外部工具** 并找到 **外部脚本编辑器** 来配置文本编辑器。从下拉菜单中选择你喜欢的工具，或浏览**启动器位置**。见图 6-12。

![../images/504537_1_En_6_Chapter/504537_1_En_6_Fig12_HTML.jpg](img/504537_1_En_6_Fig12_HTML.jpg)

**图 6-12** 使用外部脚本编辑器

在文本编辑器中打开脚本后，你需要做的第一件事是在代码中导入 MLAPI 库。你将在文件开头编写 `using MLAPI;`。

```
using MLAPI;
```

为了连接和控制 UI 面板的可见性，创建一个 `GameObject` 类型的 `public` 变量并将其命名为 `ConnectionPanelUI`；见图 6-13。

![../images/504537_1_En_6_Chapter/504537_1_En_6_Fig13_HTML.jpg](img/504537_1_En_6_Fig13_HTML.jpg)

**图 6-13** 创建 `ConnectionPanelUI` 变量

现在返回 Unity 编辑器，将 Canvas 添加到此公共字段。你可以通过将 Canvas `GameObject` 拖拽到此字段来实现。或者，你可以单击字段角落的圆形符号，然后从下拉菜单中选择 **Canvas**。见图 6-14。

![../images/504537_1_En_6_Chapter/504537_1_En_6_Fig14_HTML.jpg](img/504537_1_En_6_Fig14_HTML.jpg)

**图 6-14** 将 Canvas 添加到公共字段

之后，你可以使用 `ConnectionPanelUI` 变量控制 Canvas。要为 Host 按钮创建按钮功能，请按如下方式创建一个公共 `StartHost` 函数。

```
public void StartHost()
{
    ConnectionPanelUI.gameObject.SetActive(false);
    NetworkManager.Singleton.ConnectionApprovalCallback += ApprovalCheck;
    NetworkManager.Singleton.StartHost(SpawnCharacter(), Quaternion.identity);
}
```

此代码创建了一个名为 `StartHost` 的函数，当用户点击屏幕上的 Host 按钮时运行。当用户点击 Host 按钮时，它将隐藏 Canvas，我们使用 `setActive(false)` 来实现这一点。

`NetworkManager` 是一个单例类，可在 MLAPI 库中使用。我们使用该类的实例来传递参数以启动托管服务器。在此例中，它接收 `spawnCharacter` 函数及其位置。

`ApprovalCheck` 确定 UNet 传输设置中的网络设置是否正确。它还确定客户端是否可以加入游戏。

要了解更多关于单例、事件和委托的信息，请阅读更多关于 C# 参考的内容。

此代码隐藏了 UI 面板并作为主机启动服务器；它还在 `SpawnCharacter()` 函数定义的位置生成玩家。

要使用此函数提供批准，你必须设置密码。为此，你必须定义通过委托事件调用的批准检查函数。

为了简化代码，这里使用了硬编码密码。通过此更改，主机的代码将发生变化，因为主机必须拥有一个认证系统来验证新玩家。

一旦点击 `StartHost` 按钮，其请求的连接批准会回调以检查并验证密码。

```
private void ApprovalCheck(byte[] connectionData, ulong ClientID, NetworkManager.ConnectionApprovedDelegate callback)
{
    bool approve = System.Text.Encoding.ASCII.GetString(connectionData) == "Password1234";
    callback(true, null, approve, SpawnCharacter(), Quaternion.identity);
}
```

## 加入游戏

要加入任何在线游戏，你必须知道服务器的 IP 地址，这样游戏才能连接并共享数据。为此，你需要在加入服务器时输入 IP 地址。

默认情况下，本地主机的 IP 是 `127.0.0.1`，因此你可以将此 IP 硬编码到游戏中。由于这是一个网络游戏，一台服务器可以托管多个游戏。游戏服务器会配备某种身份验证系统来允许或阻止玩家。

收到回调后，主机将启动游戏。此时客户端需要连接到玩家。你通过使用 `InputOnValueChangeEvent()`，将游戏 UI 中的 IP 地址作为动态字符串值传递给代码。

要加入游戏，主机和客户端都必须知道 IP。你将 IP 地址传递给 MLAPI 的 `UNetTransport` 层，这是 Unity 的低级网络库。为此，你需要再次设置对 `NetworkManager` 及其 `UNetTransport` 组件的引用。

```
transport = NetworkManager.Singleton.GetComponent();
```

一旦获得对 `UNetTransport` 的引用，你就可以为客户端连接设置 IP。

```
public void Join()
{
    transport = NetworkManager.Singleton.GetComponent();
    transport.ConnectAddress = ipAddress;
    ConnectionPanelUI.gameObject.SetActive(false);
    NetworkManager.Singleton.NetworkConfig.ConnectionData = System.Text.Encoding.ASCII.GetBytes("Password1234");
    NetworkManager.Singleton.StartClient();
}
```

这段代码将网络管理器实现为名为 `singleton` 的单例模式。它与 `MonoBehaviour` 一起定义。这个单例包含了关于主机、服务器和客户端的信息。

你将在 Unity 的 `onGUI()` 方法中调用这些方法，以便在运行时渲染它们。

## MLAPI 事件消息传递

为了理解 MLAPI 的事件消息传递，本节将使用一个射击机制示例。要实现这一点，你必须为子弹编写对象池代码。

### 使用远程过程调用（RPC）

网络通信接口利用远程过程调用在客户端和服务器之间共享信息。

特别是在权威服务器配置下，未经服务器同意，任何事物都无法移动，并且玩家发出的大多数命令都需要由服务器执行。在这些情况下，命令的通信可以通过 RPC 建立。例如，如果玩家需要射击，玩家将初始化一个 `[ServerRPC]`，以便服务器代表玩家进行射击。类似地，服务器会将数据发送回来，`gameObject` 可以使用 `[ClientRPC]` 参数接收这些数据。

有关 MLAPI 中更多此类参数，请参阅文档中的“事件消息传递”参考。

### 在多人游戏中处理子弹

在普通游戏中，一旦子弹被射出，玩家或游戏管理器就会控制子弹并决定下一步行动。这在单人游戏中运行良好，因为一切都是本地的。但多人游戏并非如此。子弹不能由游戏管理器管理，因为所有玩家都有一个管理所有本地变化的游戏管理器。由于服务器是最高权威，并且管理着所有玩家，因此子弹的控制权应该交给服务器。

但这也不可能，因为服务器必须进行大量计算，可能无法妥善管理游戏。

最常见的方法之一是将子弹详细信息共享给所有客户端。然后客户端可以自行计算，服务器只需监控即可。

```
public GameObject gunbullet;
public Transform gun;
// 每帧调用一次 Update
void Update()
{
    if(IsLocalPlayer)
    {
        if(Input.GetMouseButtonDown(0))
        {
            ShootServerRPC();
        }
    }
}
[ServerRpc]
void ShootServerRPC()
{
    ShootClientRpc();
}
[ClientRpc]
void ShootClientRpc()
{
    var bullet = Instantiate(gunbullet, gun.position, Quaternion.identity);
    bullet.transform.position = gun.transform.position;
    //待实现子弹命中逻辑
}
```

多人游戏中不止一个玩家，由于他们拥有相同的移动脚本，你需要确定哪个组件是本地玩家。这是因为你将在本地玩游戏，而游戏的其他部分来自服务器。

为了实现这一点，代码会检查你是否是本地玩家，并调用 `shootserverRPC`，这将指示服务器使用 RPC 调用发射子弹。

## 总结

本章讨论了常见的多人游戏术语，并深入探讨了开发多人游戏的过程。你学习了多人游戏的工作原理以及数据如何在服务器和玩家之间共享。为了创建这个游戏，你使用了 Unity 的 MLAPI，这是一个中级网络库。