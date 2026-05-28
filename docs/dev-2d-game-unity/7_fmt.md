# 七、角色、协程和出生点

这一章将看到我们构建一些对任何视频游戏都很重要的核心组件。我们将构建一个游戏管理器，负责协调和运行游戏逻辑，比如在玩家死亡时让她出生。我们还将构建一个摄像机管理器，以确保摄像机总是设置正确。我们将更深入地了解 Unity，并学习如何通过编程来做事情，而不是依赖 Unity 编辑器。从长远来看，以编程方式做事可以让你的游戏架构更加灵活，并节省你的时间。在本章中，你还会学到 C# 和 Unity 编辑器的一些有用的特性，它们会让你的生活更简单，代码更整洁。

## 创建游戏管理器

到目前为止，我们一直在创建游戏的一些片段，这些片段之间没有任何协调逻辑。我们将创建一个游戏管理器脚本或“类”，它将负责运行游戏逻辑，例如，如果玩家被敌人杀死，它将生成玩家。

## 一个

在我们开始编写 `RPGGameManager` 脚本之前，让我们先了解一种叫做 Singleton 的软件设计模式。在应用的生命周期内，应用需要创建一个且只有一个特定类的实例时，可以使用单例。当你有一个类提供游戏中其他几个类使用的功能时，比如在游戏管理器类中协调游戏逻辑，单例是很有用的。单例可以提供对这个类及其功能的公共统一访问点。它们还提供惰性实例化，这意味着它们是在第一次被访问时创建的。

在我们开始把单例看作游戏开发架构的救星之前，让我们先来看看单例的一些缺点。

尽管单例可以为功能提供统一的访问点，但这也意味着单例持有状态不确定的全局可访问值。整个游戏中的任何一段代码都可以访问和设置 Singleton 中的数据。虽然这看起来是件好事，但是想象一下，试图找出访问单例的 20 个不同类中的哪一个将特定的属性设置为不正确的值。那是噩梦的内容。

使用 Singleton 的另一个缺点是，我们很难控制 Singleton 实例化的精确时间。例如，假设我们的游戏正处于一段非常图形化的代码中，突然一个我们希望在游戏早期创建的单例被实例化了。游戏断断续续，影响最终用户的体验。

对于单身族，还有其他几个有争议的优点和缺点，你应该仔细阅读它们，并自己决定何时使用它们。如果谨慎使用，独生子女肯定会让你的生活更轻松。

将我们的 `RPGGameManager` 类实现为单例类是有意义的，因为在任何时候，我们只需要一个类来协调游戏逻辑。我们不会有任何性能问题，因为当场景加载时，我们正在访问和初始化 `RPGGameManager`。

每个单例都包含防止创建该单例的其他实例的逻辑，从而保持其作为单个唯一实例的状态。我们将在稍后创建 `RPGGameManager` 类时回顾其中的一些逻辑。

### 创建单例

在层级中创建一个新的游戏对象，重命名为：“RPGGameManager”。然后在脚本下创建一个名为“经理”的新文件夹。

创建一个名为“RPGGameManager”的新 C# 脚本，并将其移动到 Manager 文件夹中。将脚本添加到 RPGGameManager 对象中。

在 Visual Studio 中打开 `RPGGameManager` 脚本，并使用以下代码构建 `RPGGameManager` 类：

```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class RPGGameManager : MonoBehaviour
{

// 1
    public static RPGGameManager sharedInstance = null;

    void Awake()
    {

// 2
        if (sharedInstance != null && sharedInstance != this)
        {
// 3
            Destroy(gameObject);
        }
        else
        {
// 4
            sharedInstance = this;
        }
    }

    void Start()
    {
// 5
        SetupScene();
    }

// 6
    public void SetupScene()
    {
        // empty, for now
    }
}
```

```cs
// 1
```

一个 `static` 变量：`sharedInstance` 用于访问 Singleton 对象。通过这个属性应该*只能*访问单例。

重要的是要理解 `static` 变量属于*类本身* (`RPGGameManager`)，而不是该类的一个特定实例。属于类本身的一个结果是内存中只存在一个 `RPGGameManager.sharedInstance` 的副本。

如果我们在 Hierarchy 视图中创建两个 RPGGameManager 对象，第二个要初始化的对象将与第一个 RPGGameManager 共享同一个 `sharedInstance`。这种情况本来就令人困惑，所以我们将采取措施防止它发生。

检索对 `sharedInstance` 的引用的语法：

```cs
RPGGameManager gameManager = RPGGameManager.sharedInstance;
// 2
```

我们只希望一次存在一个 `RPGGameManager` 实例。检查 `sharedInstance` 是否已经初始化并且不等于当前实例。如果您以某种方式在层次中创建 RPGGameManager 的多个副本，或者如果您以编程方式实例化 RPGGameManager 预置的副本，这种情况是可能发生的。

```cs
// 3
```

如果 `sharedInstance` 已经初始化，不等于当前实例，那么销毁它。应该只有一个 RPGGameManager 实例。

```cs
// 4
```

