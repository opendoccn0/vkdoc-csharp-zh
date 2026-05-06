# 使用离散关键帧实现动画

与线性插值动画对象只能在起点和终点之间移动不同，*关键帧*动画允许你创建一个特定时间点应发生的动画属性值集合。

为了说明离散关键帧类型的使用方法，假设你要构建一个`Button`控件，使其内容在 3 秒内逐字显示"OK!"。你可以在`AnimateString.xaml`文件中找到以下标记。请将此标记复制到你的`MyXamlPad.exe`程序（或 Kaxaml）中并查看效果：

```
<Window
  Height="100" Width="300"
  WindowStartupLocation="CenterScreen" Title="Animate String Data!">
  <StackPanel>
    <Button Name="myButton" Height="40"
      FontSize="16pt" FontFamily="Verdana" Width="100">
      <Button.Triggers>
        <EventTrigger RoutedEvent="Button.Loaded">
          <BeginStoryboard>
            <Storyboard>
              <StringAnimationUsingKeyFrames RepeatBehavior="Forever"
                Storyboard.TargetProperty="Content"
                Duration="0:0:3">
                <DiscreteStringKeyFrame Value="" KeyTime="0:0:0" />
                <DiscreteStringKeyFrame Value="O" KeyTime="0:0:1" />
                <DiscreteStringKeyFrame Value="OK" KeyTime="0:0:1.5" />
                <DiscreteStringKeyFrame Value="OK!" KeyTime="0:0:2" />
              </StringAnimationUsingKeyFrames>
            </Storyboard>
          </BeginStoryboard>
        </EventTrigger>
      </Button.Triggers>
    </Button>
  </StackPanel>
</Window>
```

首先，请注意你为按钮定义了一个事件触发器，以确保当按钮加载到内存时故事板开始执行。`StringAnimationUsingKeyFrames`类通过`Storyboard.TargetProperty`值来管理按钮内容的更改。

在`<StringAnimationUsingKeyFrames>`元素范围内，你定义了四个`DiscreteStringKeyFrame`元素，这些元素会在两秒内改变按钮的`Content`属性（注意`StringAnimationUsingKeyFrames`设置的总持续时间为三秒，因此你会在最后一个`!`和循环的`O`之间看到短暂的停顿）。

现在你已经对如何在 C#代码和 XAML 中构建动画有了更好的理解，接下来让我们看看 WPF 样式的作用，这些样式大量使用了图形、对象资源和动画。

## 理解 WPF 样式的作用

在构建 WPF 应用程序的 UI 时，一组控件通常需要共享相同的外观和感觉。例如，你可能希望所有按钮类型具有相同的高度、宽度、背景色和字符串内容的字体大小。虽然你可以通过将每个按钮的单独属性设置为相同的值来处理这个问题，但这种方法使得后续更改变得困难，因为每次更改都需要在多个对象上重置相同的属性集。

值得庆幸的是，WPF 提供了一种简单的方法来使用*样式*约束相关控件的外观和感觉。简而言之，WPF 样式是一个维护属性-值对集合的对象。从编程角度来说，单个样式使用`System.Windows.Style`类表示。该类有一个名为`Setters`的属性，它公开了一个`Setter`对象的强类型集合。正是`Setter`对象允许你定义属性-值对。

除了`Setters`集合之外，`Style`类还定义了一些其他重要成员，允许你合并触发器、限制样式的应用范围，甚至基于现有样式创建新样式（可以将其视为"样式继承"）。请注意`Style`类的以下成员：

- `Triggers`：公开一个触发器对象集合，允许你在样式中捕获各种事件条件
- `BasedOn`：允许你基于现有样式构建新样式
- `TargetType`：允许你限制样式的应用范围

## 定义和应用样式



在几乎所有情况下，`Style`对象都将作为对象资源打包。与任何对象资源一样，您可以在窗口或应用程序级别，以及在专用资源字典中打包它（这非常棒，因为它使`Style`对象在整个应用程序中易于访问）。现在回想一下，目标是定义一个`Style`对象，该对象（至少）用一组属性-值对填充`Setters`集合。

让我们构建一个样式，用于捕获应用程序中控件的基本字体特征。首先创建一个名为`WpfStyles`的新 WPF 应用程序。打开`App.xaml`文件并定义以下命名样式：

```xml
<Application.Resources>
    <Style x:Key="BasicControlStyle">
        <Setter Property="Control.FontSize" Value="14"/>
        <Setter Property="Control.Height" Value="40"/>
        <Setter Property="Control.Cursor" Value="Hand"/>
    </Style>
</Application.Resources>
```

请注意，您的`BasicControlStyle`向内部集合添加了三个`Setter`对象。现在，让我们将此样式应用于主窗口中的几个控件。由于此样式是一个对象资源，想要使用它的控件仍然需要使用`{StaticResource}`或`{DynamicResource}`标记扩展来定位该样式。当它们找到该样式时，会将资源项设置为同名的`Style`属性。

将默认的`Grid`控件替换为以下标记：

```xml
<StackPanel>
    <Label x:Name="lblInfo" Content="This style is boring..."
           Style="{StaticResource BasicControlStyle}" Width="150"/>
    <Button x:Name="btnTestButton" Content="Yes, but we are reusing settings!"
            Style="{StaticResource BasicControlStyle}" Width="250"/>
</StackPanel>
```

如果您在 Visual Studio 设计器中查看窗口（或运行应用程序），您会发现两个控件都支持相同的光标、高度和字体大小。

## 覆盖样式设置

虽然您的两个控件都已选择使用该样式，但如果某个控件想要应用样式然后更改某些已定义的设置，那也是可以的。例如，`Button`现在将使用`Help`光标（而不是样式中定义的`Hand`光标）。

```xml
<Button x:Name="btnTestButton" Content="Yes, but we are reusing settings!"
        Cursor="Help" Style="{StaticResource BasicControlStyle}" Width="250" />
```

样式在使用该样式的控件的各个属性设置之前被处理；因此，控件可以在逐个案例的基础上“覆盖”设置。

## `TargetType`对样式的影响

目前，您的样式定义方式使得任何控件都可以采用它（并且必须通过设置控件的`Style`属性来显式地这样做），因为每个属性都由`Control`类限定。对于一个定义了数十个设置的程序，这将导致大量重复代码。清理此样式的一种方法是使用`TargetType`属性。当您将此属性添加到`Style`的开始元素时，您可以精确地标记一次它可以在哪里应用（在此示例中，在`App.XAML`中）。

```xml
<Style x:Key="BasicControlStyle" TargetType="Control">
    <Setter Property="FontSize" Value="14"/>
    <Setter Property="Height" Value="40"/>
    <Setter Property="Cursor" Value="Hand"/>
</Style>
```

> **注意**：当您构建一个使用基类类型的样式时，如果您为派生类型不支持的依赖属性赋值，则无需担心。如果派生类型不支持给定的依赖属性，它将被忽略。

这有些帮助，但您仍然有一个可以应用于任何控件的样式。当您想要定义一个只能应用于特定类型控件的样式时，`TargetType`属性更有用。将以下新样式添加到应用程序的资源字典中：

```xml
<Style x:Key="BigGreenButton" TargetType="Button">
    <Setter Property="FontSize" Value="20"/>
    <Setter Property="Height" Value="100"/>
    <Setter Property="Width" Value="100"/>
</Style>
```



```xml
<Setter Property="Background" Value="DarkGreen"/>
<Setter Property="Foreground" Value="Yellow"/>
</Style>

此样式仅适用于`Button`控件（或`Button`的子类）。如果将其应用于不兼容的元素，将会出现标记和编译器错误。按如下方式添加一个使用此新样式的`Button`：

```xml
<Button x:Name="btnAnotherButton" Content="OK!" Margin="0,10,0,0"
Style="{StaticResource BigGreenButton}" Width="250" Cursor="Help"/>
```

你将看到如图 28-7 所示的输出。

**图 28-7.** 具有不同样式的控件

`TargetType`的另一个作用是，如果`x:Key`属性*不存在*，则该样式将应用于样式定义范围内该类型的所有元素。

以下是另一个应用程序级样式，它将自动应用于当前应用程序中的所有`TextBox`控件：

```xml
<!-- 所有文本框的默认样式。 -->
<Style TargetType="TextBox">
  <Setter Property="FontSize" Value="14"/>
  <Setter Property="Width" Value="100"/>
  <Setter Property="Height" Value="30"/>
  <Setter Property="BorderThickness" Value="5"/>
  <Setter Property="BorderBrush" Value="Red"/>
  <Setter Property="FontStyle" Value="Italic"/>
</Style>
```

现在你可以定义任意数量的`TextBox`控件，它们将自动获得定义好的外观。

如果某个`TextBox`不希望使用此默认外观，可以通过将`Style`属性设置为`{x:Null}`来退出。例如，`txtTest`将获得默认的未命名样式，而`txtTest2`则自行定义样式。

```xml
<TextBox x:Name="txtTest"/>
<TextBox x:Name="txtTest2" Style="{x:Null}" BorderBrush="Black"
BorderThickness="5" Height="60" Width="100" Text="Ha!"/>
```

## 子类化现有样式

你还可以通过`BasedOn`属性，基于现有样式构建新样式。被扩展的样式必须在字典中具有适当的`x:Key`，因为派生样式将通过名称使用`{StaticResource}`或`{DynamicResource}`标记扩展来引用它。以下是一个基于`BigGreenButton`的新样式，它将按钮元素旋转了 20 度：

```xml
<!-- 此样式基于 BigGreenButton。 -->
<Style x:Key="TiltButton" TargetType="Button" BasedOn="{StaticResource BigGreenButton}">
  <Setter Property="Foreground" Value="White"/>
  <Setter Property="RenderTransform">
    <Setter.Value>
      <RotateTransform Angle="20"/>
    </Setter.Value>
  </Setter>
</Style>
```

要使用此新样式，请将按钮的标记更新为：

```xml
<Button x:Name="btnAnotherButton" Content="OK!" Margin="0,10,0,0"
Style="{StaticResource TiltButton}" Width="250" Cursor="Help"/>
```

这将把外观更改为图 28-8 所示的图像。

**图 28-8.** 使用派生样式

## 使用触发器定义样式

WPF 样式还可以通过将`Trigger`对象封装在`Style`对象的`Triggers`集合中来包含触发器。在样式中使用触发器，可以让你以某种方式定义某些`<Setter>`元素，使得它们仅在给定触发器条件为真时才被应用。例如，你可能希望在鼠标悬停在按钮上时增大字体大小。或者，你可能希望确保当前获得焦点的文本框以特定颜色高亮显示。触发器对于这类情况非常有用，因为它们允许你在属性发生变化时执行特定操作，而无需在代码隐藏文件中编写显式的 C#代码。

以下是对`TextBox`样式的更新，确保当`TextBox`获得输入焦点时，其背景变为黄色：

```xml
<!-- 所有文本框的默认样式。 -->
<Style TargetType="TextBox">
  <Setter Property="FontSize" Value="14"/>
  <Setter Property="Width" Value="100"/>
  <Setter Property="Height" Value="30"/>
  <Setter Property="BorderThickness" Value="5"/>
  <Setter Property="BorderBrush" Value="Red"/>
  <Setter Property="FontStyle" Value="Italic"/>
```



```xml
<!-- 以下设置器仅在文本框获得焦点时生效。 -->
<Style.Triggers>
  <Trigger Property="IsFocused" Value="True">
    <Setter Property="Background" Value="Yellow"/>
  </Trigger>
</Style.Triggers>
</Style>
```

如果你测试这个样式，你会发现当你在各个`TextBox`对象之间切换焦点时，当前选中的`TextBox`会呈现亮黄色背景（前提是该文本框没有通过将`{x:Null}`赋值给`Style`属性来退出此样式）。

属性触发器非常智能，当触发条件*不成立*时，属性会自动恢复为默认的赋值。因此，一旦`TextBox`失去焦点，它就会自动恢复为默认颜色，无需你进行任何额外操作。相比之下，事件触发器（在介绍 WPF 动画时曾提及）不会自动恢复到之前的状态。

## 定义包含多个触发器的样式

触发器也可以设计成在*多个条件*同时成立时，才应用所定义的`<Setter>`元素。假设你希望仅当`TextBox`同时获得焦点且鼠标悬停在其边界内时，才将其背景设置为黄色。为此，你可以使用`<MultiTrigger>`元素来定义每个条件，如下所示：

```xml
<!-- 所有文本框的默认样式。 -->
<Style TargetType="TextBox">
  <Setter Property="FontSize" Value="14"/>
  <Setter Property="Width" Value="100"/>
  <Setter Property="Height" Value="30"/>
  <Setter Property="BorderThickness" Value="5"/>
  <Setter Property="BorderBrush" Value="Red"/>
  <Setter Property="FontStyle" Value="Italic"/>
  <!-- 以下设置器仅在文本框获得焦点且鼠标悬停于其上时生效。 -->
  <Style.Triggers>
    <MultiTrigger>
      <MultiTrigger.Conditions>
        <Condition Property="IsFocused" Value="True"/>
        <Condition Property="IsMouseOver" Value="True"/>
      </MultiTrigger.Conditions>
      <Setter Property="Background" Value="Yellow"/>
    </MultiTrigger>
  </Style.Triggers>
