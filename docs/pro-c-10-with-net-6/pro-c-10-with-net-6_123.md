# 由于 Windows Presentation Foundation 是一个图形密集型的 GUI API，因此它提供了多种渲染图形输出的方式也就不足为奇了。本章首先探讨了 WPF 应用程序实现此目的的三种方式（形状、图形和视觉对象），并讨论了各种渲染基元，例如画笔、钢笔和变换。

请记住，当需要构建交互式 2D 渲染时，形状使过程变得非常简单。然而，静态、非交互式的渲染可以通过使用图形和几何图形以更优化的方式进行渲染，而视觉层（仅在代码中可访问）则为您提供最大的控制权和性能。

##### 第 28 章：WPF 资源、动画、样式和模板

本章将向您介绍三个重要（且相互关联）的主题，这些主题将加深您对 Windows Presentation Foundation (WPF) API 的理解。首要任务是了解*逻辑资源*的作用。您将看到，逻辑资源（也称为*对象资源*）系统是一种在 WPF 应用程序中命名和引用常用对象的方式。虽然逻辑资源通常用 XAML 编写，但也可以在过程代码中定义。

接下来，您将学习如何定义、执行和控制动画序列。与您可能认为的相反，WPF 动画并不仅限于视频游戏或多媒体应用程序。在 WPF API 下，动画可以非常微妙，例如让按钮在获得焦点时发光，或者扩展 `DataGrid` 中选中行的大小。理解动画是构建自定义控件模板的关键方面（您将在本章后面看到）。

然后，您将探索 WPF 样式和模板的作用。与使用 CSS 或 ASP.NET 主题引擎的网页非常相似，WPF 应用程序可以为一组控件定义通用的外观和感觉。您可以在标记中定义这些样式，并将它们存储为对象资源以供以后使用，还可以在运行时动态应用它们。最后一个示例将教您如何构建自定义控件模板。

### 理解 WPF 资源系统

您的第一个任务是研究嵌入和访问应用程序资源的主题。WPF 支持两种类型的资源。第一种是*二进制资源*，此类资源通常包括大多数程序员认为是传统意义上的资源（嵌入的图像文件或声音剪辑、应用程序使用的图标等）。

第二种类型称为*对象资源*或*逻辑资源*，它表示一个命名的 .NET 对象，可以在整个应用程序中打包和重用。虽然任何 .NET 对象都可以打包为对象资源，但在处理任何类型的图形数据时，逻辑资源特别有用，因为您可以定义常用的图形基元（画笔、钢笔、动画等）并在需要时引用它们。

© Andrew Troelsen, Phil Japikse 2022  
A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_28`](https://doi.org/10.1007/978-1-4842-7869-7_28#DOI)

### 使用二进制资源

在讨论对象资源之前，让我们快速了解一下如何将*二进制资源*（例如图标或图像文件，如公司徽标或动画图像）打包到您的应用程序中。如果您想跟着操作，请创建一个名为 `BinaryResourcesApp` 的新 WPF 应用程序。更新初始窗口的标记以处理 `Window Loaded` 事件，并使用 `DockPanel` 作为布局根，如下所示：

```xml
<Window x:Class="BinaryResourcesApp.MainWindow"
        <!-- 为简洁起见省略 -->
        Title="Fun with Binary Resources" Height="500" Width="649" Loaded="MainWindow_OnLoaded">
    <DockPanel LastChildFill="True">
    </DockPanel>
