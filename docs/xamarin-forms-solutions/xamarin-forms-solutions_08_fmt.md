# 2. 用户界面

智能手机已经侵入了我们的生活。无论是锻炼、阅读邮件、查看社交媒体，还是办理银行业务，我们在智能手机上执行的所有这些不同类型的活动中，很大一部分都来自于这些应用通过其用户界面所提供的体验。一个好的用户界面旨在满足用户的需求，并使其体验愉快和满意。

在第 1 章中，我们讨论了`Xamarin.Forms`用户界面是如何作为其支持的不同平台之上的一个抽象层。我们还讨论了如何在`XAML`或代码中创建我们的用户界面。在本章中，我们将探讨在创建我们自己的用户界面时需要了解的一些常见概念。

本章还将探讨一些更高级的用户界面概念，例如使用现有的`Xamarin.Forms`动画以及创建你自己的动画。使用自定义字体也是我们经常需要做的事情，因此本章也会对此进行介绍。

代码共享和复用是`Xamarin.Forms`中的一个重要概念。这就是为什么我们还将深入探讨如何使用自定义绑定创建可复用的控件。为了结束本章，我们将介绍手势的基础知识，因为通过直观的手势导航应用正变得越来越普遍。

## 探索布局选项

在屏幕上构建和定位信息是创建美观用户界面的较难任务之一。幸运的是，`Xamarin.Forms`提供了一些开箱即用的控件，我们可以用它们来更好地构建我们的数据。我们将通过深入介绍其中的许多控件来开始本章，为你提供能够为特定任务选择正确控件所需的工具。

### 使用正确的布局控件

由于每个布局控件都以自己的方式工作，因此理解每个控件的作用以及它们如何有益于我们的用户界面设计非常重要。我们可以以各种不同的组合方式组合所有这些布局，以实现我们追求的外观和感觉。图 2-1 展示了所有不同可用布局类型的比较。我们将在本章中更详细地描述其中的大多数类型。

![A469504_1_En_2_Fig1_HTML.jpg](img/A469504_1_En_2_Fig1_HTML.jpg)

**图 2-1** Xamarin Forms 中可用的不同布局类型

### `StackLayout`

`StackLayout`是最简单的布局控件之一。它只是以水平或垂直方式堆叠其所有子元素。`StackLayout`使我们能够创建非常简单的线性布局，但也允许我们通过在其中嵌套其他布局控件来创建更复杂的布局。

每个`StackLayout`在其每个子控件之间应用一个小的边距，该边距由`Spacing`属性控制。此属性的默认值是六个设备无关单位。清单 2-1 中的示例展示了如何创建一个`StackLayout`。

```
Listing 2-1 A Simple StackLayout That Stacks All of Its Children Vertically
```

清单 2-1 中所示示例的结果如图 2-2 所示。

![A469504_1_En_2_Fig2_HTML.jpg](img/A469504_1_En_2_Fig2_HTML.jpg)

**图 2-2** 在 iOS 和 Android 上使用 `StackLayout`

### `RelativeLayout`

`RelativeLayout`用于相对于其父布局或另一个布局来定位和调整项目大小。要定义`RelativeLayout`中视图的行为，我们可以使用约束。每个视图都可以使用`XConstraint`和`YConstraint`进行约束，这使我们能够在 X 轴（水平）或 Y 轴（垂直）上约束视图的位置，或者两者都约束。

我们还可以使用`WidthConstraint`和`HeightConstraint`来约束视图的大小。一个约束由几个属性组成，我们可以使用这些属性来影响元素的定位方式：

*   **Type** — 定义约束是相对于父视图还是另一个视图。

*   **Property** — 用作约束基础的属性。

*   **Factor** — 应用于属性值的因子。

*   **Constant** — 值的偏移量。

*   **ElementName** — 此约束所相对于的视图的名称（如果不是父视图）。

在`XAML`中定义约束时，我们可以将这些属性全部组合到一个附加属性中。清单 2-2 中显示的示例展示了如何做到这一点。

```
Listing 2-2 Setting Up Constraints on a RelativeLayout
```

查看此示例时，我们可以看到这里发生了几件事。我们首先看到的是，我们使用附加属性`XConstraint`和`YConstraint`来约束我们的`StackLayout`。

要创建一个约束，我们使用`ConstraintExpression`，它是一个包含定义约束所需的所有属性的对象。在此示例中，约束基于父容器的宽度和高度。我们以这样一种方式约束示例中的`StackLayout`，使其定位在其父容器高度和宽度的一半（0.5）处。然后，由于定义的`Constant`值，布局的 X 和 Y 值会减少 10 个设备无关单位。图 2-3 显示了此示例在设备上的效果。请记住，视图的默认锚点位于其左上角，这就是定位应用于该点的原因。

![A469504_1_En_2_Fig3_HTML.jpg](img/A469504_1_En_2_Fig3_HTML.jpg)

**图 2-3** 在 iOS 和 Android 上使用 `RelativeLayout`

### `AbsoluteLayout`

`AbsoluteLayout`控件可用于相对于其自身的大小和位置来定位和调整元素大小。其工作方式类似于 HTML/CSS 中元素的绝对定位。`AbsoluteLayout`使得将元素对齐到屏幕的一侧或居中元素变得容易。

我们锚定元素的方式是`AbsoluteLayout`的核心。视图内元素的默认锚点始终位于其容器的左上角。要在`AbsoluteLayout`中定位元素，我们可以使用以下四个值：

*   **X** — 锚点的水平位置。

*   **Y** — 锚点的垂直位置。

*   **Width** — 视图的宽度。

*   **Height** — 视图的高度。

这些值中的每一个都有一个比例值或一个绝对值。比例值的范围从 0 到 1，并在其父级内调整视图大小。将 0.5 的比例宽度值应用于包含在宽度为 500 个设备无关单位的布局控件中的控件，将得到一个宽度为 250 个设备无关单位的控件。

