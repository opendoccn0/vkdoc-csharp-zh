# 10. GUI 与菜单

随着 Unity 期待已久的 Unity UI 的加入，图形界面变得既强大又复杂。其代价是，你不再需要为位置和交互编写所有代码。在本章中，你将通过为游戏内统计数据提供一个抬头显示（HUD）来为游戏增添更多压力，从而填补游戏最后几个部分。你还将创建一个简单的菜单。虽然你的游戏只有一个关卡，但你可以让玩家在每次游戏开始时调整难度。

## 使用 Unity UI

Unity UI 的设计强烈倾向于移动设备的特殊需求，它在简化菜单和 HUD 的创作方面取得了长足进步。传统的 GUI Text 和 GUI Texture 对象已从菜单选项中移除，但完全基于脚本的 Unity GUI 系统仍然存在。早期 Unity GUI 系统的两个最大缺点是：它必须完全通过脚本实现（没有直接与之关联的游戏对象），并且就资源而言，它对移动设备来说效率极低。

### 布局

Unity UI 系统最受赞赏的方面之一是其布局能力。元素不仅可以很好地对齐，而且你还可以控制它们是否应随窗口大小调整而缩小，或者保持其相对位置和大小。此方案的关键是一个锚定系统以及它所基于的画布概念，特别是画布的 Canvas Scaler 组件。

对于此项目的 UI，你将在 2D 空间中工作。但请注意，Unity UI 对象虽然本质上是 2D 的，但存在于 3D 空间中。虽然通常与观察屏幕平行，但你也可以选择倾斜画布，为玩家呈现 GUI 的真实透视视图。让我们先创建一个新场景来进行一些实验：

1.  创建一个新文件夹并将其命名为 Scenes。
2.  将所有场景拖入其中，以整理 Project 视图。
3.  在 Scenes 文件夹中创建一个新场景，并将其命名为 Start Menu。
4.  双击打开新场景，并删除 Directional Light。
5.  选择 Main Camera，并将其 Clear Flags 设置为 Solid Color。
6.  如果尚未关闭，请在 Scene 视图的 Gizmos 下拉列表中关闭 Camera 图标。

如前所述，所有 Unity UI 对象都必须是 Canvas 对象的子对象。但是，创建 UI 对象会自动为你生成 Canvas。

1.  从 GameObject 菜单中，选择 UI ➤ Button。在 Hierarchy 视图中，你将看到 Button 已自动添加为 Canvas 的子对象（图 10-1）。

![A323847_1_En_10_Fig1_HTML.jpg](img/A323847_1_En_10_Fig1_HTML.jpg)

图 10-1.

Canvas 和 EventSystem 随第一个 UI 对象自动生成 Button 当前位于 Game 视图的左下角。要设置其位置，你需要将 Scene 视图切换到 2D 显示。
2.  将 Scene 视图切换为 2D（图 10-2）。

![A323847_1_En_10_Fig2_HTML.jpg](img/A323847_1_En_10_Fig2_HTML.jpg)

图 10-2.

使用 2D 显示的 Scene 视图 2D 显示本质上是来自 z 方向背面的等轴测（或平面）视图（图 10-3）。

![A323847_1_En_10_Fig3_HTML.jpg](img/A323847_1_En_10_Fig3_HTML.jpg)

图 10-3.

关闭 2D 显示后的 Scene 视图 Canvas 反映了 Game 视图所决定的大小。它不是一个可以调整的游戏对象，但在 GUI 设置过程中防止其意外变化至关重要。
3.  使用 2 × 3 布局，或浮动 Scene 或 Game 视图，尝试通过使用一些预设来更改 Game 视图的宽高比，并在 Scene 视图中观察结果（图 10-4）。

![A323847_1_En_10_Fig4_HTML.jpg](img/A323847_1_En_10_Fig4_HTML.jpg)

图 10-4.

宽高比影响 Canvas 边界，5:4（左）和 16:10（右）
4.  选择 Button，并观察 Canvas 中心的四个锚点图标（图 10-5）。

![A323847_1_En_10_Fig5_HTML.jpg](img/A323847_1_En_10_Fig5_HTML.jpg)

图 10-5.

Button 在 Canvas 中心的锚点 当 Canvas 的宽高比改变时，Button 保持其与锚点的距离，导致其在屏幕上移动或移出屏幕。
5.  将 Game 视图设置回 Free Aspect。
6.  单击并将 Button 向上拖向其锚点（图 10-6）。

![A323847_1_En_10_Fig6_HTML.jpg](img/A323847_1_En_10_Fig6_HTML.jpg)

图 10-6.



围绕锚点移动按钮时，参考线会报告按钮与锚点之间的偏移量。当按钮到达中心位置时，参考线会变为蓝色。与锚点的偏移量会反映在检查器中的 Pos X、Pos Y 和 Pos Z 属性上。当按钮居中时，这些值将显示为 0,0,0。按钮的大小由其宽度和高度决定。锚点的位置是归一化的，其中 0,0 表示左下角，1,1 表示右上角。当前 X 和 Y 的最小值和最大值均为 0.5。

7.  移动按钮使其在锚点上居中，观察蓝色参考线以确认按钮已居中。
8.  尝试调整游戏视图的宽高比。这次按钮会保持其中心位置，同时也会保持其大小和宽高比。四个锚点可以手动移动，也可以移动到预设位置。让我们用两种方法做几个实验。
9.  选中按钮，点击检查器左上角的“锚点预设”按钮，然后选择右下角的“全拉伸”选项（图 10-7）。

![A323847_1_En_10_Fig7_HTML.jpg](img/A323847_1_En_10_Fig7_HTML.jpg)

图 10-7.

在锚点预设中选择“全拉伸”预设 锚点预设图标会随之改变，以反映所选预设。
10. 更改游戏视图窗口的大小，以观察全拉伸效果（图 10-8）。

![A323847_1_En_10_Fig8_HTML.jpg](img/A323847_1_En_10_Fig8_HTML.jpg)

图 10-8.

按钮随窗口一起拉伸 你会注意到，如果窗口的宽高比过于极端，按钮上会出现一个红色的 X，表示它将不可见。显然，这可能是一个严重的问题。更糟糕的是，如果你在一个分辨率下调整了大小，可能会对其他分辨率或宽高比下的尺寸产生不利影响。
11. 尝试其他一些锚点预设，并调整游戏视图的宽高比。

“顶部/底部”和“左/右”预设对于 HUD（平视显示器）很有用，可以将元素保持在屏幕两侧，但缩放可能仍然是个问题。现在是时候设置 Canvas 游戏对象的 Canvas Scaler 组件了。这将帮助你以最少的工作量，将 UI 设置为能适配多种屏幕分辨率。默认情况下，其 UI 缩放模式设置为“恒定像素大小”。由于在这个项目中你不需要考虑像素完美，因此你将把它改为更灵活的选择。

1.  选择 Canvas 对象，并将其 UI 缩放模式设置为“随屏幕大小缩放”（图 10-9）。

![A323847_1_En_10_Fig9_HTML.jpg](img/A323847_1_En_10_Fig9_HTML.jpg)

图 10-9.

“随屏幕大小缩放”选项 首先要设置一个分辨率。一个好的起点是选择你计划支持的最小分辨率。目前，Lumia 520 手机（一款 Windows 手机，也是所有操作系统中销量最高的手机之一）支持 854 × 480 像素。这个分辨率大致是 16:9 的宽高比，这会在游戏板的两侧留出空间来放置一些 UI 元素。
2.  将参考分辨率设置为 854 × 480。
3.  将游戏视图设置为 16:9（图 10-10）。

![A323847_1_En_10_Fig10_HTML.jpg](img/A323847_1_En_10_Fig10_HTML.jpg)

图 10-10.

设置游戏视图的宽高比 你将使用屏幕匹配模式的默认选项：“匹配宽度或高度”。接下来的决策点是：是匹配宽度、高度，还是取两者之间的某个值。这通过屏幕匹配模式下方的滑块来完成。你将使用的背景图片在两侧被裁剪的效果会比在顶部和底部被裁剪更好，因此你将选择让高度作为主导参数。
4.  将匹配滑块一直向右拖动，使其值为 1。目前，对于启动画面，你只需使用居中选项，应该不会有问题。
5.  选择按钮，并将其锚点设置回居中预设（图 10-11）。