</Window>
```

现在，假设您的应用程序需要在窗口的某个部分显示三个图像文件之一。



基于用户输入。WPF 的 `Image` 控件不仅可以显示典型的图像文件（`*.bmp`、`*.gif`、`*.ico`、`*.jpg`、`*.png`、`*.wdp` 或 `*.tiff`），还可以显示 `DrawingImage` 中的数据（如第 [27](https://doi.org/10.1007/978-1-4842-7869-7_27) 章所述）。

你可以为窗口构建一个 UI，其中包含一个 `DockPanel`，里面有一个带有“上一张”和“下一张”按钮的简单工具栏。在此工具栏下方，你可以放置一个 `Image` 控件，该控件当前未设置 `Source` 属性值，如下所示：

```xml
<DockPanel LastChildFill="True">
  <ToolBar Height="60" Name="picturePickerToolbar" DockPanel.Dock="Top">
    <Button x:Name="btnPreviousImage" Height="40" Width="100" BorderBrush="Black"
            Margin="5" Content="上一张" Click="btnPreviousImage_Click"/>
    <Button x:Name="btnNextImage" Height="40" Width="100" BorderBrush="Black"
            Margin="5" Content="下一张" Click="btnNextImage_Click"/>
  </ToolBar>
  <!-- 我们将在代码中填充此 Image。 -->
  <Border BorderThickness="2" BorderBrush="Green">
    <Image x:Name="imageHolder" Stretch="Fill" />
  </Border>
</DockPanel>
```

接下来，添加以下空事件处理程序：

```csharp
private void MainWindow_OnLoaded(
    object sender, RoutedEventArgs e)
{
}

private void btnPreviousImage_Click(
    object sender, RoutedEventArgs e)
{
}

private void btnNextImage_Click(
    object sender, RoutedEventArgs e)
{
}
```

当窗口加载时，图像将被添加到一个集合中，“下一张”和“上一张”按钮将循环浏览该集合。现在应用程序框架已就绪，让我们来研究实现此功能的不同选项。

## 在项目中包含松散资源文件

一种选择是将图像文件作为一组松散文件，放置在应用程序安装路径的子目录中。

首先，在项目中添加一个名为 `Images` 的新文件夹。右键单击该文件夹，选择“添加” ➤ “现有项”，将一些图像添加到该文件夹中。请确保将“添加现有项”对话框中的文件筛选器更改为 `*.*`，以便显示图像文件。你可以添加自己的图像文件，也可以使用可下载代码中名为 `Deer.jpg`、`Dogs.jpg` 和 `Welcome.jpg` 的三个图像文件。

### 配置松散资源

若要在生成项目时将 `\Images` 文件夹的内容复制到 `\bin\Debug` 文件夹，请先在解决方案资源管理器中选择所有图像。然后，在保持这些图像选中的状态下，右键单击并选择“属性”以打开“属性”窗口。将 `生成操作` 属性设置为 `Content`，并将 `复制到输出目录` 属性设置为“始终复制”（见图 28-1）。

***图 28-1.** 配置要复制到输出目录的图像数据*

> **注意：** 你也可以选择“如果较新则复制”，如果你正在构建包含大量内容的大型项目，这将节省时间。对于此示例，“始终复制”即可。

如果生成项目，现在可以单击解决方案资源管理器的 `显示所有文件` 按钮，并在 `\bin\Debug` 目录下查看已复制的 `Image` 文件夹（你可能需要单击 `刷新` 按钮）。

## 以编程方式加载图像

WPF 提供了一个名为 `BitmapImage` 的类，该类属于 `System.Windows.Media.Imaging` 命名空间。此类允许你从图像文件加载数据，该文件的位置由 `System.Uri` 对象表示。添加一个 `List<BitmapImage>` 来保存图像，以及一个 `int` 来存储当前显示图像的索引。

```csharp
// BitmapImage 文件的列表。
List<BitmapImage> _images = new List<BitmapImage>();

// 列表中的当前位置。
private int _currImage = 0;
```

在窗口的 `Loaded` 事件中，填充图像列表，然后将 `Image` 控件源设置为列表中的第一个图像。

```csharp
private void MainWindow_OnLoaded(
    object sender, RoutedEventArgs e)
{
    try
    {
        string path = Environment.CurrentDirectory;

        // 窗口加载时从磁盘加载这些图像。
        _images.Add(new BitmapImage(new Uri($@"{path}\Images\Deer.jpg")));
    }
}
```



`_images.Add(new BitmapImage(new Uri($@"{path}\Images\Dogs.jpg")));`

`_images.Add(new BitmapImage(new Uri($@"{path}\Images\Welcome.jpg")));`

`// Show first image in the List.`