要提供这些值，需要将它们包装在一个`Rectangle`对象中。每个标签都有一个`LayoutBounds`和一个`LayoutFlags`附加属性。`LayoutBounds`附加属性接受这个`Rectangle`对象，以允许你定义 X、Y、宽度和高度。

`LayoutFlags`属性有以下选项可用：

*   **None** — 所有值都被解释为绝对值。这是默认行为。

*   **All** — 所有值都被解释为比例值。

*   **WidthProportional** — 只有宽度被解释为比例值，而其他值被解释为绝对值。

*   **HeightProportional** — 只有高度被解释为比例值，而其他值被解释为绝对值。

*   **XProportional** — 只有 X 值被解释为比例值，而其他值被解释为绝对值。

*   `YProportional`——仅将 Y 值解释为比例值，其他值解释为绝对值。

*   `PositionProportional`——仅将 X 和 Y 值解释为比例值，其他值解释为绝对值。

*   `SizeProportional`——仅将宽度和高度解释为比例值，其他值解释为绝对值。

那么，我们如何结合这两个属性来定位视图呢？清单 2-3 展示了在 `AbsoluteLayout` 中使用 `LayoutBounds` 和 `LayoutFlags`（在适用情况下）定位五个 `Label` 的示例。

```
清单 2-3 在 XAML 中使用 AbsoluteLayout 并定义其边界
```

此代码示例生成的屏幕如图 2-4 所示。我们可以看到每个 `Label` 在 `AbsoluteLayout` 中都有一个特定的位置。

![A469504_1_En_2_Fig4_HTML.jpg](img/A469504_1_En_2_Fig4_HTML.jpg)

图 2-4 在 iOS 和 Android 上使用 AbsoluteLayout

## Grid

`Grid` 布局本质上是一个包含行和列的表格。然而，网格的主要目的并非显示表格数据。`Grid` 控件的行和列纯粹用于在页面上结构化其他控件，除了高度和宽度之外，它们本身没有任何样式属性。

设置 `Grid` 需要通过 `RowDefinitions` 和 `ColumnDefinitions` 分别定义行和列。这些对象定义了行和列的大小，可以设置为以下三个值之一：

*   绝对值——行或列将采用此固定大小。

*   比例值——通过使用星号（`*`），我们可以按比例调整行和列的大小。

*   自动——根据其内容自动调整行或列的大小。

清单 2-4 中的示例展示了一个简单的 `Grid` 设置，探索了所有这些选项。

```
清单 2-4 在 XAML 中使用所有单位类型创建 Grid
```

此 `Grid` 包含三行，其中最后一行恰好高 150 个设备无关单位。剩余高度由另外两行均分，其中第一行的高度是中间行的三倍。它还包含两列，其中第一列的大小根据其内容调整，剩余的可用宽度由第二列占据。

要将控件放置到特定的行或列中，我们首先需要将它们添加为 `Grid` 的子元素。在 XAML 中，我们可以使用附加属性 `Grid.Row` 和 `Grid.Column` 来定义控件应放置的行和列。请记住，这些值是基于零的编号序列，这意味着第一行和第一列由值 0 标识。其他选项，如 `Grid.RowSpan` 和 `Grid.ColumnSpan`，允许我们将一个控件同时放置到多行或多列中。通过在 `Grid` 上使用 `RowSpacing` 和 `ColumnSpacing` 属性，我们可以定义每行和每列之间的固定间距。清单 2-5 展示了如何使用这些附加属性的示例。

```
清单 2-5 在 XAML 中使用附加的 Grid 选项
```

此示例的结果如图 2-5 所示。

![A469504_1_En_2_Fig5_HTML.jpg](img/A469504_1_En_2_Fig5_HTML.jpg)

图 2-5 在 iOS 和 Android 上使用 Grid

## ScrollView

我们不可避免地会遇到这样一种情况：我们试图在屏幕上显示的内容超出了可用空间。这时 `ScrollView` 就派上了用场。顾名思义，我们可以使用它来确保超出屏幕的内容可以滚动查看，因此分辨率较小的设备用户也可以使用该应用。`ScrollView` 还可以在键盘弹出时自动向上移动内容。

请参见清单 2-6。

```
清单 2-6 在 XAML 中定义 ScrollView
```

清单 2-6 中显示的示例使用了 `ScrollView` 的滚动功能。`BoxView` 对于任何正常屏幕分辨率来说都太高了，因此它会将 Label 推出屏幕。但是，因为我们将 `StackLayout` 包裹在 `ScrollView` 中，所以我们可以向下滚动以到达 Label。如果我们没有将内容包裹在 `ScrollView` 中，这是不可能的。`ScrollView` 还有一些额外的属性供我们使用：

*   `ContentSize`——提供一个 `Size` 对象，表示 `ScrollView` 内容的大小。

*   `Orientation`——表示滚动方向，可以是 `Both`、`Horizontal` 或 `Vertical`。

*   `ScrollX`——指示当前的横向滚动位置。

*   `ScrollY`——指示当前的纵向滚动位置。

*   `HorizontalScrollBarVisibility`——定义是否显示横向滚动条。

*   `VerticalScrollBarVisibility`——定义是否显示纵向滚动条。

`ScrollView` 还为我们提供了一些其他有趣的选项。我们可以使用其 `ScrollToAsync` 方法滚动到特定的子视图或 `ScrollView` 的特定坐标。此方法还接受一个布尔值，指示滚动运动应该是平滑动画还是即时完成。最后，当滚动到特定的子视图时，我们可以使用 `ScrollToPosition` 枚举：

*   `Start`——将子视图滚动到 `ScrollView` 可见部分的起始位置。

*   `End`——将子视图滚动到 `ScrollView` 可见部分的末尾。

