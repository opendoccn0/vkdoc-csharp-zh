# 八、最后的步骤

在前一章中，我们发现为了阻止保龄球和大头针穿过我们生成的平面，我们需要在场景中保持平面(`t`)游戏对象。这样做的原因是 Unity 在生成平面之前创建（或实例化）保龄球并固定游戏对象。在这一章中，我们将对我们的项目进行一些修改，以便能够做到这一点。

## 创建预设

我们需要做的第一步是将我们的保龄球和保龄球瓶游戏对象变成预设。为此，我们需要在 `Assets` 文件夹中创建一个 `Prefabs` 子文件夹。在项目选项卡中选择资产文件夹，右键单击并选择创建文件夹（图 8-1）。

![img/460089_1_En_8_Fig1_HTML.jpg](img/460089_1_En_8_Fig1_HTML.jpg)

图 8-1：在资产文件夹中创建子文件夹

选中新的子文件夹，将其重命名为预设（图 8-2）。

![img/460089_1_En_8_Fig2_HTML.jpg](img/460089_1_En_8_Fig2_HTML.jpg)

图 8-2：创建预设文件夹

首先，我将把我的 `BowlingPinCollider` 游戏对象重命名为 `BowlingPin`。要在层级选项卡中执行此操作，请选择 `BowlingPinCollider` 游戏对象，右键单击游戏对象并选择重命名（您也可以在层级中选择游戏对象，然后左键单击文件名）。现在重命名这个文件为 `BowlingPin`。这不仅将保持我们的文件命名惯例的一致性，而且还将有助于在创建预制品时识别它。

现在在层次选项卡中，选择保龄球和保龄球瓶游戏对象，并将它们拖到预设文件夹中（图 8-3）。

![img/460089_1_En_8_Fig3_HTML.jpg](img/460089_1_En_8_Fig3_HTML.jpg)

图 8-3：保龄球和保龄球瓶预制品

现在 Unity 已经很好地将这些游戏对象转换为预置，我们可以在运行时包含它们来实例化这些新创建的资产。要检查这些资产现在是否是预设，请在层级中选择 `BowlingPin`，在检查器中，您会看到属性已经更改（图 8-4）。

![img/460089_1_En_8_Fig4_HTML.jpg](img/460089_1_En_8_Fig4_HTML.jpg)

图 8-4：保龄球预制品的属性

在图 8-4 中，查看检查器的顶部（标签属性的正下方），你会看到我们现在有了预设属性（选择、还原、应用）。这证实了我们已经成功地将这个游戏对象变成了一个预置。现在，我们可以在运行时实例化这些预置。额外的好处是，我们也可以实例化尽可能多的预置。为了在运行时实例化这些游戏对象，我们需要创建一些代码。

### 添加更多保龄球瓶

第一步是我们要添加更多的保龄球瓶。为此，我们将更新我们的 `BowlingPin` 预置。在层级中，选择 `Bowling_Pin` 游戏对象并复制九次。现在，我们将重命名这些副本，并转换它们的起始位置。如果你在场景视图或游戏视图中查看，你会注意到我们制作的所有副本都很好地定位在相同的变换位置。虽然这对玩家来说可能很棒，但我们想让它变得更有挑战性。

虽然有正确的尺寸来设置销架的位置，但我们将把销放置在一个倒三角形中，但会给我们的设计增添一点艺术气息。

在层次结构中，选择第一个 `Bowling_Pin` 游戏对象，并将其重命名为 `BowlingPin 5`，然后在预设设置的检查器中，选择“应用”。虽然在这种情况下并不完全必要，但我们将对所有的 `Bowling_Pin` 游戏对象进行更改，因此对所有对象都进行更改是一种很好的做法。

在层次中，选择第二个保龄球瓶游戏对象，并将其重命名为 `BowlingPin 4`。现在，在检查器中，将 X 变换位置设置为 `-1.12`，然后选择“应用”将所有更改应用到该预设。对于剩余的保龄球瓶，我们将遵循相同的步骤。然而，为了避免在每个引脚上重复这些步骤，我在表 8-1 中总结了这些步骤。完成后，你应该有一个类似于我在图 8-5 中看到的视图。

![img/460089_1_En_8_Fig5_HTML.jpg](img/460089_1_En_8_Fig5_HTML.jpg)

图 8-5：最终销架视图

表 8-1：保龄球瓶设置