`imageHolder.Source = _images[_currImage];`

```
}
catch (Exception ex)
{
    MessageBox.Show(ex.Message);
}
```

接下来，实现上一张和下一张的处理程序，以便循环浏览图片。如果用户到达列表末尾，则从开头重新开始，反之亦然。

```
private void btnPreviousImage_Click(
    object sender, RoutedEventArgs e)
{
    if (--_currImage < 0)
    {
        _currImage = _images.Count - 1;
    }
    imageHolder.Source = _images[_currImage];
}

private void btnNextImage_Click(
    object sender, RoutedEventArgs e)
{
    if (++_currImage >= _images.Count)
    {
        _currImage = 0;
    }
    imageHolder.Source = _images[_currImage];
}
```

此时，你可以运行程序并逐张翻阅图片。

![](img/index-1275_1.png)

## 嵌入应用程序资源

如果你希望将图片文件作为二进制资源直接编译到 .NET 程序集中，请在解决方案资源管理器中选择图片文件（位于 `\Images` 文件夹中，而非 `\bin\Debug\Images` 文件夹）。将 `生成操作` 属性更改为 `Resource`，并将 `复制到输出目录` 属性设置为“不复制”（见图 28-2）。

***图 28-2.** 将图片配置为嵌入资源*

现在，使用 Visual Studio 的“生成”菜单，选择 `清理解决方案` 选项以清除 `\bin\Debug\Images` 的当前内容，然后重新生成项目。刷新解决方案资源管理器，观察 `\bin\Debug\Images` 目录中数据的缺失情况。使用当前的生成选项，你的图形数据不再复制到输出文件夹，而是嵌入到程序集本身中。这确保了资源的存在，但也会增加编译后程序集的大小。

你需要修改代码，通过从编译后的程序集中提取这些图片来将其加载到列表中。

```
// 从程序集中提取并加载图片
_images.Add(new BitmapImage(new Uri(@"/Images/Deer.jpg", UriKind.Relative)));
_images.Add(new BitmapImage(new Uri(@"/Images/Dogs.jpg", UriKind.Relative)));
_images.Add(new BitmapImage(new Uri(@"/Images/Welcome.jpg", UriKind.Relative)));
```

在这种情况下，你不再需要确定安装路径，只需按名称列出资源即可，这考虑了原始子目录的名称。另请注意，在创建 `Uri` 对象时，你指定了 `UriKind` 值为 `Relative`。此时，你的可执行文件是一个独立的实体，可以从机器上的任何位置运行，因为所有编译后的数据都位于二进制文件中。

## 使用对象（逻辑）资源

在构建 WPF 应用程序时，通常会在窗口内或多个窗口或项目中的多个位置定义一段可复用的 XAML。例如，假设你创建了一个*完美*的线性渐变画刷，它由十行标记组成。现在，你想将该画刷用作项目中（包含八个窗口）每个 `Button` 控件的背景色，总共涉及 16 个 `Button` 控件。

最糟糕的做法是将 XAML 复制并粘贴到每个控件。显然，这将是一场维护噩梦，因为每次想要调整画刷的外观和感觉时，都需要进行大量修改。

幸运的是，*对象资源*允许你定义一块 XAML，为其命名，并将其存储在合适的字典中供以后使用。与二进制资源类似，对象资源通常会被编译到需要它们的程序集中。但是，你无需为此修改 `生成操作` 属性。如果将 XAML 放在正确的位置，编译器会处理其余工作。

使用对象资源是 WPF 开发的重要组成部分。正如你将看到的，对象资源可以



##### 排版后的内容

对象资源可能比自定义画笔复杂得多。你可以定义基于 XAML 的动画、3D 渲染、自定义控件样式、数据模板、控件模板等，并将每个资源打包为可重用的资源。