如果这是唯一的实例，则将 `sharedInstance` 变量赋给当前对象。

```cs
// 5
```

将所有逻辑整合到一个方法中来设置场景。这使得将来从 `Start()` 方法之外的地方再次调用变得更加容易。

```cs
// 6
```

`SetupScene()` 方法暂时是空的，但是很快就会改变。

### 构建一个游戏管理器预置

让我们创建一个 RPGGameManager 预置。遵循同样的过程，我们总是用游戏对象来创建预置：

1.  将 RPGGameManager 游戏对象从层次视图拖动到项目视图的预设文件夹中，创建一个预设。

2.  通常我们会从层次视图中删除原始的 RPGGameManager 对象。这一次，将它保留在层次视图中，因为我们还没有完成对它的处理。

我们创建了一个负责运行游戏的集中管理类。因为它是单例的，所以一次只存在 RPGGameManager 类的一个实例。

## 产生点数

我们希望能够在场景中的特定位置创建或“繁殖”角色——一个玩家或一个敌人。如果我们在繁殖敌人，那么我们可能也想定期繁殖它们。为了完成这一点，我们将创建一个产卵点预置，并附上一个脚本与产卵逻辑。

在层级视图中右键单击，创建一个空的游戏对象，并将其重命名为：“SpawnPoint”。

向我们刚刚创建的名为“SpawnPoint”的 SpawnPoint 对象添加一个新的 C# 脚本。将脚本移动到 MonoBehaviours 文件夹。

在 Visual Studio 中打开 `SpawnPoint` 脚本，并使用以下代码：

```cs
using UnityEngine;

public class SpawnPoint : MonoBehaviour
{

// 1
    public GameObject prefabToSpawn;

// 2
    public float repeatInterval;

    public void Start()
    {
// 3
        if (repeatInterval > 0)
        {
// 4
            InvokeRepeating("SpawnObject", 0.0f, repeatInterval);
        }
    }

// 5
    public GameObject SpawnObject()
    {

// 6
        if (prefabToSpawn != null)
        {
// 7
            return Instantiate(prefabToSpawn, transform.position, Quaternion.identity);
        }

// 8
        return null;
    }
}
```

```cs
// 1
```

这可能是任何我们想要一次或在一个一致的时间间隔产卵的预置。我们将在 Unity 编辑器中将它设置为玩家或敌人的预设。

```cs
// 2
```

如果我们想定期生成预设，我们将在 Unity 编辑器中设置这个属性。

```cs
// 3
```

如果 `repeatInterval` 大于 0，那么我们表示对象应该在某个预设的时间间隔重复产生。

```cs
// 4
```

因为`repeatInterval`大于 0，我们使用`InvokeRepeating()`以规则的、重复的间隔产生对象。`InvokeRepeating()`的方法签名有三个参数：要调用的方法、第一次调用前等待的时间以及两次调用之间等待的时间间隔。

```cs
// 5
```

`SpawnObject()`负责实例化预置和“生成”对象。方法签名表明它将返回类型为：`GameObject`的结果，这将是衍生对象的一个实例。我们将这个方法的访问修饰符设置为：`public`，这样就可以从外部调用了。

```cs
// 6
```

为了避免错误，在实例化副本之前，检查以确保我们已经在 Unity 编辑器中设置了预置。

```cs
// 7
```

在当前 SpawnPoint 对象的位置实例化预设。有几种不同类型的`Instantiate`方法用于实例化预设。我们使用的具体方法是一个预置，一个指示位置的`Vector3`，和一个称为四元数的特殊类型的数据结构。四元数用来表示旋转，`Quaternion.identity`表示“不旋转”所以我们在没有旋转的情况下，在种子点的位置实例化预设。我们不会讨论四元数，因为它们可能非常复杂，超出了本书的范围。

返回预置的新实例的引用。

```cs
// 8
```

如果`prefabToSpawn`为空，那么这个种子点可能没有在编辑器中正确配置。返回`null`；

## 建立一个产卵点预置

计划是这样的：我们将首先为玩家设置一个产卵点，看看所有的碎片是如何组合在一起的，然后我们将为敌人设置一个产卵点。要构建一个通用的 SpawnPoint，将我们刚刚编写的脚本添加到 SpawnPoint 游戏对象中，然后创建一个预置。

按照下面的过程来创建一个预置的游戏对象：

1.  从层级视图中拖动游戏对象到项目视图中的预设文件夹，创建一个预设。

2.  从层次视图中删除原始 SpawnPoint 对象。

将 SpawnPoint 预设拖到你希望玩家出现的场景中。将 Spawn Point 的新实例重命名为“PlayerSpawnPoint”，如图 7-1 所示。不要按“应用”按钮，因为我们不想把这个改变应用到预置本身——只应用到这个实例。

![img/464283_1_En_7_Fig1_HTML.jpg](img/464283_1_En_7_Fig1_HTML.jpg)

图 7-1 重命名产卵点

正如你在图 7-2 中看到的，在场景中几乎看不到产卵点的位置。因为 GameObject 实例没有附加精灵，所以很难看到。