*   `Center`——将子视图滚动到 `ScrollView` 可见部分的中心。

*   `MakeVisible`——滚动子视图，使其在视图中可见。

如果我们想知道用户何时在我们的 `ScrollView` 中进行了滚动，我们可以处理 `Scrolled` 事件。需要注意的是，此事件仅在滚动完成时才会触发。事件处理程序接收 `ScrolledEventArgs`，它具有 `ScrollX` 和 `ScrollY` 属性，指示滚动完成后 `ScrollView` 的最终位置。

## 确定正确的对齐和扩展

每个 Xamarin.Forms 视图都可以在水平和垂直方向上进行对齐。为此，我们使用 `HorizontalOptions` 和 `VerticalOptions` 属性。每个可能的选项对视图的对齐和扩展都有不同的影响。可用选项在 `LayoutOptions` 结构中定义。`HorizontalOptions` 和 `VerticalOptions` 的默认选项都是 `Fill`。有效值为：

*   `Start`

*   `Center`

*   `End`

*   `Fill`

*   `StartAndExpand`

*   `CenterAndExpand`

*   `EndAndExpand`

*   `FillAndExpand`

### 对齐

控件的对齐决定了视图在其父布局中的定位方式。这仅适用于父布局有可用空间来定位控件的情况。`Start`、`Center`、`End` 和 `Fill` 值可用于定义视图的对齐方式。

*   水平对齐时，`Start` 将元素置于左侧。对于垂直对齐，元素位于其父元素的顶部。

*   水平对齐时，`End` 将元素置于右侧。对于垂直对齐，元素位于其父元素的底部。

*   `Center` 值在水平和垂直方向上将元素居中。

*   `Fill` 值确保元素在水平应用时填充其父元素的整个宽度。对于垂直对齐，元素将填充其父元素的整个高度。

