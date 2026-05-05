# Silverlight 控件

对于使用过 Silverlight 1.0 的人来说，你最初可能注意到的现象之一就是缺少常见的控件，例如 `Button`、`TextBox` 和 `ListBox`。事实上，Silverlight 1.0 只提供了两个基本控件：`Rectangle` 和 `TextBlock`。开发者需要基于这两个控件来实现所有需要的丰富控件。可以想象，仅使用这两个基础控件来创建所有表单控件是一项相当繁重的工作。

此后，微软对 Silverlight 的愿景已超越基本动画，不再仅仅用于美化应用程序，而是进入了功能丰富的用户界面领域。为此，Silverlight 包含了一个强大的控件基础，你可以在 Silverlight 应用程序中使用这些控件。

在本章中，你将首先通过检查控件属性和事件来总体了解 Silverlight 控件。然后，你将简要了解 Silverlight 中包含的一些更常见的表单控件。本章对这些常见的 Silverlight 控件进行了高级介绍。在本书的其余部分，你将持续使用这些控件，因此稍后你将看到更具体的使用场景。

## 设置控件属性

设置属性最直接、最简单的方法是使用属性语法。然而，在某些情况下，你将使用元素语法。

### 属性语法

大多数可以用简单字符串表示的属性都可以使用属性语法来设置。在 XAML 中设置属性就像在 XML 中设置属性一样。一个 XML 元素包含一个节点和属性。Silverlight 控件以相同的方式定义，其中控件名称是节点，属性被定义为属性。

例如，你可以轻松地使用属性语法来设置 `Button` 控件的 `Width`、`Height` 和 `Content` 属性。以下控件定义包含一个 `Button` 元素，以及 `Width`、`Height` 和 `Content` 属性及其属性值 `100`、`30` 和 `"Click Me"`：

```xml
<Button Width="100" Height="30" Content="点击我！"></Button>
```

### 元素语法

当属性值无法表示为简单字符串，因而无法使用属性语法设置属性时，最常使用元素语法。同样，这与在 XML 中使用元素非常相似。以下是设置按钮背景颜色的示例：

```xml
<Button Width="100" Height="30" Content="点击我！">
    <Button.Background>
        <SolidColorBrush Color="蓝色"/>
    </Button.Background>
    <Button.Foreground>
        <SolidColorBrush Color="红色"/>
    </Button.Foreground>
</Button>
```

### 启用类型转换器的属性

有时，通过属性定义属性时，该值无法表示为简单字符串，而是会转换为更复杂的类型。启用类型转换器的属性的一个常见用法是 `Margin`。`Margin` 属性可以设置为简单字符串，如下例所示：



`<Button Width="100" Content="Click Me!" Margin="15"></Button>` 当你以这种方式设置 `Margin` 属性时，左、右、上、下四个边距均被设置为 15 像素。如果你希望将上边距设置为 15 像素，而其他三个边距为 0，该怎么办？为此，你可以按如下方式设置 `Margin` 属性：

`<Button Width="100" Content="Click Me!" Margin="0,15,0,0"></Button>` 在这种情况下，Silverlight 会获取字符串 `"0,15,0,0"` 并将其转换为更复杂的类型。

该字符串被转换为四个值：左边距 = 0，上边距 = 15，右边距 = 0，下边距 = 0。

这种类型转换的概念对 Silverlight 来说并不新鲜。对于熟悉层叠样式表（CSS）的人来说，存在类似的结构。例如，在定义边框样式时，在边框的简单字符串值中，你实际上是在设置厚度、颜色和线条样式。

以下 CSS 中的边框赋值将边框厚度设置为 1 像素，线条样式设置为实线，颜色设置为 `#333333`（深灰色）：

```
border: 1px solid #333333;
```

## 附加属性

在第 3 章中，你学习了如何通过使用附加属性在 `Canvas` 面板中设置控件的位置。*附加属性*是附加到父控件上的属性。在第 3 章的示例中，你通过设置两个附加属性 `Canvas.Top` 和 `Canvas.Left` 来指定 `Button` 控件在 `Canvas` 对象中的位置。这两个属性引用了 `Button` 控件的父级，即 `Canvas`。

