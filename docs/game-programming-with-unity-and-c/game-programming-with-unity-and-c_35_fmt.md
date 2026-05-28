# 31. 建造与出售

UI 就位后，是时候为其连接功能了，让玩家能够建造和出售塔。这将教会我们如何处理 UI 事件以响应按钮点击。我们还将学习如何使用一种基本的新类型——字典，它对于存储和检索已建造的塔来说将是一个救星。

## 事件

与用户有某种交互的 UI 元素会在检视面板中暴露事件字段，例如按钮有一个`OnClick`事件，在按钮被点击时触发。这些字段允许我们将功能附加到事件上，以便在事件发生时执行某些操作。

我们可以为单个 UI 元素的单个事件添加任意数量的`动作`。我们添加的每个动作首先会要求我们引用一个想要与之交互的目标对象。然后，会出现一个下拉字段，让我们指向该对象上的某个成员：一个变量或一个方法。

如果我们将一个游戏对象拖放到此字段上，我们可以访问其附加的任何组件或游戏对象本身的成员。例如，如果我们将玩家摄像机游戏对象拖放到该字段上，我们可以访问`GameObject`类型以及`Transform`和`Player`脚本中的成员。

接下来发生什么取决于我们在引用的对象中指向的内容：

*   **如果我们指向一个变量**，会弹出一个字段，让我们设置该变量的值。当事件发生时，变量值会被设置为我们放入该字段的任何值。一个主要的限制是，我们不能指向自己的脚本变量——只能指向内置 Unity 类型的成员，比如游戏对象的名称或`Transform`的父对象。

*   **如果我们指向一个方法**，它必须是一个公共方法，且参数不超过一个，并且参数必须是可序列化的类型——例如基本值类型、脚本或内置组件。如果该方法声明了一个参数，我们会得到一个字段来设置参数值。当事件发生时，该方法会被调用，并使用我们在字段中提供的参数值。

    因此，如果我们声明一个接受单个参数并将变量设置为该参数值的公共方法，我们*可以*设置自己的脚本变量。虽然不如直接设置变量方便，但它是可行的。

当需要实现按钮功能时，我们将使用这些动作从脚本中调用方法。我们将在每个建造按钮的`OnClick`事件中赋予动作，以调用设置相应塔预制体进行建造的方法，并为我们提供对按钮的引用，以便在选中和取消选中时来回更改其颜色。

当我们的脚本准备好建造一个塔时，它可以使用该塔预制体变量来确定要实例化哪个塔，并且由于它是一个塔，它将有一个`goldCost`变量，我们可以用它来确定玩家是否有足够的钱来建造它。

## 设置

当我们在舞台上放置炮塔时，我们会始终将其 Y 轴位置保持在 0，而 X 和 Z 轴的值则设为 10 的倍数（例如 10、20、30 等，也包括负值）。一个炮塔的宽度和长度均为 10 个单位，因此我们只允许玩家按照炮塔尺寸的增量来放置它们。最终，这就像一个炮塔网格，每个网格单元中同时只能存在一个炮塔。不过，要让玩家在舞台上放置炮塔，我们需要允许他们通过点击来指定放置位置。

为此，我们将探索一些新的方法和概念。我们将学习如何执行`射线投射`。这是一种物理方法，其原理是向场景中“发射一条射线”，以检测它是否与任何碰撞体相交。你需要定义射线的起点、方向以及总射程。如果射线击中了任何物体，该方法将返回关于被击中物体的信息。

为了获取玩家鼠标光标在舞台上悬停的点，我们可以从鼠标光标位置发射一条射线，射向舞台。方便的是，Unity 的`Camera`组件内置了一个方法，可以将屏幕上的一个点转换为一个`Ray`实例。`Ray`是一种存储射线起点和方向的数据类型，我们可以将其作为参数传递给射线投射方法。

让我们开始吧。首先，我们要给玩家一个指示，显示他们的鼠标光标在舞台上的悬停位置。为此，我们将从鼠标位置进行射线投射，获取射线与舞台的交点，然后将一个“高亮器”对象放置在该位置。但我们不想仅仅向玩家显示他们点击到的舞台上的精确点。我们希望它符合 10 的倍数，以向玩家展示炮塔将被放置的网格模式。

首先，我们将高亮器制作成一个与炮塔大小相同的薄立方体：

*   创建一个**没有父对象**的立方体。将其命名为`Highlighter`。

*   将其缩放设置为 (10, .4, 10)。

*   将其层级设置为`Ignore Raycast`，这样当尝试用射线检测舞台时，我们就不会误击中高亮器。

*   创建一个名为`Highlighter`的材质，并为该立方体赋予一个十六进制值为 FFFFFF 的颜色——纯白色。我们还要让它稍微透明一点。在颜色选择器中设置十六进制值后，还要将颜色选择器上方的`A`（alpha，即透明度）字段（就在十六进制字段上方）更改为 60。颜色设置就完成了，但我们还需要将 Inspector 中材质设置最顶部的`Rendering Mode`字段更改为`Transparent`。如果你将`Rendering Mode`保留为默认的`Opaque`设置，alpha 值将被忽略，对象将始终是完全不透明的。

*   默认情况下，**停用**`Highlighter`游戏对象。

这个立方体现在在 X 轴和 Z 轴上的尺寸与炮塔相同，因此我们只需要编写脚本，使其在舞台上定位到鼠标光标下方，并始终将其 X 和 Z 位置吸附到 10 的倍数上。

我们将保留处理摄像机移动的`Player`脚本，并创建一个名为“Game”的新脚本来处理游戏状态、敌人生成以及类似的一般游戏机制。