| BowlingPin 号 | X | Y | Z |
| :--- | :--- | :--- | :--- |
| 保龄球瓶 1 | −2.40 | Zero | Zero |
| 保龄球瓶 2 | −0.50 | Zero | −1.24 |
| 保龄球瓶 3 | Zero point five | Zero | −1.24 |
| 保龄球瓶 4 | −1.12 | Zero | Zero |
| 保龄球瓶 5 | Zero | Zero | Zero |
| 保龄球瓶 6 | One point one two | Zero | Zero |
| 保龄球瓶 7 | One point seven two | Zero | One point one two |
| 保龄球瓶 8 | Zero point six | Zero | One point one two |
| 保龄球瓶 9 | Zero point six | Zero | One point one two |
| 保龄球瓶 10 | −2.40 | Zero | One point one two |

最后，将父 `BowlingPin` `GameObject` 重命名为 `Pin Rack`（这在技术上是保龄球瓶倒三角形的正确术语）。

### 在运行时实例化游戏对象

由于我们将在运行时实例化 `BowlingBall` 和 `BowlingPin` 预置，我们可以禁用层次中的相关资产。选择保龄球游戏对象，并在检查器中，取消选择预设名称旁边的复选框（图 8-6）。

![img/460089_1_En_8_Fig6_HTML.jpg](img/460089_1_En_8_Fig6_HTML.jpg)

图 8-6：从场景中取消选择保龄球

你会注意到保龄球预设在场景视图中不再可见。对销架重复相同的步骤。

### 创建 `Instantiate_GameObjects` 脚本

为了防止您忘记如何创建脚本，我将在这里重复这些步骤。如果你已经知道了，那么请随意跳过下面几段。

在项目视图中，选择脚本文件夹，右键单击并选择创建 ➤ C# 脚本（图 8-7）。

![img/460089_1_En_8_Fig7_HTML.jpg](img/460089_1_En_8_Fig7_HTML.jpg)

图 8-7：创建 C# 脚本

选中新的脚本，将这个脚本重命名为 `Instantiate_GameObjects`（图 8-8）。

![img/460089_1_En_8_Fig8_HTML.jpg](img/460089_1_En_8_Fig8_HTML.jpg)

图 8-8：脚本文件夹中的 `Instantiate_GameObjects` 脚本文件

现在，我们已经准备好输入脚本，在运行时实例化游戏中的预设。双击我们刚刚在 IDE 中创建的新的 `Instantiate_GameObjects` 脚本文件，并输入清单 8-1 中的代码。

```
清单 8-1 Instantiate_GameObjects 脚本
```