```
<Canvas>
  <Button Width="100" Content="Click Me!"
          Canvas.Top="10" Canvas.Left="13" />
</Canvas>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00122.jpeg)

## 在控件中嵌套控件

当你初次查看 Silverlight 中包含的控件时，可能会感到相当熟悉，因为它们看起来符合预期。然而，当你更深入地研究控件功能时，你会发现这些控件比它们最初看起来要灵活和强大得多。

Silverlight 中控件的一个关键特性是能够在控件内放置几乎任何内容。一个 `Button` 控件可以包含一个 `StackPanel`，而该 `StackPanel` 又可以包含一个 `Ellipse` 控件和一个 `TextBlock` 控件。对于控件可以包含的内容，实际上几乎没有限制。图 4-1 展示了一个标准 Silverlight `Button` 控件的示例，其中包含一个 `StackPanel`、一个嵌套的 `StackPanel`、一个 `Ellipse`、一个 `TextBlock` 和一个 `ListBox`。

**图 4-1.** 包含嵌套控件的 `Button` 控件

以下代码用于生成图 4-1 中的控件：

```
<Button Height="220" Width="200">
  <StackPanel Orientation="Vertical">
    <StackPanel
      Margin="5"
      Background="Transparent"
      VerticalAlignment="Center"
      Orientation="Horizontal">
      <Ellipse Fill="Yellow" Width="25" />
      <TextBlock
        VerticalAlignment="Center"
        Margin="5"
        Text="查看天气预报" />
    </StackPanel>
    <ListBox
      FontSize="11"
      Opacity="0.5"
      Background="Transparent"
      BorderThickness="0"
      Margin="2"
      x:Name="lstForecastGlance">
      <ListBoxItem>
        <TextBlock
          VerticalAlignment="Center"
          Text="周一：晴 (85)" />
      </ListBoxItem>
      <ListBoxItem>
        <TextBlock
          VerticalAlignment="Center"
          Text="周二：局部多云 (89)" />
      </ListBoxItem>
      <ListBoxItem>
        <TextBlock
          VerticalAlignment="Center"
          Text="周三：雷阵雨 (78)" />
      </ListBoxItem>
      <ListBoxItem>
        <TextBlock
          VerticalAlignment="Center"
          Text="周四：雷阵雨 (76)" />
      </ListBoxItem>
      <ListBoxItem>
        <TextBlock
          VerticalAlignment="Center"
          Text="周五：局部多云 (71)" />
      </ListBoxItem>
      <ListBoxItem>
        <TextBlock
          VerticalAlignment="Center"
          Text="周六：大部晴朗 (74)" />
      </ListBoxItem>
      <ListBoxItem>
        <TextBlock
          VerticalAlignment="Center"
          Text="周日：晴 (80)" />
      </ListBoxItem>
    </ListBox>
  </StackPanel>
</Button>
```

如代码所示，该示例只是在 `Button` 控件内嵌套了额外的内容。可以想象，这是一个非常强大的功能。

## 在 Silverlight 中处理事件



与其他 Microsoft 编程框架一样，Silverlight 提供了一种事件机制来跟踪 Silverlight 应用程序中发生的操作。Silverlight 中跟踪两种类型的操作：

- 基于用户某些输入触发的操作。输入操作由浏览器处理并“冒泡”到 Silverlight 对象模型。
- 基于特定对象状态（包括对象在应用程序中的状态）变化触发的操作。这些操作直接从 Silverlight 对象模型处理。

事件处理程序是在给定事件触发时执行的方法。你可以在 XAML 标记本身或托管代码中定义事件处理程序。以下练习演示了如何以两种方式定义事件处理程序。

**试一试：在 XAML 中声明事件**

让我们从在 XAML 标记中定义事件处理程序开始：

1. 打开 Visual Studio 2010，创建一个名为 `EventHandlers` 的新 Silverlight 项目。允许 Visual Studio 创建一个 Web 应用程序项目来托管该应用程序。
2. 项目创建后，你应该会看到 `MainPage.xaml` 文件。如果你没有看到 XAML 源代码，请切换到该视图以便编辑 XAML。在 Silverlight 页面的根 `Grid` 中，添加网格行和列定义（如第 3 章所述），以定义四行两列，如下所示：

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <Grid.RowDefinitions>
        <RowDefinition Height="70" />
        <RowDefinition Height="70" />
        <RowDefinition Height="70" />
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="150" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>
</Grid>
```