![A323847_1_En_10_Fig11_HTML.jpg](img/A323847_1_En_10_Fig11_HTML.jpg)

图 10-11.

居中的锚点预设 锚点居中后，最重要的元素——按钮，将保持相同的大小，无论屏幕分辨率如何。接下来我们看看如何固定按钮的大小。要操作按钮，你会看到，一旦选中它，它会显示一个 Rect（矩形）变换工具（图 10-12）。

![A323847_1_En_10_Fig12_HTML.jpg](img/A323847_1_En_10_Fig12_HTML.jpg)

图 10-12.

Rect 变换工具 通过点击并拖动这些条，你可以改变按钮在所选边上的大小。通过点击并拖动角落的蓝色圆点，你可以同时在两个轴上改变大小。中心的蓝色圆环是枢轴点，可以通过点击其中心并拖动来重新定位。而且，如果你将光标放在角落圆点的外侧，你可以沿 Z 轴旋转该对象。正如预期的那样，对齐吸附功能实现得很好，可以帮助你进行布局。提示 在变换 UI 游戏对象时，要小心不要误选了它的子对象。例如，按钮有一个文本子对象。
6.  如果你的按钮显示红色 X，请拖动按钮变换工具的顶部或底部，确保它再次正面朝外，然后将其重新居中于锚点。
7.  将鼠标悬停在枢轴点圆圈上，直到它高亮显示。然后点击并将其拖动到按钮的下边缘。
8.  在检查器中，将按钮的 Pos Y 设置为 30，使其在锚点上方偏移该距离。
9.  拖动按钮变换工具的顶部，将按钮的高度调整为 40（向上拉动时，观察检查器中的高度值）。
10. 要获得均匀的宽度，直接在检查器的宽度参数中输入值 250（图 10-13）。

![A323847_1_En_10_Fig13_HTML.jpg](img/A323847_1_En_10_Fig13_HTML.jpg)

图 10-13.

使用检查器和 Rect 变换工具调整大小和重新定位后的按钮
11. 将按钮重命名为“开始按钮”。

除了开始按钮，你还会给玩家一个调整游戏难度的机会。为此，你将使用一个滑块：



1.  在层级视图中双击按钮以聚焦该视图。
2.  从 GameObject 菜单中，选择 UI ➤ Slider，并将其命名为 Difficulty Slider。滑块（Slider）的锚点应已居中于画布（Canvas）内，这样它也会相对于画布保持其大小。此外，当父对象的锚点设置好后，所有子对象都将继承这些锚点。
3.  将其宽度（Width）设置为 250，高度（Height）设置为 40。
4.  将其向下移动到 Y 位置（Y Position）约为 -88 处。经过新的尺寸调整后，滑块看起来相当笨重。让我们看看能对它做些什么。
5.  将滑块组件的值（Value）设置为 0.9，这样你就能看到滑块的各个部分。
6.  接下来，展开 Difficulty Slider 以检查其层级结构。除了一个背景（Background）外，它还有两个子对象：一个填充区域（Fill area）和一个手柄滑动区域（Handle Slide area）。背景可以增加滑块手柄的拾取区域，这对于小手机屏幕和粗大的玩家手指来说是一种有用的行为。
7.  暂时停用背景对象。
8.  选择手柄（Handle），在其图像组件（Image component）的源图像（Source Image）中，点击浏览图标，然后选择 UISprite 而不是 Knob。

滑块看起来更像一个常规滑块了（图 10-14）。

![A323847_1_En_10_Fig14_HTML.jpg](img/A323847_1_En_10_Fig14_HTML.jpg)

图 10-14.

重新设计后的滑块

你还需要为滑块添加一个标签：

1.  创建一个新的文本对象，并将其命名为 Slider Label。
2.  将其放置在 Play Button 和 Difficulty Slider 之间。
3.  在文本组件中，将其对齐方式（Alignments）设置为居中，字体样式（Font Style）设置为粗体（Bold），字体大小（Font Size）设置为 30。
4.  将文本设置为 easy med hard。文本大小对于其边界矩形来说过大，因此无法显示。你可以调整其大小，或者允许文本溢出。
5.  将水平和垂直溢出（Horizontal and Vertical Overflows）设置为溢出（Overflow）。
6.  将其颜色（Color）设置为饱和的绿色。
7.  将 Slider Label 拖入 Difficulty Slider 组中，以便它继承居中的锚点。
8.  在游戏视图中切换到自由宽高比（Free Aspect），并更改视图大小，以确保三个 GUI 元素保持其大小和位置（图 10-15）。

![A323847_1_En_10_Fig15_HTML.jpg](img/A323847_1_En_10_Fig15_HTML.jpg)

图 10-15.

添加的文本

### 处理精灵纹理

现在让我们来看看 UI 对象的一些更具视觉效果的方面。按钮由两个组件组成：一个图像组件和一个按钮组件。图像组件被设置为接收精灵（Sprite）类型的图像，其图像类型（Image Type）设置为切片（Sliced）。这意味着纹理可以被设置为仅拉伸纹理的内部部分，而保持边角不变。

在导入 UI 纹理之前，你将利用 2D 模式。这将加快仅用于 UI 的纹理的处理速度，在导入时将它们设置为精灵类型，而不是你在第 4 章中看到的纹理类型。

1.  从编辑（Edit）菜单中，选择项目设置（Project Settings）➤ 编辑器（Editor）。
2.  将默认行为模式（Default Behavior Mode）更改为 2D（图 10-16）。

![A323847_1_En_10_Fig16_HTML.jpg](img/A323847_1_En_10_Fig16_HTML.jpg)

图 10-16.

更改默认行为模式 除了将导入的纹理设置为精灵类型外，此设置还会将场景视图更改为 2D。你已经在使用场景视图的 2D 显示，但这无疑会节省处理纹理的时间。但请注意，它还会将新摄像机设置为正交投影而非透视投影。
3.  从第 10 章的 Assets 文件夹中将 UI Textures 文件夹拖入项目。它包含几个用于菜单和 HUD 的新纹理（图 10-17）。

![A323847_1_En_10_Fig17_HTML.jpg](img/A323847_1_En_10_Fig17_HTML.jpg)

图 10-17.

双列布局中的新 GUI 纹理

你首先会注意到，精灵纹理在双列布局中都有展开箭头。与具有内置映射的 3D 对象不同，对于共享图集纹理的 2D 对象，你必须指定纹理表是如何划分的。其次，你会看到精灵的透明背景以熟悉的灰色棋盘格图案显示（图 10-18）。

![A323847_1_En_10_Fig18_HTML.jpg](img/A323847_1_En_10_Fig18_HTML.jpg)

图 10-18.

精灵类型显示其透明度（左），纹理类型显示其纯色背景（中）和 Alpha 通道（右）

让我们继续自定义开始菜单的 GUI 对象。

1.  从 UI Textures 文件夹中选择 Play Group 对象。
2.  从精灵模式（Sprite Mode）下拉菜单中，选择多张（Multiple）（图 10-19）。

![A323847_1_En_10_Fig19_HTML.jpg](img/A323847_1_En_10_Fig19_HTML.jpg)

图 10-19.

选择多张精灵模式选项 对于 Play 按钮，你将使用多张精灵。
3.  点击精灵编辑器（Sprite Editor）按钮（它位于右侧中间位置）。
4.  在精灵编辑器的左上角，点击切片（Slice）并选择按单元格计数网格（Grid By Cell Count）选项。
5.  将列数（Column）和行数（Row）设置为 2，然后按下切片（Slice）（图 10-20）。

![A323847_1_En_10_Fig20_HTML.jpg](img/A323847_1_En_10_Fig20_HTML.jpg)

图 10-20.

使用按单元格计数网格选项来分割图集纹理表 会出现细灰色线条指示切片位置。
6.  点击精灵编辑器左上角的应用（Apply）按钮，然后关闭它。
7.  在项目视图中点击 PlayGroup 纹理的展开箭头。

从纹理表生成的新精灵现在可供使用（图 10-21）。

![A323847_1_En_10_Fig21_HTML.jpg](img/A323847_1_En_10_Fig21_HTML.jpg)

图 10-21.

从图集纹理表生成的精灵，单列布局（左）和双列布局（右）

让我们将新的精灵纹理加载到 Play 按钮上。