![img/464283_1_En_7_Fig2_HTML.jpg](img/464283_1_En_7_Fig2_HTML.jpg)

图 7-2 没有精灵的游戏对象有时很难在场景视图中看到

### 小费

当游戏没有运行时，为了使产卵点更容易在场景中定位，选择产卵点，然后按下检查器左上角的图标，如图 7-3 所示。

![img/464283_1_En_7_Fig3_HTML.jpg](img/464283_1_En_7_Fig3_HTML.jpg)

图 7-3 在检查器中选择图标

选择一个图标来直观地表示场景中的选定对象。你应该看到选中的图标出现在场景中的物体上，如图 7-4 所示。

![img/464283_1_En_7_Fig4_HTML.jpg](img/464283_1_En_7_Fig4_HTML.jpg)

图 7-4 使用图标使对象更容易在场景中找到

这些图标也可以在运行时通过选择游戏窗口右上角的 Gizmos 按钮来显示，如图 7-5 所示。

![img/464283_1_En_7_Fig5_HTML.jpg](img/464283_1_En_7_Fig5_HTML.jpg)

图 7-5 使用 Gizmos 按钮设置图标在运行时可见

### 配置玩家产卵点

我们仍然需要配置产卵点，以便它知道要产卵的预设。如图 7-6 所示，通过将 PlayerObject 预设拖到相应的属性，将附加的 Spawn Point 脚本中的“预设生成”属性设置为 PlayerObject 预设。让重复间隔设置为 0，因为我们只想繁殖玩家一次。

![img/464283_1_En_7_Fig6_HTML.jpg](img/464283_1_En_7_Fig6_HTML.jpg)

图 7-6 配置种子点脚本

因为计划是使用 PlayerSpawnPoint 来生成播放器，所以从 Hierarchy 视图中删除播放器实例。

按下播放，你会立即注意到没有任何变化。那个运动员不见了。这是因为我们实际上还没有在任何地方调用 SpawnPoint 类的`SpawnObject()`方法。让我们修改 RPGGameManager 来调用`SpawnObject()`。

切换回 Unity 编辑器并打开 RPGGameManager 类。

### 产生玩家

将以下属性添加到类的顶部：

```cs
public class RPGGameManager : MonoBehaviour
{
    // 1
    public SpawnPoint playerSpawnPoint;

    // ...Existing code from the RPGGameManager class...
}
```

```cs
// 1
```

属性将保存一个特别为玩家指定的种子点的引用。我们保留了这个特定的重生点的参考，因为我们希望当玩家过早死亡时能够重生。

添加以下方法：

```cs
public void SpawnPlayer()
{
    // 1
    if (playerSpawnPoint != null)
    {
        // 2
        GameObject player = playerSpawnPoint.SpawnObject();
    }
}
```

```cs
// 1
```

在我们尝试使用它之前，检查一下`playerSpawnPoint`属性是否不为空。

```cs
// 2
```

调用`playerSpawnPoint.SpawnObject`上的`SpawnObject()`方法来生成播放器。存储对实例化播放器的本地引用，我们很快就会用到它。

在 RPGGameManager 的`SetupScene()`方法中，添加一行：

```cs
public void SetupScene()
{
    // 1
    SpawnPlayer();
}
```

```cs
// 1
```

这将调用我们刚刚编写的`SpawnPlayer()`方法。

最后，我们需要在 Hierarchy 视图中配置 RPGGameManager 实例，引用玩家种子点。将 PlayerSpawnPoint 从 Hierarchy 视图中拖放到 RPGGameManager 实例中的 Player Spawn Point 属性中，如图 7-7 所示。

![img/464283_1_En_7_Fig7_HTML.jpg](img/464283_1_En_7_Fig7_HTML.jpg)

图 7-7 将 Player Spawn Point 属性设置为 PlayerSpawnPoint 实例

按 Play，你应该会看到玩家对象出现在场景中玩家产卵点的位置。

### 概括起来

1.  产卵点用于确定产卵的对象类型和产卵的位置。我们已经配置了玩家种子点实例来引用玩家对象预置。

2.  在 RPGGameManager 实例中配置对玩家种子点的引用。

3.  在 RPGGameManager 的`SetupScene()`方法中，调用 Player Spawn Point 类的`SpawnObject()`方法。

### 敌人的滋生地

让我们建造一个出生点来繁殖敌人。因为我们已经建立了一个产卵点预置，这将是快速的。

1.  拖放一个预置到场景中。

2.  将其重命名为 EnemySpawnPoint。

    *   (可选)将图标更改为红色，以便我们可以在场景视图中轻松查看它

3.  将“预设为产卵”属性设置为敌人预设。

4.  将重复间隔设置为 10 秒，每 10 秒产生一个敌人。

配置完敌人的产卵点后，场景应该类似于图 7-8 。

![img/464283_1_En_7_Fig8_HTML.jpg](img/464283_1_En_7_Fig8_HTML.jpg)

图 7-8 SpawnPoint 的一个实例，配置为使用自定义的红色图标来繁殖敌人，使其容易被看到