3. 接下来，在左上角的网格单元格中添加一个 `Button` 控件，并在右上角的单元格中添加一个 `TextBlock` 控件。

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <Grid.RowDefinitions>
        <RowDefinition Height="70" />
        <RowDefinition Height="70" />
        <RowDefinition Height="70" />
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="150" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>
    <Button
        Width="125"
        Height="35"
        Content="XAML Event" />
    <TextBlock
        Text="Click the XAML Event!"
        Grid.Column="1"
        VerticalAlignment="Center"
        HorizontalAlignment="Center" />
</Grid>
```

4. 为按钮添加 `Click` 属性。当你输入 `Click=` 时，Visual Studio 会提示你自动创建一个新的事件处理程序，如图 4-2 所示。当显示 `<New Event Handler>` 选项时，只需按 Enter 键，Visual Studio 将完成 `Click` 属性，如下所示：

```xml
<Button Width="125" Height="35"
    Content="XAML Event" Click="Button_Click" />
```

**图 4-2.** Visual Studio 自动创建事件处理程序

5. 此外，Visual Studio 会自动向 Silverlight 应用程序的代码隐藏类添加一个名为 `Button_Click` 的事件处理程序，如下所示：

```csharp
public partial class MainPage : UserControl
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void Button_Click(object sender, RoutedEventArgs e)
    {
    }
}
```

6. 在此示例中，你将更改 `TextBlock` 中的 `Text` 属性。为此，你首先需要为 `TextBlock` 指定一个名称，以便从代码隐藏中访问它。添加以下代码：

```xml
<TextBlock
    Name="txtXAMLEventText"
    Text="Click the XAML Event!"
    Grid.Column="1"
    VerticalAlignment="Center"
    HorizontalAlignment="Center" />
```

7. 现在，在 `Button_Click` 事件中更改 `TextBlock` 的 `Text` 属性，如下所示：

```csharp
private void Button_Click(object sender, RoutedEventArgs e)
{
    txtXAMLEventText.Text = "Thank you for clicking!";
}
```



8.  运行应用程序，并点击 XAML 事件按钮。按钮右侧的文本将变为“感谢点击！”。图 4-3 和图 4-4 展示了点击 XAML 事件按钮前后应用程序的界面。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00261.jpeg)

![](img/00170.jpeg)

第 4 章 — SILVERLIGHT 控件

**图 4-3.** 按钮点击前的 `TextBlock`

9.  现在你已经了解了如何在 XAML 标记中定义事件处理程序，在下一个练习中，你将继续使用托管代码添加另一个事件处理程序。

**图 4-4.** 按钮点击后的 `TextBlock`

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 4 章 — SILVERLIGHT 控件

## 动手试一试：在托管代码中声明事件处理程序

让我们继续使用上一个练习中名为 `EventHandlers` 的项目。你将添加另一个按钮，并使用托管代码为其连接事件处理程序。

1.  在 `Grid` 的第二行中添加另一个 `Button` 和 `TextBlock`，如下所示：

```
<Grid x:Name="LayoutRoot" Background="White">
    <Grid.RowDefinitions>
        <RowDefinition Height="70" />
        <RowDefinition Height="70" />
        <RowDefinition Height="70" />
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="150" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>
    <Button
        Width="125"
        Click="Button_Click"
        Height="35"
        Content="XAML Event" />
    <TextBlock
        Name="txtXAMLEventText"
        Text="Click the XAML Event!"
        Grid.Column="1"
        VerticalAlignment="Center"
        HorizontalAlignment="Center" />
    <Button
        Width="125"
        Height="35"
        Content="Managed Event"
        Grid.Row="1" />
    <TextBlock
        Text="Click the Managed Event!"
        Grid.Column="1"
        VerticalAlignment="Center"
        HorizontalAlignment="Center"
        Grid.Row="1" />