## `Resources`属性的作用

如前所述，对象资源必须放置在合适的字典对象中，才能在应用程序中跨范围使用。目前，`FrameworkElement`的每个派生类都支持`Resources`属性。该属性封装了一个`ResourceDictionary`对象，其中包含已定义的对象资源。`ResourceDictionary`可以容纳任何类型的项，因为它基于`System.Object`类型操作，并且可以通过 XAML 或过程代码进行操作。

在 WPF 中，所有控件、窗口、页面（用于构建导航应用程序时）和`UserControl`都继承自`FrameworkElement`，因此几乎所有组件都提供了对`ResourceDictionary`的访问。此外，`Application`类虽然不继承`FrameworkElement`，但也支持一个同名的`Resources`属性，用于相同的目的。

## 定义窗口级资源

为了开始探索对象资源的作用，创建一个名为`ObjectResourcesApp`的新 WPF 应用程序，并将初始的`Grid`更改为水平对齐的`StackPanel`布局管理器。在此`StackPanel`中，定义两个`Button`控件，如下所示（你实际上不需要太多内容来说明对象资源的作用，这样就可以了）：

```xml
<StackPanel Orientation="Horizontal">
    <Button Margin="25" Height="200" Width="200" Content="OK" FontSize="20"/>
    <Button Margin="25" Height="200" Width="200" Content="Cancel" FontSize="20"/>
</StackPanel>
```