按下播放键，每 10 秒钟就会有敌人出现。我们还没有编写任何人工智能来使敌人移动或攻击，所以玩家暂时是安全的。

当你带着玩家在地图上走来走去的时候，你可能已经注意到有什么不对劲了。镜头不再跟随玩家！大灾难！这是因为我们现在正在动态生成玩家，而不是在 Cinemachine 虚拟相机中设置玩家预置实例——follow 属性。虚拟摄像机没有跟随目标，因此保持在同一位置。

## 摄像机管理器

为了恢复相机跟随玩家在地图上走动的行为，我们将创建一个相机管理器类，并让游戏管理器使用它来确保虚拟相机被正确设置。这个摄像头管理器在未来会很有用，它是一个集中配置摄像头行为的地方，而不是将摄像头代码嵌入到我们应用的各个地方。

在层次中创建一个新的游戏对象，并将其重命名为`RPGCameraManager`。创建一个名为`RPGCameraManager`的新脚本，并将其添加到`RPGCameraManager`对象中。在 Visual Studio 中打开该脚本。

我们将再次使用单例模式，就像我们在本章前面对`RPGGameManager`所做的那样。

对`RPGCameraManager`类使用以下代码:

```cs
using UnityEngine;

// 1
using Cinemachine;

public class RPGCameraManager : MonoBehaviour {

    public static RPGCameraManager sharedInstance = null;

// 2
      [HideInInspector]
    public CinemachineVirtualCamera virtualCamera;

// 3
    void Awake()
    {
        if (sharedInstance != null && sharedInstance != this)
        {
            Destroy(gameObject);
        }
        else
        {
            sharedInstance = this;
        }

// 4
        GameObject vCamGameObject = GameObject.FindWithTag("VirtualCamera");

//5
        virtualCamera = vCamGameObject.GetComponent<CinemachineVirtualCamera>();
    }
}
```

```cs
// 1
```

导入`Cinemachine`名称空间，以便`RPGCameraManager`能够访问 Cinemachine 类和数据类型。

```cs
// 2
```

存储对 Cinemachine 虚拟摄像机的引用。使其成为`public`以便其他类可以访问它。因为我们将以编程方式设置它，所以使用`[HideInInspector]`属性，这样它就不会出现在 Unity 编辑器中。

```cs
// 3
```

实现单例模式。

```cs
// 4
```

在当前场景中找到虚拟摄像机游戏对象。在下面一行中，我们将获得对其虚拟相机组件的引用。我们还需要在 Unity 编辑器中创建这个标签，并配置虚拟摄像机来使用它。

记住游戏对象可以有多个组件，每个组件提供不同的功能。这就是所谓的“组合”设计模式。

```cs
// 5
```

虚拟摄像机的所有属性，如跟随目标和正交尺寸，都可以通过脚本和 Unity 编辑器进行配置。保存对虚拟摄像机组件的引用，这样我们就可以通过编程来控制这些虚拟摄像机属性。

从`RPGCameraManager`创建一个预置，但在层次视图中保留一个实例。

### 使用相机管理器

在`RPGGameManager`类中，将以下属性添加到该类的顶部:

```cs
public RPGCameraManager cameraManager;
```

我们制作这个属性`public`是因为我们要通过 Unity 编辑器来设置它。`RPGGameManager`将在生成播放器时使用对`RPGCameraManager`的引用，正如您将在下面的代码中看到的那样。

仍然在`RPGGameManager`类中，将`SpawnPlayer()`方法更改为以下内容:

```cs
public void SpawnPlayer()
{
    if (playerSpawnPoint != null)
    {
        GameObject player = playerSpawnPoint.SpawnObject();
// 1
        cameraManager.virtualCamera.Follow = player.transform;
    }
}
```

```cs
// 1
```

我们已经将这一行添加到了`SpawnPlayer()`。将`virtualCamera`的`Follow`属性设置为`player`对象的`transform`。这将指示 Cinemachine 虚拟摄像机在玩家在地图上走动时再次跟随她。

切换回 Unity 编辑器，并在层次结构中选择`RPGGameManager`实例。我们将配置游戏管理器来使用相机管理器。

将`RPGCameraManager`实例拖动到层次结构中`RPGGameManager`的`CameraManager`属性中，如图 7-9 所示。

![img/464283_1_En_7_Fig9_HTML.jpg](img/464283_1_En_7_Fig9_HTML.jpg)

图 7-9

设置摄像机管理器属性

在我们的虚拟摄像机再次跟随玩家之前，还有最后一件事要做:在虚拟摄像机上设置标签，以便`RPGCameraManager`脚本可以找到它。

在层次视图中选择虚拟摄影机对象。默认情况下，虚拟摄像机将被命名为:`CM vcam1`。点按检查器中的“标签”下拉菜单。如果您需要复习标签下拉菜单的位置，请看图 7-10 。

![img/464283_1_En_7_Fig10_HTML.jpg](img/464283_1_En_7_Fig10_HTML.jpg)

图 7-10

标签下拉菜单