那么，继续创建`Game`脚本，创建一个同样名为`Game`的空游戏对象，并将该脚本的一个实例附加到它上面。

让我们开始编写`Game`脚本：

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using TMPro;
public class Game : MonoBehaviour
{
    private enum Mode
    {
        Build,
        Play
    }
    private Mode mode = Mode.Build;
    [Header("Build Mode")]
    [Tooltip("当前金币。在 Inspector 中设置以定义初始金币。")]
    public int gold = 50;
    [Tooltip("高亮器射线投射的层级遮罩。应包含舞台的层级。")]
    public LayerMask stageLayerMask;
    [Tooltip("对 Highlighter 游戏对象 Transform 的引用。")]
    public Transform highlighter;
    [Tooltip("对炮塔出售面板的引用。")]
    public RectTransform towerSellingPanel;
    [Tooltip("对炮塔出售面板中退款文本 Text 组件的引用。")]
    public TextMeshProUGUI sellRefundText;
    [Tooltip("对 UI 左下角当前金币文本 Text 组件的引用。")]
    public TextMeshProUGUI currentGoldText;
    [Tooltip("应用于选中的建造按钮的颜色。")]
    public Color selectedBuildButtonColor = new Color(.2f, .8f, .2f);
    // 上一帧的鼠标位置。
    private Vector3 lastMousePosition;
    // 上次检查时的当前金币数。
    private int goldLastFrame;
    // 如果光标当前在舞台上则为 true，否则为 false。
    private bool cursorIsOverStage = false;
    // 对由建造按钮选中的炮塔预制体的引用。
    private Tower towerPrefabToBuild = null;
    // 对当前选中的建造按钮 Image 组件的引用。
    private Image selectedBuildButtonImage = null;
    // 当前选中的炮塔实例（如果有）。
    private Tower selectedTower = null;
}
```

首先，脚本顶部有两个额外的“using”语句：`UnityEngine.UI`，这是内置 UI 组件的声明位置；以及`TMPro`，它是 Text Mesh Pro 的缩写，为我们提供了下面变量中要使用的一种类型：`TextMeshProUGUI`。这是用于绘制按钮和面板文本的 TextMeshPro 组件的类型名称。我们需要引用该组件，以便通过代码更改玩家当前金币的文本以及炮塔出售面板的退款文本，后者会告知玩家如果同意出售炮塔将获得多少金币。

在脚本类的最开始，我们有一个简单的枚举来跟踪当前是游玩模式还是建造模式，并将其存储在`mode`变量中——初始设置为建造模式，以便玩家在游戏开始时可以布置他们的第一批炮塔。

然后是我们的变量。让我们逐一介绍它们以及我们计划如何使用它们：

*   `gold` – 当前金币将由 `Game` 脚本处理，因为它也处理建造和出售。

*   `stageLayerMask` – `LayerMask` 是我们之前未使用过的 Unity 内置类型。它类似于我们所有碰撞层（在项目设置中定义）的集合，允许我们单独勾选或取消勾选每个层。我们将把它传递给射线投射调用，以定义射线应该与哪些层碰撞（已勾选的层）以及应该忽略哪些层。在 Inspector 中，层级遮罩字段显示为一个下拉列表，列出了所有层级，每个层级都可以点击以切换其开启或关闭状态。

*   `highlighter` – 对高亮器 Transform 的引用，我们将用它来定位高亮器。我们还会通过它来获取游戏对象，以便在鼠标未悬停在舞台上时停用高亮器，防止鼠标移远后高亮器挂在舞台边缘。

*   `towerSellingPanel` – 对炮塔出售面板 RectTransform 的引用。我们将用它来持续将面板定位在选中的炮塔上方。

*   `sellRefundText` – 如前所述，这是炮塔出售面板中退款文本的 TextMeshPro 组件。它会显示“售价 XX 金币”，但我们会更改“XX”以匹配炮塔出售时给予的金币数量。

*   `currentGoldText` – 与 `sellRefundText` 类似，我们使用此变量在左下角设置玩家当前金币的指示器。

*   `selectedBuildButtonColor` – 应用于已选中的建造按钮的颜色，用于将其与当前选中的按钮区分开来。我们使用 `Color` 构造函数将其初始化为默认值：20% 红色、80% 绿色和 20% 蓝色。但由于它是一个公共变量，如果需要，我们可以在 Inspector 中更改它。

*   `lastMousePosition` – 我们在此处跟踪每一帧的鼠标位置。通过比较上一帧的鼠标位置与当前鼠标位置，我们可以判断鼠标在本帧是否移动过。只有当鼠标移动时，我们才会执行射线投射，以节省不必要的处理开销。

*   `goldLastFrame` – 我们还跟踪上一帧拥有的金币数量，用于检测何时需要更新 `currentGoldText`。

*   `cursorIsOverStage` – 如果射线投射未能找到舞台，我们会将此变量设为 `false`，并停用高亮器使其不再显示。一旦射线投射再次找到舞台，我们会重新激活高亮器，并将此变量设回 `true`。

*   `towerPrefabToBuild` – 指向我们想要建造的塔楼预制体的指针。此变量将由一个方法设置，该方法将关联到我们建造按钮的 `OnClick` 事件，使按钮将此变量设置为与该建造按钮关联的塔楼预制体。如果此变量不为 `null`，则表示已选中一个建造按钮，点击舞台将尝试建造此塔楼。如果为 `null`，则表示未选中任何建造按钮。

*   `selectedBuildButtonImage` – 指向当前选中的建造按钮的 `Image` 组件的指针。同样，这也是由我们将要设置的 `OnClick` 事件来赋值的。我们将使用它来更改选中建造按钮的颜色，以区别于其他按钮。

*   `selectedTower` – 当前选中的塔楼实例。当塔楼出售面板的“出售”按钮被点击时，此实例将被出售。如果为 `null`，则表示没有选中的塔楼。

添加完代码并保存脚本后，请继续在 Inspector 中设置引用。完成后，Inspector 中 `Game` 脚本的“建造模式”变量应如图 31-1 所示。

![](img/486227_2_En_31_Fig1_HTML.jpg)

游戏脚本窗口的截图，显示了建造模式下的 6 个设置。舞台层遮罩为默认值。高亮器变换、塔楼出售面板矩形变换、使用 Text Mesh Pro U G U I 的出售退款文本、使用 Text Mesh Pro U G U I 的当前金币文本以及建造按钮颜色均已选中。

图 31-1

设置完所有引用后，Inspector 中 `Game` 脚本的建造模式设置

请注意，对于“舞台层遮罩”，我们取消了除“默认”层之外的所有层的勾选，而“默认”层正是我们舞台所在的层。**这一点很重要！** 默认情况下，层遮罩会设置为“无”设置。这将导致你的射线投射无法与任何物体碰撞，并且很可能让你抓狂地找不到原因，因为它甚至不会抛出错误。

除此之外，这些引用指向的是以变量本身命名的游戏对象中的组件，因此只需按名称将层级视图中的游戏对象拖放到对应的变量字段中即可。

## 建造模式逻辑

让我们声明一个单独的方法来处理所有建造模式逻辑。我们将把它拆分成后续要声明的几个方法。我们将在 `Update` 方法中调用此方法以执行建造模式逻辑，但仅在当前“模式”为 `Mode.BuildMode` 时调用。

在 `Game` 脚本变量定义下方添加此代码：

```
void BuildModeLogic()
{
    PositionHighlighter();
    PositionSellPanel();
    UpdateCurrentGold();
    //如果鼠标左键在光标位于舞台上时被点击：
    if (cursorIsOverStage && Input.GetMouseButtonDown(0))
    {
        OnStageClicked();
    }
    //如果按下了 Escape 键：
    if (Input.GetKeyDown(KeyCode.Escape))
    {
        DeselectTower();
        DeselectBuildButton();
    }
}