1.  选择 Play 按钮，并将 PlayGroup_0 加载为图像组件的源图像（Source Image）。
2.  在按钮组件中，将过渡（Transition）更改为精灵交换（Sprite Swap）。
3.  将 PlayGroup_1 加载为高亮精灵（Highlighted Sprite），将 PlayGroup_2 加载为按下精灵（Pressed Sprite）（图 10-22）。



![A323847_1_En_10_Fig22_HTML.jpg](img/A323847_1_En_10_Fig22_HTML.jpg)

图 10-22.

为按钮过渡加载的精灵图 在放置好按钮图像后，你会发现需要调整按钮以匹配图像。  
4.  在按钮的图像组件中，点击“保持宽高比”。  
5.  点击“设置原生大小”。由于纹理提供了文字，你可以删除默认的文本对象。  
6.  展开“播放按钮”，选择其子对象“文本”，并删除该文本游戏对象。  
7.  点击“播放”，通过悬停和点击来测试按钮。

现在，让我们为滑动条添加一些自定义纹理：

1.  停止播放模式。  
2.  展开“难度滑动条”，选择子对象“背景”。  
3.  激活它，并将其矩形变换的顶部、底部、左侧和右侧参数均设置为 -5。  
4.  将其颜色设置为 r: 24, g: 65, b: 255。背景图像为纯蓝色。  
5.  选择“填充区域”的子对象“填充”和“手柄切片区域”的子对象“手柄”，并将 BlueButton 精灵纹理指定为它们的源图像。

纹理在填充图像上被拉伸，在手柄上被压缩（图 10-23）。

![A323847_1_En_10_Fig23_HTML.jpg](img/A323847_1_En_10_Fig23_HTML.jpg)

图 10-23.

被拉伸的 BlueButton 精灵

对于此图像，你将使用 Unity 的切片功能。该功能也称为 9 切片，它定义了图像中允许拉伸的区域，从而使边角保持原始像素大小。

1.  在项目视图中选择 BlueButton 精灵。  
2.  打开精灵编辑器。由于精灵模式设置为“单张”，编辑器会显示切片辅助线（细绿色线条），围绕在图像外部。  
3.  点击并拖动辅助线手柄来调整其位置，使所有边框均为 12 像素（图 10-24）。

![A323847_1_En_10_Fig24_HTML.jpg](img/A323847_1_En_10_Fig24_HTML.jpg)

图 10-24.

切片后的 BlueButton 精灵  
4.  点击“应用”并关闭编辑器。在查看更改之前，你需要更新图像组件中的图像类型。  
5.  选择这两个对象，并将其图像类型设置为“切片”。  
6.  在场景或游戏视图中检查更改。

这次，边角保持不变，而中心被拉伸（图 10-25）。

![A323847_1_En_10_Fig25_HTML.jpg](img/A323847_1_En_10_Fig25_HTML.jpg)

图 10-25.

滑动条部件，切片纹理保持了边角

如果你好奇为什么手柄看起来仍然被压缩，请考虑精灵的大小：32 像素。如果边框占用了 24 像素（12 + 12），而手柄使用的像素少于 24，则剩余像素必须被压缩才能适配。

让我们在填充图像上放置一个更有趣的纹理，看看滑动条在运行时的表现。

1.  选择子对象“填充”，并将 DiagonalStripes 精灵纹理指定为其源图像。此图像也会被拉伸，但切片无法解决这个问题。这次你将把它设置为平铺。  
2.  在图像组件中，将其图像类型从“简单”更改为“平铺”。纹理将平铺以适配对象。  
3.  点击“播放”并移动滑动条。填充图像会改变大小，但映射保持不变（图 10-26）。

![A323847_1_En_10_Fig26_HTML.jpg](img/A323847_1_En_10_Fig26_HTML.jpg)

图 10-26.

难度滑动条的填充在数值变化时保持其映射

### 背景管理

接下来，你将添加一张背景图像，通过暗示游戏玩法和环境来让开始菜单更具吸引力。一旦你不再使用居中对齐的锚点选项，在目标宽高比下进行初始设置就变得更加重要。

1.  停止播放模式。  
2.  将游戏视图设置为 16:9 宽高比。  
3.  从 UI 部分创建一个新的图像对象，并将其命名为“菜单背景”。  
4.  将新图像拖到画布组的顶部，以便它最先被绘制，或者位于其他对象的后面。  
5.  加载 SplashStart 精灵作为其源图像。  
6.  将其边缘对齐到画布的边缘。  
7.  将锚点保留在“中间/居中”。  
8.  尝试调整游戏视图，看看背景在不同宽高比下的表现（图 10-27）。

![A323847_1_En_10_Fig27_HTML.jpg](img/A323847_1_En_10_Fig27_HTML.jpg)

图 10-27.

三种不同的游戏视图宽高比：6:9（左）、3:2（中）、5:4（右）

背景会根据画布缩放器按高度缩放，两侧则被裁剪。

添加标题将更具挑战性。首先从你计划支持的最小分辨率开始。目前，Lumia 520 手机（所有操作系统中销量最高的手机之一）支持 854 × 480 像素。为了简化测试，你将为游戏视图设置几个自定义分辨率。请注意，这些自定义分辨率将成为编辑器布局的新部分，但不会存储在项目中。

1.  点击游戏视图宽高比下拉菜单底部的加号图标，并添加以下分辨率（图 10-28）：

![A323847_1_En_10_Fig28_HTML.jpg](img/A323847_1_En_10_Fig28_HTML.jpg)

图 10-28.

为游戏视图添加自定义分辨率 Lumia 520, 854 × 480 720p, 1024 × 720 1080p, 1920 × 1080 Surface Pro, 3:2, 2160 × 1440 提示 资源商店中有许多有用的物品，包括一个专门用于测试不同尺寸和分辨率的工具。如果你打算认真进入移动市场，请务必查看 Flying Whale 的 xARM。接下来，你将浮动游戏窗口，以便不受阻碍地调整大小和更改设置。为了更容易恢复到你喜欢的布局，你可以先保存一个自定义布局。  
2.  从编辑器右上角的布局下拉菜单中，选择“保存布局”。  
3.  为其命名一个有意义的名称。  
4.  点击游戏视图选项卡，将其拖离编辑器，直到它不再尝试停靠。  
5.  从布局下拉菜单中选择你的新布局，查看保存的布局是否重置。  
6.  再次拖出游戏视图。

对于标题图像，你将把锚点安排在中心与完全拉伸之间的中间位置。这将允许一定程度的尺寸增大，但不会大到压倒按钮和滑动条，后两者保持相同大小，不受屏幕尺寸影响。

1.  选择 Lumia 520 分辨率，并将视图放大到足以看到正确分辨率。  
2.  创建一个新的图像，并将其命名为“标题图像”。  
3.  加载 TipPuzzleTitle 图像作为其源图像，并将其设置为“保持宽高比”。  
4.  在矩形变换中，将 Z 旋转设置为 13.5。  
5.  调整大小，直到图像适合左上角（图 10-29）。

![A323847_1_En_10_Fig29_HTML.jpg](img/A323847_1_En_10_Fig29_HTML.jpg)

图 10-29.



标题图片挤在视野中，你的小游戏标题图片并没有你期望的那么大、那么重要。让我们使用 Canvas Scaler 来为标题争取更多空间。

6.  选择 Canvas Scaler，并将其参考分辨率设置为 1024 × 720。背景图片需要相应调整以进行补偿。
7.  将 Game 视图设置为 Lumia 尺寸，并将背景图片吸附到新的 Canvas 边界上。此时，合乎逻辑的做法可能是将图片锚定到 Canvas 的左上角。但是，通过将锚点推到现有 UI 元素的底角，你可以获得一点缩放效果，并保持图片更大。
8.  按照图 10-30 设置大小、位置和锚点。

![A323847_1_En_10_Fig30_HTML.jpg](img/A323847_1_En_10_Fig30_HTML.jpg)

图 10-30.

经过自定义调整的标题图片

9.  使用其他分辨率进行检查，看看标题的显示效果如何（图 10-31）。

![A323847_1_En_10_Fig31_HTML.jpg](img/A323847_1_En_10_Fig31_HTML.jpg)

图 10-31.

标题图片在 Lumia（左）、720p（中）和 Surface Pro（右）屏幕预设之间的轻微缩放

左侧的锚点与 Canvas 的左侧对齐，将图片锚定到左侧，以便其缩放。右侧的锚点稍微超过一半，因此图片的缩放幅度大约只有锚点一直延伸到右侧时的一半。在开启 Preserve Aspect 的情况下，只要 Max Y 靠近顶部以将其从顶部锚定，精确的顶部/底部数值就不那么关键了。