将名为“VirtualCamera”的标签添加到标签列表中。然后在层次中再次选择虚拟相机对象，并将标签设置为您刚刚创建的 Virtual Camera 标签(图 7-11 )。

![img/464283_1_En_7_Fig11_HTML.jpg](img/464283_1_En_7_Fig11_HTML.jpg)

图 7-11

将标记设置为 VirtualCamera，以便`RPGCameraManager`脚本可以找到它

再次按下播放键，让玩家在地图上走一圈。当玩家在地图上走来走去时，摄像机应该再次跟随她。

### 角色类设计

如果你还记得在第六章中，我们设计了一个名为:`Character`的类。目前，只有玩家职业从角色继承，但在未来，每个从角色继承的职业都需要对其他角色造成伤害，对其造成伤害，甚至死亡的能力。这一章的剩余部分将涉及到设计和扩充角色、玩家和敌人的职业。

### 虚拟关键字

C# 中的“`virtual`”关键字用于声明类、方法或变量将在当前类中实现，但是如果当前实现不充分，也可以在继承类中覆盖。

在下面的代码中，我们构建了杀死一个角色的基本功能，但是继承类可能需要额外的功能。

因为我们游戏中的所有角色都是凡人，我们将在父类中提供一个杀死他们的方法。将以下内容添加到角色类的底部:

```cs
// 1
public virtual void KillCharacter()
{
// 2
    Destroy(gameObject);
}
```

```cs
// 1
```

当人物生命值为零时，将调用此方法。

```cs
// 2
```

当角色被杀死时，调用`Destroy(gameObject)`将破坏当前游戏对象并将其从场景中移除。

### 敌人阶级

成为英雄的一部分是面对逆境和可能的危险。在这一部分，我们将建造一个敌人职业，并赋予它伤害玩家的能力。

在第六章中，我们用一个巧妙的技巧用可脚本化的对象构建了一个名为`HitPoints`的可脚本化的对象，它可以立即与玩家的生命值栏共享数据。`Character`类包含一个由继承自`Character`的`Player`类使用的类型为`HitPoints`的属性。

因为我们游戏中的敌人不会有屏幕上的生命值条，所以他们不需要一个`HitPoints` ScriptableObject。只有拥有健康栏的玩家需要访问一个`HitPoints` ScriptableObject。因此，我们可以通过简单地使用一个常规的`float`变量来追踪生命值，从而简化我们追踪敌方职业生命值的方法。

### 重构

为了简化我们的类架构，我们将重构一些代码。重构代码是一个简单的术语，用来在不改变现有代码行为的情况下对其进行重构。

在 Visual Studio 中打开角色类和播放器类。将`hitPoints`变量从角色类移至玩家类，移至我们已有属性的顶部:

```cs
public HitPoints hitPoints;
```

选择敌人对象预设，并添加一个名为:敌人的脚本。在 Visual Studio 中打开敌方脚本。删除敌人类中的默认代码，并替换为以下代码。

```markdown
## 敌人类

```cs
using UnityEngine;