void Update()
{
    //如果我们处于建造模式，则运行建造模式逻辑：
    if (mode == Mode.Build)
        BuildModeLogic();
}
```

这向我们展示了建造模式逻辑的高级概览：

*   `PositionHighlighter` 将从鼠标光标向舞台发射射线。如果射线击中舞台，我们将更新高亮器的位置并确保其处于激活状态（可见）。如果未击中舞台，我们将停用高亮器。

*   `PositionSellPanel` 将重新定位塔楼出售面板，使其位于当前选中塔楼的屏幕位置（如果当前有选中的塔楼）。这样，即使玩家摄像机移动，面板也能保持在选中塔楼的上方。

*   `UpdateCurrentGold` 将更新左下角金币指示器的文本，使其与玩家当前拥有的金币数量一致。

*   `OnStageClicked` 将在舞台被点击时调用。我们使用声明的 `cursorIsOverStage` 布尔变量，仅在光标实际悬停在舞台上时才调用此方法——该变量在 `PositionHighlighter` 方法（执行射线投射的地方）中设置。

*   `DeselectTower` 清除选中的塔楼并停用（隐藏）塔楼出售面板。

*   `DeselectBuildButton` 清除选中的塔楼预制体，并将选中建造按钮的颜色恢复为其正常状态。

让我们开始逐个声明这些方法。首先，也是最重要的，让我们定位高亮器并学习如何执行射线投射。我将把接下来所有这些方法声明在 `BuildModeLogic` 方法之上：

```
void PositionHighlighter()
{
    //如果本帧的鼠标位置与上一帧不同：
    if (Input.mousePosition != lastMousePosition)
    {
        //从摄像机处获取鼠标位置发出的射线：
        Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
        RaycastHit hit; //被击中物体的信息将存储在此处
        //使用我们的层遮罩发射射线并检查是否击中了任何物体：
        if (Physics.Raycast(ray, out hit, Mathf.Infinity, stageLayerMask.value))
        {
            //如果确实击中了物体，使用 hit.point 获取击中位置：
            Vector3 point = hit.point;
            //将 X 和 Z 值四舍五入到 10 的倍数：
            point.x = Mathf.Round(hit.point.x * .1f) * 10;
            point.z = Mathf.Round(hit.point.z * .1f) * 10;
            //将 Z 值限制在 -80 到 80 之间，以防止超出舞台边缘：
            point.z = Mathf.Clamp(point.z, -80, 80);
            //确保 Y 值始终为 .2，即高亮器高度的一半：
            point.y = .2f;
            //确保高亮器处于激活状态（可见）并设置其位置：
            highlighter.position = point;
            highlighter.gameObject.SetActive(true);
            cursorIsOverStage = true;
        }
        else //如果射线没有击中任何物体，
        {
            //... 将 cursorIsOverStage 标记为 false：
            cursorIsOverStage = false;
            //停用高亮器游戏对象，使其不再显示：
            highlighter.gameObject.SetActive(false);
        }
    }
    //确保我们跟踪本帧的鼠标位置：
    lastMousePosition = Input.mousePosition;
}
```

只有当本帧的鼠标位置与上一帧不同时，我们才执行射线投射。在该方法的最后，我们将`lastMousePosition`设置为其当前位置，以便为下一帧做好准备。这仅仅是为了避免不必要的射线投射，从而节省处理能力。

我们声明一个`Ray`变量。为了获取场景中标记为`"MainCamera"`的摄像机，我们引用`"Camera.main"`。场景默认包含的摄像机会带有此标签，但如果没有，则应在 Inspector（检视面板）中设置，该标签位于 Player Camera 名称字段正下方、Layer 字段左侧，如图 31-2 所示。

![](img/486227_2_En_31_Fig2_HTML.jpg)

一张 Inspector 窗口的截图，显示了 Player Camera 的设置。静态复选框未勾选。从标签下拉菜单中选择了 Main Camera。选择了默认层级。

图 31-2

Player Camera 游戏对象 Inspector 顶部的标签字段

使用`"Camera.main"`成员可以让我们轻松地即时获取此`Camera`组件。我们调用的`Camera`方法`ScreenPointToRay`会返回一个新的`Ray`实例，该实例模拟一条从摄像机射出、起始于特定屏幕位置的光线。我们提供的参数是想要使用的屏幕位置。这样我们就得到了一条从鼠标位置开始、从摄像机射出的光线。

之后，我们声明另一个局部变量：一个名为`"hit"`的`RaycastHit`。接着我们调用`"Physics.Raycast"`，如你所见，我们将`"hit"`作为参数传入，但在它前面使用了一个新关键字：`"out"`。

方法中的参数可以声明为`"out"`参数，这意味着该值以引用方式传入，因此对它所做任何修改都会反映到我们的变量中。

要理解这意味着什么，你需要认识到`值类型`和`引用类型`之间的区别。

`引用类型`是通过声明一个`class`（类）来创建的。当我们引用一个类的实例时，我们指向的是该类型的单个实例。一个变量和一个参数会指向同一个实例，对其中任何一个所做的修改都会自动影响另一个——因为，再次强调，它们都指向完全相同的数据。如果你创建一个类实例并将其存储在变量 A 中，然后创建许多其他变量都引用变量 A，那么所有变量都指向同一个类实例。改变其中一个，就等于改变了所有。

`值类型`是通过声明一个`struct`（结构体，structure 的简称）来创建的，它类似于类，但在传递时（以及其他方面）处理方式不同。每当引用一个结构体时，例如在赋值变量或将变量作为参数传递给方法调用时，结构体会被复制并生成一个新实例。如果你创建一个结构体实例并将其存储在变量 A 中，然后创建许多其他变量都引用变量 A；每个变量都会存储自己的结构体实例。每次赋值都会复制该结构体。改变其中一个变量只会改变*那个*变量，这与类不同。

这种区别可能你之前并未过多思考，因为它感觉像是内在的，但结构体类型最明显的例子是`string`、`float`、`int`和`bool`，这些类型从我们编程之旅开始就一直在大量使用。

如果我们声明一个`int`变量并为其赋值，然后将其作为参数传递给一个方法调用，那么该方法内对该参数所做的任何更改都不会影响我们的变量，对吧？例如：

```
void ChangeNumber(int number)
{
    number += 5;
}
int someNumber = 5;
ChangeNumber(someNumber);
Debug.Log(someNumber); //仍然输出 5。
```

这是因为`int`是值类型。它是一个结构体，而不是类。当你将`"someNumber"`变量作为参数传递时，实际上是在创建它的一个副本，并将该副本传入方法调用，因此方法对参数所做的任何更改都不会反映到我们的变量上。它们不指向相同的数据。

标记为`"out"`的参数是一种绕过此问题的方法。`RaycastHit`是一个结构体，因此它作为值类型传递。但`Raycast`方法将`RaycastHit`参数声明为`"out"`，因此方法内对其所做的任何更改都会影响我们传入的相同数据。我们的变量和参数都会指向同一个实例，就像它是一个类而不是结构体一样。如果`Raycast`方法检测到碰撞，它就可以用我们可以通过变量访问的信息来填充`RaycastHit`。

这种方式之所以有效，并不仅仅是因为*我们*在`Raycast`调用中放置了`"out"`关键字。相反，是`Raycast`方法在其声明中放置了`"out"`关键字。我们只是也必须将其放在那里——这有点像确认我们知道它是一个`"out"`参数。

解决了这个问题之后，我们传递给`"Physics.Raycast"`调用的参数顺序如下：

*   要投射的`Ray`（光线）

*   用于填充碰撞信息的`"out"` `RaycastHit`（如果发生碰撞）

*   投射光线的最大**距离**，我们传入`"Mathf.Infinity"`

*   要使用的**层级遮罩**值

当你像这样将层级遮罩传递给一个方法时，它通常不会要求你提供`LayerMask`实例本身。它要求的是一个`int`值。要获取这个值，只需引用`LayerMask`的`"value"`成员，它就会在幕后施展魔法。

你可以使用多种不同类型的参数调用`"Physics.Raycast"`——它有超过 10 个重载。我们之前提到过重载，但回顾一下，重载是接受不同参数集的方法的独立实现。你可以声明多个同名方法，但每个方法有不同的参数——这些就是重载，每个重载都使用自己声明的一组参数来实现。借助`Raycast`方法提供的重载，我们可以省略`"hit"`，可以用其单独组件（起点和方向）替换`Ray`，以及其他类似的特例情况。然而，我们正在使用的重载提供了我们所需的所有控制。

`Raycast`方法被包裹在一个`"if"`语句中，因为如果它碰撞到某物则返回`true`，否则返回`false`。利用这一点，我们可以做出相应反应：如果光线没有击中舞台，我们就停用高亮器并将`"cursorIsOverStage"`设置为`false`。如果它确实击中了舞台，我们就使用`"hit"`中唯一需要关注的成员：`"point"`。这是光线在碰撞器（舞台）上击中的位置。

我们使用一些数学运算将数值四舍五入到 10 的倍数。这个公式并不复杂：我们先将值乘以 0.1f，这样，例如，值 14 就变成了 1.4。然后我们对这个值进行四舍五入，取最接近的整数——所以 1.4 会变成 1。之后，我们只需乘以 10 将其缩放回来。因此，14 变成 1.4，然后四舍五入为 1，再变回 10。我们对两个轴都这样做，但 Z 轴随后会被限制在 -80 到 80 之间。这可以防止玩家在舞台底部两行和顶部两行放置塔楼，从而为生成点和泄漏点预留一些空间，并防止玩家直接在生成点/泄漏点上方建造。

我们将 Y 值设置为 0.2，这是我们高亮器立方体高度的一半。这使其能够很好地与舞台齐平。

### 应用高亮器

在执行完数学运算并设置好位置后，我们当然不能忘记将其实际应用到高亮器游戏对象上。我们还要确保高亮器处于激活状态，并且 `cursorIsOverStage` 被设置为 `true`。

这为我们提供了所需功能的一小部分。要让我们的建造模式按预期工作，还有很多事情要做——但既然我们刚刚攻克了光线投射并设置了一个功能片段，那就让我们看看它的实际效果吧。

### 声明占位方法

我们在 `BuildModeLogic` 中调用了另外五个方法，但尚未声明它们，因此只需为它们声明基本的空方法作为占位符，让编译器安静下来，以便我们运行游戏。暂时将这些方法放在 `PositionHighlighter` 方法下方，稍后我们会用正确的方法替换它们：

```
void PositionSellPanel(){}
void UpdateCurrentGold(){}
void OnStageClicked(){}
void DeselectTower(){}
void DeselectBuildButton(){}
```

保存脚本并尝试运行游戏。你会注意到，当你移动鼠标时，高亮器会跳转到相应位置，并且只有当鼠标越过高亮器的任何边缘时才会移动。

## 字典

我们继续。为了存储已建造的炮塔，我们将使用一种新的集合类型——不是 `List` 或数组，而是**字典**。这是一种非常有用的集合类型，它不通过索引存储项目，而是通过“键”来存储。`List` 只接受一个泛型类型，即存储在 `List` 中的类型，而字典在声明时需要接受两个泛型类型：**键**类型和**值**类型。

键用于标识存储在字典中的值（项目）。每当你想在字典中存储一个项目或从字典中获取一个项目时，你都需要提供一个键。与数组和 `List` 中提供 `int` 索引不同，我们提供一个键类型的实例，并返回关联的值。如果字典中没有该键对应的值，则会报错。

简而言之，键是我们标识值的方式。字典中的每个项目都与一个键配对，每个键只有一个值。如果你为一个已有不同值的键分配新值，旧值将被覆盖。同一个键在字典中不能出现多次。

在我们的案例中，键是炮塔位置的 `Vector3`，值是炮塔脚本实例本身。让我们在 **Game** 脚本的其他私有变量下方声明这个字典：

```
//通过位置存储炮塔实例的字典
private Dictionary<Vector3, Tower> towers = new Dictionary<Vector3, Tower>();
```

“<”和“>”括号之间提供的第一个泛型类型是键。第二个类型 `Tower` 是值。这意味着我们通过炮塔在舞台上的 `Vector3` 位置来存储炮塔实例。每当我们添加一个炮塔时，它的键就是“`Tower.transform.position`”。

这对我们来说非常完美，因为我们知道同一时间同一位置只会有一个炮塔——毕竟我们不打算允许用户将炮塔建造在彼此内部。这也意味着，要获取某个位置的炮塔实例，我们只需将该位置作为键传递给字典即可。如果那里存在炮塔，我们就能获取到它。而且，由于我们将高亮器的位置精确四舍五入到 10 的倍数——这正是我们在定位炮塔时要做的事情——我们可以使用它的位置来获取该位置的炮塔（如果有的话）。

从字典中获取和设置值是通过**索引**完成的，就像数组和 `List` 一样，使用 **[]** 语法。不过，我们放入的不是索引，而是键。当然，键必须与我们在创建字典时为键声明的泛型类型匹配，否则会出现编译器错误。

这意味着，如果我们想获取高亮器位置的炮塔，只需输入：

```
towers[highlighter.position]
```

要在建造时在某个位置设置炮塔实例，我们可以输入：

```
towers[somePosition] = someTower;
```

但在允许用户建造之前，我们需要知道该位置是否已存在炮塔。为此，字典提供了 **ContainsKey** 方法。该方法接受一个键，如果存在关联的值则返回 `true`，否则返回 `false`。

要检查 `Vector3` “`somePosition`” 处是否存在炮塔，我们只需这样做：

```
//检查炮塔是否存在：
if (towers.ContainsKey(somePosition))
{
    //如果存在，我们可以安全地获取它：
    var tower = towers[somePosition];
}
```

### 实现 OnStageClicked 方法

但理论已经足够——让我们直接使用字典来看看它的实际效果。我们将实现 `OnStageClicked` 方法，该方法已在“`cursorIsOverStage`”为 `true` 时用户左键单击时被调用。

在这个方法中，我们根据当前是否选中了建造按钮来执行不同的操作。

如果选中了建造按钮，点击舞台应尝试建造炮塔，前提是我们有足够的资金。

如果未选中任何建造按钮，那么点击舞台将选中光标下的防御塔（如果有的话）。稍后，我们会将“出售防御塔面板”定位到选中的防御塔上方，但目前我们只需要设置“`selectedTower`”，确保“出售防御塔面板”处于激活状态（从而可见），并重置退款文本以显示正确的金币数量。

请记住，我们之前声明了那五个空方法，这样编译器就不会因为我们调用未声明的方法而报错。`OnStageClicked` 就是其中之一，所以请务必将空方法声明替换为以下内容；否则，我们会有两个同名方法（这可不妙）：

```csharp
void OnStageClicked()
{
    //如果选中了一个建造按钮：
    if (towerPrefabToBuild != null)
    {
        //如果该位置没有防御塔，并且我们有足够的金币来建造选中的防御塔：
        if (!towers.ContainsKey(highlighter.position) && gold >= towerPrefabToBuild.goldCost)
        {
            BuildTower(towerPrefabToBuild, highlighter.position);
        }
    }
    //如果未选中任何建造按钮：
    else
    {
        //检查当前高亮位置是否有防御塔：
        if (towers.ContainsKey(highlighter.position))
        {
            //将选中的防御塔设为此塔：
            selectedTower = towers[highlighter.position];
            //更新退款文本：
            sellRefundText.text = "for " + Mathf.CeilToInt(selectedTower.goldCost * selectedTower.refundFactor) + " gold";
            //确保出售防御塔的 UI 面板处于激活状态以显示：
            towerSellingPanel.gameObject.SetActive(true);
        }
    }
}
```

`BuildTower` 方法是一个新方法，我们稍后会声明它。它接收要建造的防御塔预制体和建造位置作为参数，并执行你所期望的操作——实例化防御塔实例并将其放置在指定位置。

由于我们不处理金币的小数部分，因此在计算退款金额时，我们调用了 **`Mathf.CeilToInt`**。术语“Ceil”是 *ceiling*（天花板）的缩写，意思就是“向上取整”。即使只有一点点小数部分，它也会被向上取整——例如，`2.004f` 会变成 `3`。方法名中的“ToInt”表示我们希望返回时将浮点数转换为整数。还有一个替代方法是“`Mathf.Ceil`”，它同样向上取整，但返回的是浮点数。此外还有“`Mathf.FloorToInt`”，它会向下取整——但我们会善待玩家，如果有小数部分，就多给他们一枚金币。

在选择防御塔时，我们会将“`sellRefundText`”更改为显示“for […] gold”，其中 […] 是防御塔的金币成本乘以其退款系数，该系数决定了出售时能拿回的金币百分比。

### 实现 BuildTower 方法

让我们声明 `BuildTower` 方法，让编译器不再抱怨。我会把它放在 `OnStageClicked` 方法的正下方：

```csharp
void BuildTower(Tower prefab, Vector3 position)
{
    //在指定位置实例化防御塔，并将其放入字典中：
    towers[position] = Instantiate(prefab, position, Quaternion.identity);
    //减少玩家金币：
    gold -= towerPrefabToBuild.goldCost;
    //更新迷宫路径：
    UpdateEnemyPath();
}
```

这里我们看到对“`towers`”字典中一个值的赋值。我们使用位置作为键，并分配一个防御塔引用作为值，为此我们实例化了一个新的预制体实例。你不需要调用方法来向字典添加元素——只需使用索引器进行赋值，无论该键是否已存在于字典中，值都会被分配给该键。

我们从当前金币中减去建造费用，然后调用一个名为 `UpdateEnemyPath` 的方法。我们将在后面声明该方法，并在下一章中实现它，届时我们将开始处理生成敌人和寻路逻辑。我们在这里调用它，是为了更新敌人穿越迷宫所走的路径——毕竟，每当放置（或出售）一座新防御塔时，路径可能会改变为更优的路线。

## 点击事件方法

尽管有了这些代码，我们仍然无法建造防御塔。我们需要声明当建造按钮被点击时要调用的方法，然后必须将这些方法连接到各个建造按钮的 `OnClick` 事件上。

正如我们在本章开头所确立的，任何具有单个可序列化类型参数或没有参数的公共方法，都可以通过 UI 事件来调用。当建造按钮被点击时，我们需要做两件事：设置选中的按钮的 `Image` 组件，以便我们可以更改其颜色，并设置“towerPrefabToBuild”。由于我们不能在单个方法调用中使用两个参数，因此我们必须将功能拆分为两个独立的方法，放在 `BuildTower` 方法下方：

```csharp
public void OnBuildButtonClicked(Tower associatedTower)
{
    //设置要建造的预制体：
    towerPrefabToBuild = associatedTower;
    //清除选中的防御塔（如果有的话）：
    DeselectTower();
}