现在，单击 OK 按钮，并使用集成的画笔编辑器（在第[27](https://doi.org/10.1007/978-1-4842-7869-7_27)章中讨论）将`Background`颜色属性设置为自定义画笔类型。完成此操作后，请注意画笔是如何嵌入在`<Button>`和`</Button>`标签范围内的，如下所示：

```xml
<Button Margin="25" Height="200" Width="200" Content="OK" FontSize="20">
    <Button.Background>
        <RadialGradientBrush>
            <GradientStop Color="#FFC44EC4" Offset="0" />
            <GradientStop Color="#FF829CEB" Offset="1" />
            <GradientStop Color="#FF793879" Offset="0.669" />
        </RadialGradientBrush>
    </Button.Background>
</Button>
```

![](img/index-1277_1.jpg)

第 28 章 ■ WPF 资源、动画、样式和模板

为了让 Cancel 按钮也能使用此画笔，你应该将`<RadialGradientBrush>`的作用域提升到父元素的资源字典中。例如，如果你将其移动到`<StackPanel>`，那么两个按钮都可以使用相同的画笔，因为它们是布局管理器的子元素。更好的是，你可以将画笔打包到`Window`本身的资源字典中，这样窗口的所有内容都可以使用它。

当你需要定义资源时，使用属性元素语法来设置所有者的`Resources`属性。你还需要为资源项指定一个`x:Key`值，窗口的其他部分在引用该对象资源时将使用此值。请注意，`x:Key`和`x:Name`是不同的！`x:Name`属性允许你在代码文件中将对象作为成员变量访问，而`x:Key`属性允许你引用资源字典中的项。

Visual Studio 允许你使用其相应的属性窗口将资源提升到更高的作用域。为此，首先找到包含你想要打包为资源的复杂对象的属性（在此示例中为`Background`属性）。在该属性的右侧有一个小方块，单击它会打开一个弹出菜单。从中选择“转换为新资源”选项（参见图 28-3）。

***图 28-3.** 将复杂对象移动到资源容器中*

![](img/index-1278_1.png)

第 28 章 ■ WPF 资源、动画、样式和模板

系统会要求你为资源命名（`myBrush`）并指定放置位置。对于此示例，保留当前文档的默认选择（参见图 28-4）。



### **图 28-4.** 为对象资源命名

完成后，你会看到画笔已被移动到 `Window.Resources` 标签内。

```
<Window.Resources>
    <RadialGradientBrush x:Key="myBrush">
        <GradientStop Color="#FFC44EC4" Offset="0" />
        <GradientStop Color="#FF829CEB" Offset="1" />
        <GradientStop Color="#FF793879" Offset="0.669" />
    </RadialGradientBrush>
</Window.Resources>
```

并且 `Button` 控件的 `Background` 属性已更新为使用新的资源。

```
<Button Margin="25" Height="200" Width="200" Content="OK"
        FontSize="20" Background="{DynamicResource myBrush}"/>
```

创建资源向导会将新资源创建为 `DynamicResource`。你将在后文中了解 `DynamicResources`，但现在，请将其更改为 `StaticResource`，如下所示：

```
<Button Margin="25" Height="200" Width="200" Content="OK"
        FontSize="20" Background="{StaticResource myBrush}"/>
```

为了看到效果，请将“取消”按钮的 `Background` 属性更新为同一个 `StaticResource`，这样你就能看到资源复用的实际效果。

```
<Button Margin="25" Height="200" Width="200" Content="Cancel"
        FontSize="20" Background="{StaticResource myBrush}"/>
```

### 第 28 章 ■ WPF 资源、动画、样式和模板

#### `{StaticResource}` 标记扩展

`{StaticResource}` 标记扩展仅在初始化时应用一次资源，并在应用程序生命周期内保持与原始对象的“连接”。某些属性（如渐变停止点）会更新，但如果你创建了一个新的 `Brush`，例如，控件将不会更新。为了演示这一点，请为每个 `Button` 控件添加 `Name` 和 `Click` 事件处理程序，如下所示：

```
<Button Name="Ok" Margin="25" Height="200" Width="200" Content="OK"
        FontSize="20" Background="{StaticResource myBrush}" Click="Ok_OnClick"/>
<Button Name="Cancel" Margin="25" Height="200" Width="200" Content="Cancel"
        FontSize="20" Background="{StaticResource myBrush}" Click="Cancel_OnClick"/>
```

接下来，将以下代码添加到 `Ok_OnClick()` 事件处理程序中：

```
private void Ok_OnClick(object sender, RoutedEventArgs e)
{
    // 获取画笔并进行更改。
    var b = (RadialGradientBrush)Resources["myBrush"];
    b.GradientStops[1] = new GradientStop(Colors.Black, 0.0);
}
```

> **注意：** 这里你使用 `Resources` 索引器按名称查找资源。但请注意，如果找不到该资源，这将引发运行时异常。你也可以使用 `TryFindResource()` 方法，该方法不会引发运行时错误；如果找不到指定资源，它只会返回 `null`。

运行程序并单击“确定”按钮时，你会看到渐变相应地发生了变化。现在，将以下代码添加到 `Cancel_OnClick()` 事件处理程序中：

```
private void Cancel_OnClick(object sender, RoutedEventArgs e)
{
    // 将一个全新的画笔放入 myBrush 槽中。
    Resources["myBrush"] = new SolidColorBrush(Colors.Red);
}
```

再次运行程序，单击“取消”按钮，什么也不会发生！

#### `{DynamicResource}` 标记扩展

属性也可以使用 `DynamicResource` 标记扩展。为了看到区别，请将“取消”按钮的标记更改为以下内容：

```
<Button Name="Cancel" Margin="25" Height="200" Width="200" Content="Cancel"
        FontSize="20" Background="{DynamicResource myBrush}" Click="Cancel_OnClick"/>
```

这次，当你单击“取消”按钮时，“取消”按钮的背景会发生变化，但“确定”按钮的背景保持不变。这是因为 `{DynamicResource}` 标记扩展能够检测到底层的键控对象是否已被新对象替换。正如你可能猜到的，这需要一些额外的运行时基础设施，因此通常应坚持使用 `{StaticResource}`，除非你确定有一个对象资源会在运行时被替换为不同的对象，并且希望所有使用该资源的项都能得到通知。

#### 应用程序级资源

当你在窗口的资源字典中拥有对象资源时，窗口中的所有元素都可以自由使用它们。



