# WPF 资源、动画、样式和模板

这些类可归为三大类。首先，任何遵循 `*数据类型*Animation` 命名约定的类（如 `ByteAnimation`、`ColorAnimation`、`DoubleAnimation`、`Int32Animation` 等）都允许你处理线性插值动画。这使你能够随时间将值从起始值平滑地更改为最终值。

其次，遵循 `*数据类型*AnimationUsingKeyFrames` 命名约定的类（如 `StringAnimationUsingKeyFrames`、`DoubleAnimationUsingKeyFrames`、`PointAnimationUsingKeyFrames` 等）代表“关键帧动画”，它允许你在一段时间内循环遍历一组已定义的值。例如，你可以使用关键帧通过循环遍历一系列单个字符来更改按钮的标题。

最后，遵循 `*数据类型*AnimationUsingPath` 命名约定的类（如 `DoubleAnimationUsingPath`、`PointAnimationUsingPath` 等）是基于路径的动画，允许你为对象设置动画，使其沿着你定义的路径移动。举例来说，如果你正在构建一个 GPS 应用程序，你可以使用基于路径的动画，让一个项目沿着到达用户目的地的最快旅行路线移动。

现在，显然，这些类*并非*用于以某种方式直接将动画序列提供给特定数据类型的变量（毕竟，你究竟如何能使用 `Int32Animation` 来为值“9”设置动画呢？）。

例如，考虑 `Label` 类型的 `Height` 和 `Width` 属性，这两个属性都是包装了 `double` 的依赖属性。如果你想定义一个动画，使标签的高度在一段时间内增加，你可以将一个 `DoubleAnimation` 对象连接到 `Height` 属性，并让 WPF 负责执行实际动画本身的细节。再举一个例子，如果你想在五秒内将画笔类型的颜色从绿色过渡到黄色，你可以使用 `ColorAnimation` 类型来实现。