public void SetSelectedBuildButton(Image clickedButtonImage)
{
    //如果已经有一个选中的建造按钮，确保其颜色被重置：
    if (selectedBuildButtonImage != null)
        selectedBuildButtonImage.color = Color.white;
    //保存被点击按钮的引用：
    selectedBuildButtonImage = clickedButtonImage;
    //设置被点击按钮的颜色：
    clickedButtonImage.color = selectedBuildButtonColor;
}
```

为了确保当我们点击建造按钮时，“出售防御塔面板”消失并且选中的防御塔被清除，我们运行了 `DeselectTower`，它目前只是一个空的方法占位符，但我们很快就会实现它。

我们还存储了被点击建造按钮的 `Image` 组件。这个 `Image` 组件有自己的“color”字段，它与 `Button` 组件中存在的各种颜色字段协同工作。默认情况下，`Image` 颜色是白色，这不会影响按钮的颜色。按钮定义的颜色是什么，它就会显示什么。但是通过设置这个颜色，我们可以将 `Image` 颜色与 `Button` 颜色混合，从而提供一种简单的方法来着色，而无需设置 `Button` 组件的所有各种颜色字段，因为它有正常、高亮（表示鼠标悬停）、按下等状态的颜色。这样，当我们想要将颜色恢复为正常状态时，就不必记住要将颜色设置回什么。我们只需将 `Image` 颜色设置回白色，`Button` 颜色就会接管。

另外，在我们用新选中的图像替换当前选中的图像之前，我们还会将当前选中的图像（如果有的话）的 `Image` 颜色设置回白色。

请注意，我们将这些方法声明为 `public`。如果它们是 `private` 的，我们将无法在 `OnClick` 事件中分配它们。

为了能够访问我们的方法，我们需要编译代码，以便检测到这些方法。再次强调，我们正在尝试调用尚未声明的方法——特别是 `UpdateEnemyPath`——所以让我们将其声明为一个空方法，然后将按钮事件连接到我们的方法调用上：

```csharp
void UpdateEnemyPath(){}
```

这样，当我们保存并返回编辑器时，应该就没有错误需要处理了。

目前，我们只需要设置我们的**箭塔建造按钮**，因为我们还没有设置其他防御塔或其预制体。在层级视图中，选择**箭塔建造按钮**，它是画布中“建造按钮面板”的子对象。在检查器窗口中，转到 `Button` 组件的底部：

*   在列出 `OnClick` 事件的地方，点击右下角的小加号 (+) 图标来添加一个事件。

*   在显示“Runtime Only”的下拉字段下方，应该有一个设置为“None”的对象字段。将层级视图中的 `Game` 游戏对象（即附加了我们的 `Game` 脚本的那个）拖拽到这个字段上。

*   标题为“No Function”的字段将变为可用。点击它，你会看到 `GameObject`、`Transform` 和 `Game` 的选项。这些是 `Game` 游戏对象上我们可以通过事件进行交互的组件。

*   点击 **Game** 选项——这里指的是我们的 `Game` 脚本实例，而非同名的游戏对象。更多选项将会展开，每个选项都是我们可以交互的变量或方法。选择我们的方法 `OnBuildButtonClicked`。

*   会弹出一个与该按钮关联的塔楼预制体字段。这是 `OnBuildButtonClicked` 方法的参数。将**项目**窗口中的**箭塔**预制体拖拽到这个字段上。

*   再次点击加号，为我们创建第二个事件，并引用 `Game` 游戏对象，然后使用下拉菜单选择 **Game** ➤ `SetSelectedBuildButton` 方法。在检查器中向上滚动，将此建造按钮的 `Image` 组件拖拽到参数字段上。

完成后，`OnClick` 事件应如图 31-3 所示。

![](img/486227_2_En_31_Fig3_HTML.jpg)

`OnClick` 窗口的截图。顶部的操作为：运行时、`Game`、`Game.OnBuildButtonClicked` 和 Arrow Tower、Firing Tower。底部的操作为：运行时、`Game`、`Game.SetSelectedBuildButton` 和 Arrow Tower Button、`Image`。

图 31-3

设置了两个动作以调用 `Game` 脚本中方法的 `OnClick` 事件

最后，部分功能已经可以运行了。现在运行游戏，你应该能够点击游戏中的**箭塔**按钮，使其变为绿色，表示它已被选中。然后点击舞台，就会在高亮器所在位置建造一个箭塔实例。

然而，我们的金币还没有在 UI 的左下角面板中更新，并且按下 Escape 键也不会取消选中建造按钮，因为我们还没有实现 `DeselectBuildButton`。

让我们来实现这个方法。这也是我们之前为了不让编译器报错而声明的方法之一，但我们从未填充代码，所以请确保找到那个空的声明，而不是重新编写它：

```csharp
void DeselectBuildButton()
{
    //清空要建造的塔楼预制体（如果有的话）：
    towerPrefabToBuild = null;
    //重置选中建造按钮的颜色（如果有的话）：
    if (selectedBuildButtonImage != null)
    {
        selectedBuildButtonImage.color = Color.white;
        selectedBuildButtonImage = null;
    }
}
```

这个简短的方法已经通过我们的 `BuildModeLogic` 方法在按下 Escape 键时被调用了。它将与当前选中的建造按钮相关的变量置空，并将 `Image` 组件恢复为默认的白色，这样按钮就不再显示为选中状态。

现在让我们来实现 `UpdateCurrentGold`——同样，用以下代码替换旧的空方法：

```csharp
void UpdateCurrentGold()
{
    //如果金币自上一帧以来发生了变化，更新文本以匹配：
    if (gold != goldLastFrame)
        currentGoldText.text = gold + " gold";
    //每帧记录金币值：
    goldLastFrame = gold;
}
```

完成之后，建造一座塔楼应该会立即导致左下角金币减少。“currentGoldText”被设置为我们的“gold”变量的整数值，然后我们添加一个空格和单词“gold”，这样显示出来就是例如“50 gold”，而不仅仅是“50”。

不过，我们仍然无法出售塔楼。我们需要通过实现 `PositionSellPanel` 方法来持续定位出售面板，使其保持在所选塔楼的上方——再次提醒，我们已经有占位方法了，所以替换它：

```csharp
void PositionSellPanel()
{
    //如果存在选中的塔楼：
    if (selectedTower != null)
    {
        //将塔楼的世界位置（向前移动 8 个单位）转换为屏幕空间：
        var screenPosition = Camera.main.WorldToScreenPoint(selectedTower.transform.position + Vector3.forward * 8);
        //将位置应用到塔楼出售面板上：
        towerSellingPanel.position = screenPosition;
    }
}
```

这里，我们使用了一个新的摄像机方法：`WorldToScreenPoint`。它接受一个世界空间中的位置，并将其转换为屏幕上的一个点。我们给出的位置是所选塔楼的位置，但我们将其向前移动了 8 个单位，以便将面板放置在屏幕上塔楼的“上方”——因为塔楼向前移动相当于在舞台上向上移动，这相对于我们的摄像机来说就是向上移动。

我们已经将 `selectedTower` 变量设置为在未选中建造按钮且高亮器位于塔楼位置时点击的任何塔楼。完成此设置后，你应该能够运行游戏，点击箭塔建造按钮，点击舞台建造一座塔楼，按 Escape 键取消选中建造按钮，然后点击你建造的塔楼来选中它。面板应该会显示在塔楼上方，文本中显示正确的金币退款金额，如图 31-4 所示。

![图 31-4 显示在箭塔上方的塔楼出售面板](img/486227_2_En_31_Fig4_HTML.jpg)

游戏屏幕截图，显示箭塔的俯视图。顶部的弹出式塔楼出售面板显示“sell for 3 gold”，并带有一个关闭按钮。

由于我们还没有设置“出售”或“X”按钮执行任何操作，点击它们会令人失望。让我们来改变这一点。

我们需要实现计划通过按钮事件调用的方法。首先是点击“出售”按钮时触发的方法：

```csharp
public void OnSellTowerButtonClicked()
{
    //如果存在选中的塔楼，则出售它：
    if (selectedTower != null)
        SellTower(selectedTower);
}
```

当然，我们必须实现我们试图调用的 `SellTower` 方法：

```csharp
void SellTower(Tower tower)
{
    //由于塔楼即将不存在，取消选中它：
    DeselectTower();
    //退还玩家金币：
    gold += Mathf.CeilToInt(tower.goldCost * tower.refundFactor);
    //使用塔楼位置从字典中移除它：
    towers.Remove(tower.transform.position);
    //销毁塔楼游戏对象：
    Destroy(tower.gameObject);
    //刷新寻路：
    UpdateEnemyPath();
}
```

我们使用 `CeilToInt` 处理退款值，并将钱加回玩家的当前金币中。要从我们的 `towers` 字典中移除塔楼，我们调用 `Remove` 方法。它接受我们要移除的值的键。由于键是关联塔楼的位置，我们只需要访问给定的 `Tower` 参数并引用其 `transform.position` 即可。

然后我们销毁塔楼游戏对象。

由于塔楼刚刚从舞台上移除，我们需要再次更新敌人路径，以确保它找到通过舞台的最简单路径，以防该塔楼阻挡了更理想的路线。

我们还需要编写取消选中塔楼的方法内容。这个方法我们也有一个占位符，但在添加代码时请确保将其设为 `public`；否则，我们将无法在 UI 事件中访问它：

```csharp
public void DeselectTower()
{
    //清空选中的塔楼并隐藏出售塔楼面板：
    selectedTower = null;
    towerSellingPanel.gameObject.SetActive(false);
}
```

现在，我们只需要添加事件。这将与我们为建造按钮添加事件的方式相同。在层级视图中，找到你的**塔楼出售面板**中的**出售按钮**，并添加一个 `OnClick` 事件，调用 `Game` ➤ `OnSellTowerButtonClicked`。

对于 **X 按钮**（它是出售按钮的兄弟节点，因此在层级视图中应该很近），添加一个事件，调用 `Game` ➤ `DeselectTower`。

这两个方法都没有需要引用的参数，所以我们只需要指向方法即可。

至此，建造模式的核心功能将可以运行：

*   点击建造按钮会选中它，使其变为绿色（除非你在 `Game` 脚本中更改了颜色）。目前，其他三个建造按钮还没有连接它们的事件，因为我们还没有制作它们的塔楼，所以它们不会执行任何操作，但箭塔可以。现在，我们知道在后续阶段如何设置其他按钮了。

*   在选中建造按钮时点击舞台，如果玩家有足够的资金，就会在那里建造塔楼。

*   在选中建造按钮或选中塔楼时按下 Escape 键，将清除当前选择。

*   在未选中建造按钮时点击塔楼，会选中该塔楼，并在其上方显示出售面板。点击“出售”按钮会卖掉塔楼并返还资金，而点击 X 按钮则会取消选中塔楼，面板随之消失。

*   在选中塔楼时点击建造按钮，也会清除塔楼的选择状态。

*   购买或出售塔楼导致的任何金币变化，都会更新左下角的金币指示器。

## 总结

本章内容重要，涉及许多新概念。我们学习了如何…

*   在 UI 元素的特定**事件**上附加**动作**。这使我们能够从脚本或组件中调用方法，或者设置组件或游戏对象中属性的值。如果你想通过动作调用方法，该方法必须是 `public` 的，并且**参数不能超过一个**。

*   执行**射线投射**，从起点出发，沿某个方向移动最大距离，以检测碰撞。

*   使用 `Camera` 的 `WorldToScreenPoint` 方法，将世界坐标转换为屏幕坐标。

*   使用 `LayerMask` 定义射线投射可以碰撞的层级。层级遮罩可以在 Inspector 中方便地设置。

*   使用 `Camera` 的 `ScreenPointToRay` 方法，从给定的屏幕位置获取一条从摄像机射出的**射线**。

*   使用**字典**通过键/值对存储对象：要添加一个值，必须同时将其与一个键关联。在声明和构造字典实例时，需要使用“<”和“>”尖括号提供键和值的泛型类型。

最后，我们可以开始为游戏模式处理敌人的寻路和生成逻辑，让那些塔楼有目标可以射击——接下来就是实现最后三种塔楼类型了。