让我们研究一下 Hierarchy 视图中的顺序如何影响交互。

1.  点击 Play 并测试 UI。难度滑块可以工作，但 Play 按钮没有响应。标题图片虽然文字部分是透明的，但它挡住了按钮。
2.  在 Hierarchy 视图中，将 Title Image 移到 Play Button 之上，但保持在 Menu Background 之下。
3.  点击 Play 并再次测试。由于按钮和滑块为了标题图片而缩小，增加滑块的拾取区域将变得很重要。
4.  选择 Difficulty Slider，并在其内部创建一个新的 Image GameObject。
5.  将其命名为 Background Pick，并将其移到原始的 Background 对象之上。
6.  调整其大小，使其在两侧和底部比滑块的其他部分更大，并几乎延伸到顶部的 Start Button（图 10-32）。

![A323847_1_En_10_Fig32_HTML.jpg](img/A323847_1_En_10_Fig32_HTML.jpg)

图 10-32.

使用 Image 增加滑块的拾取区域

7.  在其 Color 参数中，将其 Alpha 值设为 0。在你可以编写脚本让按钮打开 Board Level 之前，必须先将两个场景添加到构建中。第一个场景将放在位置 0，并且是运行构建的游戏时加载的第一个场景。可以从构建中添加、删除和重新排序场景。
8.  保存场景。
9.  从 File 菜单中，选择 Build Settings 并点击 Add Current。
10.  关闭 Build Settings 窗口。

Start Menu 已添加到构建中。

### Game Level GUI

除了一些例外，Game Level GUI 在技术上与 Start Menu 的 GUI 类似，因此你将把它作为 Unity 包导入。

1.  打开 Board Level 场景。
2.  从第 10 章的 Assets 文件夹导入 GameLevelGUI.unitypackage。
3.  将 Game Level GUI 预制体从 Assets/Prefabs 文件夹拖到 Hierarchy 视图中。

新的 UI 没什么特别的，但它包含一个复选框，并且更深入地涉及 Text 组件功能。就像 Start Menu 的一些元素一样，这些元素被锚定在两侧。某些元素的缩放方式可以与 Canvas Scaler 的处理方式略有不同。让我们从检查目标分辨率下的 GUI 开始。

1.  将 Game 视图设置为 Lumia 520 设置。
2.  如有必要，调整摄像机的 x、y 和 z 位置。将游戏板居中在视口中（图 10-33）。

![A323847_1_En_10_Fig33_HTML.jpg](img/A323847_1_En_10_Fig33_HTML.jpg)

图 10-33.

在 Lumia 520 分辨率下导入的 Game Level GUI 与 Start Menu 一样，最小的分辨率应该是你的控件占据最多屏幕空间的地方。
3.  尝试其他预设屏幕尺寸（图 10-34）。

![A323847_1_En_10_Fig34_HTML.jpg](img/A323847_1_En_10_Fig34_HTML.jpg)

图 10-34.

三种目标尺寸/宽高比下的 Game Level GUI

在较窄的宽高比下，GUI 元素有点拥挤，但控件已经缩小到刚好不会干扰发生动作的游戏板区域。在急于缩小控件之前，请记住有些控件是用来按的，不能小到让触摸变得模糊不清。

在连接按钮功能之前，你将使用 Play Again 按钮创建一个动画，以标记弹珠到达路径终点。除了动画化常见的变换之外，你还可以动画化锚点。

1.  在 Hierarchy 视图中选择 Play Again Button。
2.  从 Window 菜单中，打开 Animation 窗口并点击 Create 按钮（图 10-35）。

![A323847_1_En_10_Fig35_HTML.jpg](img/A323847_1_En_10_Fig35_HTML.jpg)

图 10-35.

为 UI 对象创建新的 Animation 剪辑

3.  将新剪辑命名为 ButtonAni，并创建一个名为 Animation Clips 的新文件夹来存储它。
4.  点击时间线上的时间指示器，并将其拖到 1:00。
5.  在 Scene 视图中，将 Button 移动到中心（注意橙色参考线），并在 Inspector 中将其 X 和 Y 缩放设置为 2。
6.  现在将其锚点设置为 Middle/Center 预设。
7.  将时间指示器从 0:00 拖到 1:00 以查看动画。
8.  点击 Animation 的 Play 按钮并观察速度。有点慢。
9.  将 1:00 时间点处的顶部关键帧（这将移动该时间点的所有内容）拖到 0:4，然后再次点击 Play。动画更快了。
10.  关闭 Animation 窗口，并在 Inspector 中查看 Play Again 的新 Animator 组件。

创建动画会自动添加 Animator 组件，并为其创建一个以按钮名称命名的 Animator Controller，即 Play Again Button。

让我们继续按钮的动画。

1.  点击 Play。按钮反复动画化到中心。除了防止循环动画外，你还必须阻止按钮在启动时播放动画。
2.  在 Project 视图中找到并选择 ButtonAni 剪辑，并在 Inspector 中取消选中 Loop Time 复选框。
3.  选中 Play Again Button，打开 Animator 选项卡，右键单击，然后选择 State ➤ Empty 以创建一个新状态。提示：双击对象 Animator 组件中的 Controller 也会打开 Animator 视图。
4.  右键单击它并选择 Set As Layer Default State。然后在 Inspector 中将其命名为 Default。
5.  点击 Play。

现在按钮将不再在启动时自动播放。

还有最后一件图形方面的事情要做。让我们为 Board Level 的背景添加一个漂亮的渐变。你将使用第二个 Canvas，以便可以将其设置为在 3D 场景后面绘制：

1.  创建一个新的 Canvas 对象，并将其命名为 Canvas Background。
2.  向其添加一个 Image 对象，并将其命名为 Background。
3.  将 BackgroundStrip 拖入作为其 Source Image。
4.  将锚点设置到 Canvas 的边缘（Stretch/Stretch），并将图片也缩放到它们。
5.  将 Canvas Render Mode 设置为 Screen Space Camera。背景会落到其他 UI 对象后面。
6.  将 Main Camera 加载为 Render Camera。在 Game 视图中，背景会落到 3D 对象后面。
7.  测试不同的屏幕尺寸和宽高比，以确保它在任何预设下都能良好运行。



## 连接功能

在 GUI 元素就位并正确调整大小后，现在需要将它们连接到驱动显示的代码上。生命值参数已经就位，但游戏计时器本身需要一些脚本编写。我们先处理这个。从现在开始，许多脚本将相互通信，这当然意味着需要大量相互引用的介绍。

虽然偶尔手动拖放到参数中并不麻烦，但很快就会变得繁琐。如果只在加载时使用 `GameObject.Find()` 倒也不错，但你可以通过使用 `FindWithTag` 来改进，这样它就不必遍历场景中的所有对象。为每个通信对象创建单独的标签会有些过度，但通过添加几个额外的标签可以提高效率。你已经将游戏棋子标记为 Game Piece。现在为管理棋盘层级 UI 的脚本创建一个新标签：

1.  选择任意对象。
2.  在 Inspector 顶部，打开 Tag 下拉菜单并选择 Add Tag。点击加号两次以创建两个新标签。
3.  将它们命名为 HUD 和 Holder。

### 制作游戏计时器

这个小游戏已经充满了奖励和陷阱，让玩家在游戏过程中保持投入，因此你的下一个任务是吸引玩家想要一次又一次地玩这个游戏。可以通过让玩家尝试让弹珠穿过另一种游戏棋子来引入计分系统，但更好的解决方案是使用完成路径所需的时间作为“再玩一次”的激励。计时器本身相对简单。记住，`Time.time` 返回自游戏开始以来的秒数。在这种情况下，你将使用 `Time.timeSinceLevelLoad`，因为 `Time.time` 会返回自整个游戏开始以来的时间——也就是说，从开始菜单（一旦你连接好它）开始。你还需要能够出于各种原因启动和停止计时器，因此需要编写更多脚本。

让我们从创建一个脚本来管理所有游戏 HUD 开始：

1.  打开 Board Level 场景。
2.  在 Game Scripts 文件夹中创建一个新的 C# 脚本，并将其命名为 GameHUD。
3.  添加以下代码以访问 Unity UI 元素：

```
    using UnityEngine.UI;
    ```