</Grid>
```

2.  为了在托管代码中引用新的 `Button` 控件，你必须为其和 `TextBlock` 控件指定一个名称，如下面的代码片段所示：

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00104.jpeg)

第 4 章 — SILVERLIGHT 控件

```
<Button
    Name="btnManaged"
    Width="125"
    Height="35"
    Content="Managed Event"
    Grid.Row="1" />
<TextBlock
    Name="txtManagedEventText"
    Text="Click the Managed Event!"
    Grid.Column="1"
    VerticalAlignment="Center"
    HorizontalAlignment="Center"
    Grid.Row="1" />
```

3.  此时，你的页面应如图 4-5 所示。

**图 4-5.** 更新后的 Silverlight 页面

4.  接下来，你需要为“Managed Event”按钮的 `Click` 事件添加事件处理程序。右键单击 Silverlight 页面，然后选择“查看代码”。这将切换到页面的代码隐藏文件。

5.  在这里，你将使用标准的 CLR 语言特定语法来添加事件处理程序。由于你使用的是 C#，语法是使用 `+=` 运算符并将其分配给一个新的 `EventHandler`。Visual Studio 会帮助你完成此操作。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00020.jpeg)

第 4 章 — SILVERLIGHT 控件

6.  在 `Page` 构造函数的 `InitializeComponent()` 方法调用之后，开始输入 `this.btnManaged.Click +=`。此时，Visual Studio 会显示消息“new `RoutedEventHandler(btnManaged_Click)`; (按 TAB 键插入)”，如图 4-6 所示。按 Tab 键完成事件处理程序的定义。

**图 4-6.** Visual Studio 协助在托管代码中连接事件处理程序

7.  Visual Studio 再次提示你输入事件处理程序的名称。继续按 Tab 键接受默认名称。此时，你的源代码应如下所示：

```
public partial class MainPage : UserControl
{
    public MainPage()
    {
        InitializeComponent();
        this.btnManaged.Click += new RoutedEventHandler(btnManaged_Click);
    }

    void btnManaged_Click(object sender, RoutedEventArgs e)
    {
        throw new NotImplementedException();
    }