</Style>
```

##### 动画样式

样式还可以包含触发动画序列的触发器。以下是最后一个样式示例，当应用于`Button`控件时，当鼠标进入按钮表面区域，控件会放大和缩小尺寸：

```xml
<!-- 会变大的按钮样式！ -->
<Style x:Key="GrowingButtonStyle" TargetType="Button">
  <Setter Property="Height" Value="40"/>
  <Setter Property="Width" Value="100"/>
  <Style.Triggers>
    <Trigger Property="IsMouseOver" Value="True">
      <Trigger.EnterActions>
        <BeginStoryboard>
          <Storyboard TargetProperty="Height">
            <DoubleAnimation From="40" To="200"
                             Duration="0:0:2" AutoReverse="True"/>
          </Storyboard>
        </BeginStoryboard>
      </Trigger.EnterActions>
    </Trigger>
  </Style.Triggers>
</Style>
```

这里，`Triggers`集合会监视`IsMouseOver`属性是否返回 true。当此情况发生时，你定义了一个`<Trigger.EnterActions>`元素来执行一个简单的故事板，该故事板会在两秒内强制按钮的高度增长到 200（然后恢复到 40）。如果你想执行其他属性更改，还可以定义一个`<Trigger.ExitActions>`作用域，以定义当`IsMouseOver`变为 false 时要执行的任何自定义操作。

##### 以编程方式分配样式

请记住，样式也可以在运行时应用。如果你希望让最终用户选择其 UI 的外观和感觉，或者需要根据安全设置（例如`DisableAllButton`样式）强制实施某种外观，这会非常有用。

在本项目中，你定义了几种样式，其中许多可以应用于`Button`控件。因此，让我们重新设计主窗口的 UI，允许用户通过`ListBox`选择名称来挑选这些样式。根据用户的选择，你将应用相应的样式。以下是`<Window>`元素的新（也是最终的）标记：

```xml
<DockPanel >
  <StackPanel Orientation="Horizontal" DockPanel.Dock="Top" Margin="0,0,0,50">
```



```xml
<Label Content="请为此按钮选择一种样式" Height="50"/>
```

![](img/index-1297_1.png)

# 第 28 章 ■ WPF 资源、动画、样式和模板

```xml
<ListBox x:Name="lstStyles" Height="80" Width="150" Background="LightBlue"
         SelectionChanged="comboStyles_Changed" />
</StackPanel>
<Button x:Name="btnStyle" Height="40" Width="100" Content="确定!"/>
</DockPanel>
```

`ListBox` 控件（名为 `lstStyles`）将在窗口的构造函数中动态填充，如下所示：

```csharp
public MainWindow()
{
    InitializeComponent();

    // 用所有按钮样式填充列表框。
    lstStyles.Items.Add("GrowingButtonStyle");
    lstStyles.Items.Add("TiltButton");
    lstStyles.Items.Add("BigGreenButton");
    lstStyles.Items.Add("BasicControlStyle");
}
```

最后一项任务是在相关代码文件中处理 `SelectionChanged` 事件。请注意以下代码中如何通过继承的 `TryFindResource()` 方法按名称提取当前资源：

```csharp
private void comboStyles_Changed(object sender, SelectionChangedEventArgs e)
{
    // 从列表框中获取选定的样式名称。
    var currStyle = (Style)TryFindResource(lstStyles.SelectedValue);
    if (currStyle == null) return;

    // 设置按钮类型的样式。
    this.btnStyle.Style = currStyle;
}
```

运行此应用程序时，您可以即时从这四种按钮样式中选择一种。图 28-9 显示了您完成的应用程序。

**图 28-9.** 具有不同样式的控件

# 第 28 章 ■ WPF 资源、动画、样式和模板

## 逻辑树、可视化树和默认模板

既然您已经了解了样式和资源，那么在开始学习如何构建自定义控件之前，还需要研究几个预备主题。具体来说，您需要了解逻辑树、可视化树和默认模板之间的区别。当您在 Visual Studio 或 `kaxaml.exe` 等工具中输入 XAML 时，您的标记是 XAML 文档的*逻辑视图*。同样，如果您编写 C# 代码向布局控件添加新项，则是在向逻辑树中插入新项。本质上，逻辑视图表示您的内容将如何定位在 `Window`（或其他根元素，如 `Page` 或 `NavigationWindow`）的各个布局管理器中。

然而，每个逻辑树背后都有一个更为详细的表示形式，称为*可视化树*，WPF 在内部使用它来正确地将元素渲染到屏幕上。在任何可视化树中，都将包含用于渲染每个对象的模板和样式的完整详细信息，包括任何必要的绘图、形状、视觉对象和动画。

理解逻辑树和可视化树之间的区别很有用，因为当您构建自定义控件模板时，本质上是在替换控件默认可视化树的全部或部分，并插入您自己的内容。因此，如果您希望 `Button` 控件呈现为星形，您可以定义一个新的星形模板并将其插入到 `Button` 的可视化树中。从逻辑上讲，`Button` 仍然是 `Button` 类型，并且它按预期支持属性、方法和事件。但在视觉上，它呈现出了全新的外观。仅此一点就使 WPF 成为一个极其有用的 API，因为其他工具包需要您构建一个新类来制作星形按钮。而使用 WPF，您只需定义新的标记即可。

> **注意：** WPF 控件通常被描述为*无外观*。这指的是 WPF 控件的外观和感觉与其行为完全独立（且可自定义）。

###### 以编程方式检查逻辑树

虽然在运行时分析窗口的逻辑树并不是一项非常常见的 WPF 编程活动，但值得一提的是，`System.Windows` 命名空间定义了一个名为 `LogicalTreeHelper` 的类，它允许您在运行时检查逻辑树的结构。为了说明逻辑树、可视化树和控件模板之间的联系，请创建一个名为 `TreesAndTemplatesApp` 的新 WPF 应用程序。



# 将网格替换为包含两个按钮控件和一个启用滚动条的大型只读文本框的标记

`TextBox` 并启用滚动条。请确保使用 IDE 处理每个按钮的 `Click` 事件。以下 XAML 代码即可完美实现：

```
<DockPanel LastChildFill="True">
  <Border Height="50" DockPanel.Dock="Top" BorderBrush="Blue">
    <StackPanel Orientation="Horizontal">
      <Button x:Name="btnShowLogicalTree" Content="窗口的逻辑树"
              Margin="4" BorderBrush="Blue" Height="40" Click="btnShowLogicalTree_Click"/>
      <Button x:Name="btnShowVisualTree" Content="窗口的可视化树"
              BorderBrush="Blue" Height="40" Click="btnShowVisualTree_Click"/>
    </StackPanel>
  </Border>
  <TextBox x:Name="txtDisplayArea" Margin="10" Background="AliceBlue" IsReadOnly="True"
           BorderBrush="Red" VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Auto" />
</DockPanel>
```

在你的 C# 代码文件中，定义一个名为 `_dataToShow` 的字符串成员变量。现在，在 `btnShowLogicalTree` 对象的 `Click` 事件处理程序中，调用一个递归调用的辅助函数，用 `Window` 的逻辑树填充该字符串变量。为此，你需要调用 `LogicalTreeHelper` 的静态 `GetChildren()` 方法。代码如下：

```
private string _dataToShow = string.Empty;

private void btnShowLogicalTree_Click(object sender, RoutedEventArgs e)
{
    _dataToShow = "";
    BuildLogicalTree(0, this);
    txtDisplayArea.Text = _dataToShow;
}

void BuildLogicalTree(int depth, object obj)
{
    // 将类型名称添加到 dataToShow 成员变量中。
    _dataToShow += new string(' ', depth) + obj.GetType().Name + "\n";

    // 如果某个项不是 DependencyObject，则跳过它。
    if (!(obj is DependencyObject))
        return;

    // 对每个逻辑子项进行递归调用。
    foreach (var child in LogicalTreeHelper.GetChildren((DependencyObject)obj))
    {
        BuildLogicalTree(depth + 5, child);
    }
}

private void btnShowVisualTree_Click(object sender, RoutedEventArgs e)
{
}
```

如果你运行应用程序并单击第一个按钮，你将在文本区域看到打印出的树状结构，它几乎就是原始 XAML 的精确副本（见图 28-10）。

![](img/index-1301_1.png)

***图 28-10.** 运行时查看逻辑树*

###### 以编程方式检查可视化树

也可以使用 `System.Windows.Media` 命名空间中的 `VisualTreeHelper` 类在运行时检查 `Window` 的可视化树。以下是第二个 `Button` 控件（`btnShowVisualTree`）的 `Click` 事件实现，它执行类似的递归逻辑来构建可视化树的文本表示：

```
using System.Windows.Media;

private void btnShowVisualTree_Click(object sender, RoutedEventArgs e)
{
    _dataToShow = "";
    BuildVisualTree(0, this);
    txtDisplayArea.Text = _dataToShow;
}

void BuildVisualTree(int depth, DependencyObject obj)
{
    // 将类型名称添加到 dataToShow 成员变量中。
    _dataToShow += new string(' ', depth) + obj.GetType().Name + "\n";

    // 对每个可视化子项进行递归调用。
    for (int i = 0; i < VisualTreeHelper.GetChildrenCount(obj); i++)
    {
        BuildVisualTree(depth + 1, VisualTreeHelper.GetChild(obj, i));
    }
}
```

如图 28-11 所示，可视化树暴露了多个底层渲染代理，例如 `ContentPresenter`、`AdornerDecorator`、`TextBoxLineDrawingVisual` 等。

![](img/index-1301_1.png)

***图 28-11.** 运行时查看可视化树*

###### 以编程方式检查控件的默认模板

回顾一下，WPF 使用可视化树来理解如何渲染 `Window` 及其包含的所有元素。每个 WPF 控件都将其自身的渲染命令集存储在其默认模板中。从编程角度来说，任何模板都可以表示为 `ControlTemplate` 类的实例。此外，你可以通过使用名称恰当的 `Template` 属性来获取控件的默认模板，如下所示：

```
// 获取 Button 的默认模板。
Button myBtn = new Button();
```



`ControlTemplate template = myBtn.Template;`

同样，你也可以在代码中创建一个新的 `ControlTemplate` 对象，并将其赋值给控件的 `Template` 属性，如下所示：

```
// 为按钮插入一个新模板。
Button myBtn = new Button();
ControlTemplate customTemplate = new ControlTemplate();

// 假设此方法添加了星形模板的所有代码。
MakeStarTemplate(customTemplate);
myBtn.Template = customTemplate;
```

虽然你可以在代码中构建新模板，但更常见的做法是在 XAML 中完成。不过，在开始构建自己的模板之前，让我们先完成当前示例，并添加在运行时查看 WPF 控件默认模板的功能。这可能是查看模板整体构成的一种有用方法。使用一个新的 `StackPanel` 控件更新窗口的标记，该控件停靠在主 `DockPanel` 的左侧，定义如下（放置在 `<TextBox>` 元素之前）：

```
<Border DockPanel.Dock="Left" Margin="10" BorderBrush="DarkGreen" BorderThickness="4"
        Width="358">
    <StackPanel>
        <Label Content="输入 WPF 控件的完整名称" Width="340" FontWeight="DemiBold" />
        <TextBox x:Name="txtFullName" Width="340" BorderBrush="Green"
                 Background="BlanchedAlmond" Height="22" Text="System.Windows.Controls.Button" />
        <Button x:Name="btnTemplate" Content="查看模板" BorderBrush="Green"
                Height="40" Width="100" Margin="5" Click="btnTemplate_Click"
                HorizontalAlignment="Left" />
        <Border BorderBrush="DarkGreen" BorderThickness="2" Height="260"
                Width="301" Margin="10" Background="LightGreen" >
            <StackPanel x:Name="stackTemplatePanel" />
        </Border>
    </StackPanel>
</Border>
```

为 `btnTemplate_Click()` 事件添加一个空的事件处理函数，如下所示：

```
private void btnTemplate_Click(
    object sender, RoutedEventArgs e)
{
}
```

左上角的文本区域允许你输入位于 `PresentationFramework.dll` 程序集中的 WPF 控件的完全限定名称。加载该库后，你将动态创建该对象的一个实例，并将其显示在左下角的大方块中。最后，控件的默认模板将显示在右侧的文本区域中。首先，向你的 C# 类中添加一个类型为 `Control` 的新成员变量，如下所示：

```
private Control _ctrlToExamine = null;
```

以下是剩余的代码，这需要你导入 `System.Reflection`、`System.Xml` 和 `System.Windows.Markup` 命名空间：

```
private void btnTemplate_Click(
    object sender, RoutedEventArgs e)
{
    _dataToShow = "";
    ShowTemplate();
    txtDisplayArea.Text = _dataToShow;
}