4.  在类声明下方添加以下变量：

```
    // 计时器变量
    float elapsedTime; // 需要用于启动和停止计时器
    float startTime; //
    bool ticking = false; // 计时器活动标志
    string formattedTime; // 将浮点数转换为适合显示的字符串
    public Text currentETime; // 经过时间的 GUI
    // 生命值变量
    internal int health = 10; // 跟踪生命值
    ```

最后一行用于 `health` 变量。虽然它在 MarbleManager 脚本中被跟踪，但一旦路径完成，弹珠就会被停用，导致 `health` 变量无法访问。生命值在 PortalHopper 脚本中调整，因此同时向 GameHUD 脚本发送更新会很容易。
5.  创建处理计时器状态的函数：

```
    public void ToggleTimer (bool state) {
    ticking = state;
    if (state) startTime = Time.timeSinceLevelLoad - elapsedTime;
    else elapsedTime = Time.timeSinceLevelLoad - startTime;
    }
    ```

此函数负责设置计时器的状态。传递 `true` 启动计时器，传递 `false` 停止计时器。当你最初启动计时器时，`Time.timeSinceLevelLoad`（自关卡加载以来经过的时间）为 0。由于这是第一次启动，`elapsedTime` 也为 0，因此第一个 `startTime` 将为 0。当前经过的时间始终可以通过 `Time.timeSinceLevelLoad - startTime` 计算。暂停后，游戏重新启动，`startTime` 会重新计算。新的 `startTime` 是当前的 `Time.timeSinceLevelLoad` 减去经过的时间。图 10-36 可能有助于你直观地理解该功能。

![A323847_1_En_10_Fig36_HTML.jpg](img/A323847_1_En_10_Fig36_HTML.jpg)

图 10-36.

时间代码功能示例
6.  从 `Start` 函数启动计时器：

```
    ToggleTimer (true); // 调用函数并启动计时器
    formattedTime = string.Format("{0:0}:{1:00}", 0, 0);
    ```

第二行初始化用于 GUI 的时间。使用 `string.Format`，你在花括号内定义格式，参数 `0, 0` 替换括号内的占位符。稍后，当你允许玩家随时暂停游戏时，也会加入暂停逻辑。在 `Update` 函数中，你将把时间分解为秒和分钟，并输入到相同的字符串格式中。
7.  在 `Update` 函数中，如果计时器正在运行，则计算当前经过的时间：

```
    if (ticking) {
    float timer = Time.timeSinceLevelLoad  - startTime;
    int minutes = Mathf.FloorToInt(timer / 60F);
    int seconds = Mathf.FloorToInt(timer - minutes * 60);
    formattedTime = string.Format("{0:0}:{1:00}", minutes, seconds);
    currentETime.text = formattedTime; // 更新 GUI 文本
    }
    ```

此代码将当前经过的时间分解为秒和分钟，然后将值输入字符串，以便 GUI 在 Text 组件中显示。
8.  保存脚本。
9.  创建一个新的空游戏对象，并将其命名为 HUD Manager。
10.  将 GameHUD 脚本拖到它上面，并为其分配 HUD 标签。
11.  从 Canvas 中，找到 Timer Label 的 Elapsed Time Value 对象，并将其拖到 HUD Manager 的 Current E Time 参数中。
12.  点击 Play。

计时器正常运转，但在路径完成时尚未停止。

PathCellManager 脚本包含路径完成时执行的代码，因此它需要在该时刻通知计时器停止。

1.  打开 PathCellManager 脚本。
2.  添加以下变量以标识 GameHUD 脚本：

```
    GameHUD gameHUD; // 以便在游戏结束时关闭计时器
    ```

3.  在 `Start` 函数中，添加以下代码：

```
    gameHUD = GameObject.FindWithTag("HUD ").GetComponent();
    ```

4.  在 `ProcessWinner` 函数的顶部附近，添加以下代码：

```
    // 关闭计时器
    gameHUD.ToggleTimer(false);
    ```

5.  保存脚本。
6.  点击 Play 并完成路径。

路径完成时，计时器会正常停止。

现在，你将了解如何在弹珠逃离棋盘时暂停计时器。由于玩家可能通过剧烈倾斜棋盘触发该事件，一点时间惩罚可能是一个很好的威慑，但考虑到玩家小心操作时物理引擎仍可能失效，你不希望为整个重置时间“收费”。在这种情况下，弹珠逃离到触发重置之间会有一个短暂的延迟时间，因此惩罚会自动非常小。重置在 DeathZoneReset 脚本中触发，但实际上由 MarbleManager 脚本处理。

1.  打开 MarbleManager 脚本。
2.  添加变量以标识 GameHUD：

```
    GameHUD gameHUD; // 以便在重置时关闭计时器
    ```

3.  在 `Start` 函数的顶部，添加以下代码：

```
    gameHUD = GameObject.FindWithTag("HUD ").GetComponent();
    ```

4.  在 `IEnumerator DelayReset` 的顶部，添加以下代码：

```
    // 关闭计时器
    gameHUD.ToggleTimer(false);
    ```

5.  在底部，`SetToStart()` 行下方，添加以下代码：

```
    // 打开计时器
    gameHUD.ToggleTimer(true);
    ```

6.  保存脚本。
7.  点击 Play 并倾斜棋盘，直到弹珠逃离。

现在，计时器应在弹珠重置时暂停，并在弹珠重新出现时再次启动。



### 添加生命值

在将生命值连接到新的 GUI 之前，你需要让 PortalHopper 脚本更新 GameHUD 脚本中的值，这样即使弹珠被禁用，该值也仍然可用。

如果生命值需要每帧更新，你可以直接更新变量，并将代码添加到 `Update` 函数中。但生命值只需要在每次分数调整后更新，因此你将调用一个函数来处理值的变更。

1.  打开 PortalHopper 脚本。
2.  添加用于标识 GameHUD 的变量：

```
    GameHUD gameHUD; // 以便 HUD 可以追踪生命值
    ```

3.  在 `Start` 函数中添加以下代码：

```
    gameHUD = GameObject.FindWithTag("HUD ").GetComponent();
    ```

4.  在 `OnTriggerEnter` 函数中，`print(marbleManager.health)` 这行代码下方，添加以下代码：

```
    gameHUD.UpdateHealthGUI(health); // 在 HUD 中更新并处理生命值
    ```

5.  注释掉 `print` 这行代码。
6.  保存脚本。

现在生命值已在 GameHUD 脚本中更新，你可以将其值连接到生命值文本和生命值条对象：

1.  打开 GameHUD 脚本。
2.  添加以下变量：

```
    public RectTransform healthBar; // 生命值条图像的 Rect Transform
    public Text healthText; // 生命值标签
    public Image imageColor;
    ```

对于生命值条，你将调整其 Y 轴缩放并更改图像颜色。因为缩放是一个变换（transform），你必须使用常规流程来设置其值。请注意，你获取的是其局部缩放值。
3.  创建 `UpdateHealthGUI` 函数：

```
    public void UpdateHealthGUI(int newHealth) {
    // 生命值条的值
    health = newHealth;
    Vector3 tempScale = new Vector3(healthBar.localScale.x,healthBar.localScale.y,healthBar.localScale.z);
    tempScale.y = health/20f;
    healthBar.localScale = tempScale;
    healthText.text = string.Format("{0}%", health);
    }
    ```

4.  保存脚本。
5.  将“生命值文本”对象拖拽到新的“Health Text”参数上。
6.  将“生命值条”对象同时拖拽到“Health Bar”和“Image Color”参数上。
7.  点击“播放”按钮进行测试。

文本会保持实时更新，并且生命值条会根据该值进行缩放。

计算颜色变化会相当简单。在最大值为 20 的情况下，如果生命值小于等于 5，颜色将变为红色，警告玩家被旋转器击中会丢失路径进度。如果生命值大于 15，颜色将变为绿色，表示击中软糖时会获得路径进度。

与其硬编码颜色，不如创建一个渐变，并从其上的对应位置采样颜色。

1.  继续在 GameHUD 脚本中，添加以下变量：

```
    public Gradient gradient; // 生命值条图像的颜色来源
    ```

2.  在 `UpdateHealthGUI` 函数的末尾，添加以下代码：

```
    // 生命值条颜色
    imageColor.color = gradient.Evaluate(tempScale.y);
    ```