```markdown
# Instantiate_GameObjects 脚本

```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Instantiate_GameObjects : MonoBehaviour
{
    public GameObject bowlingBallPrefab;    //Used to store the bowling ball prefab and create an object based on that.
    public GameObject bowlingPinPrefab;     //Used to store the bowling pin prefab and create an object based on that.

    public Transform terrain; //Here just to easily double check if we are finding the correct plane object.

    public bool once = false;

    // Update is called once per frame
    void LateUpdate()
    {
        //Look for a plane with the tag "Terrain" that will be generated based off another script and a prefab attached to it.
        terrain = GameObject.FindWithTag("Terrain").transform;
        if (once && (terrain != null))
        {

            once = false;
            InstantiateGameObjects(terrain.position);
        }
    }

    //Create a Bowling Ball and Pin Rack slightly above the plane/terrain/bowling lane.
    //Called from the ARGeneratePlane script, so that immediately after the plane is created, the game objects are too with minimal resource usage.

    public void InstantiateGameObjects(Vector3 plane)
    {
        once = false;

        plane.y += 0.5f;   //Make sure that the objects appear above the plane.

        //Make sure the the objects appear towards the middle of the plane.
        if(plane.x >= 0)
        {
            plane.x += 2;
        }
        else
        {
            plane.x += -2;

        }

        Instantiate(bowlingBallPrefab, plane, Quaternion.identity);  //Create the Pin Rack

    }
} 
```

## 从场景中禁用游戏对象

以防你不确定如何禁用游戏对象，在层级中选择平面(t)游戏对象，在检查器中，通过单击游戏对象名称旁边的复选框取消选择它(图 8-9 )。

![img/460089_1_En_8_Fig9_HTML.jpg](img/460089_1_En_8_Fig9_HTML.jpg)

**图 8-9** 禁用的游戏对象

## 创建游戏管理器

我们现在要创建一个游戏管理器。游戏管理器是保存评分系统、音频管理器等资产的好地方，也是包含我们创建的 `Instantiate_GameObjects` 脚本的好地方。

在层级中，创建一个空的游戏对象，并将其命名为 `GameManager`。从项目视图的脚本文件夹中，将 `Instantiate_GameObjects` 脚本拖到这个游戏对象上(图 8-10 )。

![img/460089_1_En_8_Fig10_HTML.jpg](img/460089_1_En_8_Fig10_HTML.jpg)

**图 8-10** 带有 `Instantiate_GameObjects` 脚本的游戏管理器

在图 8-10 中，我已经将保龄球和保龄球瓶预设添加到游戏管理器中。

## FindWithTag

敏锐的读者会注意到，在我们的 `Instantiate_GameObjects` 脚本中，我们引用了 `FindWithTag` 函数。我们需要更新我们创建的飞机游戏对象来添加这个标签。

在层次结构中，选择创建的平面游戏对象，在检查器中，选择标签属性的下拉菜单并选择标签地形(图 8-11 )。

![img/460089_1_En_8_Fig11_HTML.jpg](img/460089_1_En_8_Fig11_HTML.jpg)

**图 8-11** 为创建的飞机游戏对象选择地形标签

由于我们不再使用点击测试组件，我们可以禁用它(图 8-12 )。

![img/460089_1_En_8_Fig12_HTML.jpg](img/460089_1_En_8_Fig12_HTML.jpg)

**图 8-12** 创建的飞机游戏对象设置

对于我们的游戏，我们真的不需要点云，所以我也要从场景中禁用它们。

现在是拯救我们游戏的好时机。

## 测试

在游戏开发(和应用开发)的世界里，我们无法避免测试和再测试。然而，这一次，我将构建并尝试在我的设备上运行我的精彩游戏。我们需要做的第一件事是禁用场景中的 `ARKitRemote` 游戏对象。我还不打算删除它，因为我觉得我们可能有更多的测试和开发要做。

在层次中，选择 `ARKitRemote` 游戏对象并取消选择。

现在是拯救我们游戏的好时机。我已经决定对我的场景文件名使用版本控制。这样，如果出现任何问题，我可以回到正常工作的场景。因此，从菜单中，我选择了文件➤另存为，我选择调用我的场景文件名为 fugubowlar 测试，我保存在场景文件夹中。

现在从主菜单中，选择构建设置。确保您选择了当前场景，并在播放器设置中更改版本号。

现在选择构建并运行。

嗯，成功了。现在，我们可以移除所有不使用的游戏对象和组件，并再次进行测试。如果不起作用，请检查您的设置，然后重试。这对我来说很有效，我承认，这离一个完全成熟的可发行游戏还很远，但这是一个很好的起点。

### 最后的话

在前面的章节中，我指出我将在 Unity AR 视频脚本中的透明材质设置的属性框中解释 YUV 材质的作用。YUV 材质是一种着色器，它用真实世界的视频填充背景缓冲区。在这种情况下，我们使用着色器将摄像机中的真实视频“投影”到游戏中。YUV 是一种颜色编码系统，通常用作彩色图像管道的一部分。它将人类感知考虑在内，对彩色图像或视频进行编码。关于 YUV 颜色编码系统的详细解释，这里有一个非常好的解释: [`https://docs.microsoft.com/en-us/windows/desktop/medfound/about-yuv-video`](https://docs.microsoft.com/en-us/windows/desktop/medfound/about-yuv-video) 。

游戏开发比我们在这本书里讨论的要多得多。下一步将是添加一个用户界面，当完全完善后，我们可能想在资产商店上发布我们的游戏。资产商店上已经有许多关于出版的好书和教程(例如: [`https://unity3d.com/learn/tutorials/topics/mobile-touch/how-submit-ios-app-store-overview`](https://unity3d.com/learn/tutorials/topics/mobile-touch/how-submit-ios-app-store-overview) ，或者 [`https://developer.apple.com/app-store/resources/`](https://developer.apple.com/app-store/resources/) )。我建议你查看这些资源，并希望你在发布你的 AR 游戏时让我知道。Ganbatte kudasai(好运)！

### 摘要

在这一章中，我们将两个游戏对象转换成了预设。然后我们创建并更新了保龄球预制品。然后我们添加了一个脚本来实例化 `GameManager` 脚本，它将在运行时将这些预置添加到游戏中。
```