private void ShowTemplate()
{
    // 移除当前在预览区域中的控件。
    if (_ctrlToExamine != null)
        stackTemplatePanel.Children.Remove(_ctrlToExamine);

    try
    {
        // 加载 PresentationFramework，并创建指定控件的实例。
        // 为显示目的设置其大小，然后添加到空的 StackPanel 中。
        Assembly asm = Assembly.Load("PresentationFramework, Version=4.0.0.0," +
            "Culture=neutral, PublicKeyToken=31bf3856ad364e35");
        _ctrlToExamine = (Control)asm.CreateInstance(txtFullName.Text);
        _ctrlToExamine.Height = 200;
        _ctrlToExamine.Width = 200;
        _ctrlToExamine.Margin = new Thickness(5);
        stackTemplatePanel.Children.Add(_ctrlToExamine);

        // 定义一些 XML 设置以保留缩进。
        var xmlSettings = new XmlWriterSettings { Indent = true };

        // 创建一个 StringBuilder 来保存 XAML。
        var strBuilder = new StringBuilder();

        // 根据我们的设置创建一个 XmlWriter。
        var xWriter = XmlWriter.Create(strBuilder, xmlSettings);

        // 现在基于 ControlTemplate 将 XAML 保存到 XmlWriter 对象中。
        XamlWriter.Save(_ctrlToExamine.Template, xWriter);

        // 在文本框中显示 XAML。
        _dataToShow = strBuilder.ToString();
    }
    catch (Exception ex)
    {
        _dataToShow = ex.Message;
    }
}
```

大部分工作只是对编译后的 BAML 资源进行微调，以将其映射为 XAML 字符串。



图 28-12 展示了最终应用程序的运行效果，显示了 `System.Windows.Controls.DatePicker` 控件的默认模板。该图片展示了通过点击控件右侧按钮访问的 `Calendar`。

![](img/index-1304_1.png)

第 28 章 ■ WPF 资源、动画、样式和模板

**图 28-12.** 在运行时检查 `ControlTemplate`

很好！现在你应该对逻辑树、可视化树和控件默认模板如何协同工作有了更清晰的认识。接下来，本章剩余部分将教你如何构建自定义模板和用户控件。

##### 使用触发器框架构建控件模板

在为控件构建自定义模板时，你可以完全使用 C# 代码来实现。采用这种方法，你需要将数据添加到 `ControlTemplate` 对象中，然后将其分配给控件的 `Template` 属性。然而，大多数情况下，你会使用 XAML 来定义 `ControlTemplate` 的外观，并添加少量代码（或可能相当多的代码）来驱动运行时行为。

在本章剩余部分，你将学习如何使用 Visual Studio 构建自定义模板。在此过程中，你将了解 WPF 触发器框架和可视化状态管理器 (VSM)，并学习如何使用动画为最终用户提供视觉提示。仅使用 Visual Studio 构建复杂模板可能需要大量输入和繁重的工作。可以肯定的是，生产级模板将受益于 Blend for Visual Studio（现已随 Visual Studio 免费安装的配套应用程序）。然而，鉴于本书此版本未涵盖 Blend 的使用，现在是时候撸起袖子，手动编写一些标记了。

首先，创建一个名为 `ButtonTemplate` 的新 WPF 应用程序。对于此项目，你更关注创建和使用模板的机制，因此请将 `Grid` 替换为以下标记：

```
<StackPanel Orientation="Horizontal">
  <Button x:Name="myButton" Width="100" Height="100" Click="myButton_Click"/>
</StackPanel>
```

第 28 章 ■ WPF 资源、动画、样式和模板

在 `Click` 事件处理程序中，只需显示一个消息框（通过 `MessageBox.Show()`）来显示一条确认点击控件的消息。请记住，在构建自定义模板时，控件的*行为*是恒定的，但*外观*可以变化。

目前，此 `Button` 使用默认模板渲染，正如上一个示例所示，该模板是给定 WPF 程序集中的 BAML 资源。当你想定义自己的模板时，本质上就是用自己创建的可视化树替换这个默认的可视化树。首先，更新 `<Button>` 元素的定义，使用属性元素语法指定一个新模板。此模板将使控件呈现圆形外观。

```
<Button x:Name="myButton" Width="100" Height="100" Click="myButton_Click">
  <Button.Template>
    <ControlTemplate>
      <Grid x:Name="controlLayout">
        <Ellipse x:Name="buttonSurface" Fill="LightBlue"/>
        <Label x:Name="buttonCaption"
               VerticalAlignment="Center"
               HorizontalAlignment="Center"
               FontWeight="Bold" FontSize="20" Content="OK!"/>
      </Grid>
    </ControlTemplate>
  </Button.Template>
</Button>
```

在这里，你定义了一个模板，其中包含一个命名的 `Grid` 控件，该控件又包含一个命名的 `Ellipse` 和一个 `Label`。由于你的 `Grid` 没有定义行或列，每个子元素会堆叠在前一个控件之上，从而使内容居中。如果你现在运行应用程序，你会注意到 `Click` 事件*仅*在鼠标光标位于 `Ellipse` 边界内时触发！这是 WPF 模板架构的一个出色特性：你无需重新计算命中测试、边界检查或任何其他底层细节。因此，如果你的模板使用 `Polygon` 对象来渲染一些不规则的几何形状，你可以放心，鼠标命中测试的细节是相对于控件的形状，而不是更大的边界矩形。

###### 将模板作为资源



目前，你的模板被嵌入到特定的 `Button` 控件中，这限制了其复用性。理想情况下，你应该将模板放入资源字典中，以便在项目之间复用圆形按钮模板，或者至少将其移动到应用程序资源容器中，以便在当前项目内复用。让我们将本地 `Button` 资源提升到应用程序级别：从 `Button` 中剪切模板定义，并将其粘贴到 `App.xaml` 文件中的 `Application.Resources` 标签内。同时添加 `Key` 和 `TargetType`，如下所示：

```xml
<Application.Resources>
    <ControlTemplate x:Key="RoundButtonTemplate" TargetType="{x:Type Button}">
        <Grid x:Name="controlLayout">
            <Ellipse x:Name="buttonSurface" Fill="LightBlue"/>
            <Label x:Name="buttonCaption" VerticalAlignment="Center" HorizontalAlignment="Center"
                   FontWeight="Bold" FontSize="20" Content="OK!"/>
        </Grid>
    </ControlTemplate>
</Application.Resources>
```

将 `Button` 标记更新为以下内容：

```xml
<Button x:Name="myButton" Width="100" Height="100"
        Click="myButton_Click"
        Template="{StaticResource RoundButtonTemplate}">
</Button>
```

现在，由于此资源对整个应用程序可用，你只需应用该模板即可定义任意数量的圆形按钮。为了测试目的，再创建两个使用此模板的 `Button` 控件（无需为这些新项处理 `Click` 事件）。

```xml
<StackPanel>
    <Button x:Name="myButton" Width="100" Height="100"
            Click="myButton_Click"
            Template="{StaticResource RoundButtonTemplate}"></Button>
    <Button x:Name="myButton2" Width="100" Height="100"
            Template="{StaticResource RoundButtonTemplate}"></Button>
    <Button x:Name="myButton3" Width="100" Height="100"
            Template="{StaticResource RoundButtonTemplate}"></Button>
</StackPanel>
```

###### 使用触发器融入视觉提示

当你定义自定义模板时，默认模板的视觉提示也会被移除。例如，默认按钮模板包含一些标记，这些标记会告知控件在特定 UI 事件发生时（例如获得焦点、被鼠标点击、启用或禁用等）应如何显示。用户通常很习惯这类视觉提示，因为它能让控件产生一种触觉反馈。然而，你的 `RoundButtonTemplate` 并未定义任何此类标记，因此无论鼠标如何操作，控件的外观都完全相同。理想情况下，控件在被点击时应略有不同（例如通过颜色变化或投影），以让用户知道视觉状态已改变。

这可以通过你已经学过的触发器来实现。对于简单操作，触发器效果很好。还有其他方法可以实现这一点，但超出了本书的范围，更多信息请访问 [`docs.microsoft.com/en-us/dotnet/desktop-wpf/themes/how-to-create-apply-template`](https://docs.microsoft.com/en-us/dotnet/desktop-wpf/themes/how-to-create-apply-template)。

举例来说，用以下标记更新你的 `RoundButtonTemplate`，其中添加了两个触发器。第一个触发器会在鼠标悬停于控件表面时，将控件颜色改为蓝色，前景色改为黄色。第二个触发器会在鼠标按下控件时，缩小 `Grid`（以及所有子元素）的尺寸。

```xml
<ControlTemplate x:Key="RoundButtonTemplate" TargetType="Button" >
    <Grid x:Name="controlLayout">
        <Ellipse x:Name="buttonSurface" Fill="LightBlue" />
        <Label x:Name="buttonCaption" Content="OK!"
               FontSize="20" FontWeight="Bold"
               HorizontalAlignment="Center"
               VerticalAlignment="Center" />
    </Grid>
    <ControlTemplate.Triggers>
        <Trigger Property="IsMouseOver" Value="True">
            <Setter TargetName="buttonSurface" Property="Fill"
                    Value="Blue"/>
            <Setter TargetName="buttonCaption"
                    Property="Foreground" Value="Yellow"/>
        </Trigger>
    </ControlTemplate.Triggers>
</ControlTemplate>
```



`<Trigger Property="IsPressed" Value="True">`

`<Setter TargetName="controlLayout" Property="RenderTransformOrigin" Value="0.5,0.5"/>`

`<Setter TargetName="controlLayout" Property="RenderTransform">`

`<Setter.Value>`

`<ScaleTransform ScaleX="0.8" ScaleY="0.8"/>`

`</Setter.Value>`

`</Setter>`

`</Trigger>`

`</ControlTemplate.Triggers>`

`</ControlTemplate>`

###### `{TemplateBinding}` 标记扩展的作用

控件模板的问题在于，每个按钮的外观和文本都相同。将标记更新为以下内容不会产生任何效果：

```
<Button x:Name="myButton" Width="100" Height="100"
        Background="Red" Content="Howdy!" Click="myButton_Click"
        Template="{StaticResource RoundButtonTemplate}" />
<Button x:Name="myButton2" Width="100" Height="100"
        Background="LightGreen" Content="Cancel!" Template="{StaticResource
        RoundButtonTemplate}" />
<Button x:Name="myButton3" Width="100" Height="100"
        Background="Yellow" Content="Format" Template="{StaticResource RoundButtonTemplate}" />
```

这是因为控件的默认属性（例如 `BackGround` 和 `Content`）在模板中被覆盖了。要启用它们，必须将它们映射到模板中的相关属性。在构建模板时，可以通过使用 `{TemplateBinding}` 标记扩展来解决这些问题。这允许你捕获使用模板的控件所定义的属性设置，并用它们来设置模板本身的值。

以下是 `RoundButtonTemplate` 的修订版本，它现在使用此标记扩展将 `Button` 的 `Background` 属性映射到 `Ellipse` 的 `Fill` 属性；同时确保 `Button` 的 `Content` 确实传递给了 `Label` 的 `Content` 属性：

```
<Ellipse x:Name="buttonSurface" Fill="{TemplateBinding Background}"/>
<Label x:Name="buttonCaption" Content="{TemplateBinding Content}"
       FontSize="20" FontWeight="Bold" HorizontalAlignment="Center"
       VerticalAlignment="Center" />
```

通过此更新，你现在可以创建各种颜色和文本值的按钮。图 28-13 显示了更新后的 XAML 的结果。

![](img/index-1308_1.png)

**图 28-13.** 模板绑定允许值传递到内部控件。

###### `ContentPresenter` 的作用

在设计模板时，你使用了一个 `Label` 来显示控件的文本值。与 `Button` 一样，`Label` 也支持 `Content` 属性。因此，鉴于你使用了 `{TemplateBinding}`，你可以定义一个包含比简单字符串更复杂内容的 `Button`。

但是，如果你需要将复杂内容传递给一个*没有* `Content` 属性的模板成员，该怎么办？当你想在模板中定义一个通用的*内容显示区域*时，可以使用 `ContentPresenter` 类，而不是特定类型的控件（`Label` 或 `TextBlock`）。本示例中无需这样做；不过，以下是一些简单的标记，说明了如何构建一个使用 `ContentPresenter` 来显示使用该模板的控件的 `Content` 属性值的自定义模板：

```
<!-- 此按钮模板将显示宿主按钮的 Content 属性所设置的任何内容。 -->
<ControlTemplate x:Key="NewRoundButtonTemplate" TargetType="Button">
    <Grid>
        <Ellipse Fill="{TemplateBinding Background}"/>
        <ContentPresenter HorizontalAlignment="Center" VerticalAlignment="Center"/>
    </Grid>
</ControlTemplate>
```

## 将模板整合到样式中

目前，你的模板仅定义了 `Button` 控件的基本外观。然而，建立控件基本属性（内容、字号、字重等）的过程是 `Button` 自身的职责。

```
<!-- 目前必须由 Button 设置基本属性值，而非模板。 -->
<Button x:Name="myButton" Foreground="Black" FontSize="20"
        FontWeight="Bold"
        Template="{StaticResource RoundButtonTemplate}"
        Click="myButton_Click"/>
```




如果你愿意，可以在**模板中**建立这些值。通过这样做，你可以有效地创建默认的外观和感觉。你可能已经意识到，这是 WPF 样式的任务。当你构建一个样式（以处理基本属性设置）时，你可以在**样式内部**定义一个模板！以下是你在`App.xaml`的应用程序资源中更新的应用程序资源，它已被重新键控为`RoundButtonStyle`：

```xml
<!-- A style containing a template. -->
<Style x:Key="RoundButtonStyle" TargetType="Button">
    <Setter Property="Foreground" Value="Black"/>
    <Setter Property="FontSize" Value="14"/>
    <Setter Property="FontWeight" Value="Bold"/>
    <Setter Property="Width" Value="100"/>
    <Setter Property="Height" Value="100"/>
    <!-- Here is the template! -->
    <Setter Property="Template">
        <Setter.Value>
            <ControlTemplate TargetType="Button">
                <!-- Control template from above example -->
            </ControlTemplate>
        </Setter.Value>
    </Setter>
</Style>
```

通过此更新，你现在可以通过设置`Style`属性来创建按钮控件，如下所示：

```xml
<Button x:Name="myButton" Background="Red" Content="Howdy!"
        Click="myButton_Click" Style="{StaticResource RoundButtonStyle}"/>