// 1
public class Enemy : Character
{

// 2
    float hitPoints;
}
```

我们的敌人类继承自 `Character`，这意味着它可以访问 `Character` 类中的公共属性和方法。

类型为 `float` 的简化的 `hitPoints` 变量。

在这些代码更改之后，我们的玩家职业将继续使用我们在第六章中创建的 `HitPoints` ScriptableObject。我们还创建了一个敌人类，它包含了一个追踪生命值的简单方法。敌人职业也获得了角色职业中与生命值相关的现有属性：`startingHitPoints` 和 `maxHitPoints`。

### 小费

当重构代码时，最好保持较小的变化，然后进行测试以确保正确的行为，从而最小化引入新错误的机会。进行小的改变，然后测试的迭代循环是保持你理智的好方法。

### 内部访问修饰符

注意，我们在敌人类的 `hitPoints` 变量前面省略了任何访问修饰符关键字（`public`，`private`）。在 C# 中，缺少访问修饰符意味着默认情况下将使用 `internal` 访问修饰符。`internal` 访问修饰符将对变量或方法的访问限制在同一个“程序集”内。汇编是 C# 中使用的一个术语，可以认为包含了 C# 项目。

## 协同程序

我们将暂停一下构建角色和敌人的职业，来讨论一下合一的一个重要而有用的特性。当在 Unity 中调用一个方法时，该方法一直运行到完成，然后返回到最初的调用点。常规方法中发生的一切都必须发生在 Unity 引擎的单个框架中。如果你的游戏调用了一个运行时间超过一帧的方法，Unity 实际上会强制整个方法在该帧内被调用。当这种情况发生时，你不会得到你想要的结果。甚至有可能用户看不到应该运行几秒钟的方法的结果，因为它将在单个框架内运行和完成。

为了解决这个难题，Unity 提供了一个叫做**协程**的东西。协程可以被认为是可以在执行过程中暂停，然后在下一帧继续执行的函数。打算在多个帧的过程中执行的长时间运行的方法通常被实现为协程。

声明协程和使用返回类型一样简单：`IEnumerator` 并在方法体中的某个地方包含一行指令 Unity 引擎暂停或“让步”。正是这条 `yield` 线告诉引擎暂停执行并返回到后续帧中的相同点。

### 调用协程

一个名为 `RunEveryFrame()` 的假想协程可以通过将其包含在方法 `StartCoroutine()` 中来启动，如下所示：

```cs
StartCoroutine(RunEveryFrame());
```

### 暂停或“放弃”执行

`RunEveryFrame()` 将一直运行，直到到达一个 `yield` 语句，此时它将暂停，直到下一帧，然后继续执行。一个 `yield` 声明可能看起来像：

```cs
yield return null;
```

### 完整的协程

下面的 `RunEveryFrame()` 方法只是协程的一个例子。不要把它添加到你的代码中，但是要确保你理解它是如何工作的：

```cs
public IEnumerator RunEveryFrame()
{

// 1
    while(true)
    {
        print("I will print every Frame.");
        yield return null;
    }
}
```

我们将 `print` 和 `yield` 语句包含在一个 `while()` 循环中，以保持该方法无限期运行，也就是说，使其长期运行并跨越多个帧。

### 具有时间间隔的协同程序

协程也可以用于以固定的时间间隔调用代码，比如每 3 秒，而不是每一帧。在下一个例子中，我们没有使用 `yield return null` 来暂停，而是使用 `yield return new WaitForSeconds()` 并传递一个时间间隔参数：

```cs
public IEnumerator RunEveryThreeSeconds()
{
    while (true)
    {
        print("I will print every three seconds.");
        yield return new WaitForSeconds(3.0f);
    }
}
```

当这个示例协程到达 `yield` 语句时，执行将暂停 3 秒钟，然后恢复。由于 `while()` 循环，每三秒钟就会调用并打印一次 `print` 语句。

我们将编写一些协程来构建角色、玩家和敌人类的功能。

## 抽象关键字

C# 中的 `abstract` 关键字用于声明类、方法或变量**不能在当前类中实现**，而**必须由继承类实现**。

敌人和玩家职业都继承自角色职业。通过将以下方法的定义放在角色类中，我们要求敌人和玩家类在游戏编译和运行之前实现它们。

将下面的 `using` 语句添加到角色类的顶部。我们需要导入 `System.Collections` 来使用协程。

```cs
using System.Collections;
```

然后在 `KillCharacter()` 方法下添加以下内容：

```cs
// 1
public abstract void ResetCharacter();

// 2
public abstract IEnumerator DamageCharacter(int damage, float interval);
```

将角色设置回其原始开始状态，以便可以再次使用。

被其他角色调用来伤害当前角色。对角色造成的伤害量和时间间隔。该时间间隔可用于反复出现损坏的情况。

如前所述，返回类型：`IEnumerator` 在协程中是必需的。`IEnumerator` 是 `System.Collections` 名称空间的一部分，这就是为什么我们必须在前面添加导入行：`using System.Collections`。

请记住，所有抽象方法都必须在代码编译和运行之前实现。因为这个方法在玩家和敌人的父类中，所以我们必须在两个类中都实现这两个方法。

## 实现敌人类

既然我们是协程专家，并且已经构建了角色类，我们将从 `DamageCharacter()` 协程开始实现抽象方法。

想象一下我们游戏中的一个场景，一个敌人撞上了玩家，而玩家没有让开。我们的游戏逻辑说，只要敌人和玩家保持联系，敌人就会持续伤害她。另一个定期造成伤害的场景是玩家走过熔岩。那只是科学。

为了实现这个场景，我们已经将 `DamageCharacter()` 方法声明为一个协程，以允许该方法定期应用损害。在 `DamageCharacter()` 的实现中，我们将利用：`yield return new WaitForSeconds()` 将执行暂停一段指定的时间。

### DamageCharacter() 方法

将以下导入添加到类的顶部：

```cs
using System.Collections;
```

我们需要导入 `System.Collections` 来使用协程。

在敌人类内部实现 `DamageCharacter()` 方法：

```cs
// 1
public override IEnumerator DamageCharacter(int damage, float interval)
{

// 2
    while (true)
    {

// 3
        hitPoints = hitPoints - damage;

// 4
        if (hitPoints <= float.Epsilon)
        {
// 5
            KillCharacter();
            break;
        }

// 6
        if (interval > float.Epsilon)
        {
            yield return new WaitForSeconds(interval);
        }
        else
        {
// 7
            break;
        }
    }
}
```

当在一个派生（继承）类中实现一个 `abstract` 方法时，使用 `override` 关键字来指示该方法正在从基类（父类）中覆盖 `KillCharacter()` 方法。

这个方法需要两个参数：`damage` 和 `interval`。`Damage` 是对角色造成的伤害量，`interval` 是施加 `damage` 之间等待的时间。传递一个 `interval` = 0，正如我们将看到的，将造成 `damage` 一次，然后返回。

这个 `while()` 循环将继续施加 `damage` 直到角色死亡，或者如果 `interval` = 0，它将 `break` 并返回。
```

从电流`hitPoints`中减去`damage`的量，并将结果设置为`hitPoints`。