所有对齐选项的示例如图 [2-6](#A469504_1_En_2_Chapter.

### 使用对齐和扩展选项

![A469504_1_En_2_Fig6_HTML.jpg](img/A469504_1_En_2_Fig6_HTML.jpg)

**图 2-6** 在 iOS 和 Android 上使用对齐和扩展选项

### 扩展

`Expansion`（扩展）定义了控件在父控件中是否应消耗额外的可用空间。为了提供这种行为，所有可用的`LayoutOptions`值都有一个以`AndExpand`为后缀的变体。当定义`StartAndExpand`、`CenterAndExpand`、`EndAndExpand`或`FillAndExpand`时，元素将在对齐后占用任何未使用的可用空间。

关于扩展，我们还需要考虑以下几点：

- 未使用的空间由所有启用了扩展的子元素平均共享。

- 当没有未使用的可用空间时，扩展选项无效。

- 使用`Fill`时，我们为视图提供的任何宽度或高度值都将被覆盖。

所有扩展选项的示例也显示在图 2-6 中。

## 边距和内边距

在视图上定义`Margin`（边距）或`Padding`（内边距）可以影响该视图在屏幕上的渲染方式。这两个属性是相关的：

- `Margin`定义了元素与其相邻元素之间的空间量。边距可以应用于 Xamarin.Forms 提供的所有不同`Layout`类和`View`类。

- `Padding`定义了元素与其子元素之间的空间量。设置内边距可以将控件与其内容分开。内边距可以应用于 Xamarin.Forms 提供的所有不同`Layout`类。

在指定边距和/或内边距时，我们需要考虑这些值会被添加到应用它们的控件的高度和/或宽度上。例如，当给一个元素设置 20 个设备无关单位的边距和 30 个设备无关单位的内边距时，该元素与其他元素之间的距离至少为 50 个设备无关单位。

### 指定厚度值

边距和内边距都使用`Thickness`结构来表示。创建厚度实例有三种方式：

- **使用单个值**——这意味着我们提供的值将应用于元素的四个边（左、上、右、下）。这意味着指定 20 个设备无关单位的内边距会使元素的宽度和高度各增加 40 个设备无关单位。

- **使用两个值**——使用两个值实例化`Thickness`意味着第一个值水平应用（左和右），第二个值垂直应用（上和下）。

- **使用四个值**——使用全部四个值允许我们区分元素的左、上、右、下边，从而对元素及其子元素的位置拥有最大控制权。

清单 2-7 中显示的示例涉及了所有这三种选项。

```
Listing 2-7 Applying a Padding and a Margin in XAML Using the Thickness Structure
```

## 介绍 FlexLayout

`FlexLayout`是 Xamarin.Forms 3.0 中引入的一种特殊布局控件。它的工作方式类似于`StackLayout`，根据`Direction`属性在水平或垂直交叉轴上显示其子控件。然而，当子控件过多无法在屏幕上显示时，它能够进行换行，从而创建灵活的盒式布局。在对其子控件进行对齐和间距设置时，它还支持多种选项。

由于其灵活性，`FlexLayout`可以作为`StackLayout`的直接替代品。然而，`FlexLayout`开箱即用地为我们提供了更多选项。

让我们看一下清单 2-8 中的示例，其结果如图 2-7 所示。

```
Listing 2-8 A Simple FlexLayout Defined in XAML, Acting Similar to a StackLayout
```

我们将`Direction`属性设置为`Column`，这会导致所有子元素排列成单列，类似于垂直方向的`StackLayout`。`AlignItems`属性设置为`Center`，意味着所有子元素水平居中。与`StackLayout`相比，这是一个巨大的改进，因为在`StackLayout`中我们需要为每个子元素单独设置此项。最后，我们将`JustifyContent`属性设置为`SpaceEvenly`。这会导致所有元素在可用高度上均匀分布。这类似于在每个子元素上设置`VerticalOptions`属性，但使用`FlexLayout`实现起来要容易得多。

![A469504_1_En_2_Fig7_HTML.jpg](img/A469504_1_En_2_Fig7_HTML.jpg)

**图 2-7** 一个充当垂直方向 StackLayout 的 FlexLayout

由于`FlexLayout`中可用的属性数量众多，我们应该更深入地了解它们是什么以及如何使用它们来创建我们想要的布局。其中一些属性作为附加属性（attached properties）起作用，这意味着它们可以在子元素上设置，以决定它们如何与`FlexLayout`交互。

## 方向

`Direction`属性是`FlexDirection`类型的枚举，可以包含以下四个值之一：

- `Column`——垂直堆叠项目，从顶部开始，类似于垂直方向的`StackLayout`。

- `Row`——默认值，水平堆叠项目，从左侧开始，类似于水平方向的`StackLayout`。

- `ColumnReverse`——垂直堆叠项目，但顺序相反，从底部开始。

- `RowReverse`——水平堆叠项目，但顺序相反，从右侧开始。

所有这些选项都按列出的顺序显示在图 2-8 中（从左到右，从上到下）。

![A469504_1_En_2_Fig8_HTML.png](img/A469504_1_En_2_Fig8_HTML.png)

**图 2-8** 图示`Direction`属性的选项

## 换行

`Wrap`属性是`FlexWrap`类型的枚举，可以包含以下三个值之一：

- `NoWrap`——默认值，不进行任何换行，意味着项目会被调整大小以适应屏幕。此行为可以通过使用`Shrink`属性来影响。

- `Wrap`——对项目进行换行，意味着当一个项目不适合屏幕时，它会根据`Direction`属性移动到下一行或下一列。

- `Reverse`——与`Wrap`选项相同，但项目按相反顺序排列。

所有这些选项都按列出的顺序显示在图 2-9 中（从左到右）。

![A469504_1_En_2_Fig9_HTML.jpg](img/A469504_1_En_2_Fig9_HTML.jpg)

**图 2-9** 图示`Wrap`属性的选项

## 内容对齐

`JustifyContent`属性是`FlexJustify`类型的枚举，可以包含以下六个值之一：

- `Start`——默认值，将项目对齐到屏幕左侧。

- `Center`——将项目对齐到屏幕中心。

- `End`——将项目对齐到屏幕右侧。

- `SpaceBetween`——将剩余空间平均分配给所有项目。

- `SpaceAround`——将剩余空间平均分布在所有项目周围。

- `SpaceEvenly`——将剩余空间平均分配在项目之间、第一个项目之前和最后一个项目之后。

所有这些选项都显示在图 2-10 中以说明其行为。

![A469504_1_En_2_Fig10_HTML.jpg](img/A469504_1_En_2_Fig10_HTML.jpg)

## AlignItems

`AlignItems`属性与`AlignContent`一起，决定了子元素在交叉轴上的对齐方式。当某个特定元素需要不同的值时，我们可以使用`AlignSelf`附加属性来覆盖通过此属性设置的值。`AlignItems`属性是`FlexAlignItems`类型的枚举，可以包含以下四个值之一：

- `Stretch` — 默认值，拉伸子元素以填充屏幕。

- `Start` — 将子元素对齐到每行或每列的起始位置。

- `Center` — 将子元素对齐到每行或每列的中心位置。

- `End` — 将子元素对齐到每行或每列的末尾位置。

所有这些选项如图 2-11 所示，以说明其行为。

![A469504_1_En_2_Fig11_HTML.png](img/A469504_1_En_2_Fig11_HTML.png)

**图 2-11** `AlignItems`属性的可用选项示意图

## AlignContent

与`AlignItems`类似，`AlignContent`属性也在交叉轴上对齐元素，但它对齐的是整行或整列，而非单个元素。`AlignContent`属性是`FlexAlignContent`类型的枚举，可以包含以下七个值之一：

- `Stretch` — 默认值，拉伸内容以填充屏幕。

- `Start` — 将内容对齐到屏幕的起始位置。

- `Center` — 将内容对齐到屏幕的中心位置。

- `End` — 将内容对齐到屏幕的末尾位置。

- `SpaceBetween` — 将剩余空间平均分配到所有行或列之间。

- `SpaceAround` — 将剩余空间平均分配到所有行或列的周围。

- `SpaceEvenly` — 将剩余空间平均分配到每行或列之间，以及第一行/列之前和最后一行/列之后。

应用`Start`、`Center`和`End`值的结果如图 2-12 所示，以说明其行为。

![A469504_1_En_2_Fig12_HTML.png](img/A469504_1_En_2_Fig12_HTML.png)

**图 2-12** `AlignContent`属性的部分可用选项示意图

应用`SpaceBetween`、`SpaceAround`和`SpaceEvenly`值的结果如图 2-13 所示，以说明其行为。

![A469504_1_En_2_Fig13_HTML.jpg](img/A469504_1_En_2_Fig13_HTML.jpg)

**图 2-13** `AlignContent`属性的更多可用选项示意图

## AlignSelf

`AlignSelf`附加属性是`FlexAlignSelf`类型的枚举，可以包含以下五个值之一：

- `Auto` — 默认值，继承`FlexLayout`上`AlignItems`属性设置的值。

- `Stretch` — 拉伸该元素以填充屏幕。

- `Start` — 将该元素对齐到每行或每列的起始位置。

- `Center` — 将该元素对齐到每行或每列的中心位置。

- `End` — 将该元素对齐到每行或每列的末尾位置。

由于这是一个附加属性，我们可以将其添加到`FlexLayout`的任何子元素上。此属性允许我们为特定元素覆盖在`FlexLayout`的`AlignItems`属性中指定的值，从而对元素的对齐方式提供更高级别的控制。

## Order

`Order`附加属性允许我们影响`FlexLayout`中子元素的排列顺序。当未指定顺序时，每个控件按照其添加到`FlexLayout`的`Children`属性中的顺序进行排列。通过指定`Order`属性，我们可以覆盖其位置。未指定顺序的子元素将按照它们被添加到`FlexLayout`的顺序进行排列。

## Basis

`Basis`附加属性指示分配给其所应用的`FlexLayout`子元素的空间大小。

使用`Basis`属性，我们可以指定一个元素在`FlexLayout`主轴方向上占用的空间量。此属性是`FlexBasis`类型，这是一个结构体，允许我们以设备无关单位或可用大小的百分比来指定所需的大小。默认值是`FlexBasis.Auto`，这意味着将使用子控件请求的宽度或高度。清单 2-9 展示了设置`Basis`属性的示例。

```
Listing 2-9 Setting the Basis Property Using Device-Independent Units or a Percentage
```

图 2-14 所示的示例展示了为`Basis`属性设置的几个不同选项。如果`Basis`设置为 100%，子元素将占据`FlexLayout`的整个高度。在这种情况下，它还会换行到下一列并占据该列的整个高度。此行为也在图 2-14 中进行了说明，其中左侧截图显示两个`Label`元素的`Basis`设置为设备无关单位的绝对值。右侧截图显示相同的示例，但`Basis`属性设置为 100%。请注意，`Label`元素显示为按`Row`方式排列，但`Direction`属性实际上设置为`Column`。

![A469504_1_En_2_Fig14_HTML.jpg](img/A469504_1_En_2_Fig14_HTML.jpg)

**图 2-14** 使用`Basis`属性缩放子元素

## Grow

`Grow`属性是一个大于或等于 0 的浮点值，当我们在`Wrap`属性中使用`NoWrap`值时，这一点很重要。通常，当子元素的宽度或高度小于可用空间时，子元素会调整大小以适合屏幕。通过为`Grow`属性指定一个正值，我们可以优先考虑哪些控件应占用`FlexLayout`中的可用空间。

将`Grow`值设置为正值表示给定元素应占用主轴上的所有剩余空间。当多个元素设置了正值的`Grow`时，剩余空间将在这些元素之间共享。`Grow`属性的值定义了这些元素之间应如何按比例调整大小。图 2-15 展示了使用`Grow`属性的示例。

![A469504_1_En_2_Fig15_HTML.jpg](img/A469504_1_En_2_Fig15_HTML.jpg)

**图 2-15** 使用`Grow`属性在使用`NoWrap`时优先控制控件

在此示例中，左侧截图中的标签没有设置`Grow`值。在右侧截图中，第二个项目的`Grow`值为 2，第四个项目的`Grow`值为 3。这意味着这两个项目将占用所有剩余空间，并以 2:3 的比例在它们之间平均分配。

### Shrink

`Shrink`属性是一个大于 0 的浮点值，当我们在`Wrap`属性中使用`NoWrap`值时，这一点很重要。它与`Grow`属性完全相反，这意味着当子元素的宽度或高度大于可用空间时，子元素会调整大小以适合屏幕。通过为`Shrink`属性指定一个值，我们可以优先考虑哪些控件应以完整尺寸显示。

将`Shrink`值设置为 0 意味着该元素将尽可能以其完整尺寸显示。默认值为 1，因此设置大于 1 的值意味着该元素将比其他元素收缩得更多。我们也可以同时使用`Grow`和`Shrink`来适应元素大小可能在太小无法适应屏幕或太大无法适应屏幕之间变化的情况。图 2-16 展示了使用`Shrink`属性的示例。

![A469504_1_En_2_Fig16_HTML.jpg](img/A469504_1_En_2_Fig16_HTML.jpg)

### 图 2-16 使用 `Shrink` 属性在启用 `NoWrap` 时对控件进行优先级排序

在左侧示例中，每个标签的默认 `Shrink` 值均为 1。这意味着所有项目会被等比例缩放以适应屏幕。在右侧示例中，第二个和第六个项目的 `Shrink` 值为 4，而第四个项目的 `Shrink` 值为 6。如您所见，这改变了这些项目相对于其他项目的缩放方式。

## 基于数据更改 UI

我们可能会遇到需要根据事件或数据变化来更改控件外观的场景。实现这一目标有多种方式，但最简单的方式是在 Xamarin.Forms 中使用触发器。触发器共有四种类型：

- **属性触发器**——当控件的某个属性被设置为特定值时触发。

- **数据触发器**——当属性的数据绑定发生变化时触发。

- **事件触发器**——当控件上的事件被触发时触发。

- **多重触发器**——允许在触发操作前设置多个触发条件。

每种触发器都有其特定用途，将在后续章节中详细说明。触发器可以直接添加到控件上，也可以添加到页面级或应用级资源字典中，从而一次性将触发器应用于多个控件。触发器包含一个或多个设置器，用于定义触发时需要执行的操作。

### 属性触发器

这种触发器是最简单的一种。它响应其所附加控件的属性变化。我们可以通过将触发器添加到控件的 `Triggers` 集合中来创建它。一个或多个设置器定义了应执行的操作。

```
清单 2-10 为 Entry 添加属性触发器以更改其样式
```

清单 2-10 中的示例展示了一个 `Entry` 控件，其 `Triggers` 集合中添加了一个属性触发器。需要监视变化的属性是 `IsFocused` 属性，当其值变为 true 时，我们使用设置器将控件的背景色设置为浅黄色。我们可以在同一个触发器内添加多个设置器，例如，如果我们还想更改边框颜色，只需向触发器添加一个新的设置器即可。

### 数据触发器

数据触发器使用数据绑定来确定是否应触发并调用其设置器。它看起来与属性触发器非常相似，但有一个重要区别：它不使用 `Property` 属性，而是使用 `Binding` 属性。

```
清单 2-11 为 Entry 添加数据触发器以更改其样式
```

清单 2-11 中的示例使用了数据绑定语法 `{Binding MyIntegerValue}`，这是我们引用定义触发器的控件绑定上下文中属性的方式。更多关于数据绑定的信息请参见第 3 章。当数据绑定的整数值等于零时，触发器被激活。如果触发器成功触发，`Entry` 控件的背景色应变为浅蓝色。

### 事件触发器

事件触发器作用于控件公开的每个事件。例如，按钮的 `Clicked` 事件可用于触发事件触发器。清单 2-12 中的示例展示了如何在 XAML 中实现事件触发器。

```
清单 2-12 为按钮添加事件触发器并使用 TriggerAction
```

由于事件触发器本身是一个相当简单的概念，我们决定通过引入触发器操作的概念来增加一些变化，而不是使用之前示例中用到的设置器。`local` 命名空间前缀在 `ContentPage` 声明中定义，这意味着我们可以在 XAML 页面中使用此命名空间中声明的任何控件或类。

在此示例中，我们在此命名空间中创建了一个自定义的 `TriggerAction`。让我们看看如何实现它。

要创建触发器操作，我们创建一个新类并使其继承自 `TriggerAction<T>`，其中 `T` 是触发器将应用到的控件类型。之后唯一需要做的就是重写 `Invoke` 方法，该方法在满足触发条件时被调用。

```
public class ValidationTriggerAction : TriggerAction {
    protected override void Invoke (Entry entry) {
        bool isValid = Double.TryParse (entry.Text, out double result);
        entry.TextColor = isValid ? Color.Black : Color.Red;
    }
}
清单 2-13 一个在输入不是有效 Double 时更改文本颜色的触发器操作
```

清单 2-13 中的示例展示了一个触发器操作，当用户输入不是数值时，它会更改 `Entry` 的文本颜色。触发器操作通过 `Invoke` 方法的参数向我们提供了其所应用控件的实例。我们可以使用该实例根据我们选择的条件来设置属性。触发器操作可以应用于本章中描述的任何类型的触发器。

### 多重触发器

多重触发器与本章中提到的其他类型的触发器非常相似。它们的特殊之处在于能够定义多个条件，这些条件必须全部为真，触发器才会触发。使用多重触发器，我们可以定义一个同时从多个控件获取输入的触发器，如清单 2-14 所示。

```
清单 2-14 一个从页面上多个控件获取输入的多重触发器
```

此示例展示了一个多重触发器，它使用页面上的两个 `Entry` 控件来确定 `Button` 是否启用。在此示例中，我们使用 `BindingCondition` 来绑定页面上不同控件的属性。另一种选择是使用 `PropertyCondition` 来引用当前控件的属性。

### 结合样式使用触发器

在本节开头，我们提到还可以将触发器添加到页面级或应用级资源字典中，这使我们能够在整个应用程序中重用它们。为此，我们可以从中创建一个 `Style`，并将其放入页面级或应用级资源字典中。清单 2-15 展示了这样一个示例。

```
清单 2-15 通过样式添加触发器
```

此示例展示了如何为当前页面上的每个 `Entry` 添加一个触发器。该触发器确保当 `Entry` 获得焦点时，其背景色变为灰色。通过将此样式声明放入应用级资源字典，我们可以将其应用于整个应用中的每个 `Entry` 控件。

### 使用 `EnterActions` 和 `ExitActions`

到目前为止，我们看到的触发器都是设置某个属性，但还有其他方式可以处理触发器事件。我们还可以使用触发器的 `EnterActions` 和 `ExitActions` 集合，通过为它们提供 `TriggerAction<T>` 的实现，正如我们在清单 2-13 中看到的那样。一个特别适合这种方式的场景是创建在某个属性值变化时触发的动画。

```
清单 2-16 在触发条件满足时运行动画
```

清单 2-16 中的示例展示了我们可以为触发器添加多个 `EnterActions` 和 `ExitActions`。我们甚至还可以提供额外的设置器。在此示例中，我们使用清单 2-17 中的 `FadeTriggerAction` 来动画化当控件获得焦点时 `Entry` 控件背景色的变化。

# 使用动画

在上一节中，我们见识了一些动画魔法，并且可以在 Xamarin.Forms 中实现许多酷炫的动画。这意味着我们甚至无需编写任何平台特定代码！在日常使用应用时，我们可能已经不再注意到它们，但动画在移动应用中无处不在。它可能是一个小动画，比如点击“点赞”按钮时心脏图标跳动，但这些简单的动画可以为我们的应用增添许多特色。

## 添加简单动画

Xamarin.Forms 中的动画是作为`View`类的扩展方法实现的。这意味着我们可以将它们应用于任何继承自`View`的类，而 Xamarin.Forms 中基本上所有 UI 元素都继承自`View`。每个动画方法实现单一类型的动画。这些动画方法是异步的，这意味着我们应该使用`await`运算符调用它们，以便能够确定它们是否已完成。通过省略`await`运算符，我们可以让多个动画同时运行，因为我们不会等待每个动画完成。这两种场景都可以通过组合来创建复杂的动画。

本节中的示例图片展示了我们将要介绍的每种动画在不同平台上的前后效果，以说明动画在两个平台上完全相同。

### 平移

平移动画允许我们在屏幕上水平和/或垂直移动视图。这可用于将视图移出或移入屏幕，或用于垂直弹跳动画。要使用平移动画，我们需要调用`TranslateTo`方法。前两个参数是我们想要将视图平移到的 X 和 Y 坐标。负值会将视图向左和向上平移，而正值则将视图向右和向下移动。第三个参数是动画的持续时间（以毫秒为单位）。清单 2-18 中的示例展示了如何平移视图，图 2-17 显示了结果。

![A469504_1_En_2_Fig17_HTML.jpg](img/A469504_1_En_2_Fig17_HTML.jpg)

图 2-17 使用动画平移视图的结果

```csharp
public async Task PerformTranslation(View view)
{
    await view.TranslateTo(100, 100, 1000);
}
```

清单 2-18 使用`TranslateTo`方法在屏幕上平移视图

需要注意的一点是，当我们最初将一个交互式元素（如按钮）定位在屏幕外，然后将其平移到屏幕上时，处理输入的元素部分仍然在屏幕外，用户无法与其交互。这意味着我们可以按下按钮，但什么也不会发生。在这种情况下，建议在动画完成后将视图定位到它需要的位置，并在屏幕加载时执行任何必要的平移操作，将其移出屏幕。

### 缩放

我们可以通过`ScaleTo`扩展方法来缩放视图，以增大或减小其大小。此方法获取当前的`Scale`因子，并将其与给定值相乘。提供值 2 意味着元素将缩放为其原始默认缩放大小（1）的 2 倍。

第二个参数是动画的持续时间（以毫秒为单位）。清单 2-19 中显示了一个缩放示例。图 2-18 显示了结果。

![A469504_1_En_2_Fig18_HTML.jpg](img/A469504_1_En_2_Fig18_HTML.jpg)

图 2-18 使用动画缩放图像的结果

```csharp
public async Task ScaleElement(Image image)
{
    // Scale 属性的默认值为 1。
    // 将 Scale 的值设置为当前值 * 2。
    await image.ScaleTo(2, 1000);
    // 将 Scale 的值设置为 5 (2+3)。
    await image.RelScaleTo(3, 1000);
}
```

清单 2-19 使用`ScaleTo`方法在屏幕上缩放图像

我们可以使用的另一种缩放方法是`RelScaleTo`方法。这种相对缩放方法在动画开始前获取当前的`Scale`属性值，并将提供给该方法的值添加到`Scale`属性的当前值中。我们可以使用相对缩放来递增`Scale`值，而不是像`ScaleTo`方法那样进行乘法运算。清单 2-19 中显示了一个示例。

### 旋转

要原地旋转元素，我们可以使用旋转动画。此旋转在给定的角度上进行，最大为 360 度。为此，`RotateTo`方法获取当前的`Rotation`角度，并在提供的动画持续时间内旋转到给定的角度。这意味着，如果元素当前旋转了 20 度，而您提供了 90 度的旋转角度，则元素将仅旋转 70 度。清单 2-20 中的代码说明了如何使用`RotateTo`方法。此动画需要 1000 毫秒才能完成。图 2-19 显示了结果。

![A469504_1_En_2_Fig19_HTML.jpg](img/A469504_1_En_2_Fig19_HTML.jpg)

图 2-19 使用动画旋转图像的结果

```csharp
public async Task RotateImage(Image image)
{
    await image.RotateTo(45, 1000);
}
```

清单 2-20 使用`RotateTo`方法在屏幕上旋转图像

但是，如果我们不想考虑元素的当前旋转角度怎么办？要从起始位置旋转元素一个给定的角度，我们可以使用`RelRotateTo`方法。这种相对旋转获取元素的当前`Rotation`属性，并使用提供的旋转角度进行旋转，确保元素始终从其起始位置旋转给定的量。

### 淡入淡出

当我们想要淡入或淡出一个元素时，可以使用`FadeTo`方法来影响其`Opacity`值。不透明度为 0 意味着元素完全不可见，而不透明度为 1 则表示元素完全可见。`FadeTo`方法接受一个表示所需`Opacity`的参数，并用于从其当前不透明度向该值进行动画处理。与大多数动画方法一样，此方法的最后一个参数表示动画的持续时间（以毫秒为单位）。清单 2-21 显示了代码，图 2-20 显示了结果。

![A469504_1_En_2_Fig20_HTML.jpg](img/A469504_1_En_2_Fig20_HTML.jpg)

图 2-20 使用动画淡入淡出图像的结果

```csharp
public async Task FadeImage(Image image)
{
    await image.FadeTo(0.3, 1000);
}
```

清单 2-21 使用`FadeTo`方法在屏幕上淡入淡出图像

## 使用锚点

`ScaleTo`和`RotateTo`方法都可以通过设置其锚点来影响。这些锚点由我们正在动画化的元素的`AnchorX`和`AnchorY`属性表示。默认情况下，这些属性设置为我们要缩放或旋转的视图的中心点。通过设置锚点，我们可以基于其他元素的位置而不是自身位置来动画化视图。清单 2-22 中的示例展示了如何操作。

`html#PC22`围绕位于坐标值`(0, 0)`的屏幕左上角旋转图像。请注意，这些属性的值是相对的。这意味着值`0`位于轴的起点，值`1`位于轴的终点。锚点的默认值`(0.5)`位于中心。如果我们想围绕屏幕的右上角旋转，则需要将锚点值分别设置为`0`（`AnchorX`）和`1`（`AnchorY`），如清单 2-22 所示。图 2-21 展示了结果。

![A469504_1_En_2_Fig21_HTML.jpg](img/A469504_1_En_2_Fig21_HTML.jpg)

图 2-21 更改旋转动画的锚点

```csharp
public async Task RotateImage(Image image) {
    image.AnchorX = 0;
    image.AnchorY = 0;
    await image.RotateTo(40, 1000);
}
```

清单 2-22 更改动画的锚点

### 取消动画

当存在活动动画时，可以使用`ViewExtensions.CancelAnimations`方法将其取消。此静态方法会取消作为参数传入的视图上运行的所有动画。清单 2-23 中的示例取消了图像上所有正在运行的动画。

```csharp
public class FadeTriggerAction : TriggerAction {
    public FadeTriggerAction() {}
    public int StartsFrom { set; get; }
    protected override void Invoke (VisualElement element) {
        element.Animate("FadeOnFocus", new Animation( (d)=>{ var val = StartsFrom == 1 ? d : 1-d; element.BackgroundColor = Color.FromRgb(1, val, 1); }), length: 1000, easing: Easing.Linear); } }
```

清单 2-17 在焦点上动画化背景颜色的触发器动作

请务必记住，使用`EnterActions`和`ExitActions`时需遵循一些规则。例如，此类行为不适用于事件触发器，因为它们不与特定属性关联。同样重要的是，`setter`不会等待`EnterActions`和`ExitActions`完成。这两种机制完全独立运行。

```
public void CancelAnimation(Image image) {
    ViewExtensions.CancelAnimations(image);
}
```

**清单 2-23** 取消特定视图上的动画

### 组合动画

到目前为止，我们只研究了创建单个动画。动画方法也可以组合起来创建动画序列，这也称为**复合动画**。为此，我们可以使用`await`运算符，它会在当前动画完成后立即触发下一个动画，从而创建顺序动画。清单 2-24 中的示例在四秒内将图像在屏幕上移动，最终在动画结束时回到其起始位置。

```
public async Task CompoundAnimation(Image image) {
    await image.TranslateTo(-10, 0, 1000);
    await image.TranslateTo(0, -10, 1000);
    await image.TranslateTo(10, 0, 1000);
    await image.TranslateTo(0, 10, 1000);
}
```

**清单 2-24** 一个复合动画按顺序触发多个动画

我们组合动画的另一个选择是创建**合成动画**。复合动画和合成动画的主要区别在于，后者允许您创建同时运行的动画。这可以通过省略应同时运行的动画的`await`运算符来实现。

```
public async Task CompositeAnimation(Image image) {
    image.RotateTo (360, 4000);
    await image.TranslateTo(-10, 0, 1000);
    await image.TranslateTo(0, -10, 1000);
    await image.TranslateTo(10, 0, 1000);
    await image.TranslateTo(0, 10, 1000);
}
```

**清单 2-25** 一个合成动画可以同时运行多个动画

清单 2-25 中的示例展示了与清单 2-24 中相同的复合动画，但我们添加了一个旋转组件，其持续时间与平移动画相同。通过省略`await`运算符，旋转动画被视为“发射后不管”的动画，代码会立即继续执行平移动画。通过调整每个动画的计时以及是否使用`await`运算符，我们可以创建各种复杂的动画。

我们还可以使用的另一个选项是，使用它们各自的`Task`对象来组合动画，并使用一些可用的`Task`方法批量等待它们。清单 2-26 中显示的示例说明了这一点。

```
public async Task CompositeAnimation() {
    var rotateAnimation = image.RotateTo(360, 4000);
    var translateAnimation = image.TranslateTo(-100, 0, 3000);
    await Task.WhenAll(rotateAnimation, translateAnimation);
    image.TranslateTo(10, 0, 1000);
    image.TranslateTo(0, 10, 1000);
}
```

**清单 2-26** 使用`Task`对象创建合成动画

我们创建了两个动画，它们使用`Task`对象的`WhenAll`方法同时启动。这会启动所有任务，并仅在所有任务完成后才继续执行。然后，另外两个平移动画也会同时运行，因为它们没有被等待。

### 使用缓动函数

我们创建的每个动画都支持一个称为**缓动**的概念。这表示动画在其生命周期内加速和减速的方式。Xamarin.Forms 中提供了一系列预定义的缓动函数，允许我们通过调整其缓动值来创建不同类型的动画。默认情况下，以下缓动函数可用：

*   `BounceIn` — 在动画开始时弹跳。

*   `BounceOut` — 在动画结束时弹跳。

*   `CubicIn` — 缓慢增加动画速度。

*   `CubicInOut` — 在动画开始时增加速度，在动画结束时降低速度。

*   `CubicOut` — 快速降低动画速度。

*   `Linear` — 默认值，使用恒定的动画速度。

*   `SinIn` — 平滑地增加动画速度。

*   `SinInOut` — 在动画开始时平滑地增加速度，在动画结束时平滑地降低速度。

*   `SinOut` — 平滑地降低动画速度。

*   `SpringIn` — 在动画接近结束时非常快速地加速。

*   `SpringOut` — 在动画接近结束时快速减速。

`In`和`Out`后缀表示给定缓动函数影响动画的哪个部分。使用缓动函数就像将其作为附加参数提供给我们的动画方法一样简单，如清单 2-27 所示。

```
public async Task RotateImage(Image image) {
    await image.RotateTo(90, 1000, Easing.CubicOut);
}
```

**清单 2-27** 在旋转图像时使用`Easing.CubicOut`

除了所有现有的缓动函数之外，我们还可以创建自己的缓动函数。为此，Xamarin.Forms 包含一个`Easing`类，它允许我们指定一个传递函数，该函数控制动画在运行时如何加速或减速。

### 使用自定义动画

Xamarin.Forms 中所有现有的动画都是使用一个或多个`Animation`类的实例创建的。要创建我们自己的自定义动画，我们可以使用此类来动画化现有扩展方法未动画化的属性。

#### 创建动画

创建自定义动画时，我们需要向`Animation`类型的对象实例传递几个参数：正在动画化的属性的起始值和结束值，以及设置此属性的回调方法。运行实际的动画需要我们调用自定义`Animation`对象上的`Commit`方法。

```
public void CustomAnimation(Image image) {
    var animation = new Animation (v => image.Scale = v, 1, 2);
    animation.Commit (this, "ScaleIt", 100, 2000, Easing.Linear, (v, c) => image.Scale = 1, () => true);
}
```

**清单 2-28** 在代码中创建的自定义动画

在清单 2-28 所示的示例中，我们创建了一个动画，它将图像参数的`Scale`属性从`1`动画化到`2`。由于`Commit`方法接受的参数数量，需要对其进行一些额外的说明。需要传入以下值：

*   第一个参数表示动画的所有者。我们可以传入正在动画化的视图或视图所在的页面。

*   第二个参数是动画的名称。