```

虽然按钮的渲染和行为是相同的，但将模板嵌套在样式中的好处是，你可以为常见属性提供一组预设值。至此，你已了解了如何使用 Visual Studio 和触发器框架为控件构建自定义模板。虽然 Windows Presentation Foundation API 还有更多内容未在此处探讨，但你应该已经为进一步学习打下了坚实的基础。

#### 总结

本章的第一部分探讨了 WPF 的资源管理系统。你首先了解了如何处理二进制资源，然后研究了对象资源的作用。正如你所了解的，对象资源是命名的 XAML 数据块，可以存储在不同位置以重用内容。

接下来，你学习了 WPF 的动画框架。在这里，你有机会使用 C#代码以及 XAML 创建一些动画。你了解到，如果在标记中定义动画，则需要使用`<Storyboard>`元素和触发器来控制执行。然后，你研究了 WPF 的样式机制，该机制大量使用了图形、对象资源和动画。

你研究了**逻辑树**和**可视化树**之间的关系。逻辑树基本上是你编写的用于描述 WPF 根元素的标记的一对一对应关系。在这个逻辑树背后，是一个更深的可视化树，其中包含详细的渲染指令。

然后，我们研究了**默认模板**的作用。请记住，当你构建自定义模板时，本质上是在移除控件可视化树的全部（或部分）内容，并用你自己的自定义实现替换它。

# 第 29 章

# WPF 通知、验证、命令与 MVVM

本章将通过介绍支持 Model-View-ViewModel（MVVM）模式的功能，来结束你对 WPF 编程模型的探讨。第一部分介绍 Model-View-ViewModel 模式。接下来，你将学习 WPF 的通知系统及其通过可观察模型和可观察集合对 Observable 模式的实现。让 UI 中的数据自动准确地反映数据的当前状态，可以显著改善用户体验，并减少在旧技术（如 WinForms）中为实现相同结果所需的手动编码。

在 Observable 模式的基础上，你将研究向应用程序添加验证的机制。验证是任何应用程序的重要组成部分——不仅让用户知道出了问题，还要让他们知道**哪里**出了问题。为了告知用户错误是什么，你还将学习如何将验证合并到视图标记中。

接下来，你将更深入地研究 WPF 命令系统并创建自定义命令。



##### 排版后的内容

封装程序逻辑，就像你在第 25 章中使用内置命令所做的那样。创建自定义命令有几个优点，包括（但不限于）实现代码重用、逻辑封装和关注点分离。

最后，你将在一个示例 MVVM 应用程序中将所有这些整合在一起。

## 介绍 Model-View-ViewModel

在深入探讨 WPF 中的通知、验证和命令之前，最好先理解本章的最终目标，即 Model-View-ViewModel 模式（MVVM）。MVVM 源自 Martin Fowler 的 Presentation Model 模式，它利用本章讨论的 XAML 特定功能，使你的 WPF 开发更快、更简洁。该名称本身描述了该模式的主要组件：模型（Model）、视图（View）、视图模型（ViewModel）。

### 模型（Model）

*模型*是数据的对象表示。在 MVVM 中，模型在概念上与数据访问层（DAL）中的模型相同。有时它们是相同的物理类，但对此没有要求。在阅读本章时，你将学习如何决定是使用 DAL 模型还是需要创建新的模型。

模型通常通过数据注解和`INotifyDataErrorInfo`接口利用内置（或自定义）验证，并配置为可观察的，以接入 WPF 通知系统。你将在本章后面看到所有这些内容。

© Andrew Troelsen, Phil Japikse 2022  
A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_29`](https://doi.org/10.1007/978-1-4842-7869-7_29#DOI)

第 29 章 ■ WPF 通知、验证、命令和 MVVM

### 视图（View）

*视图*是应用程序的 UI，设计得非常轻量。想象一下免下车餐厅的菜单板。菜单板显示菜单项和价格，并有一个机制让用户与后端系统通信。然而，菜单板本身没有任何智能，除非是特定的用户界面逻辑，例如在天黑时打开灯光。

MVVM 视图的开发应遵循相同的目标。任何智能都应构建在应用程序的其他地方。代码隐藏文件（例如`MainWindow.xaml.cs`）中的唯一代码应直接与操作 UI 相关。它不应基于业务规则或任何需要持久化以供将来使用的内容。虽然不是 MVVM 的主要目标，但开发良好的 MVVM 应用程序通常在代码隐藏中只有很少的代码。

### 视图模型（ViewModel）

在 WPF 和其他 XAML 技术中，*视图模型*有两个用途。

- 视图模型为视图所需的所有数据提供了一个单一入口。这并不意味着视图模型负责获取实际数据；相反，它仅仅是将数据从数据存储传输到视图的传输机制。通常，视图和视图模型之间存在一对一的对应关系，但架构差异存在，你的情况可能有所不同。
- 第二个工作是充当视图的控制器。就像菜单板一样，视图模型接收用户的指令，并将该调用转发给相关代码以确保执行正确的操作。通常，这些代码以自定义命令的形式存在。

###### 贫血模型或贫血视图模型

在 WPF 早期，当开发人员仍在研究如何最好地实现 MVVM 模式时，关于*在哪里*实现验证和 Observable 模式等项目存在重大（有时是激烈的）讨论。一个阵营（贫血模型阵营）认为所有这些都应该放在视图模型中，因为将这些功能添加到模型会破坏关注点分离。另一个阵营（贫血视图模型阵营）认为所有这些都应该放在模型中，因为这减少了代码重复。

当然，真正的答案是：视情况而定。当`INotifyPropertyChanged`、`IDataErrorInfo`和



`INotifyDataErrorInfo` 是在模型类上实现的，这确保了相关代码靠近其目标（如本章所示），并且每个模型只实现一次。

话虽如此，有时你的视图模型类本身也需要被开发为可观察对象。归根结底，你需要确定什么对你的应用程序最有意义，同时避免过度复杂化代码或牺牲 MVVM 的优势。

■ **注意** WPF 有多个 MVVM 框架可用，例如 MVVMLite、Caliburn.Micro 和 Prism（尽管 Prism 远不止是一个 MVVM 框架）。本章讨论 MVVM 模式以及 WPF 中支持实现该模式的特性。我将由读者您来研究不同的框架，并选择最适合您应用需求的框架。

## 第 29 章 ■ WPF 通知、验证、命令和 MVVM

##### WPF 绑定通知系统

WinForms 绑定系统的一个显著缺点是缺乏通知。如果视图中表示的数据通过编程方式更新，则 UI 也必须通过编程方式刷新以保持同步。这导致了对控件进行大量 `Refresh()` 调用，通常为了安全起见，调用次数会超过绝对必要的次数。虽然包含过多的 `Refresh()` 调用通常不会造成显著的性能问题，但如果调用不足，可能会对用户体验产生负面影响。

基于 XAML 的应用程序中内置的绑定系统纠正了这个问题，它允许你将数据对象和集合连接到通知系统中，方法是将它们开发为可观察对象。每当可观察模型上的属性值发生变化，或者可观察集合发生更改（例如，添加、删除或重新排序项目）时，就会引发一个事件（`NotifyPropertyChanged` 或 `NotifyCollectionChanged`）。绑定框架会自动监听这些事件的发生，并在它们触发时更新绑定的控件。更棒的是，作为开发者，你可以控制哪些属性引发通知。听起来很完美，对吧？嗯，它并不*完全*完美。如果你完全手动设置可观察模型，可能会涉及相当多的代码。幸运的是，有一个开源框架可以使其简单得多，你很快就会看到。

### 可观察模型和集合

在本节中，你将创建一个使用可观察模型和集合的应用程序。首先，创建一个名为 `WpfNotifications` 的新 WPF 应用程序。该应用程序将是一个主从表单，允许用户使用 `ComboBox` 选择特定的汽车，然后该汽车的详细信息将显示在以下 `TextBox` 控件中。通过将默认的 `Grid` 替换为以下标记来更新 `MainWindow.xaml`：

```
<Grid IsSharedSizeScope="True" Margin="5,0,5,5">
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="Auto"/>
    </Grid.RowDefinitions>
    <Grid Grid.Row="0">
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="Auto"
                    SharedSizeGroup="CarLabels"/>
            <ColumnDefinition Width="*"/>
        </Grid.ColumnDefinitions>
        <Label Grid.Column="0" Content="Vehicle"/>
        <ComboBox Name="cboCars" Grid.Column="1"
                DisplayMemberPath="PetName" />
    </Grid>
    <Grid Grid.Row="1" Name="DetailsGrid">
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="Auto"
                    SharedSizeGroup="CarLabels"/>
            <ColumnDefinition Width="*"/>
        </Grid.ColumnDefinitions>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>
        <Label Grid.Column="0" Grid.Row="0" Content="Id"/>
        <TextBox Grid.Column="1" Grid.Row="0" />
        <Label Grid.Column="0" Grid.Row="1" Content="Make"/>
        <TextBox Grid.Column="1" Grid.Row="1" />
        <Label Grid.Column="0" Grid.Row="2" Content="Color"/>
    </Grid>
</Grid>
```

![](img/index-1313_1.png)



`<TextBox Grid.Column="1" Grid.Row="2" />`

`<Label Grid.Column="0" Grid.Row="3" Content="宠物名称"/>`

`<TextBox Grid.Column="1" Grid.Row="3" />`

`<StackPanel Grid.Column="0" Grid.ColumnSpan="2" Grid.Row="4" HorizontalAlignment="Right" Orientation="Horizontal" Margin="0,5,0,5">`
`<Button x:Name="btnAddCar" Content="添加汽车" Margin="5,0,5,0" Padding="4, 2" />`
`<Button x:Name="btnChangeColor" Content="更改颜色" Margin="5,0,5,0" Padding="4, 2"/>`
`</StackPanel>`
`</Grid>`
`</Grid>`

您的窗口将类似于图 29-1。

***图 29-1.** 显示汽车详细信息的主从窗口*

`Grid`控件上的`IsSharedSizeScope`标签用于设置子网格共享尺寸。标记为`SharedSizeGroup`的`ColumnDefinitions`将自动调整为相同宽度，无需任何编程。在此示例中，如果“宠物名称”标签被更改为更长的内容，“车辆”列（位于不同的`Grid`控件中）将自动调整大小以匹配，从而保持窗口外观整洁美观。

接下来，在解决方案资源管理器中右键单击项目名称，选择**添加** ➤ **新建文件夹**，并将文件夹命名为`Models`。在此新文件夹中，创建一个名为`Car`的类。初始类如下所示：

```
public class Car
{
    public int Id { get; set; }
    public string Make { get; set; }
    public string Color { get; set; }
    public string PetName { get; set; }
}
```

## 添加绑定和数据

下一步是为控件添加绑定语句。请记住，数据绑定语句围绕数据上下文展开，该上下文可以在控件本身上设置，也可以在父控件上设置。此处，您将在`DetailsGrid`上设置上下文，因此其中包含的每个控件都将继承该数据上下文。将`DataContext`设置为`ComboBox`的`SelectedItem`属性。将包含详细信息控件的`Grid`更新为以下内容：

```
<Grid Grid.Row="1" Name="DetailsGrid"
      DataContext="{Binding ElementName=cboCars, Path=SelectedItem}" >
```

`DetailsGrid`中的文本框将显示所选汽车的各个属性。向`TextBox`控件添加适当的文本属性和相关绑定，如下所示：

```
<TextBox Grid.Column="1" Grid.Row="0" Text="{Binding Path=Id}" />
<TextBox Grid.Column="1" Grid.Row="1" Text="{Binding Path=Make}" />
<TextBox Grid.Column="1" Grid.Row="2" Text="{Binding Path=Color}" />
<TextBox Grid.Column="1" Grid.Row="3" Text="{Binding Path=PetName}" />
```

最后，向`ComboBox`添加数据。在`MainWindow.xaml.cs`中，创建一个新的`Car`记录列表，并将`ComboBox`的`ItemsSource`设置为该列表。同时，添加`Notifications.Models`命名空间的`using`语句。

```
using WpfNotifications.Models;

// 为简洁起见省略

public partial class MainWindow : Window
{
    readonly IList<Car> _cars = new List<Car>();

    public MainWindow()
    {
        InitializeComponent();

        _cars.Add(new Car {Id = 1, Color = "蓝色", Make = "雪佛兰", PetName = "小奇"});
        _cars.Add(new Car {Id = 2, Color = "红色", Make = "福特", PetName = "红骑士"});
        cboCars.ItemsSource = _cars;
    }
}
```

运行应用程序。您将看到车辆选择器中有两辆车可供选择。选择其中一辆，文本框将自动填充车辆详细信息。更改其中一辆车的颜色，选择另一辆车，然后返回您编辑过的车辆。您将看到新颜色确实仍然与该车辆关联。这并不稀奇；您已经在之前的示例中见识过 XAML 数据绑定的强大功能。

###### 以编程方式更改车辆数据

虽然前面的示例按预期工作，但如果以编程方式更改数据，UI 将*不会*反映这些更改，除非您对应用程序进行编程以刷新数据。为了演示这一点，为`btnChangeColor` `Button`添加一个事件处理程序，如下所示：

```
<Button x:Name="btnChangeColor" Content="更改颜色" Margin="5,0,5,0"
        Padding="4, 2" Click="BtnChangeColor_OnClick"/>
```



在`BtnChangeColor_Click()`事件处理程序中，使用`ComboBox`的`SelectedItem`属性定位`cars`列表中的选中记录，并将其颜色更改为`Pink`。代码如下：

```csharp
private void BtnChangeColor_OnClick(object sender, RoutedEventArgs e)
{
    _cars.First(x => x.Id == ((Car)cboCars.SelectedItem)?.Id).Color = "Pink";
}
```

运行应用，选择一辆车，然后点击`Change Color`按钮。界面上没有任何可见变化。选择另一辆车，再回到最初选中的车辆，此时你会看到更新后的值。这对用户来说体验不佳！

现在为`btnAddCar`按钮添加一个事件处理程序，如下所示：

```xml
<Button x:Name="btnAddCar" Content="Add Car" Margin="5,0,5,0" Padding="4, 2"
        Click="BtnAddCar_OnClick" />
```

在`BtnAddCar_Click`事件处理程序中，向`Car`列表添加一条新记录。

```csharp
private void BtnAddCar_Click(object sender, RoutedEventArgs e)
{
    var maxCount = _cars?.Max(x => x.Id) ?? 0;
    _cars?.Add(new Car { Id = ++maxCount, Color = "Yellow", Make = "VW", PetName = "Birdie" });
}
```

运行应用，点击`Add Car`按钮，然后检查`ComboBox`的内容。尽管你知道列表中有三辆车，但只显示了两辆！要解决这两个问题，你需要将`Car`类转换为可观察模型，并使用可观察集合来保存所有`Car`实例。

###### 可观察模型

模型属性数据发生变化但未在 UI 中显示的问题，可以通过在`Car`模型类上实现`INotifyPropertyChanged`接口来解决。`INotifyPropertyChanged`接口包含一个单一事件：`PropertyChangedEvent`。XAML 绑定引擎会监听实现了`INotifyPropertyChanged`接口的类上每个绑定属性的此事件。该接口如下所示：

```csharp
public interface INotifyPropertyChanged
{
    event PropertyChangedEventHandler PropertyChanged;
}
```

在`Car.cs`类中添加以下`using`语句：

```csharp
using System.ComponentModel;
using System.Runtime.CompilerServices;
```

接下来，在类上实现`INotifyPropertyChanged`接口，如下所示：

```csharp
public class Car : INotifyPropertyChanged
{
    // 为简洁起见省略其他代码
    public event PropertyChangedEventHandler PropertyChanged;
}
```

`PropertyChanged`事件接受一个对象引用和一个`PropertyChangedEventArgs`类的新实例，如下例所示：

```csharp
PropertyChanged?.Invoke(this,
    new PropertyChangedEventArgs("Model"));
```

第一个参数是引发事件的对象实例。`PropertyChangedEventArgs`构造函数接受一个字符串，该字符串指示已更改且需要更新的属性。当事件被引发时，绑定引擎会查找绑定到该实例上指定属性的所有控件。如果向`PropertyChangedEventArgs`传递`String.Empty`，则该实例的所有绑定属性都会被更新。

你可以控制哪些属性参与自动更新。只有在`setter`中引发`PropertyChanged`事件的属性才会被自动更新。这通常是模型类上的所有属性，但你可以根据应用程序的需求选择省略某些属性。

与其在每个参与属性的`setter`中直接引发事件，一种常见模式是创建一个辅助方法（通常命名为`OnPropertyChanged()`），该方法代表这些属性引发事件，通常放在模型的基类中。将以下方法和代码添加到`Car.cs`类中：

```csharp
protected void OnPropertyChanged([CallerMemberName] string propertyName = "")
{
    PropertyChanged?.Invoke(this,
        new PropertyChangedEventArgs(propertyName));
}
```

接下来，更新`Car`类中的每个自动属性，使其具有完整的`getter`和`setter`以及一个支持字段。当值发生变化时，调用`OnPropertyChanged()`辅助方法。以下是更新后的`Id`属性：

```csharp
private int _id;
public int Id
{
    get => _id;
    set
    {
        if (value == _id) return;
        _id = value;
        OnPropertyChanged();
    }
}
```



# 第 29 章 ■ WPF 通知、验证、命令与 MVVM

请确保对类中的所有属性都执行相同操作，然后重新运行应用程序。选择一辆车并点击“更改颜色”按钮，你将立即在 UI 中看到变化。第一个问题已解决！

## 使用 `nameof`

C# 6 新增的功能之一是 `nameof` 运算符，它可以返回传入 `nameof` 方法的项的名称字符串。你可以在属性设置器中对 `OnPropertyChanged()` 的调用中使用它，如下所示：

```csharp
public string Color
{
    get { return _color; }
    set
    {
        if (value == _color) return;
        _color = value;
        OnPropertyChanged(nameof(Color));
    }
}
```

请注意，使用 `nameof` 方法时，无需从 `OnPropertyChanged()` 中移除 `CallerMemberName` 特性（尽管它已变得不再必要）。最终，是使用 `nameof` 方法还是 `CallerMemberName` 特性，完全取决于个人偏好。

###### 可观察集合

下一个需要解决的问题是：当集合内容发生变化时更新 UI。这可以通过实现 `INotifyCollectionChanged` 接口来完成。与 `INotifyPropertyChanged` 接口类似，该接口也公开了一个事件，即 `CollectionChanged` 事件。与 `INotifyPropertyChanged` 事件不同的是，手动实现此接口不仅仅是简单地在设置器中调用一个方法。你需要创建一个完整的 `List` 实现，并在列表发生任何变化时引发 `CollectionChanged` 事件。

### 使用 `ObservableCollections` 类

幸运的是，有一种比创建自定义集合类简单得多的方法。`ObservableCollection<T>` 类实现了 `INotifyCollectionChanged`、`INotifyPropertyChanged` 和 `Collection<T>`，并且它是 .NET Core 框架的一部分。无需额外工作！要查看效果，请为 `System.Collections.ObjectModel` 添加一条 `using` 语句，然后将 `_cars` 的私有字段更新为以下内容：

```csharp
private readonly IList<Car> _cars =
    new ObservableCollection<Car>();
```

重新运行应用程序并点击“添加汽车”按钮，你将看到新记录正确显示。

## 实现脏标记

可观察模型的另一个优势是能够跟踪状态变化。在 WPF 中实现脏跟踪（跟踪对象的一个或多个值是否已更改）相当简单。向 `Car` 类添加一个名为 `IsChanged` 的 `bool` 属性。请确保像 `Car` 类中的其他属性一样调用 `OnPropertyChanged()`。

```csharp
private bool _isChanged;
public bool IsChanged {
    get => _isChanged;
    set
    {
        if (value == _isChanged) return;
        _isChanged = value;
        OnPropertyChanged();
    }
}
```

你需要在 `OnPropertyChanged()` 方法中将 `IsChanged` 属性设置为 `true`。同时，必须确保在更新 `IsChanged` 本身时不会将其设置为 `true`，否则将导致堆栈溢出异常！将 `OnPropertyChanged()` 方法更新为以下内容（其中使用了前面讨论过的 `nameof` 方法）：

```csharp
protected virtual void OnPropertyChanged(
    [CallerMemberName] string propertyName = "")
{
    if (propertyName != nameof(IsChanged))
    {
        IsChanged = true;
    }
    PropertyChanged?.Invoke(this,
        new PropertyChangedEventArgs(propertyName));
}
```

打开 `MainWindow.xaml`，向 `DetailsGrid` 添加一个额外的 `RowDefinition`。在 `Grid` 的末尾添加以下内容，其中包含一个 `Label` 和一个绑定到 `IsChanged` 属性的 `CheckBox`，如下所示：

```xml
<Label Grid.Column="0" Grid.Row="5" Content="Is Changed"/>
<CheckBox Grid.Column="1" Grid.Row="5" VerticalAlignment="Center"
    Margin="10,0,0,0" IsEnabled="False" IsChecked="{Binding Path=IsChanged}" />
```

如果你现在运行应用程序，你会发现每条记录都显示为已更改，即使你实际上并未更改任何内容！这是因为对象创建时会设置属性值，而设置任何值都会调用 `OnPropertyChanged()`，从而设置对象的 `IsChanged` 属性。要纠正此问题，请在对象初始化代码中将 `IsChanged` 属性设置为 `false`，并将其作为最后一个属性。打开 `MainWindow.xaml.cs`，将创建列表的代码更改为以下内容：

```csharp
_cars.Add(
```



# WPF 通知、验证、命令与 MVVM

## 通过 UI 交互更新数据源

`new Car {Id = 1, Color = "Blue", Make = "Chevy", PetName = "Kit", IsChanged = false}); _cars.Add(`

`new Car {Id = 2, Color = "Red", Make = "Ford", PetName = "Red Rider", IsChanged = false});`

再次运行应用程序，选择一辆车，然后点击“更改颜色”按钮。你会看到复选框被选中，同时颜色也已更新。

你可能会注意到，如果在 UI 中输入文本，`IsChanged` 复选框实际上并不会立即被选中，直到你从正在编辑的控件中跳出（Tab 键移出）。这是因为 `TextBox` 绑定上的 `UpdateSourceTrigger` 属性所致。`UpdateSourceTrigger` 决定了什么事件（例如值更改、Tab 键移出等）会触发 UI 更新底层数据。共有四个选项，如表 29-1 所示。

**表 29-1.** `UpdateSourceTrigger` 值

| 成员 | 含义 |
|--------|-----------------|
| `Default` | 设置为控件的默认值（例如，`TextBox` 控件为 `LostFocus`）。 |
| `Explicit` | 仅在调用 `UpdateSource` 方法时更新源对象。 |
| `LostFocus` | 当控件失去焦点时更新。这是 `TextBox` 控件的默认值。 |
| `PropertyChanged` | 属性更改时立即更新。这是 `CheckBox` 控件的默认值。 |

`TextBox` 的默认源触发器是 `LostFocus` 事件。通过将 `Color` 的 `TextBox` 绑定更新为以下 XAML，将其更改为 `PropertyChanged`：

```xml
<TextBox Grid.Column="1" Grid.Row="2" Text="{Binding Path=Color, UpdateSourceTrigger=PropertyChanged}" />
```

现在，当你运行应用程序并开始在 `Color` 文本框中输入时，复选框会立即被选中。你可能会问，为什么 `TextBox` 控件的默认值设置为 `LostFocus`。任何模型验证（稍后介绍）都会与 `UpdateSourceTrigger` 协同触发。对于 `TextBox` 来说，这可能会导致错误持续闪烁，直到用户输入正确的值。例如，如果验证规则不允许 `TextBox` 中的字符少于五个，那么每次按键都会显示错误，直到用户输入五个或更多字符。在这些情况下，最好等待用户跳出 `TextBox`（完成文本更改后）再更新数据源。

###### 通知与可观察对象总结

在模型上使用 `INotifyPropertyChanged`，并在列表中使用 `ObservableCollection` 类，可以通过保持数据和 UI 同步来改善用户体验。虽然这两个接口都不复杂，但它们确实需要对代码进行更新。幸运的是，微软已经包含了 `ObservableCollection` 类来处理创建可观察集合的所有底层工作。同样幸运的是，Fody 项目已更新，可以自动添加 `INotifyPropertyChanged` 功能。有了这两个工具，就没有理由不在 WPF 应用程序中实现可观察对象了。

##### WPF 验证

现在你已经实现了 `INotifyPropertyChanged` 并使用了 `ObservableCollection`，是时候为你的应用程序添加验证了。应用程序需要验证用户输入，并在输入的数据不正确时向用户提供反馈。本节涵盖了现代 WPF 应用程序中最常见的验证机制，但这些仍然只是 WPF 内置功能的一部分。

验证发生在数据绑定尝试更新数据源时。除了内置验证（例如属性设置器中的异常）之外，你还可以创建自定义验证规则。如果*任何*验证规则（内置或自定义）失败，`Validation` 类（稍后讨论）就会发挥作用。

> **注意** 对于本章中的每一节，你可以继续使用上一节中的同一个项目，也可以为每一节创建一个项目副本。在本章的代码仓库中，每一节都是一个不同的项目。



# 更新验证示例的示例项目

在本章的代码仓库中，新项目（从上一示例复制而来）名为 `WpfValidations`。

如果你使用的是上一节中的同一个项目，那么在将本节列出的示例代码复制到你的项目时，只需注意命名空间的更改即可。

## Validation 类

在向项目添加验证功能之前，理解 `Validation` 类非常重要。该类是验证框架的一部分，提供了可用于显示验证结果的方法和附加属性。`Validation` 类有三个主要属性常用于处理验证错误（如表 29-2 所示）。在本节的剩余部分，你将用到这些属性。

**表 29-2.** `Validation` 类的关键成员

| 成员 | 含义 |
|--------|-----------------|
| `HasError` | 附加属性，指示验证规则在流程中的某处失败 |
| `Errors` | 所有活动 `ValidationError` 对象的集合 |
| `ErrorTemplate` | 控件模板，当 `HasError` 设置为 `true` 时，该模板变为可见并装饰绑定元素 |

###### 验证选项

如前所述，XAML 技术提供了多种机制将验证逻辑集成到应用程序中。在接下来的几节中，你将了解三种最常用的验证选项。

### 异常通知

虽然不应使用异常来强制执行业务逻辑，但异常确实可能发生，并且应该得到妥善处理。如果代码中未处理异常，用户应收到问题的视觉反馈。与 WinForms 的一个重要区别是，WPF 绑定异常默认不会作为异常传播给用户。但是，它们会通过装饰器（位于控件上方的视觉层）以视觉方式指示。

要测试这一点，请运行应用程序，从 `ComboBox` 中选择一条记录，然后清除 `Id` 值。由于 `Id` 属性定义为 `int`（而非可空 `int`），因此需要数值。当你从 `Id` 字段移开焦点时，绑定框架会向 `Id` 属性发送一个空字符串，由于空字符串无法转换为 `int`，因此会在设置器中引发异常。通常，未处理的异常会向用户生成一个消息框，但在此例中，并未发生这种情况。如果你查看“输出”窗口的“调试”部分，将看到以下内容：

```
System.Windows.Data Error: 7 : ConvertBack cannot convert value '' (type 'String').
BindingExpression:Path=Id; DataItem='Car' (HashCode=52579650); target element is
'TextBox' (Name=''); target property is 'Text' (type 'String') FormatException:'System.
FormatException: Input string was not in a correct format.
```

异常的视觉显示是控件周围的一个细红色框，如图 29-2 所示。

**图 29-2.** 默认错误模板

红色框是 `Validation` 对象的 `ErrorTemplate` 属性，充当绑定控件的装饰器。虽然默认的错误装饰器表明确实存在错误，但并未指示*出了什么*问题。好消息是，`ErrorTemplate` 是完全可自定义的，你将在本章后面看到这一点。

### IDataErrorInfo

`IDataErrorInfo` 接口提供了一种机制，让你可以向模型类添加自定义验证。此接口直接添加到你的模型（或视图模型）类中，验证代码放在模型类内部（最好放在分部类中）。这会将验证代码集中到你的项目中，与 WinForms 项目（验证通常在 UI 本身中完成）形成鲜明对比。

此处显示的 `IDataErrorInfo` 接口包含两个属性：一个索引器和一个名为 `Error` 的字符串属性。请注意，WPF 绑定引擎不使用 `Error` 属性。

```csharp
public interface IDataErrorInfo
{
    string this[string columnName] { get; }
    string Error { get; }
}
```

你很快就会添加 `Car` 分部类，但首先需要更新 `Car.cs` 类并将其标记为分部类。接下来，在 `Models` 目录中添加另一个名为 `CarPartial.cs` 的文件。将此文件中的类重命名为 `Car`，确保该类标记为 `partial`，并添加 `IDataErrorInfo` 接口。最后，实现该接口的 API。初始代码如下所示：

```csharp
public partial class Car : IDataErrorInfo
{
    public string this[string columnName] => string.Empty;
    public string Error { get; }
}
```

要使绑定控件选择加入 `IDataErrorInfo` 接口，它必须将 `ValidatesOnDataErrors` 添加到绑定表达式中。将 `Make` 文本框的绑定表达式更新为以下内容（并以相同方式更新其余绑定语句）：

```xml
<TextBox Grid.Column="1" Grid.Row="1" Text="{Binding Path=Make,
    ValidatesOnDataErrors=True}" />
```

一旦对绑定语句进行了此更新，每次引发 `PropertyChanged` 事件时，都会调用模型上的索引器。事件中的属性名称用作索引器中的 `columnName` 参数。如果索引器返回 `string.Empty`，则框架假定所有验证均已通过，并且不存在错误条件。如果索引器返回任何非 `string.Empty` 的内容，则假定该对象实例的属性上存在错误，并且绑定到该类此特定实例上正在验证的属性的每个控件都被认为存在错误，`Validation` 对象的 `HasError` 属性设置为 `true`，并且受影响的控件的 `ErrorTemplate` 装饰器被激活。

接下来，你将在 `CarPartial.cs` 的索引器中添加一些简单的验证逻辑。验证规则很简单。

- 如果 `Make` 等于 `ModelT`，则将错误设置为 `"Too Old"`。
- 如果 `Make` 等于 `Chevy` 且 `Color` 等于 `Pink`，则将错误设置为 `$"{Make}'s don't come in {Color}"`。

首先为每个属性添加一个 `switch` 语句。为了避免在 case 语句中使用魔字符串，你将再次使用 `nameof` 方法。如果代码贯穿 `switch` 语句，则返回 `string.Empty`。接下来，添加验证规则。在相应的 case 语句中，根据前面列出的规则检查属性值。在 `Make` 属性的 case 语句中，首先检查该值是否不是 `ModelT`。如果是，则返回错误。如果通过，下一行将调用一个辅助方法，如果违反了第二条规则，该方法将返回错误，否则返回 `string.Empty`。在 `Color` 属性的 case 语句中，也调用该辅助方法。代码如下：

```csharp
public string this[string columnName]
{
    get
    {
        switch (columnName)
        {
            case nameof(Id):
                break;
            case nameof(Make):
                return Make == "ModelT"
                    ? "Too Old"
                    : CheckMakeAndColor();
            case nameof(Color):
                return CheckMakeAndColor();
            case nameof(PetName):
                break;
        }
        return string.Empty;
    }
}

internal string CheckMakeAndColor()
{
    if (Make == "Chevy" && Color == "Pink")
    {
        return $"{Make}'s don't come in {Color}";
    }
    return string.Empty;
}
```

运行应用程序，选择 Red Rider 车辆（福特），然后将 `Make` 更改为 `ModelT`。一旦你从该字段移开焦点，红色错误装饰器就会出现。现在从下拉列表中选择 Kit（这是一辆雪佛兰），然后单击“更改颜色”按钮将颜色更改为 Pink。红色错误装饰器会立即出现在 `Color` 字段上，但不会出现在 `Make` 文本框上。现在，将 `Make` 更改为 Ford，从文本框中移开焦点，请注意红色装饰器并*没有*消失！

这是因为索引器仅在为某个属性触发 `PropertyChanged` 事件时运行。



如前所述，当源对象的属性发生变化时，会触发 `PropertyChanged` 事件，这既可能通过代码（例如点击“更改颜色”按钮）发生，也可能通过用户交互（其触发时机由 `UpdateSourceTrigger` 控制）发生。当你更改颜色时，`Make` 属性并未改变，因此该事件并未针对 `Make` 属性触发。由于事件未触发，索引器未被调用，因此针对 `Make` 属性的验证也未执行。

有两种方法可以解决此问题。第一种方法是修改 `PropertyChangedEventArgs`，通过传入 `string.Empty` 而非字段名称来更新所有绑定的属性。如前所述，这会导致绑定引擎更新该实例上的*所有*属性。请按如下方式更新 `Car.cs` 类中的 `OnPropertyChanged()` 方法：

```
protected virtual void OnPropertyChanged([CallerMemberName] string propertyName = "")
{
    if (propertyName != nameof(IsChanged))
    {
        IsChanged = true;
    }
    //PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    PropertyChanged?.Invoke(this,
        new PropertyChangedEventArgs(string.Empty));
}
```

现在，当你运行相同的测试时，你会发现当 `Make` 或 `Color` 文本框中的任意一个被更新时，两者都会显示错误模板。那么，为什么不总是以这种方式触发事件呢？这主要是一个性能问题。刷新对象上的每个属性*可能*会影响性能。当然，不经过测试是无法知晓的，而且你的实际效果可能（而且很可能）会有所不同。

另一种解决方案是，当某个属性发生变化时，为其他依赖字段触发 `PropertyChanged` 事件。使用这种机制的缺点是，你（或维护你应用的其他开发者）必须知道 `Make` 和 `Color` 属性是通过验证代码关联的。

## INotifyDataErrorInfo

.NET 4.5 中引入的 `INotifyDataErrorInfo` 接口建立在 `IDataErrorInfo` 接口之上，并增加了额外的验证功能。当然，功能越强大，工作量也越大！与之前需要你特意选择加入的验证技术相比，这是一个巨大的转变，`ValidatesOnNotifyDataErrors` 绑定属性默认值为 `true`，因此将该属性添加到绑定语句中是可选的。

`INotifyDataErrorInfo` 接口非常小，但正如你很快会看到的，它需要相当多的管道代码才能使其生效。该接口如下所示：

```
public interface INotifyDataErrorInfo
{
    bool HasErrors { get; }
    event EventHandler<DataErrorsChangedEventArgs> ErrorsChanged;
    IEnumerable GetErrors(string propertyName);
}
```

`HasErrors` 属性由绑定引擎使用，用于确定实例的*任何*属性上是否存在错误。如果调用 `GetErrors()` 方法时 `propertyName` 参数为 `null` 或空字符串，则返回该实例中存在的所有错误。如果向该方法传入了 `propertyName`，则仅返回该特定属性的错误。`ErrorsChanged` 事件（类似于 `PropertyChanged` 和 `CollectionChanged` 事件）会通知绑定引擎更新当前错误列表的 UI。

### 实现支持代码

在实现 `INotifyDataErrorInfo` 时，大部分代码通常会被推送到一个基模型类中，因此只需编写一次。首先，在 `CarPartial.cs` 类中将 `IDataErrorInfo` 替换为 `INotifyDataErrorInfo`，并添加接口成员（你可以将 `IDataErrorInfo` 中的代码保留在类中；稍后你会更新它）。

```
public partial class Car: INotifyDataErrorInfo, IDataErrorInfo
{
    ...
    public IEnumerable GetErrors(string propertyName)
    {
        throw new NotImplementedException();
    }
    public bool HasErrors { get; }
    public event EventHandler<DataErrorsChangedEventArgs> ErrorsChanged;
}
```

接下来，添加一个 `Dictionary<string,List<string>>`，用于存储按属性名称分组的任何错误，如下所示：



`private readonly Dictionary<string,List<string>> _errors = new Dictionary<string, List<string>>();`

`HasErrors`属性应返回`true`，如果字典中存在*任何*错误。这可以轻松实现如下：

```csharp
public bool HasErrors => _errors.Any();
```

接下来，创建一个辅助方法来引发`ErrorsChanged`事件（就像引发`PropertyChanged`事件一样），如下所示：

```csharp
private void OnErrorsChanged(string propertyName)
{
    ErrorsChanged?.Invoke(this,
        new DataErrorsChangedEventArgs(propertyName));
}
```

如前所述，如果参数为空或`null`，`GetErrors()`方法应返回字典中的所有错误。如果传入了`propertyName`值，它将返回该属性找到的任何错误。如果参数不匹配（或该属性没有任何错误），则该方法返回`null`。

```csharp
public IEnumerable GetErrors(string propertyName)
{
    if (string.IsNullOrEmpty(propertyName))
    {
        return _errors.Values;
    }

    return _errors.ContainsKey(propertyName)
        ? _errors[propertyName]
        : null;
}
```

最后一组辅助方法将为某个属性添加一个或多个错误，或清除某个属性（或所有属性）的所有错误。每当字典发生变化时，记得调用`OnErrorsChanged()`辅助方法。

```csharp
private void AddError(string propertyName, string error)
{
    AddErrors(propertyName, new List<string> { error });
}

private void AddErrors(
    string propertyName, IList<string> errors)
{
    if (errors == null || !errors.Any())
    {
        return;
    }

    var changed = false;
    if (!_errors.ContainsKey(propertyName))
    {
        _errors.Add(propertyName, new List<string>());
        changed = true;
    }

    foreach (var err in errors)
    {
        if (_errors[propertyName].Contains(err)) continue;
        _errors[propertyName].Add(err);
        changed = true;
    }

    if (changed)
    {
        OnErrorsChanged(propertyName);
    }
}

protected void ClearErrors(string propertyName = "")
{
    if (string.IsNullOrEmpty(propertyName))
    {
        _errors.Clear();
    }
    else
    {
        _errors.Remove(propertyName);
    }

    OnErrorsChanged(propertyName);
}
```

现在的问题是“这段代码如何被激活？”绑定引擎监听`ErrorsChanged`事件，如果绑定语句的错误集合发生变化，它将更新 UI。但验证代码仍然需要一个触发器来执行。有两种机制可以实现这一点，接下来将讨论它们。

### 使用`INotifyDataErrorInfo`进行验证

检查错误的一个地方是在属性设置器中，如下例所示，简化为仅检查`ModelT`验证：

```csharp
public string Make
{
    get { return _make; }
    set
    {
        if (value == _make) return;

        _make = value;

        if (Make == "ModelT")
        {
            AddError(nameof(Make), "Too Old");
        }
        else
        {
            ClearErrors(nameof(Make));
        }

        OnPropertyChanged(nameof(Make));
        OnPropertyChanged(nameof(Color));
    }
}
```

这种方法的主要问题是，您必须将验证逻辑与属性设置器结合在一起，使代码更难阅读和维护。

### 结合`IDataErrorInfo`与`INotifyDataErrorInfo`进行验证

您在上一节中看到，`IDataErrorInfo`可以添加到分部类中，这意味着您不必更新设置器。您还看到，当对某个属性引发`PropertyChanged`时，索引器会自动被调用。结合`IDataErrorInfo`和`INotifyDataErrorInfo`，为您提供了`INotifyDataErrorInfo`的额外验证功能，以及`IDataErrorInfo`提供的与设置器的分离。

使用`IDataErrorInfo`的目的不是为了运行验证，而是确保每次对对象引发`PropertyChanged`时，都会调用您利用`INotifyDataErrorInfo`的验证代码。由于您不使用`IDataErrorInfo`进行验证，请始终从索引器返回`string.Empty`。将索引器和`CheckMakeAndColor()`辅助方法更新为以下代码：

```csharp
public string this[string columnName]
{
    get
    {
        ClearErrors(columnName);
        switch (columnName)
        {
            case nameof(Id):
                break;
            case nameof(Make):
                CheckMakeAndColor();
                if (Make == "ModelT")
                {
```



```csharp
AddError(nameof(Make), "Too Old");

hasError = true;

}

break;

case nameof(Color):

CheckMakeAndColor();

break;

case nameof(PetName):

![](img/index-1328_1.png)

第 29 章 ■ WPF 通知、验证、命令和 MVVM

break;

}

return string.Empty;

}

}

internal bool CheckMakeAndColor()

{

if (Make == "Chevy" && Color == "Pink")

{

AddError(nameof(Make), $"{Make} 没有 {Color} 颜色");

AddError(nameof(Color),

$"{Make} 没有 {Color} 颜色");

return true;

}

return false;

}
```

运行应用程序，选择 `Chevy`，并将颜色更改为 `Pink`。除了 `Make` 和 `Model` 文本框周围出现红色装饰器外，您还会看到整个包含 `Car` 详细信息字段的网格周围出现一个红色框装饰器（如图 29-3 所示）。

***图 29-3.** 更新后的错误装饰器*

这是使用 `INotifyDataErrorInfo` 的另一个优势。除了出现错误的控件外，定义数据上下文的控件也会应用错误模板。

## 显示所有错误

`Validation` 类的 `Errors` 属性以 `ValidationError` 对象的形式返回特定对象上的所有验证错误。每个 `ValidationError` 对象都有一个 `ErrorContent` 属性，其中包含该属性的错误消息列表。这意味着您想要显示的错误消息位于这个列表中的列表内。为了正确显示它们，您需要创建一个包含 `ListBox` 的 `ListBox` 来显示数据。

这听起来有点递归，但一旦您看到它，就会明白其中的道理。

首先，向 `DetailsGrid` 添加另一行，并确保 `Window` 的 `Height` 至少为 300。

在最后一行添加一个 `ListBox`，并将 `ItemsSource` 绑定到 `DetailsGrid`，路径使用 `Validation.Errors`，如下所示：

```xml
<ListBox Grid.Row="6" Grid.Column="0" Grid.ColumnSpan="2"
         ItemsSource="{Binding ElementName=DetailsGrid, Path=(Validation.Errors)}">
</ListBox>
```

向 `ListBox` 添加一个 `DataTemplate`，并在 `DataTemplate` 中添加一个绑定到 `ErrorContent` 属性的 `ListBox`。在这种情况下，每个 `ListBoxItem` 的数据上下文是一个 `ValidationError` 对象，因此您无需设置数据上下文，只需设置路径即可。将绑定路径设置为 `ErrorContent`，如下所示：

```xml
<ListBox.ItemTemplate>
    <DataTemplate>
        <ListBox ItemsSource="{Binding Path=ErrorContent}"/>
    </DataTemplate>
</ListBox.ItemTemplate>
```

运行应用程序，选择 `Chevy`，并将颜色设置为 `Pink`。您将看到图 29-4 中显示的错误。

***图 29-4.** 显示错误集合*

这只是验证和显示生成错误功能的冰山一角，但它应该能帮助您顺利开发出改善用户体验的信息丰富的用户界面。

## 将支持代码移至基类

您可能已经注意到，`CarPartial.cs` 类中现在包含大量代码。由于此示例只有一个模型类，这还不算太糟。但是，当您向实际应用程序添加模型时，您不希望必须为每个模型的局部类添加所有这些基础代码。最好的做法是将所有这些支持代码下推到基类中。现在您将执行此操作。

在 `Models` 文件夹中添加一个名为 `BaseEntity.cs` 的新类文件。添加 `System.Collections` 和 `System.ComponentModel` 的 `using` 语句。将类设为 `public`，并添加 `INotifyDataErrorInfo` 接口，如下所示：

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.ComponentModel;
using System.Linq;

namespace Validations.Models
{
    public class BaseEntity : INotifyDataErrorInfo
    {
    }
}
```

将 `CarPartial.cs` 中所有与 `INotifyDataErrorInfo` 相关的代码移动到新的基类中。任何私有方法和变量都需要改为 `protected`。接下来，从 `CarPartial.cs` 类中移除 `INotifyDataErrorInfo` 接口，并添加 `BaseEntity` 作为基类，如下所示：


```csharp
public partial class Car : BaseEntity, IDataErrorInfo
{
    //为简洁起见已删除
}
```

现在，你创建的任何额外模型类都将继承所有 `INotifyDataErrorInfo` 管道代码。

###### 在 WPF 中利用数据注解

WPF 也可以利用数据注解进行 UI 验证。让我们为 `Car` 模型添加一些数据注解。

### 向模型添加数据注解

打开 `Car.cs`，为 `System.ComponentModel.DataAnnotations` 添加一个 `using` 语句。为 `Make`、`Color` 和 `PetName` 属性添加 `[Required]` 和 `[StringLength(50)]` 特性。`Required` 特性添加了一条验证规则，要求属性不能为 null（诚然，对于 `Id` 属性来说这是多余的，因为它不是可空 int 类型）。`StringLength(50)` 特性添加了一条验证规则，要求属性值不能超过 50 个字符。

### 检查基于数据注解的验证错误

在 WPF 中，你必须以编程方式检查基于数据注解的验证错误。用于基于注解验证的两个关键类是 `ValidationContext` 和 `Validator` 类。`ValidationContext` 类提供了一个上下文，用于检查类是否存在验证错误。`Validator` 类允许你在 `ValidationContext` 中检查对象是否存在基于特性的错误。

打开 `BaseEntity.cs`，并添加以下 `using` 语句：

```csharp
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
```

接下来，创建一个名为 `GetErrorsFromAnnotations()` 的新方法。此方法是泛型方法，接受一个字符串属性名和一个类型为 `T` 的值作为参数，并返回一个字符串数组。确保该方法标记为 `protected`。签名如下所示：

```csharp
protected string[] GetErrorsFromAnnotations<T>(
    string propertyName, T value)
{ }
```

在该方法中，创建一个 `List<ValidationResult>` 变量来保存验证检查的结果，并创建一个作用域为传入方法的属性名的 `ValidationContext`。准备好这两项后，调用 `Validator.TryValidateProperty`，该方法返回一个 `bool` 值。如果所有检查都通过（就数据注解验证而言），则返回 `true`。否则返回 `false`，并将错误填充到 `List<ValidationResult>` 中。完整代码如下所示：

```csharp
protected string[] GetErrorsFromAnnotations<T>(
    string propertyName, T value)
{
    var results = new List<ValidationResult>();
    var vc = new ValidationContext(this, null, null)
    { MemberName = propertyName };
    var isValid = Validator.TryValidateProperty(
        value, vc, results);
    return (isValid)
        ? null
        : Array.ConvertAll(
            results.ToArray(), o => o.ErrorMessage);
}
```

现在你可以更新 `CarPartial.cs` 中的索引器方法，以检查基于数据注解的任何错误。如果发现任何错误，将它们添加到支持 `INotifyDataErrorInfo` 的错误集合中。这使我们能够清理错误处理逻辑。在索引器方法的开头，清除该列的错误。然后处理验证，最后处理实体的自定义逻辑。更新后的索引器代码如下所示：

```csharp
public string this[string columnName]
{
    get
    {
        ClearErrors(columnName);
        var errorsFromAnnotations =
            GetErrorsFromAnnotations(columnName,
                typeof(Car)
                .GetProperty(columnName)?.GetValue(this, null));
        if (errorsFromAnnotations != null)
        {
            AddErrors(columnName, errorsFromAnnotations);
        }
        switch (columnName)
        {
            case nameof(Id):
                break;
            case nameof(Make):
                CheckMakeAndColor();
                if (Make == "ModelT")
                {
                    AddError(nameof(Make), "Too Old");
                }
                break;
            case nameof(Color):
                CheckMakeAndColor();
                break;
            case nameof(PetName):
                break;
        }
        return string.Empty;
    }
}
```

运行应用程序，选择其中一辆车，并为颜色添加超过 50 个字符的文本。当超过 50 个字符的限制时，`StringLength` 数据注解会创建一个验证错误，并将其报告给用户，如图 29-5 所示。

***图 29-5.** 验证必需的数据注解*

## 自定义 ErrorTemplate

最后一个主题是创建一个样式，该样式将在控件处于错误状态时应用，并更新 `ErrorTemplate` 以显示更有意义的错误信息。正如你在第 27 章中学到的，控件可以通过样式和控件模板进行自定义。

首先在 `MainWindow.xaml` 的 `Windows.Resources` 部分添加一个新样式，目标类型为 `TextBox`。接下来，在样式上添加一个触发器，当 `Validation.HasError` 属性设置为 `true` 时设置属性。要设置的属性和值分别是 `Background`（粉色）、`Foreground`（黑色）和 `Tooltip`（设置为 `ErrorContent`）。`Background` 和 `Foreground` 的设置器并不新鲜，但设置 `ToolTip` 的语法需要一些解释。绑定指向应用此样式的控件，在本例中是 `TextBox`。路径是 `Validation.Errors` 集合的第一个 `ErrorContent` 值。标记如下：

```xml
<Window.Resources>
    <Style TargetType="{x:Type TextBox}">
        <Style.Triggers>
            <Trigger Property="Validation.HasError" Value="true">
                <Setter Property="Background" Value="Pink" />
                <Setter Property="Foreground" Value="Black" />
                <Setter Property="ToolTip"
                    Value="{Binding RelativeSource={RelativeSource Self},
                        Path=(Validation.Errors)[0].ErrorContent}"/>
            </Trigger>
        </Style.Triggers>
    </Style>