    [www.it-ebooks.info](http://www.it-ebooks.info/)

    ![](img/00244.jpeg)

    第 4 章 — SILVERLIGHT 控件

    private void Button_Click(object sender, RoutedEventArgs e)
    {
        txtXAMLEventText.Text = "Thank you for clicking!";
    }
}
```



8. 现在只剩下最后一步：将代码添加到事件处理程序中。你会注意到，默认情况下 Visual Studio 添加了自动引发 `NotImplementedException` 的代码。删除该行，并将其替换为以下代码，以更改 `TextBlock` 控件的文本。

```
void btnManaged_Click(object sender, RoutedEventArgs e)
{
    txtManagedEventText.Text = "Thank you for clicking";
}
```

9. 运行应用程序，并点击“托管事件”按钮。你将看到第二个 `TextBlock` 的文本更新为“Thank you for clicking”，如图 4-7 所示。

***图 4-7.** 托管代码事件处理程序的结果*

本练习演示了如何使用 C# 和托管代码连接事件处理程序。在本章的剩余部分，我们将介绍 Silverlight 中其他表单控件。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 多次鼠标点击支持

Silverlight 5 的新功能之一是支持鼠标右键和左键的多次点击。你可以利用此功能添加对双击和三击（或任意多次点击）的支持。这是通过在 `MouseButtonEventArgs` 对象上添加一个名为 `ClickCount` 的新属性来实现的。该属性现在会记录用户点击的次数。让我们通过一个快速示例来演示此功能。

### 动手实践：多次点击支持

首先，在 XAML 标记中定义事件处理程序：

1. 在 Visual Studio 中创建一个名为 `MultiClick` 的新 Silverlight 应用程序。让 Visual Studio 创建一个 Web 应用程序项目来托管该应用程序。

2. 在 `MainPage.xaml` 文件中，向 `LayoutRoot` `Grid` 添加一个 `Rectangle` 和一个 `TextBlock`，如下所示：

```
<Grid x:Name="LayoutRoot" Background="White">
    <StackPanel VerticalAlignment="Center" HorizontalAlignment="Center">
        <Rectangle
            MouseLeftButtonDown="Rectangle_MouseLeftButtonDown"
            Stroke="Black"
            Fill="Red"
            Width="50"
            Height="50" />
        <TextBlock Name="ClickCount" />
    </StackPanel>
</Grid>
```

3. 在 `MainPage.xaml` 文件的后台代码中，为 `MouseLeftButtonDown` 事件创建的事件处理程序添加以下代码。如果该事件未自动添加，请手动添加。

```
private void Rectangle_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
    this.ClickCount.Text = "You clicked " + e.ClickCount.ToString() + " times";
}
```

4. 这样就完成了。现在你可以运行应用程序。当矩形显示时，双击它。你将看到消息显示鼠标被点击了两次，如图 4-8 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00193.jpeg)

***图 4-8.** 多次点击支持功能*

## Border 控件

`Border` 控件提供了一种为 Silverlight 中的任意单个控件添加边框和背景的方法。尽管边框仅应用于一个控件，但你始终可以将边框放置在 `StackPanel` 或 `Grid` 周围，从而将多个控件包含在边框内。

向 Silverlight 项目添加 `Border` 控件的语法非常简单，如下例所示：

```
<Grid x:Name="LayoutRoot" Background="White">
    <Border BorderThickness="2" BorderBrush="Black" Margin="10">
        <StackPanel Margin="10">
            <Button Content="Sample Button" Margin="5" />
            <TextBlock Text="Sample TextBlock" Margin="5" />
            <ListBox Margin="5">
                <ListBoxItem>
                    <TextBlock Text="ListItem 1" />
                </ListBoxItem>
                <ListBoxItem>
                    <TextBlock Text="ListItem 2" />
                </ListBoxItem>
                <ListBoxItem>
                    <TextBlock Text="ListItem 3" />
                </ListBoxItem>
                <ListBoxItem>
                    <TextBlock Text="ListItem 4" />
                </ListBoxItem>
            </ListBox>
        </StackPanel>
    </Border>
</Grid>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00245.jpeg)

图 4-9 显示了结果。

***图 4-9.** 使用 Border 控件*



`Border`控件的另一个功能是使用`CornerRadius`属性来圆角化边框。以下是修改前述示例，为`Border`控件设置`CornerRadius`属性值为 10 的方法：

```
<Border
    BorderThickness="2"
    BorderBrush="Black"
    Margin="10"
    CornerRadius="10">
```

圆角边框的效果如图 4-10 所示。

你可以使用`Background`属性为边框声明背景色。与`BorderBrush`属性类似，`Background`属性可以设置为颜色或画刷类型。以下是一个设置边框背景色为银色的示例：