3.  保存脚本。
4.  在 Game HUD 组件中，双击渐变的颜色条以打开渐变编辑器。条的上半部分用于 Alpha 值，下半部分用于颜色。
5.  通过点击第一个和最后一个 Alpha 通道标记并调整其值，将它们设置为白色，即 255。对于颜色，点击颜色条下半部分的上方以创建新标记。你可以通过拖拽或输入位置来移动新创建的标记。你可以通过点击所选标记的颜色样本并在常规颜色编辑器中设置来设置不同的颜色。Unity 限制你最多使用八个颜色标记和八个 Alpha 通道标记。
6.  按照图 10-37 设置颜色。

![A323847_1_En_10_Fig37_HTML.jpg](img/A323847_1_En_10_Fig37_HTML.jpg)

图 10-37.

生命值渐变、位置、颜色及其 RGB 值
7.  在 GameHUD 中，在 `Start` 函数中初始化新的生命值显示值：

```
    UpdateHealthGUI(health); // 初始化生命值 GUI
    ```

8.  保存脚本。

要测试此时的功能，你可能会花费额外的时间来躲避旋转器或被助推器吹离航线。为了提高效率，你可以关闭会妨碍测试的游戏对象。

1.  禁用旋转器和助推器。
2.  点击“播放”并累积足够的分数以达到 20。
3.  启用旋转器和助推器。
4.  测试生命值条在分数上下波动时的行为。

生命值条提供了改进的反馈，让玩家随时了解弹珠的生命值状态。



### 暂停游戏

要实现暂停切换功能，你需要在 GameHUD 脚本中通过 `Time.scale` 来操控时间。将时间缩放设置为 0 可以有效地停止游戏运行，但同时允许玩家与 GUI 控件进行交互。

在时间缩放为 0 时停止播放模式会产生一些严重的副作用，因为当你停止播放模式时，它不会自动重置为 1。这可能会阻止碰撞体状态重置、阻止 yield 语句结束，并对任何使用系统时钟的内容造成严重破坏。幸运的是，你将添加一些代码来防止测试过程变得痛苦。

1.  打开 GameHUD 脚本。
2.  创建以下变量：

```
    // 暂停游戏标志
    bool isPaused;
    ```

3.  添加以下函数来切换时间：

```
    public void PauseToggle () {
    if (isPaused) {
    print("取消暂停");
    Time.timeScale = 1.0f;
    isPaused = false;
    }
    else {
    print("已暂停");
    Time.timeScale = 0.0f;
    isPaused = true;
    }
    }
    ```

为了在暂停期间停止播放模式时重新开启时间缩放，你将使用 `OnApplicationQuit`，然后检查是否是编辑器。
4.  添加以下函数以确保时间缩放被重置：

```
    public void OnApplicationQuit() {
    Time.timeScale=1; // 退出时始终重置时间缩放
    }
    ```

5.  保存脚本。

对于之前的 UI 对象，你使用了脚本来更新它们的各种参数以匹配游戏状态。这次，由于切换是交互式的，玩家将改变游戏状态。要从 UI 对象调用函数，你将使用 Toggle 组件的 On Value Changed 标志。与 Unity 中大多数需要创建脚本来持有 `OnValueChanged` 函数的情况不同，UI 系统允许你在对象的 GUI 组件中创建事件，选择包含你想要调用的脚本组件的对象，并指定其中的方法或函数。

提示

从 On Click 事件调用的任何函数或方法都必须声明为 public。

1.  选择 Pause 切换/复选框对象。
2.  在 Toggle 脚本组件中，取消激活 Is On 参数（就在 Toggle Transition 参数上方），这样它在启动时将是关闭状态。
3.  在 Toggle 组件底部，点击加号图标创建一个新的 On Value Changed 事件（如果从包导入时还没有的话）（图 10-38）。

![A323847_1_En_10_Fig38_HTML.jpg](img/A323847_1_En_10_Fig38_HTML.jpg)

图 10-38.

为 Unity UI 组件创建事件
4.  如果尚未设置为 Runtime Only，请立即更改该选项，以避免将来出现 TimeScale 和其他问题。
5.  将 HUD Manager 对象从 Hierarchy 视图拖拽到新事件的 Object 字段。警告：不要从 Project 视图中拖拽。这必须来自 Hierarchy 窗口，因为你需要场景中一个实际的游戏对象实例来调用此代码。
6.  从 Functions 下拉菜单中，选择 GameHUD ➤ PauseToggle( )（图 10-39）。

![A323847_1_En_10_Fig39_HTML.jpg](img/A323847_1_En_10_Fig39_HTML.jpg)

图 10-39.

加载切换状态改变时要调用的方法
7.  点击 Play 并倾斜面板。
8.  点击 Pause 切换开关。计时器停止，动画和物理效果也停止。
9.  再次点击 Pause 切换开关。一切从停止的地方恢复。然而，如果你没有注意到，玩家输入并没有被暂停。仔细想想，这很合理。如果玩家无法与 GUI 交互，他又如何能重新启动游戏呢？当你试图在视图中拖拽以倾斜面板时，问题就出现了。因为点击拖拽更像是一种 UI 类型的输入，它仍然处于活动状态！不仅如此，如果面板被倾斜，游戏现在可能会卡死。
10. 再次暂停游戏。
11. 在 Game 视图中点击并拖拽。

面板像之前一样倾斜，但弹珠保持在游戏暂停时的位置。最简单的解决方案是为 `OnMouseDrag` 函数创建一个标志。你可能会认为，如果禁用一个脚本，就可以阻止其内容被评估，但禁用唯一阻止的是它的 `Start` 函数。

让我们看看如何设置一个标志来防止用户在暂停期间进行干扰。

1.  打开 TiltBoard 脚本。
2.  添加以下变量：

```
    internal bool allowTilt = true; // 暂停倾斜标志
    ```

3.  在 `OnMouseDrag` 函数的顶部，添加以下代码：

```
    if (!allowTilt) return;
    ```

4.  保存脚本。
5.  在 GameHUD 脚本中，添加以下变量以访问 TiltBoard 脚本：

```
    public TiltBoard tiltBoard;
    ```

6.  在 `TogglePause` 函数内部，注释掉 `print("Unpaused")` 这一行，并在其下方添加：

```
    tiltBoard.allowTilt = true;
    ```

7.  注释掉 `print("Paused")` 这一行，并在其下方添加：

```
    tiltBoard.allowTilt = false;
    ```

8.  保存脚本。
9.  将 Board Group 对象分配给 HUD Manager 的新 Tilt Board 参数。
10. 点击 Play 并测试暂停期间的倾斜阻挡。这次，面板在暂停期间纹丝不动。在暂停期间阻止用户输入也防止了在重置过程中暂停的问题。Board Level 功能已经相当完善，是时候将其添加到构建中，并考虑切换关卡或场景了。
11. 停止 Play 模式并保存场景。
12. 打开 Build Settings 窗口并点击 Add Open Scenes。

将两个场景都添加到构建中后，你就可以让玩家在路径完成期间或之后重新启动游戏了。



### 鼓励再玩一局

为了吸引玩家重新开始游戏，你将在玩家完成路径时触发“再玩一次”按钮的动画。`PathCellsManager` 脚本知道何时发生这种情况。它需要与“再玩一次”按钮的 `Animator` 组件建立联系，以便触发动画。

1.  打开 `PathCellManager` 脚本。
2.  添加以下变量：

    ```
    public Animator buttonAni; // 按钮的动画控制器组件
    ```

3.  在 `ProcessWinner` 函数中，`// show menu` 这行代码下方，添加以下内容：

    ```
    buttonAni.Play("ButtonAni");
    ```

4.  保存脚本。
5.  将“再玩一次”按钮拖拽到路径管理器的“Button Ani”新参数上。
6.  点击“播放”并完成路径。

按钮会快速移动到屏幕中央并停下。

当玩家点击该按钮时，应加载“开始菜单”场景。这段代码添加在哪里并不重要，因为它将通过按钮的事件系统来访问。从逻辑上讲，将其与 HUD 的其他代码放在一起是最合理的。

在旧版本的 Unity 中，你通过 `Application.LoadLevel` 来切换关卡。现在这已改为 `SceneManager.LoadScene`，并且需要引用另一个库。

1.  打开 `GameHUD` 脚本，在靠近顶部的位置添加以下内容：

    ```
    using UnityEngine.SceneManagement;
    ```