</Window.Resources>
```

运行应用程序并创建一个错误条件。结果将类似于图 29-6，并带有显示错误消息的工具提示。

***图 29-6.** 显示自定义 ErrorTemplate*

之前的样式更改了任何处于错误状态的 `TextBox` 的外观。接下来，你将创建一个自定义控件模板，以更新 `Validation` 类的 `ErrorTemplate`，显示一个红色感叹号，并为感叹号设置工具提示。`ErrorTemplate` 是一个*装饰器*，位于控件之上。虽然刚刚创建的样式更新了控件本身，但 `ErrorTemplate` 将位于控件之上。

在刚刚创建的样式中，紧接 `Style.Triggers` 结束标签之后放置一个设置器。你将创建一个控件模板，该模板包含一个 `TextBlock`（用于显示感叹号）和一个 `BorderBrush`（用于包围包含错误的 `TextBox`）。XAML 中有一个特殊标签用于被 `ErrorTemplate` 装饰的控件，名为 `AdornedElementPlaceholder`。通过为此控件添加名称，你可以访问与该控件关联的错误。在此示例中，你需要访问 `Validation.Errors` 属性，以便获取 `ErrorContent`（就像你在 `Style.Trigger` 中所做的那样）。以下是设置器的完整标记：

```xml
<Setter Property="Validation.ErrorTemplate">
    <Setter.Value>
        <ControlTemplate>
            <DockPanel LastChildFill="True">
                <TextBlock Foreground="Red" FontSize="20" Text="!"
                    ToolTip="{Binding ElementName=controlWithError,
                        Path=AdornedElement.(Validation.Errors)[0].ErrorContent}"/>
                <Border BorderBrush="Red" BorderThickness="1">
                    <AdornedElementPlaceholder Name="controlWithError" />
                </Border>
            </DockPanel>
        </ControlTemplate>
    </Setter.Value>