```cs
// 4
```

调整敌人的`hitPoints`后，我们想检查一下`hitPoints`是否小于 0。然而，`hitPoints`的类型是:`float`，由于`floats`的实现方式，浮点运算容易出现舍入误差。因此，在某些情况下，最好将`float`值与`float.Epsilon`值进行比较，后者定义为当前系统中“大于零的最小正值”。为了敌人的生死，如果`hitPoints`小于`float.Epsilon`，那么这个角色的生命值为零。

```cs
// 5
```

如果`hitPoints`小于`float.Epsilon`(实际上为 0)，那么敌人已经被击败。呼叫`KillCharacter()`然后脱离`while()`循环。

```cs
// 6
```

如果`interval`大于`float.Epsilon`，那么我们要执行`yield`，等待`interval`秒，然后继续执行`while()`循环。在这种情况下，循环只有在角色死亡时才会退出。

```cs
// 7
```

如果`interval`不大于`float.Epsilon`(实际上等于 0)，那么这个`break`语句将被命中，`while()`循环将被中断，方法将返回。参数`interval`在伤害不连续的情况下将为零，比如单次命中。

让我们实现 `Character` 类中声明的其余抽象方法。

## 在敌人阶层

### `ResetCharacter()`

```cs
Lets build out the method to set the Character variables back to their original state. It's important to do this if we want to use the Character object again after it dies. This method can also be used to set up the variables when the Character is first created.
// 1
public override void ResetCharacter()
{
// 2
    hitPoints = startingHitPoints;
}
```

```cs
// 1
```

因为敌人类继承自角色类，所以我们在父类中`override`声明`ResetCharacter()`。

```cs
// 2
```

重置角色时，将当前生命值设置为`startingHitPoints`。我们在 Unity 编辑器中将`startingHitPoints`设置在预置本身上。

### 在 `OnEnable()`中调用 `ResetCharacter()`

敌方职业继承自角色，角色继承自`MonoBehaviour`。`OnEnable()`方法是`MonoBehaviour`类的一部分。如果`OnEnable()`是在一个类中实现的，它将在每次一个对象被激活时被调用。我们将使用`OnEnable()`来确保每次敌方目标被激活时都会发生一些事情。

```cs
private void OnEnable()
{
// 1
    ResetCharacter();
}
```

```cs
// 1
```

调用我们刚刚写的方法重置敌人。目前，“重置”敌人仅仅意味着将`hitPoints`设置为`startingHitPoints`，但是我们也可以在`ResetCharacter()`中包含其他东西。

### `KillCharacter()`

因为我们已经在角色类中将`KillCharacter()`实现为一个`virtual`方法，而敌人继承自角色，所以不需要在敌人类中实现它。除了角色实现提供的功能之外，敌人不需要任何额外的功能。

## 更新播放器类

接下来，我们将在 `Player` 类中实现抽象方法。在 Visual Studio 中打开 `Player` 类，并使用下面的代码实现 `Character` 父类的抽象方法。

将以下导入添加到类的顶部:

```cs
using System.Collections;
```

然后将下面的方法添加到 `Player` 类中:

```cs
// 1
public override IEnumerator DamageCharacter(int damage, float interval)
{
    while (true)
    {
        hitPoints.value = hitPoints.value - damage;

        if (hitPoints.value <= float.Epsilon)
        {
            KillCharacter();
            break;
        }

        if (interval > float.Epsilon)
        {
            yield return new WaitForSeconds(interval);
        }
        else
        {
            break;
        }
    }
}
```

```cs
// 1
```

实现 `DamageCharacter()`方法，就像我们在敌人类中做的那样。

```cs
public override void KillCharacter()
{
// 1
    base.KillCharacter();

// 2
    Destroy(healthBar.gameObject);
    Destroy(inventory.gameObject);
}
```

```cs
// 1
```

使用`base`关键字来引用当前类继承的父类或“基类”。调用`base.KillCharacter()`会调用父类中的`KillCharacter()`方法。父`KillCharacter()`方法销毁当前与玩家关联的`gameObject`。

```cs
// 2
```

摧毁玩家的生命值和物品。

### 重构预设实例化

在第六章中，我们在`Start()`方法中初始化了生命条和库存预置的实例。这是在我们有方法之前:`ResetCharacter()`。从`Start()`上取下以下三条线，放入`ResetCharacter()`内，如下图所示:

从`Start()`中删除这三行:

```cs
inventory = Instantiate(inventoryPrefab);
healthBar = Instantiate(healthBarPrefab);
healthBar.character = this;
```

然后创建方法`ResetCharacter()`，如下所示，**在角色父类中覆盖**方法`abstract`:

```cs
public override void ResetCharacter()
{
// 1
    inventory = Instantiate(inventoryPrefab);
    healthBar = Instantiate(healthBarPrefab);
    healthBar.character = this;

// 2
    hitPoints.value = startingHitPoints;
}
```

```cs
// 1
```

我们从 `Start()`方法中删除的三行代码。这三行代码初始化并设置健康栏和库存。