2.  添加以下函数：

    ```
    public void StartMenu () {
    // 重新开始
    SceneManager.LoadScene ("Start Menu");
    }
    public void PlayAgain () {
    // 重新开始
    SceneManager.LoadScene ("Board Level");
    }
    ```

3.  保存脚本。

使用 `SceneManager.LoadScene` 时，你可以使用场景的构建索引号或其名称。你已经将这两个场景添加到了构建中，但最终会添加一个预加载场景，以使数据保留更顺畅。通过使用关卡名称，你可以在不修改脚本的情况下添加更早的关卡。要调用该函数，你需要为按钮的“On Click”行为添加一个事件。

1.  在层级视图中选择“再玩一次”按钮。
2.  创建一个新的“On Click”事件，并将 HUD 管理器拖拽为对象。
3.  选择 `GameHUD` 的 `PlayAgain()` 作为函数。
4.  保存场景。
5.  点击“播放”，并在路径完成后点击该按钮。此时会加载“棋盘关卡”。
6.  停止播放模式，并对主菜单按钮重复此过程，调用 `StartMenu` 函数。
7.  测试主菜单按钮。

现在，你当然会想回到开始菜单，并将其“开始游戏”按钮连接到棋盘关卡。

## 完成开始菜单

在本章前面部分，你创建了一个简单的开始屏幕。它目前由一个“开始游戏”按钮和一个难度滑块组成。当游戏结束时，玩家可以在按下“再玩一次”按钮后返回开始菜单。这允许玩家根据需要更改难度。

### 加载棋盘关卡

如你所知，加载棋盘关卡很容易。在关卡之间保留数据比听起来要棘手一些。让我们从创建一个脚本来管理开始菜单的 GUI 开始。

1.  打开“开始菜单”场景。
2.  创建一个名为 `Game Manager` 的新空游戏对象。
3.  创建一个名为 `GameManager` 的新 C# 脚本。
4.  将其添加到新的游戏对象上。
5.  在脚本顶部添加以下内容：

    ```
    using UnityEngine.SceneManagement;
    using UnityEngine.UI;
    ```

6.  为“开始游戏”按钮添加以下函数：

    ```
    public void LoadGameLevel () {
    SceneManager.LoadScene ("Board Level");
    }
    ```

7.  保存脚本。
8.  选择“开始游戏”按钮，点击加号为其添加一个新的“On Click”事件。
9.  将游戏管理器拖拽为对象，并从 `GameManager` 中选择 `LoadGameLevel()` 函数。
10. 保存场景。
11. 点击“播放”并按下“开始游戏”按钮。棋盘关卡场景开始运行。
12. 停止播放模式以返回“开始菜单”场景。

### 在关卡之间保留数据

对于难度滑块，你需要在关卡切换时保留玩家选择的设置。为此，你添加一个带有 `DontDestroyOnLoad()` 的 `Awake` 函数。问题是，如果你在关卡和菜单之间来回切换，很快就会产生多个重复的对象。诀窍在于检查你想要的对象是否存在，并根据找到的结果删除多余的对象或实例化一个新的对象。这段代码有点令人困惑，但在大多数游戏中，保持数据在关卡/场景之间的持久性是必要的。

1.  在“开始菜单”场景中，创建一个空游戏对象并将其命名为 `Holder`。
2.  为其分配 `Holder` 标签。
3.  创建一个新的 C# 脚本，命名为 `Persistent`，并将其添加到 `Holder` 对象上。
4.  添加以下变量：

```
    private static Persistent instanceRef;
    ```

5.  添加 `Awake` 函数：

```
    void Awake () {
    if(instanceRef == null) {
    instanceRef = this;
    DontDestroyOnLoad(gameObject);
    }
    else {
    DestroyImmediate(gameObject);
    }
    }
    ```

这段代码检查该对象是否已存在于场景中，如果存在，则删除自身（其父对象）。
6.  将 `Holder` 游戏对象拖拽到“预制体”文件夹中，以创建它的预制体。

接下来，你将创建一个脚本，如果预制体不存在，则将其拉入场景：

1.  创建一个新脚本并将其命名为 `PersistentChecker`。
2.  添加以下变量：

```
    public GameObject holder;
    ```

3.  添加 `Awake` 函数：

```
    void Awake () {
    if (!GameObject.FindWithTag("Holder")) {
    holder = Instantiate(holder);
    holder.name = "Holder";
    }
    }
    ```

4.  保存脚本和“开始菜单”场景，然后打开“棋盘关卡”。

现在，你将创建一种方法来检查 `Holder` 对象是否存在。

1.  创建一个新的空游戏对象并将其命名为 `Check for DDLs`。
2.  将新的 `PersistentChecker` 脚本拖拽到其上。
3.  从“预制体”文件夹中，将 `Holder` 预制体加载到其 `Holder` 字段中。
4.  将 `Check for DDLs` 对象拖拽到“预制体”文件夹中并保存场景。
5.  点击“播放”并在关卡之间来回切换，观察 `Holder` 对象。

`Holder` 对象作为常规场景的附加项出现在每个场景中（图 10-40）。

![A323847_1_En_10_Fig40_HTML.jpg](img/A323847_1_En_10_Fig40_HTML.jpg)

图 10-40.

`Holder` 对象在两个关卡中保持持久性

现在，你可以将滑块数据添加到 `Persistent` 脚本中，与 `GameManager` 脚本共享，然后在棋盘关卡中使用它：

1.  将以下变量添加到 `Persistent` 脚本并保存脚本：

```
    // 使此数据对所有关卡可用
    internal int difficulty = 3; // 难度值
    ```

2.  打开“开始菜单”场景并打开 `GameManager` 脚本。
3.  添加以下变量：

```
    public Slider slider; // 访问滑块
    Persistent persistent; // 携带难度值穿越关卡的对象
    ```

4.  在 `Start` 函数中，定位 `Holder` 对象及其 `Persistent` 组件：

```
    persistent = GameObject.FindWithTag("Holder").GetComponent();
    ```

5.  在 `Start` 函数中将存储的难度值应用于滑块值：

```
    slider.value = persistent.difficulty;
    ```

到目前为止，玩家可以更改滑块的值，但它尚未与 `difficulty` 变量关联。为了跟踪其何时被更改，你将创建一个 `UpdateSliderValue` 函数，并通过滑块的事件系统访问它。

1.  添加以下 `UpdateSliderValue` 函数：

```
    public void UpdateSliderValue () {
    // 获取滑块值并更新 Persistent 脚本中的难度
    if(persistent) {
    persistent.difficulty = (int)slider.value;
    }
    }
    ```



2.  保存脚本。
3.  将“难度滑块”拖拽到游戏管理器的新“滑块”参数上。
4.  在层级视图中选中“难度滑块”。
5.  在`OnValueChanged`部分添加一个新事件。
6.  将 GameManager 拖拽为对象，并选择 GameManager 的`UpdateSliderValue()`作为函数。现在是完善滑块功能的好时机。
7.  将最小值设为 1，最大值设为 5，勾选“整数”复选框，并将（起始）值设为 3。
8.  保存场景，然后测试，确保滑块在关卡之间保留了你设置的值。

`difficulty`值将在加载棋盘关卡时被使用。它将用于修改转盘和料斗的设置，使游戏玩法更有趣。接下来，你将开始使用难度滑块的值来影响游戏玩法：

1.  在 Traveler 脚本中，添加以下变量：

```
    Persistent persistent; // 保存难度设置
    ```

2.  在`Start`函数的顶部，使用`difficulty`值根据难度调整转盘`speed`（速度）：

```
    persistent = GameObject.FindWithTag("Holder").GetComponent();
    speed = 3 * persistent.difficulty + Random.Range(0,3);
    ```

经过新的调整，当在`Random.Range`中使用时，整数形式的速度将提供更明显的变化。
3.  将速度变量改为 int 类型，同时移除 8 后面的 f，然后保存脚本。

如果你愿意，可以在`Start`函数的底部添加一个`print`语句，以便在每次启动棋盘关卡时查看赋值情况。

在 Popper_Hopper 脚本中，难度值将用于影响软糖在跳转到另一个位置之前停留的时间。

1.  打开 Popper_Hopper 脚本。
2.  添加以下变量：

```
    Persistent persistent; // 保存难度设置
    ```

3.  在`Start`函数的底部，添加以下内容：