</Setter>
```

运行应用程序并创建一个错误条件。结果将类似于图 29-7。

***图 29-7.** 显示自定义 ErrorTemplate*

###### 验证总结

至此，我们完成了对 WPF 中验证方法的介绍。当然，你还可以做更多事情。有关更多信息，请查阅 WPF 文档。

##### 创建自定义命令
```


与验证部分类似，您可以继续在同一个项目中工作，或者创建一个新项目并将所有代码复制到其中。我将创建一个名为`WpfCommands`的新项目。如果您使用同一个项目，请务必注意本节代码示例中的命名空间，并根据需要进行调整。

如您在第[25](https://doi.org/10.1007/978-1-4842-7869-7_25)章所学，命令是 WPF 的一个组成部分。命令可以挂接到 WPF 控件（例如`Button`和`MenuItem`控件）上，以处理用户事件，例如`Click()`事件。

与直接创建事件处理器并将代码直接添加到代码隐藏文件中不同，当点击事件触发时，会执行命令的`Execute()`方法。`CanExecute()`方法用于根据自定义代码启用或禁用控件。除了在第[25](https://doi.org/10.1007/978-1-4842-7869-7_25)章中使用过的内置命令之外，您还可以通过实现`ICommand`接口来创建自己的自定义命令。通过使用命令而不是事件处理器，您可以获得封装应用程序代码的好处，并且可以根据业务逻辑自动启用和禁用控件。

### 实现`ICommand`接口

快速回顾一下第[25](https://doi.org/10.1007/978-1-4842-7869-7_25)章的内容，`ICommand`接口如下所示：

```
public interface ICommand
{
    event EventHandler CanExecuteChanged;
    bool CanExecute(object parameter);
    void Execute(object parameter);
}
```

### 添加`ChangeColorCommand`

您的`Button`控件的事件处理器将被替换为命令，从“Change Color”按钮开始。首先，在您的项目中添加一个名为`Cmds`的新文件夹。添加一个名为`ChangeColorCommand.cs`的新类。将类设为`public`，并实现`ICommand`接口。添加以下`using`语句（第一个语句可能因您是否为此示例创建了新项目而有所不同）：

```
using WpfCommands.Models;
using System.Windows.Input;
```

您的类应如下所示：

```
public class ChangeColorCommand : ICommand
{
    public bool CanExecute(object parameter)
    {
        throw new NotImplementedException();
    }

    public void Execute(object parameter)
    {
        throw new NotImplementedException();
    }

    public event EventHandler CanExecuteChanged;
}
```

如果`CanExecute()`方法返回`true`，则任何绑定的控件都将被启用；如果返回`false`，则它们将被禁用。如果控件处于启用状态（因为`CanExecute()`返回`true`）并被点击，则会触发`Execute()`方法。传递给这两个方法的参数来自 UI，基于绑定语句上设置的`CommandParameter`属性。`CanExecuteChanged`事件连接到绑定和通知系统，以通知 UI `CanExecute()`方法的结果已更改（与`PropertyChanged`事件非常相似）。

在此示例中，“Change Color”按钮仅在参数不为`null`且类型为`Car`时工作。将`CanExecute()`方法更新为以下内容：

```
public bool CanExecute(object parameter)
    => (parameter as Car) != null;
```

`Execute()`方法参数的值与`CanExecute()`方法相同。由于`Execute()`方法只能在对象类型为`Car`时执行，因此必须将参数强制转换为`Car`类型并更新颜色，如下所示：

```
public void Execute(object parameter)
{
    ((Car)parameter).Color = "Pink";
}
```

### 将命令附加到`CommandManager`

命令类的最后一步是将命令注册到命令管理器。`CanExecute()`方法在窗口首次加载时触发，然后在命令管理器指示其重新执行时触发。每个命令类都必须选择加入命令管理器。这通过更新`CanExecuteChanged`事件的代码来实现，如下所示：

```
public event EventHandler CanExecuteChanged
{
    add => CommandManager.RequerySuggested += value;
    remove => CommandManager.RequerySuggested -= value;
}
```

### 更新`MainWindow.xaml.cs`



##### 排版后的内容

下一步是创建该类的实例，以便`Button`能够访问它。目前，你将把它放在`MainWindow`的代码后置文件中（本章稍后部分，你会将其移入视图模型）。打开`MainWindow.xaml.cs`，删除`Change Color`按钮的`Click`事件处理程序。在文件顶部添加以下`using`语句（同样，命名空间可能因你是在同一项目中继续操作还是新建项目而有所不同）：

```csharp
using WpfCommands.Cmds;
using System.Windows.Input;
```

接下来，添加一个名为`ChangeColorCmd`的公共属性，类型为`ICommand`，并附带一个支持字段。在属性的表达式体中，返回该支持字段（如果支持字段为`null`，请确保实例化一个新的`ChangeColorCommand`实例）。

```csharp
private ICommand _changeColorCommand = null;

public ICommand ChangeColorCmd
    => _changeColorCommand ??= new ChangeColorCommand());
```

## 更新 MainWindow.xaml

如第 25 章所述，WPF 中的可点击控件（如`Button`控件）具有一个`Command`属性，允许你将命令对象分配给该控件。首先，将你在代码后置文件中实例化的命令连接到`btnChangeColor`按钮。由于命令的属性位于`MainWindow`类上，因此你使用`RelativeSourceMode`绑定语法来定位包含`Button`的`Window`，如下所示：

```xml
Command="{Binding Path=ChangeColorCmd,
    RelativeSource={RelativeSource Mode=FindAncestor, AncestorType={x:Type Window}}}"
```

`Button`仍然需要将一个`Car`对象作为参数传递给`CanExecute()`和`Execute()`方法。这通过`CommandParameter`属性进行分配。你将其设置为`cboCars` `ComboBox`的`SelectedItem`，如下所示：

```xml
CommandParameter="{Binding ElementName=cboCars, Path=SelectedItem}"
```

按钮的完整标记如下所示：

```xml
<Button x:Name="btnChangeColor" Content="Change Color" Margin="5,0,5,0"
    Padding="4, 2" Command="{Binding Path=ChangeColorCmd,
    RelativeSource={RelativeSource Mode=FindAncestor, AncestorType={x:Type Window}}}"
    CommandParameter="{Binding ElementName=cboCars, Path=SelectedItem}"/>
```

## 测试应用程序

运行应用程序。你会看到`Change Color`命令*未*启用，如图 29-8 所示，因为未选择任何车辆。

![图 29-8](img/index-1339_1.jpg)

**图 29-8.** 未选择任何内容的窗口

现在，选择一辆车；按钮将变为启用状态，单击它将按预期更改颜色！

## 创建 CommandBase 类

如果你继续对`AddCarCommand.cs`采用此模式，则类之间将存在重复代码。这是一个很好的迹象，表明基类可以提供帮助。在`Cmds`文件夹中创建一个名为`CommandBase.cs`的新类，并为`System.Windows.Input`命名空间添加一个`using`。将类设置为`public`并实现`ICommand`接口。将类以及`Execute()`和`CanExecute()`方法更改为`abstract`。最后，从`ChangeColorCommand`类中添加更新后的`CanExecuteChanged`事件。完整实现如下所示：

```csharp
using System;
using System.Windows.Input;

namespace WpfCommands.Cmds
{
    public abstract class CommandBase : ICommand
    {
        public abstract bool CanExecute(object parameter);
        public abstract void Execute(object parameter);

        public event EventHandler CanExecuteChanged
        {
            add => CommandManager.RequerySuggested += value;
            remove => CommandManager.RequerySuggested -= value;
        }
    }
}
```

## 添加 AddCarCommand 类

在`Cmds`文件夹中添加一个名为`AddCarCommand.cs`的新类。将类设置为`public`，并将`CommandBase`添加为基类。在文件顶部添加以下`using`语句：

```csharp
using System.Collections.ObjectModel;
using System.Linq;
using WpfCommands.Models;
```




该参数应为 `ObservableCollection<Car>` 类型，因此需要在 `CanExecute()` 方法中进行验证。如果类型正确，则 `Execute()` 方法应添加一辆新车，其逻辑与 `Click` 事件处理程序相同。

```
public class AddCarCommand :CommandBase
{
    public override bool CanExecute(object parameter)
        => parameter is ObservableCollection<Car>;

    public override void Execute(object parameter)
    {
        if (parameter is not ObservableCollection<Car> cars)
        {
            return;
        }

        var maxCount = cars.Max(x => x.Id);
        cars.Add(new Car
        {
            Id = ++maxCount,
            Color = "Yellow",
            Make = "VW",
            PetName = "Birdie"
        });
    }
}
```

## 更新 MainWindow.xaml.cs

添加一个名为 `AddCarCmd` 的公共属性，类型为 `ICommand`，并包含一个支持字段。在属性的表达式体中返回该支持字段（如果支持字段为 null，请确保实例化一个新的 `AddCarCommand` 实例）。

```
private ICommand _addCarCommand = null;
public ICommand AddCarCmd
    => _addCarCommand ??= new AddCarCommand());
```

## 更新 MainWindow.xaml

更新 XAML，移除 `Click` 属性，并添加 `Command` 和 `CommandParameter` 属性。

`AddCarCommand` 将从 `cboCars` 组合框中接收车辆列表。整个按钮的 XAML 如下所示：

```
<Button x:Name="btnAddCar" Content="Add Car" Margin="5,0,5,0" Padding="4, 2"
        Command="{Binding Path=AddCarCmd,
                  RelativeSource={RelativeSource Mode=FindAncestor, AncestorType={x:Type Window}}}"
        CommandParameter="{Binding ElementName=cboCars, Path=ItemsSource}"/>
```

完成上述设置后，您现在可以使用独立类中的可重用代码来添加车辆并更新车辆颜色。

## 更新 ChangeColorCommand

最后一步是更新 `ChangeColorCommand`，使其继承自 `CommandBase`。将 `ICommand` 改为 `CommandBase`，为两个方法添加 `override` 关键字，并删除 `CanExecuteChanged` 代码。就是这么简单！新代码如下所示：

```
public class ChangeColorCommand : CommandBase
{
    public override bool CanExecute(object parameter)
        => parameter is Car;

    public override void Execute(object parameter)
    {
        ((Car)parameter).Color = "Pink";
    }
}
```

## RelayCommand

WPF 中命令模式的另一种实现是 `RelayCommand`。该模式无需为每个命令创建新类，而是通过委托来实现 `ICommand` 接口。这是一种轻量级实现，因为每个命令不需要拥有自己的类。当命令的实现不需要复用时，通常使用 `RelayCommand`。

### 创建基础 RelayCommand

`RelayCommand` 通常通过两个类来实现。当 `CanExecute()` 和 `Execute()` 方法不需要参数时，使用基础 `RelayCommand` 类；当需要参数时，则使用 `RelayCommand<T>`。我们将从基础 `RelayCommand` 类开始，该类利用了 `CommandBase` 类。在 `Cmds` 文件夹中添加一个名为 `RelayCommand.cs` 的新类。将类设为公共，并将 `CommandBase` 作为基类。添加两个类级变量来保存 `Execute()` 和 `CanExecute()` 委托。

```
private readonly Action _execute;
private readonly Func<bool> _canExecute;
```

创建三个构造函数。第一个是默认构造函数（供 `RelayCommand<T>` 派生类使用），第二个是接受 `Action` 参数的构造函数，第三个是接受 `Action` 参数和 `Func` 参数的构造函数，如下所示：

```
public RelayCommand(){}
public RelayCommand(Action execute) : this(execute, null) { }
public RelayCommand(Action execute, Func<bool> canExecute)
{
    _execute = execute
        ?? throw new ArgumentNullException(nameof(execute));
    _canExecute = canExecute;
}
```

最后，实现 `CanExecute()` 和 `Execute()` 的重写。如果 `Func` 为 null，则 `CanExecute()` 返回 `true`；如果非 null，则执行并返回 `true`。`Execute()` 执行 `Action` 参数。

```
public override bool CanExecute(object parameter)
    => _canExecute == null || _canExecute();
```



`public override void Execute(object parameter) { _execute(); }`

## 创建 `RelayCommand<T>`

在 `Cmds` 文件夹中添加一个名为 `RelayCommandT.cs` 的新类。这个类几乎是基类的翻版，唯一的区别是所有委托都接受一个参数。将类设为公共泛型类，并添加 `RelayCommand` 作为基类，如下所示：

```csharp
public class RelayCommand<T> : RelayCommand
```

添加两个类级变量来保存 `Execute()` 和 `CanExecute()` 委托：

```csharp
private readonly Action<T> _execute;
private readonly Func<T, bool> _canExecute;
```

创建两个构造函数。第一个接受一个 `Action<T>` 参数，第二个接受一个 `Action<T>` 参数和一个 `Func<T,bool>` 参数，如下所示：

```csharp
public RelayCommand(Action<T> execute):this(execute, null) {}

public RelayCommand(
    Action<T> execute, Func<T, bool> canExecute)
{
    _execute = execute
        ?? throw new ArgumentNullException(nameof(execute));
    _canExecute = canExecute;
}
```

最后，实现 `CanExecute()` 和 `Execute()` 的重写。如果 `Func` 为 `null`，则 `CanExecute()` 返回 `true`；如果不为 null，则执行并返回 `true`。`Execute()` 执行 `Action` 参数。

```csharp
public override bool CanExecute(object parameter)
    => _canExecute == null || _canExecute((T)parameter);

public override void Execute(object parameter)
{ _execute((T)parameter); }
```

## 更新 `MainWindow.xaml.cs`

当你使用 `RelayCommand` 时，在构造新命令时需要指定所有委托的方法。这并不意味着代码必须位于代码隐藏文件中（如这里所示）；它只需要能从代码隐藏文件中访问即可。它可以位于另一个类中（甚至另一个程序集中），从而提供创建自定义命令类所带来的代码封装优势。

添加一个类型为 `RelayCommand<Car>` 的新私有变量和一个名为 `DeleteCarCmd` 的公共属性，如下所示：

```csharp
private RelayCommand<Car> _deleteCarCommand = null;

public RelayCommand<Car> DeleteCarCmd
    => _deleteCarCommand ??=
        new RelayCommand<Car>(DeleteCar,CanDeleteCar));
```

还必须创建 `DeleteCar()` 和 `CanDeleteCar()` 方法，如下所示：

```csharp
private bool CanDeleteCar(Car car) => car != null;

private void DeleteCar(Car car)
{
    _cars.Remove(car);
}
```

注意方法中的强类型——这是使用 `RelayCommand<T>` 的好处之一。

## 添加并实现删除汽车按钮

将所有内容整合在一起的最后一步是添加按钮并分配 `Command` 和 `CommandParameter` 绑定。添加以下标记：

```xml
<Button x:Name="btnDeleteCar" Content="Delete Car" Margin="5,0,5,0" Padding="4, 2"
        Command="{Binding Path=DeleteCarCmd,
                  RelativeSource={RelativeSource Mode=FindAncestor, AncestorType={x:Type Window}}}"
        CommandParameter="{Binding ElementName=cboCars, Path=SelectedItem}"/>
```

现在，当你运行应用程序时，可以测试删除汽车按钮仅在从下拉列表中选择了一辆汽车时才启用，并且单击该按钮确实会从 `Car` 列表中删除该汽车。

###### 命令总结

至此，你对 WPF 命令的简要介绍就结束了。通过将事件处理从代码隐藏文件移到各个命令类中，你获得了代码封装、重用和改进可维护性的好处。如果你不需要如此程度的关注点分离，可以使用更轻量级的 `RelayCommand` 实现。目标是提高可维护性和代码质量，因此请选择最适合你的方法。

##### 将代码和数据迁移到视图模型

与“WPF 验证”部分一样，你可以继续在同一个项目中工作，也可以创建一个新项目并将所有代码复制过去。我将创建一个名为 `WpfViewModel` 的新项目。如果你使用同一个项目，请务必注意本节代码示例中的命名空间，并根据需要进行调整。

在你的项目中创建一个名为 `ViewModels` 的新文件夹，并添加一个新类，名为