```cs
// 2
```

将玩家的生命值设定为起始生命值。记住——因为起始生命值是公开的，我们可以在 Unity 编辑器中设置它。

### 回顾

让我们回顾一下我们刚刚构建的内容:

*   角色类为我们游戏中所有不同的角色类型提供了基本的功能，包括玩家和他的敌人。

*   角色类功能包括:

    *   杀死一个角色的基本功能

    *   重置角色的抽象方法定义

    *   损坏角色的抽象方法定义

### 利用我们已经建立的

我们已经构建了一些非常好的核心功能，但是我们实际上还没有使用它。敌人有可以伤害玩家的方法，但是他们现在没有被调用。为了查看`DamageCharacter()`和`KillCharacter()`方法的运行情况，我们将向敌人类添加功能，当玩家遇到敌人类时，敌人类将调用 `DamageCharacter()`方法。

在敌人类中，将这两个变量添加到类的顶部:

```cs
// 1
public int damageStrength;

// 2
Coroutine damageCoroutine;
```

```cs
// 1
```

在 Unity 编辑器中设置，这个变量将决定敌人碰到玩家时会造成多大的伤害。

```cs
// 2
```

对正在运行的协程的引用可以保存到一个变量中，并在以后停止。我们将使用`damageCoroutine`来存储对`DamageCharacter()`协程的引用，这样我们可以在以后停止它。

### 二维 `OnCollisionEnter2D`

`OnCollisionEnter2D()`是一个包含在所有`MonoBehaviours`中的方法，每当当前对象`Collider2D`与另一个`Collider2D`接触时，Unity 引擎就会调用它。

```cs
// 1
void OnCollisionEnter2D(Collision2D collision)
{
    // 2
    if(collision.gameObject.CompareTag("Player"))
    {
        // 3
        Player player = collision.gameObject.GetComponent<Player>();
        // 4
        if (damageCoroutine == null)
        {
            damageCoroutine = StartCoroutine(player.DamageCharacter(damageStrength, 1.0f));
        }
    }
}
```

碰撞细节作为参数:`collision`，传入`OnCollisionEnter2D()`。

我们想写游戏逻辑，让敌人只能伤害玩家。对比敌人碰撞过的物体上的标签，看看是不是玩家物体。

此时，我们已经确定另一个对象是播放器，因此检索对播放器组件的引用。

查看这个敌人是否已经在运行`DamageCharacter()`协程。如果不是，那么在播放器对象上启动协程。传入`DamageCharacter()`、`damageStrength`和`interval`，因为只要它们接触，敌人就会持续伤害玩家。

我们正在做一件前所未见的事情。我们在变量`damageCoroutine`中存储了对正在运行的协程的引用。我们可以调用`StopCoroutine()`并给它传递参数:`damageCoroutine`，以便随时停止协程。

### `OnCollisionExit2D`

当另一个对象的`Collider2D`停止接触当前`MonoBehaviour`对象的`Collider2D`时，调用`OnCollisionExit2D()`。

```cs
// 1
void OnCollisionExit2D(Collision2D collision)
{
    // 2
    if (collision.gameObject.CompareTag("Player"))
    {
        // 3
        if (damageCoroutine != null)
        {
            // 4
            StopCoroutine(damageCoroutine);
            damageCoroutine = null;
        }
    }
}
```

碰撞细节作为参数:`collision`，传入`OnCollisionEnter2D()`。

检查敌人停止碰撞的物体上的标签，看看它是否是玩家物体。

如果`damageCoroutine`不为空，这意味着协程正在运行，应该停止，然后设置为`null`。

停止实际上是`DamageCharacter()`的`damageCoroutine`，并将其设置为`null`。这将立即停止协程。

### 配置敌人脚本

翻回到 Unity 编辑器，配置敌人脚本，如图 7-12 所示。记住伤害强度就是敌人碰到她会对玩家造成多大的伤害。

![img/464283_1_En_7_Fig12_HTML.jpg](img/464283_1_En_7_Fig12_HTML.jpg)

图 7-12 配置敌人脚本

按下播放，并步行到一个敌人产卵点的球员。让玩家撞上一个敌人，你会注意到玩家受到一些伤害，但也会把敌人推开。这是因为玩家和敌人都有`RigidBody2D`组件附着在他们身上，并且受 Unity 的物理引擎控制。

最终敌人会追着玩家跑，但是现在，把敌人逼到墙角，保持和它的联系。观察生命值下降到 0，直到物品、生命值和玩家从屏幕上消失。

## 摘要

我们的样本游戏真的开始走到一起了。我们已经为整个游戏中的各种类型的角色创建了一个架构，并在这个过程中获得了一些关于使用 C# 的指导。我们的游戏现在有一个中央游戏管理器，负责设置场景，生成玩家，并确保相机设置正确。我们已经学习了如何编写代码来编程控制摄像机，而以前我们必须通过 Unity 编辑器来设置摄像机。我们构建了一个 Spawn Point 来生成不同的角色类型，并学习了协程，这是 Unity 开发人员工具箱中的一个重要工具。