```
    persistent = GameObject.FindWithTag("Holder").GetComponent();
    onTime = (6 - persistent.difficulty) + Random.Range(0,3);
    ```

4.  再次用可能的难度值范围测试这个公式。
5.  保存脚本。
6.  点击“播放”并测试游戏。在每次重玩时，将难度值调整到极端值。
7.  如果你觉得结果可以改进，可以在任一脚本中微调这些调整。

## 使用游戏手柄与 GUI 交互

如果你一直在担心如何让使用游戏手柄的用户与你的新 GUI 交互，那么你会很高兴听到 Unity 已经为你集成了这项功能。正如你在第 5 章中所见，许多预设的“虚拟”输入控件已经包含了摇杆版本，或者对于按钮（键盘和鼠标）来说，包含了“替代”输入。默认情况下，Unity 通过使用水平和垂直输入，将 x 和 y 轴（左摇杆）映射到了 GUI 导航。

让我们先检查默认映射，看看它如何与你的 UI 交互。当然，第一步是插入或激活（对于蓝牙）你的游戏手柄。

1.  打开或插入你的游戏手柄。
2.  打开“开始菜单”并点击“播放”。
3.  上下拨动左摇杆，看看是否有反应。没有明显的反应。事实证明，你需要进行一个小设置，才能让游戏手柄导航 UI 元素。
4.  停止播放模式，在层级视图中选择 EventSystem 对象。注意“First Selected”参数的数值字段。它需要一个游戏对象。
5.  打开 Canvas，将“Play Button”拖拽到 EventSystem 的“First Selected”字段中。
6.  点击“播放”，上下拨动左摇杆。你现在应该会看到“Play Button”的高亮随着焦点变化而开启和关闭。
7.  当“Play Button”未高亮时，用左摇杆测试左右方向。这次滑块可以工作了。如果你对移动的卡顿感到疑惑，请记住它的最大值是 5，并且设置为使用整数。你可能已经意识到，最明显的一点是，使用游戏手柄导航时，将“Highlight”参数设置为白色以外的颜色非常重要。颜色高亮是叠加的，而白色会被忽略。
8.  停止播放模式，选择“难度滑块”。
9.  将其“Highlighted Color”设置为白色以外的颜色。
10. 点击“播放”并测试结果。

效果相当难看。让我们尝试为“Highlighted Color”使用不同的图像。

1.  停止播放，将“难度滑块”的“Transition”设置为“Sprite Swap”。
2.  选择 UI Assets 文件夹，右键单击，选择“Import Package Custom ➤ Package”。
3.  从第 10 章的 Assets 文件夹中，选择“RedButtonSprite”并点击“Import”。一个漂亮的、闪亮的红色版 BlueButton 已经过 9-slice 处理，可以随时使用。
4.  在“难度滑块”组件中，将新的 RedButton 添加为“Highlighted Sprite”。
5.  点击“播放”并用游戏手柄测试。新的添加看起来好多了。不过，在更改后检查原始功能总是一个好主意。
6.  切换到鼠标，悬停，然后拖拽手柄。拖拽过程中手柄会恢复为蓝色。
7.  停止播放模式，将 RedButton 添加到“Pressed Sprite”字段。
8.  点击“播放”并测试两种导航方式。这次两种方式都运行良好。现在，你当然可能想知道如何“按下”一个高亮的按钮。快速检查输入管理器会发现，Unity 已经将其两个“Submit”输入之一映射到了“Joystick 0 button”，即游戏手柄上的 A 按钮。
9.  循环切换到“Play”按钮，按下游戏手柄的 A 按钮。游戏关卡被加载，但尚未连接以使用游戏手柄。
10. 停止播放模式并保存场景。

现在，你将在棋盘关卡中激活游戏手柄导航，看看它是否有什么意外之处。

1.  打开棋盘关卡场景。
2.  选择 EventSystem 对象，然后从“Game Level GUI ➤ Canvas ➤ Pause Label”中，将“Pause”对象拖拽到“First Selected”字段。
3.  点击“播放”并测试游戏手柄导航。
4.  在此过程中，尝试使用上下方向键。



事实证明，Unity 用于 UI 导航的水平和垂直轴已经被用来倾斜棋盘（来自第 6 章）。此时，你需要对控制方式做出关键决策。Unity 的默认设置通常相当标准，但如果更好的控制方式能让你的游戏玩法受益，你就应该更改它们。棋盘倾斜所需的技巧远比在 UI 元素间循环切换要精细得多，因此你将把 UI 导航切换到辅助摇杆（轴 4 和轴 5），并为棋盘倾斜创建几个新的虚拟输入。

1.  打开输入管理器。
2.  右键点击第二个水平元素并选择“复制数组元素”来复制它。
3.  将其中一个重命名为 Horizontal2。
4.  以同样的方式复制第二个垂直元素。
5.  将其中一个重命名为 Vertical2。
6.  在水平输入中，将轴从 X 轴更改为第 4 轴（摇杆）。
7.  在垂直输入中，将轴从 Y 轴更改为第 5 轴（摇杆）。提示 使用垂直和水平轴的 UI 分配可以在 EventSystem 的独立输入模块组件中找到。更改了 X 和 Y 输入的名称后，你必须更新 Tiltboard 脚本以匹配。
8.  打开 Tiltboard 脚本。
9.  在 `Update` 函数中，将 `"Horizontal"` 改为 `"Horizontal2"`，将 `"Vertical"` 改为 `"Vertical2"`：

```
    float xRotation = Input.GetAxis("Vertical2")  * speed * Time.deltaTime;
    float zRotation = -Input.GetAxis("Horizontal2")   * speed * Time.deltaTime;
    ```

10. 保存脚本并测试新的分配。

现在左摇杆控制棋盘倾斜，右摇杆控制 UI 导航。

暂停复选框/开关应该有一个高亮状态，但使用 RedButton 作为高亮状态在视觉上不如用于滑块时效果好。这次，你可以尝试为复选框做一个简单的透明度变化。

1.  停止播放模式并选择暂停开关。
2.  将其正常颜色设置为中等深灰色，RGB 80, 80, 80，完全不透明度 255。
3.  将其高亮颜色设置为白色，完全不透明度 255。
4.  点击播放，并通过导航离开和进入暂停复选框来测试。现在，当暂停 UI 元素获得焦点时，更容易被识别。如果你想知道为什么选择暂停作为首选选中项，那是为了让玩家无需先导航到它就能切换开关。主菜单和开始按钮不像在受到横冲直撞的薄荷糖攻击前能够暂停游戏那样紧迫。
5.  停止播放模式并保存场景和项目。

有了简单的 GUI、开始菜单和游戏控制器，在下一章中，你将添加一个奖励系统，以吸引玩家花钱来提高轻松获胜的机会。

## 总结

在本章中，你了解了 Unity 最新的 UI 系统，发现 GUI 对象与 3D 对象类似，都是由组件构成，并且实际上存在于 3D 空间中。将场景视图切换到 2D 选项后，你发现 GUI 对象可以轻松对齐和吸附。你发现的一个关键特性是锚定系统，其中四个角点的位置决定了对象是缩放还是相对于屏幕的一个或多个边界保持其位置。你了解到 Canvas Scaler 组件是优雅处理分辨率和宽高比变化的关键因素。

将编辑器的默认行为模式更改为 2D 后，你能够将 GUI 纹理作为精灵类型导入，并了解到它们可以是单个图像，也可以切片成多个图像，用于各种 Unity UI 组件。与之前的 Unity GUI 系统一样，你发现按钮和其他背景的图像可以利用 9 切片技术，该技术使图像边框保持正确，同时中心部分按比例缩放以适应。对于背景图像，你了解到最好在 Canvas Scaler 中锁定宽度或高度以进行裁剪，而不是允许非均匀缩放。

在导入用于棋盘关卡的 Unity 包后，你亲身体验了使用 GUI 组件内置事件系统调用现有函数。有了游戏 GUI，你接着创建了一个计时器来给玩家施加一点压力，然后公开了生命值系统以提供鼓励。

考虑到移动平台，你创建了一种暂停游戏的方法，发现暂停不会影响玩家的输入，只会影响游戏物理和动画。接下来，你通过 `SceneManager.LoadScene` 将开始菜单场景和棋盘关卡连接起来，还学习了如何在菜单和关卡之间保持数据持久化。最后，你初步了解了 Unity 的 UI 系统如何适应游戏控制器的使用。