需要明确的是，这些 `Animation` 类可以连接到给定对象的任何与基础类型匹配的*依赖属性*。如[第 26 章](https://doi.org/10.1007/978-1-4842-7869-7_26)所述，依赖属性是一种特殊形式的属性，许多 WPF 服务（包括动画、数据绑定和样式）都需要它。

按照惯例，依赖属性被定义为类的静态只读字段，并通过在常规属性名称后添加 `Property` 后缀来命名。例如，`Button` 的 `Height` 属性的依赖属性在代码中可以通过 `Button.HeightProperty` 访问。

## `To`、`From` 和 `By` 属性

所有 `Animation` 类都定义了以下几个控制执行动画所用起始值和结束值的关键属性：

- `To`：此属性表示动画的结束值。
- `From`：此属性表示动画的起始值。
- `By`：此属性表示动画改变其起始值的总量。

尽管所有 `Animation` 类都支持 `To`、`From` 和 `By` 属性，但它们并非通过基类的虚拟成员来接收这些属性。原因是这些属性所包装的基础类型差异很大（整数、颜色、`Thickness` 对象等），使用单个基类来表示所有可能性会导致复杂的编码结构。

与此相关，你可能还会想为什么没有使用 .NET 泛型来定义一个带有单个类型参数的泛型动画类（例如 `Animate<T>`）。同样，由于有如此多的基础数据类型（颜色、向量、整数、字符串等）用于动画化依赖属性，这不会像你期望的那样成为一个干净的解决方案（更不用说 XAML 对泛型类型的支持有限）。

## `Timeline` 基类的作用

尽管没有使用单个基类来定义虚拟的 `To`、`From` 和 `By` 属性，但 `Animation` 类确实共享一个公共基类：`System.Windows.Media.Animation.Timeline`。此类型提供了几个额外的属性来控制动画的节奏，如表 28-1 所述。

**表 28-1.** `Timeline` 基类的关键成员

| 属性 | 含义 |
|---|---|
| `AccelerationRatio`、`DecelerationRatio`、`SpeedRatio` | 这些属性可用于控制动画序列的整体节奏。 |
| `AutoReverse` | 此属性获取或设置一个值，该值指示时间线在完成正向迭代后是否反向播放（默认值为 `false`）。 |
| `BeginTime` | 此属性获取或设置此时间线应开始的时间。默认值为 0，表示动画立即开始。 |
| `Duration` | 此属性允许你设置播放时间线的持续时间。 |
| `FillBehavior`、`RepeatBehavior` | 这些属性用于控制时间线完成后应发生什么（重复动画、不执行任何操作等）。 |

## 在 C# 代码中编写动画

具体来说，你将构建一个包含 `Button` 的 `Window`，该按钮具有一个奇特的行为：每当鼠标进入其表面区域时，它会（基于左上角）旋转一圈。首先创建一个名为 `SpinningButtonAnimationApp` 的新 WPF 应用程序。将初始标记更新为以下内容（注意你正在处理按钮的 `MouseEnter` 事件）：

```xml
<Button x:Name="btnSpinner" Height="50" Width="100" Content="我会旋转！"
        MouseEnter="btnSpinner_MouseEnter" Click="btnSpinner_OnClick"/>
```

在代码隐藏文件中，导入 `System.Windows.Media.Animation` 命名空间，并在窗口的 C# 代码文件中添加以下代码：

```csharp
private bool _isSpinning = false;

private void btnSpinner_MouseEnter(
    object sender, MouseEventArgs e)
{
    if (!_isSpinning)
    {
        _isSpinning = true;

        // 创建一个 DoubleAnimation 对象，并注册
        // 到 Completed 事件。
        var dblAnim = new DoubleAnimation();
        dblAnim.Completed += (o, s) => { _isSpinning = false; };

        // 设置起始值和结束值。
        dblAnim.From = 0;
        dblAnim.To = 360;

        // 现在，创建一个 RotateTransform 对象，并将其
        // 设置到按钮的 RenderTransform 属性。
        var rt = new RotateTransform();
        btnSpinner.RenderTransform = rt;

        // 现在，对 RotateTransform 对象进行动画处理。
        rt.BeginAnimation(RotateTransform.AngleProperty, dblAnim);
    }
}

private void btnSpinner_OnClick(
    object sender, RoutedEventArgs e)
{
}
```

此方法的第一个主要任务是配置一个 `DoubleAnimation` 对象，该对象将从值 0 开始，到值 360 结束。请注意，你还在处理此对象上的 `Completed` 事件，以切换一个类级别的 `bool` 变量，该变量用于确保如果当前正在执行动画，你不会“重置”它并重新开始。

接下来，你创建一个 `RotateTransform` 对象，并将其连接到 `Button` 控件 (`btnSpinner`) 的 `RenderTransform` 属性。最后，你通知 `RenderTransform` 对象使用你的 `DoubleAnimation` 对象开始对其 `Angle` 属性进行动画处理。当你在代码中编写动画时，通常通过调用 `BeginAnimation()` 并传入你想要动画化的基础*依赖属性*（记住，按照惯例，这是类上的一个静态字段），然后传入一个相关的动画对象来实现。

让我们向程序添加另一个动画，该动画将在单击按钮时使按钮淡出至不可见。首先，在 `Click` 事件处理程序中添加以下代码：

```csharp
private void btnSpinner_OnClick(
    object sender, RoutedEventArgs e)
{
    var dblAnim = new DoubleAnimation
    {
        From = 1.0,
        To = 0.0
    };

    btnSpinner.BeginAnimation(Button.OpacityProperty, dblAnim);
}
```

在这里，你正在更改 `Opacity` 属性值以使按钮淡出视野。目前，



这很难做到，因为按钮旋转得非常快！那么，你该如何控制动画的节奏呢？

问得好。

## 控制动画的节奏

默认情况下，动画大约需要一秒钟的时间在 `From` 和 `To` 属性所赋的值之间进行过渡。因此，你的按钮有一秒钟的时间旋转完整 360 度，而按钮（在被点击时）也会在一秒钟内逐渐淡出至不可见。

如果你想为动画的过渡定义自定义时长，可以通过动画对象的 `Duration` 属性来实现，该属性可以设置为一个 `Duration` 对象的实例。通常，时间跨度是通过将一个 `TimeSpan` 对象传递给 `Duration` 的构造函数来确定的。考虑以下更新，它将给按钮整整四秒钟的时间来旋转：

```
private void btnSpinner_MouseEnter(
    object sender, MouseEventArgs e)
{
    if (!_isSpinning)
    {
        _isSpinning = true;
        // 创建一个双精度动画对象，并注册
        // 到 Completed 事件。
        var dblAnim = new DoubleAnimation();
        dblAnim.Completed += (o, s) => { _isSpinning = false; };
        // 按钮有四秒钟的时间完成旋转！
        dblAnim.Duration = new Duration(TimeSpan.FromSeconds(4));
        ...
    }
}
```

经过这样的调整，你应该有机会在按钮旋转时点击它，此时按钮将淡出。

**注意：** `Animation` 类的 `BeginTime` 属性也接受一个 `TimeSpan` 对象。请记住，可以设置此属性来建立开始动画序列之前的等待时间。

## 反转和循环播放动画

你还可以通过将 `AutoReverse` 属性设置为 `true`，告诉 `Animation` 对象在动画序列完成时反向播放动画。例如，如果你希望按钮在淡出后重新出现，可以编写以下代码：

```
private void btnSpinner_OnClick(object sender, RoutedEventArgs e)
{
    DoubleAnimation dblAnim = new DoubleAnimation
    {
        From = 1.0,
        To = 0.0
    };
    // 完成后反转。
    dblAnim.AutoReverse = true;
    btnSpinner.BeginAnimation(Button.OpacityProperty, dblAnim);
}
```

如果你希望动画重复一定次数（或一旦启动就永不停止），可以使用所有 `Animation` 类共有的 `RepeatBehavior` 属性来实现。如果向构造函数传递一个简单的数值，你可以指定一个硬编码的重复次数。另一方面，如果向构造函数传递一个 `TimeSpan` 对象，你可以设定动画应重复的时间长度。最后，如果你希望动画无限循环，只需指定 `RepeatBehavior.Forever`。考虑以下改变此示例中任一 `DoubleAnimation` 对象重复行为的方式：

```
// 无限循环。
dblAnim.RepeatBehavior = RepeatBehavior.Forever;
// 循环三次。
dblAnim.RepeatBehavior = new RepeatBehavior(3);
// 循环 30 秒。
dblAnim.RepeatBehavior = new RepeatBehavior(TimeSpan.FromSeconds(30));
```

至此，你已完成了关于如何使用 C# 代码和 WPF 动画 API 对对象各方面进行动画处理的探究。接下来，你将学习如何使用 XAML 实现相同的效果。

## 在 XAML 中编写动画

在标记中编写动画就像在代码中编写一样，至少对于简单直接的动画序列是如此。当你需要捕获更复杂的动画（可能涉及同时更改多个属性的值）时，标记的数量会显著增加。即使你使用工具生成基于 XAML 的动画，了解动画在 XAML 中的基本表示方式也很重要，因为这将使你更容易修改和调整工具生成的内容。



■ **注意**：在可下载源代码的 `XamlAnimations` 文件夹中，你会找到大量 Xaml 文件。在阅读后续几页内容时，请将这些标记文件复制到你的自定义 Xaml 编辑器或 Kaxaml 编辑器中，以查看效果。

大多数情况下，创建动画与你之前看到的类似。你仍然需要配置一个 `Animation` 对象，并将其关联到某个对象的属性上。然而，一个重要的区别在于，WPF 并不友好地支持函数调用。因此，你不再调用 `BeginAnimation()`，而是使用*情节提要*作为间接层。

让我们完整地看一个用 XAML 定义动画的示例，随后进行详细分解。以下 XAML 定义将显示一个包含单个标签的窗口。当 `Label` 对象加载到内存后，它会立即开始一个动画序列：在四秒内，字体大小从 12 磅逐渐增大到 100 磅。只要 `Window` 对象加载在内存中，该动画就会一直重复。你可以在 `GrowLabelFont.xaml` 文件中找到此标记，将其复制到 Kaxaml 中（记得按 F5 显示窗口），并观察其行为。

```
<Window
  Height="200" Width="600" WindowStartupLocation="CenterScreen" Title="Growing Label Font!">
  <StackPanel>
    <Label Content="Interesting...">
      <Label.Triggers>
        <EventTrigger RoutedEvent="Label.Loaded">
          <EventTrigger.Actions>
            <BeginStoryboard>
              <Storyboard TargetProperty="FontSize">
                <DoubleAnimation From="12" To="100" Duration="0:0:4"
                  RepeatBehavior="Forever"/>
              </Storyboard>
            </BeginStoryboard>
          </EventTrigger.Actions>
        </EventTrigger>
      </Label.Triggers>
    </Label>
  </StackPanel>
</Window>
```

现在，让我们逐步分解这个示例。

## 情节提要的作用

从最内层的元素向外看，你首先会遇到 `<DoubleAnimation>` 元素，它使用了与过程式代码中相同的属性（`From`、`To`、`Duration` 和 `RepeatBehavior`）。

```
<DoubleAnimation From="12" To="100" Duration="0:0:4"
  RepeatBehavior="Forever"/>
```

如前所述，`Animation` 元素被放置在 `<Storyboard>` 元素内。情节提要通过 `TargetProperty` 属性（此处为 `FontSize`）将动画对象映射到父类型上的指定属性。`<Storyboard>` 总是被包裹在一个名为 `<BeginStoryboard>` 的父元素中。

```
<BeginStoryboard>
  <Storyboard TargetProperty="FontSize">
    <DoubleAnimation From="12" To="100" Duration="0:0:4"
      RepeatBehavior="Forever"/>
  </Storyboard>
</BeginStoryboard>
```

## 事件触发器的作用

定义好 `<BeginStoryboard>` 元素后，你需要指定某种操作来触发动画开始执行。WPF 有几种不同的方式可以在标记中响应运行时条件，其中一种称为*触发器*。从宏观角度来看，你可以将触发器视为一种在 XAML 中响应事件条件的方式，而无需编写过程式代码。

通常，当你在 C# 中响应事件时，你会编写自定义代码，这些代码会在事件发生时执行。然而，触发器只是一种被通知某个事件条件已发生的方式（例如“我已加载到内存中！”、“鼠标悬停在我上面！”或“我获得了焦点！”）。

一旦你收到事件条件已发生的通知，就可以启动情节提要。在此示例中，你响应的是 `Label` 加载到内存的事件。因为你感兴趣的是 `Label` 的 `Loaded` 事件，所以 `<EventTrigger>` 被放置在 `Label` 的触发器集合中。

```
<Label Content="Interesting...">
  <Label.Triggers>
    <EventTrigger RoutedEvent="Label.Loaded">
      <EventTrigger.Actions>
        <BeginStoryboard>
          <Storyboard TargetProperty="FontSize">
            <DoubleAnimation From="12" To="100" Duration="0:0:4"
              RepeatBehavior="Forever"/>
          </Storyboard>
        </BeginStoryboard>
      </EventTrigger.Actions>
    </EventTrigger>
  </Label.Triggers>
</Label>
```

让我们再看一个在 XAML 中定义动画的示例，这次使用的是*关键帧*动画。