```
<Border
    BorderThickness="2"
    BorderBrush="Black"
    Margin="10"
    CornerRadius="10"
    Background="Silver">
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00202.jpeg)

**图 4-10.** 设置了`CornerRadius`属性为 10 的`Border`控件

图 4-11 展示了添加背景色后的效果。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00124.jpeg)

**图 4-11.** 背景色设置为银色的`Border`控件

以下是一个更复杂的`Border`控件示例，它通过使用`Brush`对象为边框和背景设置了渐变效果：

```
<Border BorderThickness="2" Margin="10" CornerRadius="10">
    <Border.Background>
        <LinearGradientBrush>
            <LinearGradientBrush.GradientStops>
                <GradientStop Color="Green" Offset="0" />
                <GradientStop Color="White" Offset="1" />
            </LinearGradientBrush.GradientStops>
        </LinearGradientBrush>
    </Border.Background>
    <Border.BorderBrush>
        <LinearGradientBrush>
            <LinearGradientBrush.GradientStops>
                <GradientStop Color="Black" Offset="0" />
                <GradientStop Color="White" Offset="1" />
            </LinearGradientBrush.GradientStops>
        </LinearGradientBrush>
    </Border.BorderBrush>
    <StackPanel Margin="10">
        <Button Content="Sample Button" Margin="5" />
        <TextBlock Text="Sample TextBlock" Margin="5" />
        [www.it-ebooks.info](http://www.it-ebooks.info/)
        ![](img/00139.jpeg)
        ![](img/00153.jpeg)
        ![](img/00263.jpeg)
        ![](img/00165.jpeg)
        ![](img/00086.png)
        ![](img/00310.png)
        ![](img/00229.png)
        ![](img/00149.png)
        ![](img/00046.png)
        ![](img/00056.png)
        ![](img/00280.png)
        ![](img/00185.png)
        ![](img/00116.jpeg)
        ![](img/00016.png)
        ![](img/00253.png)
        ![](img/00191.png)
        ![](img/00096.png)
        ![](img/00024.png)
        ![](img/00250.png)
        ![](img/00088.png)
        ![](img/00005.jpeg)
        ![](img/00226.png)
        ![](img/00179.png)
        ![](img/00217.png)
        ![](img/00138.png)
        ![](img/00025.jpeg)
        ![](img/00041.png)
        <ListBox Margin="5">
            <ListBoxItem>
                <TextBlock Text="ListItem 1" />
            </ListBoxItem>
            <ListBoxItem>
                <TextBlock Text="ListItem 2" />
            </ListBoxItem>
            <ListBoxItem>
                <TextBlock Text="ListItem 3" />
            </ListBoxItem>
            <ListBoxItem>
                <TextBlock Text="ListItem 4" />
            </ListBoxItem>
        </ListBox>
    </StackPanel>
</Border>
```

图 4-12 展示了应用渐变后的边框效果。

**图 4-12.** 边框和背景均使用渐变画刷的`Border`控件

## 用户输入控件

应用程序中最常见的控件之一是文本框，它是从用户处收集基本字符串输入的标准控件。同样常见的还有复选框和单选按钮，它们允许用户从选项列表中进行选择——复选框支持多选，而单选按钮仅支持单选。Silverlight 提供了`TextBox`、`CheckBox`和`RadioButton`作为这些标准控件。以下练习还将让你有机会使用`Ellipse`和`Rectangle`控件。

### 动手实验：使用`TextBox`控件

本实验通过创建一个简单的应用程序来演示 Silverlight 中`TextBox`控件的使用，该应用程序要求用户输入红、绿、蓝值，以使用指定颜色填充椭圆。最终应用程序的效果如图 4-13 所示。



### **图 4-13.** 使用 `TextBox` 控件的示例应用程序

1. 在 Visual Studio 中，创建一个名为 `TextBoxControl` 的新 Silverlight 应用程序。  
   让 Visual Studio 创建一个 Web 应用程序项目来承载你的应用程序。

2. 在 `MainPage.xaml` 文件中，在根 `Grid` 元素内添加三个 `RowDefinition` 项，如下所示：

   ```xml
   <Grid x:Name="LayoutRoot" Background="White">
       <Grid.RowDefinitions>
           <RowDefinition Height="50" />
           <RowDefinition Height="50" />
           <RowDefinition />
       </Grid.RowDefinitions>
   </Grid>
   ```

3. 将三个包含在水平方向 `StackPanel` 中的 `TextBox` 和 `TextArea` 控件添加到第一行，一个 `Button` 控件添加到第二行，一个 `Ellipse` 控件添加到第三行。此外，在第三行放置一个 `TextBlock`，使其堆叠在 `Ellipse` 控件之上，用于错误报告。为每个 `TextBox` 控件以及 `Button` 控件和 `TextBlock` 命名。这些添加操作如下代码所示：

   ```xml
   <Grid x:Name="LayoutRoot" Background="White">
       <Grid.RowDefinitions>
           <RowDefinition Height="50" />
           <RowDefinition Height="50" />
           <RowDefinition />
       </Grid.RowDefinitions>
       <StackPanel
           Orientation="Horizontal"
           HorizontalAlignment="Center">
           <TextBlock
               VerticalAlignment="Center"
               Text="Red:" />
           <TextBox
               Name="txtRed"
               Height="24"
               Width="50"
               Margin="5" />
           <TextBlock
               VerticalAlignment="Center"
               Text="Green:" />
           <TextBox
               Name="txtGreen"
               Height="24"
               Width="50"
               Margin="5" />
           <TextBlock
               VerticalAlignment="Center"
               Text="Blue:" />
           <TextBox
               Name="txtBlue"
               Height="24"
               Width="50"
               Margin="5" />
       </StackPanel>
       <Button
           Name="btnTry"
           Content="Try Color"
           Grid.Row="1"
           Width="100"
           Height="24" />
       <Ellipse
           Name="ellipse"
           Grid.Row="2"
           Stroke="Black"
           StrokeThickness="5"
           Margin="20" />
       <TextBlock
           Name="lblColor"
           Grid.Row="2"
           HorizontalAlignment="Center"
           VerticalAlignment="Center"
           FontSize="20"
           FontFamily="Arial"
           FontWeight="Bold" />
   </Grid>
   ```

4. 现在为 `Button` 控件添加 `Click` 事件。在代码隐藏文件中执行此操作，如前文“动手试一试：在 XAML 中声明事件”一节所述。

   ```csharp
   public partial class MainPage : UserControl
   {
       public MainPage()
       {
           InitializeComponent();
           this.btnTry.Click += new RoutedEventHandler(btnTry_Click);
       }

       void btnTry_Click(object sender, RoutedEventArgs e)
       {
           throw new NotImplementedException();
       }
   }
   ```

5. 当按钮被点击时，应用程序会更改 `Ellipse` 控件的 `Fill` 属性，该属性需要一个 `SolidColorBrush`。你可以使用 `Colors.FromArgb()` 方法创建 `SolidColorBrush`，该方法接受四个参数：一个用于透明度，另外三个字节分别用于红色、绿色和蓝色值。你可以通过 `TextBox` 控件的 `Text` 属性获取红色、绿色和蓝色值。

   ```csharp
   void btnTry_Click(object sender, RoutedEventArgs e)
   {
       this.ellipse.Fill = new SolidColorBrush(
           Color.FromArgb(
               255,
               byte.Parse(this.txtRed.Text),
               byte.Parse(this.txtGreen.Text),
               byte.Parse(this.txtBlue.Text)
           ));
   }
   ```

6. 由于红色、绿色和蓝色的值必须是 0 到 255 之间的整数，你可以使用 Silverlight 验证来验证它们，或者采用更简单的方法，将代码包装在 `try/catch` 块中，然后使用 `TextBlock` 报告错误。这里我们采用后一种方法。为了保持代码整洁，如果一切正常，我们会确保错误消息被清除。以下是更新后的代码：

   ```csharp
   void btnTry_Click(object sender, RoutedEventArgs e)
   {
       try
       {
           this.ellipse.Fill = new SolidColorBrush(
               Color.FromArgb(
                   255,
                   byte.Parse(this.txtRed.Text),
                   byte.Parse(this.txtGreen.Text),
                   byte.Parse(this.txtBlue.Text)
               ));
           this.lblColor.Text = "";
       }
       catch
       {
           this.lblColor.Text = "Error with R,G,B Values";
       }
   }
   ```

7. 生成并运行应用程序以查看效果。在红色、绿色和蓝色文本框中分别输入 `255`、`0` 和 `0`，然后点击 `Try Color` 按钮。



按钮。您应该会看到椭圆变为红色。为了有趣，您可以留空其中一个值，或输入一个 0 到 255 以外的值，看看错误提示信息。

现在我们已经快速了解了`TextBox`控件，接下来将目光转向另外两个常用控件：`CheckBox`和`RadioButton`。

## 动手试一试：使用`RadioButton`和`CheckBox`控件

以下练习将带您初步了解`RadioButton`和`CheckBox`控件。您将构建一个简单的调查问卷，如图 4-14 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00221.jpeg)

**图 4-14.** 使用`RadioButton`和`CheckBox`控件的示例应用程序

1. 在 Visual Studio 中创建一个新的 Silverlight 应用程序，并将其命名为`CheckBoxRadioButton`。让 Visual Studio 创建一个 Web 应用程序项目来承载该应用程序。

2. 在`MainPage.xaml`文件中，将根`Grid`分为两行。在每一行中，放置一个方向为垂直且`Margin`属性设置为 10 的`StackPanel`。

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <Grid.RowDefinitions>
        <RowDefinition />
        <RowDefinition />
    </Grid.RowDefinitions>
    <StackPanel Orientation="Vertical" Grid.Row="0" Margin="10">
    </StackPanel>
    <StackPanel Orientation="Vertical" Grid.Row="1" Margin="10">
    </StackPanel>
</Grid>
```

3. 第一行将用于演示`RadioButton`控件的使用，第二行将展示`CheckBox`控件。我们先从`RadioButton`开始。

4. `RadioButton`控件允许用户从共享同一组名的多个`RadioButton`控件中仅选择一个选项。这通过设置`RadioButton`的`Grouping`属性来实现。

5. 虽然您可以直接使用`Content`属性为每个单选按钮输入颜色选项的文本，但我觉得使用彩色矩形会不那么枯燥。正如我们在前面“在控件中嵌套控件”一节中讨论的，Silverlight 控件的一个优点就是您几乎可以在不同控件中嵌套任何内容。这又是这种灵活性的一个例子。

6. 在第一个`StackPanel`中放置五个`RadioButton`控件，每个控件都带有一个不同颜色的`Rectangle`控件。组名使用`FavoriteColor`。为了使`RadioButton`控件的内容左对齐，请将每个控件的`HorizontalAlignment`属性设置为`Left`。代码如下：

```xml
<StackPanel Orientation="Vertical" Grid.Row="0" Margin="10">
    <TextBlock
        Text="你最喜欢的颜色是什么？" />
    <RadioButton HorizontalAlignment="Left" GroupName="FavoriteColor">
        <Rectangle Width="100" Height="10" Fill="Red" />
    </RadioButton>
    <RadioButton HorizontalAlignment="Left" GroupName="FavoriteColor">
        <Rectangle Width="100" Height="10" Fill="Blue" />
    </RadioButton>
    <RadioButton HorizontalAlignment="Left" GroupName="FavoriteColor">
        <Rectangle Width="100" Height="10" Fill="Green" />
    </RadioButton>
    <RadioButton HorizontalAlignment="Left" GroupName="FavoriteColor">
        <Rectangle Width="100" Height="10" Fill="Yellow" />
    </RadioButton>
    <RadioButton HorizontalAlignment="Left" GroupName="FavoriteColor">
        <Rectangle Width="100" Height="10" Fill="Purple" />
    </RadioButton>
</StackPanel>
```

7. 接下来，对第二行的`CheckBox`控件执行相同操作，不过这里我们采用更简单的方式，直接以文本形式提供选项。此外，`CheckBox`控件默认是左对齐的，并且不需要分组。以下是`CheckBox`部分的代码：

```xml
<StackPanel Orientation="Vertical" Grid.Row="1" Margin="10">
    <TextBlock Text="你熟悉哪些技术？" />
    <CheckBox Content="Silverlight" />
    <CheckBox Content="ASP.NET" />
    <CheckBox Content="Visual Studio 2010" />
    <CheckBox Content="Expression Blend 4" />
</StackPanel>
```

8. 继续运行解决方案，即可在浏览器中看到结果。



