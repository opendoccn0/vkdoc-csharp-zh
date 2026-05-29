# 图形用户界面

在考虑这个问题时（具体来说，是考虑如何在屏幕上定位和绘制 GUI 图形），一个与屏幕尺寸相关的非常重大的问题出现了。问题在于，不同的设备、硬件和系统支持*不同*的分辨率（像素尺寸），因此你的游戏可能不会总是以单一的默认分辨率显示。当然，你可以通过 Unity（在*播放器设置*中）将游戏配置为仅以*一种*分辨率运行，拒绝所有其他分辨率，但这种排他性策略会严重限制你的游戏所能支持的设备种类，并且也会让那些喜欢对游戏显示方式有更多控制权的用户感到沮丧。此外，一些移动设备（在其默认状态下）不允许用户更改分辨率。

因此，游戏开发者更积极的回应是创建一个*单一*的 GUI，旨在支持*尽可能多的不同屏幕尺寸*。但这对于在屏幕空间中渲染、并与像素和像素位置紧密相关的 GUI 来说，会带来麻烦的影响。

特别是，如果你无法*提前知道*玩家会使用哪种屏幕尺寸来运行你的游戏，那么你就无法可靠地根据像素在屏幕上定位 GUI 元素，并期望所有用户获得一致的体验和外观。虽然 512 像素是 1024 像素宽显示器的水平中心，但对于 2048 像素宽的显示器来说就不是这样了（在那里，它将是四分之一宽度）。而且这个问题适用于*任何*屏幕尺寸和*两个*维度（X 和 Y），跨越*所有*设备和*所有*像素值。这告诉我们，如果我们想要创建符合多分辨率要求的 GUI——即一个能在所有分辨率下工作的单一 GUI 系统（*分辨率无关性*），那么以绝对像素值指定 GUI 元素的位置并没有太大帮助。解决这个问题的一个方法（此处选择的方法）是开发一种*相对*定位方案，称为*锚定*。请参考图 8-2。

**图 8-2.** 配置专用 UI 摄像机

使用锚定，位置不是以绝对像素来指定的，而是作为相对于一个固定且静态的屏幕位置的归一化偏移量来指定的，这个位置在所有可能的分辨率下都保持不变。

在图 8-2 中，屏幕中心被指定为相对于屏幕上的左中锚点的 `(0.5, 0.0)`。因此，左中锚点位于 `(0.0, 0.5)`，并且*始终*是屏幕垂直高度的一半。

而位于屏幕中心的锚定方块相对于*那个*点的偏移量为 `(0.5, 0.0)`，即屏幕水平宽度的一半。这种相对定位形式非常强大，因为它允许你通过将位置表示为比例而非绝对像素，来解析跨多个分辨率的屏幕位置。牢记此技术，让我们创建一个 `GUIObject` 类，它将作为我们创建的任何 GUI 对象的相对定位组件。这个组件将是一个“基础”组件，所有 GUI 游戏对象（至少那些希望被相对定位的对象）都应该附加 `GUIObject` 组件（完整的 `GUIObject` 源代码见代码清单 8-2）。

以下是注释。

*代码清单 8-2.* `GUIObject.cs`：一个 GUI 定位组件

```csharp
01 //------------------------------------------------
02 using UnityEngine;
03 using System.Collections;
04 [ExecuteInEditMode]
05 //------------------------------------------------
06 public class GUIObject : MonoBehaviour
07 {
08     [System.Serializable]
09     public class PixelPadding
10     {
11         public float LeftPadding;
12         public float RightPadding;
13         public float TopPadding;
14         public float BottomPadding;
15     }
16 
17     //像素内边距
18     public PixelPadding Padding;
19 
20     //水平对齐
21     public enum HALIGN {left=0, right=1};
22 
23     //垂直对齐
24     public enum VALIGN {top=0, bottom=1};
25 
26     //对齐方式
27     public HALIGN HorzAlign = HALIGN.left;
28     public VALIGN VertAlign = VALIGN.top;
29 
30     //此对象的 GUI 摄像机引用
31     public GUICam GUICamera = null;
32 
33     //缓存的变换组件引用
34     private Transform ThisTransform = null;
35 
36     //------------------------------------------------
37     // 初始化
38     void Start ()
39     {
40         //获取缓存的变换组件
41         ThisTransform = transform;
42     }
43     //------------------------------------------------
44 
45     // 每帧更新
46     void Update ()
47     {
48         //计算屏幕上的位置
49         Vector3 FinalPosition = new Vector3(HorzAlign == HALIGN.left ? 0.0f : Screen.width,
50             VertAlign == VALIGN.top ? 0.0f : -Screen.height,
51             ThisTransform.localPosition.z);
52 
53         //使用内边距进行偏移
54         FinalPosition = new Vector3(FinalPosition.x + (Padding.LeftPadding *
55             Screen.width) - (Padding.RightPadding * Screen.width), FinalPosition.y -
56             (Padding.TopPadding * Screen.height) + (Padding.BottomPadding * Screen.height),
57             FinalPosition.z);
58 
59         //转换为像素比例
60         FinalPosition = new Vector3(FinalPosition.x / GUICamera.PixelToWorldScale,
61             FinalPosition.y / GUICamera.PixelToWorldScale, FinalPosition.z);
62 
63         //更新位置
64         ThisTransform.localPosition = FinalPosition;
65     }
66     //------------------------------------------------
67 }
68 //------------------------------------------------
```

-   **第 08 行。** 这里，`[System.Serializable]` 指令用于将 `PixelPadding` 类声明为可序列化类。这意味着该类的任何实例及其成员都可以通过 Unity 编辑器中的对象检视面板进行访问和编辑。此指令对于第 18 行声明的成员变量 `Padding` 至关重要。该成员在对象检视面板中可见且可编辑（见图 8-3）。

**图 8-3.** 开始创建菜单对象...

-   **第 9–15 行。** 像素内边距类指定了要添加到锚点上的内边距量，以将 GUI 偏移到屏幕上的所需位置。尽管该成员被称为*像素内边距*，但该值是以相对术语（使用介于 0 和 1 之间的归一化值）指定的，如图 8-2 所示。标题中的*像素*一词强调，无论使用何种相对值，这些值最终都会根据屏幕分辨率解析为像素值。

-   **第 27 和 28 行。** 这里添加了两个成员变量，用于指示 GUI 控件在水平和垂直轴上的锚定方式。*左*或*右*，以及*顶部*和*底部*。因此，要将此 GUI 对象锚定到屏幕的左上角，`HorzAlign` 应设置为 `Left`，`VertAlign` 应设置为 `Top`。

-   **第 45–60 行。** `Update` 函数根据控件的锚定和内边距值，以及 GUI 摄像机的正交尺寸，计算控件的位置，确保对象在屏幕上正确定位和缩放。

为了将我们新编写的 GUI 对象付诸实践，让我们开始着手创建游戏的主菜单。

目前，我们还没有所有需要的代码——毕竟，我们还需要额外的代码来使用精灵在屏幕上实际渲染菜单。但是，现在我们已经有了一些核心的相对定位功能来帮助我们入门。对于菜单，在场景中创建一个新对象，注意将其添加到 GUI 层，并将`GUICamera`字段分配给场景中的`GUICamera`对象。然后为其添加一个`GUIObject`组件。对于 CMOD，菜单图形应居中显示在屏幕上。