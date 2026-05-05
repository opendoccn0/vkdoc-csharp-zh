# 第 12 章 Silverlight 中的样式设计

当然，您会希望为 Silverlight 应用程序创建丰富的视觉效果。您需要做出设计选择：使用什么字体大小和字体族？对象之间留多少空间？文本框和按钮的尺寸是多少？

正如您将在本章中学到的，可以通过多种方式控制 Silverlight 应用程序 UI 元素的样式。首先探讨的是直接使用内联属性，然后介绍如何定义和应用 Silverlight 样式。

## 内联属性

您可以直接在对象定义中设置样式属性。例如，以下代码片段在 `TextBlock` 本身中设置了 `FontFamily`、`FontSize`、`FontWeight` 和 `Margin` 属性：

```xml
<TextBlock
    Grid.Row="0"
    Grid.Column="0"
    Text="First Name"
    FontFamily="Verdana"
    FontSize="16"
    FontWeight="Bold"
    Margin="5" />
```

您可以使用 Visual Studio 或 Expression Blend 设置内联属性。下面我们尝试两种方法。

### 动手实验：使用 Visual Studio 设置内联属性

以下练习演示如何使用 Visual Studio 2010 通过内联属性定义 Silverlight 应用程序的外观。在本练习中，您将为一个简单的数据输入应用程序创建 UI。由于重点在于控件的外观，因此不会向应用程序添加任何逻辑。

1. 打开 Visual Studio 2010，创建一个名为 `VSInlineStyling` 的新 Silverlight 应用程序。允许 Visual Studio 创建一个 Web 应用程序项目来托管该应用程序。

2. 项目创建后，您应该会看到 `MainPage.xaml` 文件。如果未看到 XAML 源代码，请切换到该视图。首先调整 `UserControl` 的大小以获得更多工作空间。将 `Height` 设置为 `400`，`Width` 设置为 `600`，如下所示：

   [www.it-ebooks.info](http://www.it-ebooks.info/)

   ```xml
   <UserControl x:Class="VSInlineStyling.MainPage"
       Width="600" Height="400">
       <Grid x:Name="LayoutRoot" Background="White">
       </Grid>
   </UserControl>
   ```

3. 向根 `Grid` 添加四行两列。将左侧列的宽度设置为 `150`，其余行和列的定义保持默认，如下所示：

   ```xml
   <Grid x:Name="LayoutRoot" Background="White">
       <Grid.RowDefinitions>
           <RowDefinition />
           <RowDefinition />
           <RowDefinition />
           <RowDefinition />
       </Grid.RowDefinitions>
       <Grid.ColumnDefinitions>
           <ColumnDefinition Width="150" />
           <ColumnDefinition />
       </Grid.ColumnDefinitions>
   </Grid>
   ```

4. 接下来，在左上角的三行中添加 `TextBlock` 控件，在右上角的三行中添加 `TextBox` 控件，文本分别为 `First Name`、`Last Name` 和 `Age`。然后在右下角的行中添加一个水平 `StackPanel`，其中包含三个 `Button` 控件。为这些按钮设置标签 `Save`、`Next` 和 `Delete`。（同样，您不会为这些控件添加任何逻辑，仅修改它们的外观。）此布局的代码如下：

   ```xml
   <Grid x:Name="LayoutRoot" Background="White">
       <Grid.RowDefinitions>
           <RowDefinition />
           <RowDefinition />
           <RowDefinition />
           <RowDefinition />
       </Grid.RowDefinitions>
       <Grid.ColumnDefinitions>
           <ColumnDefinition Width="150" />
           <ColumnDefinition />
   ```


```xml
</Grid.ColumnDefinitions>

<TextBlock Grid.Row="0" Grid.Column="0" Text="名字" />

<TextBlock Grid.Row="1" Grid.Column="0" Text="姓氏" />

<TextBlock Grid.Row="2" Grid.Column="0" Text="年龄" />

<TextBox Grid.Row="0" Grid.Column="1" />

<TextBox Grid.Row="1" Grid.Column="1" />

<TextBox Grid.Row="2" Grid.Column="1" />

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00158.jpeg)

# 第 12 章 — SILVERLIGHT 中的样式设计

<StackPanel Grid.Row="3" Grid.Column="2" Orientation="Horizontal">

<Button Content="保存" />

<Button Content="下一步" />

<Button Content="删除" />

</StackPanel>

</Grid>

5. 按 `F5` 启动应用程序。你会看到你创建的界面远谈不上美观，如图 12-1 所示。那么，让我们通过添加一些样式，让这个丑陋的界面变得好看一点。

***图 12-1.** 未设置样式的默认输入表单*

6. 从三个 `TextBlock` 控件开始。在 Visual Studio 中，直接在每个 `TextBlock` 定义中设置 `FontFamily`、`FontSize`、`FontWeight` 和 `Margin` 属性，如下面的代码片段所示。在输入属性名称时，你会注意到 IntelliSense 让这项任务变得不那么繁琐。在“名字” `TextBlock` 上设置完这四个属性后，将这些属性复制并粘贴到其他两个 `TextBlock` 控件上：

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00203.jpeg)

# 第 12 章 — SILVERLIGHT 中的样式设计

```
<TextBlock Grid.Row="0" Grid.Column="0" Text="名字"
FontFamily="Verdana"
FontSize="16"
FontWeight="Bold"
Margin="5" />
<TextBlock Grid.Row="1" Grid.Column="0" Text="姓氏"
FontFamily="Verdana"
FontSize="16"
FontWeight="Bold"
Margin="5" />
<TextBlock Grid.Row="2" Grid.Column="0" Text="年龄"
FontFamily="Verdana"
FontSize="16"
FontWeight="Bold"
Margin="5" />
```

7. 再次运行应用程序。你可以看到对 `TextBlock` 标签所做的更改，如图 12-2 所示。

***图 12-2.** 设置了样式的 TextBlock 标签输入表单*

8. 现在让我们关注 `TextBox` 控件。为这些控件添加以下样式属性：

[www.it-ebooks.info](http://www.it-ebooks.info/)

# 第 12 章 — SILVERLIGHT 中的样式设计

```
<TextBox Grid.Row="0" Grid.Column="1"
VerticalAlignment="Top"
Height="24"
Margin="5"
FontSize="14"
FontFamily="Verdana"
Foreground="Blue"
Background="Wheat" />
<TextBox Grid.Row="1" Grid.Column="1"
VerticalAlignment="Top"
Height="24"
Margin="5"
FontSize="14"
FontFamily="Verdana"
Foreground="Blue"
Background="Wheat" />
<TextBox Grid.Row="2" Grid.Column="1"
VerticalAlignment="Top"
Height="24"
Margin="5"
FontSize="14"
FontFamily="Verdana"
Foreground="Blue"
Background="Wheat" />
```

9. 运行应用程序查看效果。它应该看起来像图 12-3。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00125.jpeg)

# 第 12 章 — SILVERLIGHT 中的样式设计

***图 12-3.** 设置了样式的 TextBox 控件输入表单*

10. 注意行之间的间距太大了。理想情况下，间距只需足够让控件的边距提供分隔即可。要调整此间距，在每个 `RowDefinition` 上，将 `Height` 属性更改为 `Auto`，如下所示：

```
<Grid.RowDefinitions>
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="150" />
<ColumnDefinition />
</Grid.ColumnDefinitions>
```

11. 再次运行应用程序，看看此时的效果。图 12-4 显示了自动高度设置的结果。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00009.jpeg)

# 第 12 章 — SILVERLIGHT 中的样式设计

***图 12-4.** 设置了样式的 RowDefinitions 输入表单*

12. 接下来要处理的是 `Button` 控件。为这三个控件添加以下样式属性：

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00247.jpeg)

# 第 12 章 — SILVERLIGHT 中的样式设计

```
<Button Content="保存"
FontFamily="Verdana"
FontSize="11"
Width="75"
Margin="5" />
<Button Content="下一步"
FontFamily="Verdana"
FontSize="11"
Width="75"
Margin="5" />
```



```xml
<Button Content="Delete" FontFamily="Verdana" FontSize="11" Width="75" Margin="5" />
```

13. 运行应用程序以查看效果。它应该看起来像图 12-5。

***图 12-5.** 带有样式化按钮的输入表单*

14. 最后，为整个应用程序添加外边距会更好。为此，只需在根`Grid`中添加一个`Margin`属性定义，如下所示：

```xml
<Grid x:Name="LayoutRoot" Background="White" Margin="25">
```

15. 按`F5`键。最终产品是一个看起来相当不错的 UI，如图 12-6 所示。

***图 12-6.** 使用内联属性样式化的最终输入表单*

正如你在本练习中所见，在 Visual Studio 中设置内联属性的过程简单直接。然而，示例应用程序只包含了九个控件。你将在本章后面的“Silverlight 样式”部分看到一些更好的选择。接下来，让我们看看如何在 Expression Blend 中设置内联属性。

## 动手试一试：使用 Expression Blend 设置内联属性

前面的示例使用了 Visual Studio 来设置应用程序控件的内联属性。如果你不太喜欢大量输入，你可能会发现 Expression Blend 是设置这些属性的更好地方。在接下来的练习中，你将执行与上一个练习相同的样式设置，但这次你将使用 Expression Blend 来设置属性，而不是 Visual Studio 2010。让我们试试看！

1. 打开 Expression Blend，创建一个名为`BlendStyling`的新 Silverlight 应用程序。

2. 在 Expression Blend 中创建时，`UserControl`默认大小为 640×480，因此你可以保留该尺寸。首先要做的是添加列和行定义。你可以从上一个练习中复制并粘贴网格定义，或者使用 Expression Blend 的网格编辑器添加列和行，如第 9 章所述。结果应该看起来像图 12-7。

3. 接下来，将控件添加到表单中。在工具箱中，双击`TextBlock`控件三次，向网格中添加三个`TextBlock`控件。然后双击`TextBox`控件三次，这将在`TextBlock`控件下方添加三个`TextBox`控件。

4. 双击`StackPanel`布局控件。添加`StackPanel`后，在“对象和时间线”面板中双击它，使其轮廓显示出来，如图 12-8 所示。

***图 12-7.** 完成的网格布局*

***图 12-8.** 在“对象和时间线”面板中选择 StackPanel*

5. 选中`StackPanel`后，双击`Button`控件三次。三个`Button`控件将出现在`StackPanel`内，如图 12-9 所示。

***图 12-9.** 添加到 StackPanel 中的 Button 控件*

6. 默认情况下，Expression Blend 会添加许多你不需要的属性。在接下来的步骤中，你将删除以下 XAML 中以粗体显示的属性：

```xml
<Grid x:Name="LayoutRoot" Background="White" >
    <Grid.RowDefinitions>
        <RowDefinition/>
        <RowDefinition/>
        <RowDefinition/>
        <RowDefinition/>
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="150"/>
        <ColumnDefinition/>
    </Grid.ColumnDefinitions>
    <TextBlock HorizontalAlignment="Left"
               VerticalAlignment="Top" Text="TextBlock" TextWrapping="Wrap"/>
    <TextBlock HorizontalAlignment="Left"
               VerticalAlignment="Top" Text="TextBlock" TextWrapping="Wrap"/>
    <TextBlock HorizontalAlignment="Left"
               VerticalAlignment="Top" Text="TextBlock" TextWrapping="Wrap"/>
    <TextBox HorizontalAlignment="Left"
             VerticalAlignment="Top" Text="TextBox" TextWrapping="Wrap"/>
    <TextBox HorizontalAlignment="Left"
             VerticalAlignment="Top" Text="TextBox" TextWrapping="Wrap"/>
```



```xml
<TextBox HorizontalAlignment="Left" VerticalAlignment="Top" Text="TextBox" TextWrapping="Wrap"/>
<StackPanel Margin="0,0,50,20">
    <Button Content="Button"/>
    <Button Content="Button"/>
    <Button Content="Button"/>
</StackPanel>
</Grid>
```

7.  在 **对象和时间线** 面板中，高亮选中所有 `TextBlock` 和 `TextBox` 控件，如图 12-10 所示。按住 `Shift` 或 `Ctrl` 键并单击，即可在 **对象和时间线** 面板中高亮选中多个项目。

    ![图 12-10](img/00051.jpeg)

    **图 12-10.** 在“对象和时间线”面板中选择多个对象

8.  选中这六个控件后，查看 **属性** 面板。请注意，在 XAML 中设置的任何属性右侧都会有一个白点。（您无法编辑的属性会显示灰点。）您可以通过单击白点并选择 **重置**，轻松地从 XAML 中移除这些属性并重置代码。首先，重置位于 **属性** 面板 **布局** 部分的 `HorizontalAlignment` 属性，如图 12-11 所示。然后重置 `VerticalAlignment` 属性。这将移除 XAML 中的 `HorizontalAlignment` 和 `VerticalAlignment` 属性定义。

    ![图 12-11](img/00288.jpeg)

    **图 12-11.** 重置 HorizontalAlignment 属性

9.  `TextWrapping` 属性位于 **属性** 面板的 **文本** 部分，但您需要展开该部分才能看到它。我认为这是一个向您展示 **属性** 面板另一功能的好机会。在 **属性** 面板顶部的 **搜索** 框中输入 `TextWrapping`。这将筛选 **属性** 面板，仅显示 `TextWrapping` 属性。单击并同样重置该属性。

10. 接下来，高亮选中 `StackPanel`，并以相同方式重置其 `Margin` 属性。完成所有这些步骤后，XAML 应包含以下源代码：

    ```xml
    <Grid x:Name="LayoutRoot" Background="White" >
        <Grid.RowDefinitions>
            <RowDefinition/>
            <RowDefinition/>
            <RowDefinition/>
            <RowDefinition/>
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="150"/>
            <ColumnDefinition/>
        </Grid.ColumnDefinitions>
        <TextBlock Text="TextBlock"/>
        <TextBlock Text="TextBlock"/>
        <TextBlock Text="TextBlock"/>
        <TextBox Text="TextBox"/>
        <TextBox Text="TextBox"/>
        <TextBox Text="TextBox"/>
        <StackPanel>
            <Button Content="Button"/>
            <Button Content="Button"/>
            <Button Content="Button"/>
        </StackPanel>
    </Grid>
    ```

11. 现在，您需要将这些控件放置到网格中的正确单元格中。单击以在 **对象和时间线** 面板中高亮选中控件。在 **属性** 面板的 **布局** 部分，您将看到 `Row` 和 `Column` 属性。设置它们的值，以获得以下结果：

    ```xml
    <Grid x:Name="LayoutRoot" Background="White" >
        <Grid.RowDefinitions>
            <RowDefinition/>
            <RowDefinition/>
            <RowDefinition/>
            <RowDefinition/>
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="150"/>
            <ColumnDefinition/>
        </Grid.ColumnDefinitions>
        <TextBlock Text="TextBlock"/>
        <TextBlock Text="TextBlock" Grid.Row="1"/>
        <TextBlock Text="TextBlock" Grid.Row="2"/>
        <TextBox Text="TextBox" Grid.Column="1"/>
        <TextBox Text="TextBox" Grid.Column="1" Grid.Row="1"/>
        <TextBox Text="TextBox" Grid.Row="2" Grid.Column="1"/>
        <StackPanel Grid.Column="1" Grid.Row="3">
            <Button Content="Button"/>
            <Button Content="Button"/>
            <Button Content="Button"/>
        </StackPanel>
    </Grid>
    ```

12. 逐一检查每个 `TextBlock` 控件，将其 `Text` 属性设置为 **名字**、**姓氏** 和 **年龄**。接下来，将 `TextBox` 控件的 `Text` 属性设置为空白（或直接重置该属性）。然后将 `StackPanel` 的 `Orientation` 属性设置为 **水平**。最后，将 `Button` 控件的 `Content` 属性设置为 **保存**、**下一步** 和 **删除**。结果应如下所示：



```xml
<Grid x:Name="LayoutRoot" Background="White" >
    <Grid.RowDefinitions>
        <RowDefinition/>
        <RowDefinition/>
        <RowDefinition/>
        <RowDefinition/>
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="150"/>
        <ColumnDefinition/>
    </Grid.ColumnDefinitions>
    <TextBlock Text="First Name"/>
    <TextBlock Text="Last Name" Grid.Row="1"/>
    <TextBlock Text="Age" Grid.Row="2"/>
    <TextBox Grid.Column="1"/>
    <TextBox Grid.Column="1" Grid.Row="1"/>
    <TextBox Grid.Row="2" Grid.Column="1"/>
    <StackPanel Grid.Column="1" Grid.Row="3" Orientation="Horizontal">
        <Button Content="Save"/>
        <Button Content="Next"/>
        <Button Content="Delete"/>
    </StackPanel>
</Grid>
```

13. 运行解决方案，你将看到初始布局，它应该与你在上一个练习开始时看到的布局相同（如图 12-1 所示）。接下来要做的是为控件设置样式属性。

14. 选中所有三个`TextBlock`控件。在“属性”面板中，设置以下属性：
    - `FontFamily`：`Verdana`
    - `FontSize`：`16`
    - `FontWeight`：`Bold`
    - `Margin`：`5,5,5,5`

15. 选中三个`TextBox`控件，并设置以下属性：
    - `FontFamily`：`Verdana`
    - `FontSize`：`14`
    - `FontWeight`：`Bold`
    - `Foreground`：`#FF0008FF`
    - `Background`：`#FFF9F57D`
    - `VerticalAlignment`：`Top`
    - `Margin`：`5,5,5,5`

16. 选中三个`Button`控件，并设置以下属性：
    - `FontFamily`：`Verdana`
    - `FontSize`：`11`
    - `Width`：`75`
    - `Margin`：`5,5,5,5`

17. 切换到拆分视图模式。在 XAML 中，将光标放在其中一个`RowDefinition`项内。然后，在“属性”面板中，将`Height`属性设置为`Auto`。对`Grid`中的所有`RowDefinition`项重复此操作。完成对`RowDefinition`项的`Height`属性设置后，应用程序的 XAML 应如下所示：

```xml
<Grid x:Name="LayoutRoot" Background="White" >
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="Auto"/>
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="150"/>
        <ColumnDefinition/>
    </Grid.ColumnDefinitions>
    <TextBlock Text="First Name" FontFamily="Verdana"
               FontSize="16" FontWeight="Bold" Margin="5,5,5,5"/>
    <TextBlock Text="Last Name" Grid.Row="1" FontFamily="Verdana"
               FontSize="16" FontWeight="Bold" Margin="5,5,5,5"/>
    <TextBlock Text="Age" Grid.Row="2" FontFamily="Verdana"
               FontSize="16" FontWeight="Bold" Margin="5,5,5,5"/>
    <TextBox Text="" Grid.Row="0" Grid.Column="1"
             FontFamily="Verdana" FontSize="14" FontWeight="Bold"
             Foreground="#FF0008FF" Background="#FFF9F57D"
             VerticalAlignment="Top" Margin="5,5,5,5"/>
    <TextBox Text="" Grid.Row="1" Grid.Column="1"
             FontFamily="Verdana" FontSize="14" FontWeight="Bold"
             Foreground="#FF0008FF" Background="#FFF9F57D"
             VerticalAlignment="Top" Margin="5,5,5,5"/>
    <TextBox Text="" Grid.Row="2" Grid.Column="1"
             FontFamily="Verdana" FontSize="14" FontWeight="Bold"
             Foreground="#FF0008FF" Background="#FFF9F57D"
             VerticalAlignment="Top" Margin="5,5,5,5"/>
    <StackPanel Grid.Row="3" Grid.Column="1" Orientation="Horizontal">
        <Button Content="Save" Margin="5,5,5,5"
                Width="75" FontFamily="Verdana"/>
        <Button Content="Next" Margin="5,5,5,5"
                Width="75" FontFamily="Verdana"/>
        <Button Content="Delete" Margin="5,5,5,5"
                Width="75" FontFamily="Verdana"/>
    </StackPanel>
</Grid>
```

18. 你的应用程序将显示为类似于图 12-12 所示的样子。运行应用程序时，它应该与上一个练习结束时（如图 12-6 所示）的应用程序非常相似。

**图 12-12.** Expression Blend 中的最终项目

让代码完美无缺并非本练习的重点。如果你的应用程序看起来与我的截图不完全一样，那也没关系。主要目标是让你熟悉在 Expression Blend 中设置和重置内联属性。



在这两个练习中，你了解了如何使用 Visual Studio 2010 和 Expression Blend 中的内联属性来更改 Silverlight 应用程序的外观。虽然这种方法非常直接，但在包含大量控件的普通应用程序中，设置所有属性可能会变得繁琐。而且，如果你需要更改应用程序中某些元素的外观，这将不是一项容易的任务。这就是 Silverlight 样式发挥作用的地方。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 12 章 Silverlight 样式设计

### Silverlight 样式

在上一节中，你了解了如何通过设置内联属性来更改 Silverlight 应用程序的外观。这种方法完全可行，但会带来维护问题。从维护的角度来看，最好将样式属性与控件定义分开。例如，考虑以下 `TextBlock` 定义：

```
<TextBlock
    Grid.Row="0"
    Grid.Column="0"
    Text="First Name"
    FontFamily="Verdana"
    FontSize="16"
    FontWeight="Bold"
    Margin="5" />
```

假设你在整个应用程序中都这样定义所有 `TextBlock` 控件。那么，如果你想更新应用程序文本框的外观，就需要逐个修改 `TextBox` 定义。为了节省时间并避免错误，最好能够在一个中心位置更新与控件外观相关的属性，而不是在每个控件实例中进行修改。

这个问题对于 Silverlight 来说当然并不新鲜。多年来，开发人员和设计师在使用基于 HTML 的页面时一直面临这一挑战。HTML 通过一种称为层叠样式表（CSS）的技术解决了这个问题。开发人员无需直接指定 HTML 控件的不同属性，只需为控件指定一个对应于样式表中样式的样式即可。样式表（而非 HTML）定义了所有控件的所有不同外观属性。这样，如果开发人员想要调整应用程序中某个控件的属性，他们可以在样式表中一次性修改，该更改将自动反映在应用程序中引用该样式的每个控件中。

Silverlight 提供了类似的解决方案。Silverlight 允许你创建样式资源，其方式与在 CSS 样式表中定义样式非常相似。在 Silverlight 中，样式资源是分层的，可以在页面级别或应用程序级别定义。如果在页面级别定义，则样式仅对该页面上的控件可用。在应用程序级别定义的样式可以被整个应用程序中所有页面上的控件使用。本章后面的“Silverlight 样式层次结构”部分提供了有关样式层次结构的更多信息。

Silverlight 样式使用 `<Style>` 元素定义，该元素需要两个属性：`Key` 属性表示样式的名称，`TargetType` 属性告诉 Silverlight 哪种类型的控件将获得该样式。在 `<Style>` 元素内部，样式由一个或多个 `<Setter>` 元素组成，这些元素定义了 `Property` 属性和 `Value` 属性。例如，前面 `TextBlock` 控件的外观属性可以在以下 Silverlight 样式定义中定义：

```
<Style x:Key="FormLabel" TargetType="TextBlock">
    <Setter Property="FontFamily" Value="Verdana"/>
    <Setter Property="FontSize" Value="16"/>
    <Setter Property="FontWeight" Value="Bold"/>
    <Setter Property="Margin" Value="5,5,5,5"/>
</Style>
```

在 HTML 中，要从控件引用样式，只需设置 `style` 属性。在 Silverlight 中，此语法看起来略有不同。Silverlight 样式使用 XAML 标记扩展在控件中引用。你在第 5 章中见过标记扩展的使用——当在 Silverlight 中使用数据绑定时，你使用 `{Binding, <path>}` 的形式设置控件的属性。要从你的 `TextBlock` 引用示例中的 `FormLabel` 样式，语法如下所示：



# 第 12 章 — Silverlight 中的样式设计

`<TextBlock Text="Age" Grid.Row="2" Style="{StaticResource FormLabel}"/>` 让我们尝试一下样式，首先从在页面级别定义样式开始。

## 动手实践：将样式用作静态资源

在本练习中，你将使用 Expression Blend 在页面级别将样式定义为静态资源。

应用程序将拥有非常简单的用户界面，以便你专注于样式。

1. 在 Expression Blend 中，创建一个名为 `Styles` 的新 Silverlight 应用程序 + 网站。

2. 双击工具箱中的 `StackPanel` 控件以添加一个 `StackPanel`。选中 `StackPanel` 后，重置 `Width` 和 `Height` 属性，以便 `StackPanel` 自动调整大小。接下来，双击“对象和时间线”面板中的 `StackPanel` 以将其选中。（你应该会看到 `StackPanel` 项周围的边框发生变化。）选中 `StackPanel` 后，向其中添加两个 `TextBox` 和两个 `Button` 控件。“对象和时间线”面板应如图 12-13 所示。

***图 12-13.** “对象和时间线”面板中的应用程序控件*

3. 此时的 XAML 应如下所示：

```
<Grid x:Name="LayoutRoot" Background="White" >
    <StackPanel HorizontalAlignment="Left" VerticalAlignment="Top">
        <TextBox Text="TextBox" TextWrapping="Wrap"/>
        <TextBox Text="TextBox" TextWrapping="Wrap"/>
        <Button Content="Button"/>
        <Button Content="Button"/>
    </StackPanel>
</Grid>
```

4. 运行应用程序。如图 12-14 所示，此时它确实平淡无奇。现在，你将使用 Silverlight 样式来美化其外观。

***图 12-14.** 未应用样式的初始 Silverlight 应用程序*

5. 首先，你需要构建 Silverlight 样式。在“对象和时间线”面板中选择第一个 `TextBox`，然后从主菜单中选择“对象” ➤ “编辑样式” ➤ “创建空样式”。这将弹出“创建样式资源”对话框。在“名称”文本框中输入 `TextBoxStyle`，并保留默认的“定义位置”选项，该选项将在当前文档中定义样式。你的对话框应如图 12-15 所示。单击“确定”。

***图 12-15.** “创建样式资源”对话框*

6. 此时，你可能会注意到一些变化：

- “对象和时间线”面板现在包含样式对象，但所有表单对象不再可见。在“对象和时间线”面板顶部，你会看到一个向上箭头，其右侧显示文本 `TextBoxStyle (TextBox Style)`。如果将鼠标悬停在箭头上，你会看到一条消息，显示“将范围返回到 [UserControl]”，如图 12-16 所示。单击此箭头将返回到你熟悉的“对象和时间线”面板，其中显示不同的表单对象。

***图 12-16.** 单击样式名称旁边的箭头，可在“对象和时间线”面板中查看 UserControl 范围内的控件*

- 美工板顶部出现一个新的痕迹导航，如图 12-17 所示。该痕迹导航提供了另一种返回正常设计模式的方法。

***图 12-17.** 允许你返回正常设计模式的新痕迹导航*

- XAML 已更改。新增了一个 `<UserControl.Resources>` 部分，并且第一个 `TextBox` 添加了 `Style="{StaticResource TextBoxStyle}"` 属性，如下所示：

```
<UserControl.Resources>
    <Style x:Key="TextBoxStyle" TargetType="TextBox"/>
</UserControl.Resources>

<Grid x:Name="LayoutRoot" Background="White" >
    <StackPanel HorizontalAlignment="Left" VerticalAlignment="Top">
        <TextBox Text="TextBox" TextWrapping="Wrap"
                 Style="{StaticResource TextBoxStyle}"/>
        <TextBox Text="TextBox" TextWrapping="Wrap"/>
        <Button Content="Button"/>
    </StackPanel>
</Grid>
```



```xml
<Button Content="Button"/>
```

```xml
</StackPanel>
```

```xml
</Grid>
```

7. 接下来，你将为你`TextBoxStyle`设置不同的样式属性。确保`TextBoxStyle`仍在“对象和时间线”面板中，然后从“属性”面板设置以下属性：

- `FontSize`：22
- `FontFamily`：Trebuchet MS
- `Foreground`：#FFFF0000
- `Margin`：5

8. 如果你现在检查 XAML，你会看到 Expression Blend 已经向`TextBoxStyle`添加了许多`Setter`元素，如下所示：

```xml
<UserControl.Resources>
    <Style x:Key="TextBoxStyle" TargetType="TextBox">
        <Setter Property="FontSize" Value="22"/>
        <Setter Property="FontFamily" Value="Trebuchet MS"/>
        <Setter Property="Foreground" Value="#FFFF0000"/>
        <Setter Property="Margin" Value="5"/>
    </Style>
</UserControl.Resources>
```

9. 单击“对象和时间线”面板中的向上箭头返回`UserControl`，并高亮显示你添加的第一个`Button`控件。选中它后，从主菜单中选择**对象 ➤ 编辑样式 ➤ 创建空样式**。将样式命名为`ButtonStyle`，并保持其定义与此文档一致。

10. 这将创建一个`TargetType`为`Button`的新样式`ButtonStyle`，并将`Style`属性添加到表单上的第一个按钮。选中`ButtonStyle`后，设置以下属性：

- `FontSize`：20
- `FontFamily`：Trebuchet MS
- `FontWeight`：Bold
- `Width`：200
- `Margin`：5
- `Foreground`：#FF0000FF

11. 设置这些属性后，你的 XAML 将更新，向`ButtonStyle`样式添加新的`Setter`元素，如下所示：

```xml
<UserControl.Resources>
    <Style x:Key="TextBoxStyle" TargetType="TextBox">
        <Setter Property="FontSize" Value="22"/>
        <Setter Property="FontFamily" Value="Trebuchet MS"/>
        <Setter Property="Foreground" Value="#FFFF0000"/>
        <Setter Property="Margin" Value="5"/>
    </Style>
    <Style x:Key="ButtonStyle" TargetType="Button">
        <Setter Property="FontSize" Value="20"/>
        <Setter Property="FontFamily" Value="Trebuchet MS"/>
        <Setter Property="FontWeight" Value="Bold"/>
        <Setter Property="Width" Value="200"/>
        <Setter Property="Foreground" Value="#FF0000FF"/>
        <Setter Property="Margin" Value="5"/>
    </Style>
</UserControl.Resources>
```

12. 现在你已经定义了两个样式，并且你的两个控件已设置为这些样式。接下来，你需要为其他控件设置样式。

13. 返回“对象和时间线”面板中的`UserControl`，选择第二个`TextBox`控件。从主菜单中选择**对象 ➤ 编辑样式 ➤ 应用资源 ➤ TextBoxStyle**。这将向第二个`TextBox`添加`Style="{StaticResource TextBoxStyle}"`属性。

14. 选择第二个`Button`控件，然后选择**对象 ➤ 编辑样式 ➤ 应用资源 ➤ ButtonStyle**。

15. 你的 XAML 现在应如下所示：

```xml
<UserControl.Resources>
    <Style x:Key="TextBoxStyle" TargetType="TextBox">
        <Setter Property="FontSize" Value="22"/>
        <Setter Property="FontFamily" Value="Trebuchet MS"/>
        <Setter Property="Foreground" Value="#FFFF0000"/>
        <Setter Property="Margin" Value="5"/>
    </Style>
    <Style x:Key="ButtonStyle" TargetType="Button">
        <Setter Property="FontSize" Value="20"/>
        <Setter Property="FontFamily" Value="Trebuchet MS"/>
        <Setter Property="FontWeight" Value="Bold"/>
        <Setter Property="Width" Value="200"/>
        <Setter Property="Foreground" Value="#FF0000FF"/>
        <Setter Property="Margin" Value="5"/>
    </Style>
</UserControl.Resources>

<Grid x:Name="LayoutRoot" Background="White" >
    <StackPanel HorizontalAlignment="Left" VerticalAlignment="Top">
        <TextBox Text="TextBox" TextWrapping="Wrap"
                 Style="{StaticResource TextBoxStyle}"/>
        <TextBox Text="TextBox" TextWrapping="Wrap"
                 Style="{StaticResource TextBoxStyle}"/>
        <Button Content="Button" Style="{StaticResource ButtonStyle}"/>
        <Button Content="Button" Style="{StaticResource ButtonStyle}"/>
    </StackPanel>
</Grid>
```

16. 运行应用程序。表单现在如图 12-18 所示。

**图 12-18.** 应用了样式的 Silverlight 应用程序



17. 现在，假设您想要更改应用程序中文本框的宽度。目前，它们的宽度是自动设置的，但您希望将它们更改为固定的 400 像素宽度。如果您使用的是内联属性（如本章前两个练习所示），则需要为应用程序中的每个`TextBox`控件设置`Width`属性。但是，由于您使用的是 Silverlight 样式，只需更改`TextBoxStyle`，所有分配了该样式的`TextBox`控件都会自动更新。让我们看看这是如何工作的。

18. 要从 Expression Blend 修改`TextBoxStyle`属性，请单击“资源”面板。展开`UserControl`项后，您将看到列出的两个样式。在`TextBoxStyle`的右侧，您会看到一个“编辑资源”按钮，如图 12-19 所示。单击此按钮，您将看到已返回到`TextBoxStyle`的设计范围。

    ***图 12-19.** 显示`TextBoxStyle`的资源面板*

19. 在“属性”面板中，将`TextBoxStyle`的`Width`属性设置为`400`。然后，单击“对象和时间线”面板中的向上箭头以返回到`UserControl`范围。

20. 您的 XAML 现在应如下所示：

    ```xml
    <Style x:Key="TextBoxStyle" TargetType="TextBox">
        <Setter Property="FontSize" Value="22"/>
        <Setter Property="FontFamily" Value="Trebuchet MS"/>
        <Setter Property="Foreground" Value="#FFFF0000"/>
        <Setter Property="Margin" Value="5"/>
        <Setter Property="Width" Value="400"/>
    </Style>
    ```

21. 运行应用程序以确认两个文本框的宽度都已更新，如图 12-20 所示。

    ***图 12-20.** 更新了`TextBoxStyle`的应用程序*

    本练习展示了如何将 Silverlight 样式用作定义内联样式的替代方案。如您所见，这种方法提供了更简洁的 XAML，并且极大地提高了应用程序的可维护性。

### 在应用程序级别定义样式

在前面的示例中，您在`UserControl`内本地定义了样式。如果您有多个希望共享样式的`UserControl`组件，则可以在应用程序级别定义样式。就控件而言，这完全没有区别。您仍然使用`Style="{StaticResource StyleName}"`扩展属性来指示控件的样式。改变的是样式的定义位置。

在前面的示例中，您的样式是在`UserControl`本身的`<UserControl.Resources>`元素内定义的，如下所示：

```xml
<UserControl.Resources>
    <Style x:Key="TextBoxStyle" TargetType="TextBox">
        <Setter Property="FontSize" Value="22"/>
        <Setter Property="FontFamily" Value="Trebuchet MS"/>
        <Setter Property="Foreground" Value="#FFFF0000"/>
        <Setter Property="Margin" Value="5"/>
        <Setter Property="Width" Value="400"/>
    </Style>
    <Style x:Key="ButtonStyle" TargetType="Button">
        <Setter Property="FontSize" Value="20"/>
        <Setter Property="FontFamily" Value="Trebuchet MS"/>
        <Setter Property="FontWeight" Value="Bold"/>
        <Setter Property="Width" Value="200"/>
        <Setter Property="Foreground" Value="#FF0000FF"/>
        <Setter Property="Margin" Value="5"/>
    </Style>
</UserControl.Resources>

<Grid x:Name="LayoutRoot" Background="White">
    <StackPanel HorizontalAlignment="Left" VerticalAlignment="Top">
        <TextBox Text="TextBox" TextWrapping="Wrap"
                 Style="{StaticResource TextBoxStyle}"/>
        <TextBox Text="TextBox" TextWrapping="Wrap"
                 Style="{StaticResource TextBoxStyle}"/>
        <Button Content="Button" Style="{StaticResource ButtonStyle}"/>
        <Button Content="Button" Style="{StaticResource ButtonStyle}"/>
    </StackPanel>
</Grid>
```

要在应用程序级别定义样式，您需要将样式从`<UserControl.Resources>`移动到`App.xaml`文件中的`<Application.Resources>`元素内，如下所示：

```xml
<Application.Resources>
    <Style x:Key="TextBoxStyle" TargetType="TextBox">
        <Setter Property="FontSize" Value="22"/>
        <Setter Property="FontFamily" Value="Trebuchet MS"/>
        <Setter Property="Foreground" Value="#FFFF0000"/>
        <Setter Property="Margin" Value="5"/>
        <Setter Property="Width" Value="400"/>
    </Style>
    <Style x:Key="ButtonStyle" TargetType="Button">
        <Setter Property="FontSize" Value="20"/>
        <Setter Property="FontFamily" Value="Trebuchet MS"/>
        <Setter Property="FontWeight" Value="Bold"/>
        <Setter Property="Width" Value="200"/>
        <Setter Property="Foreground" Value="#FF0000FF"/>
        <Setter Property="Margin" Value="5"/>
    </Style>
</Application.Resources>
```

仅此而已。同样，控件本身没有任何变化。例如，要在您的`UserControl`上使用这些样式，XAML 仍然如下所示：

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <StackPanel HorizontalAlignment="Left" VerticalAlignment="Top">
        <TextBox Text="TextBox" TextWrapping="Wrap"
                 Style="{StaticResource TextBoxStyle}"/>
        <TextBox Text="TextBox" TextWrapping="Wrap"
                 Style="{StaticResource TextBoxStyle}"/>
        <Button Content="Button" Style="{StaticResource ButtonStyle}"/>
        <Button Content="Button" Style="{StaticResource ButtonStyle}"/>
    </StackPanel>
</Grid>
```

### 合并资源字典

Silverlight 的另一个功能是能够将样式定义放在称为“合并资源字典”的外部文件中。正如我在本章中所讨论的，您可以在文档或应用程序级别定义样式。如果在应用程序级别定义，则样式必须放在`App.xaml`文件中。这可能导致`App.xaml`文件非常庞大。相反，您现在可以将样式定义放在外部文件中，并在应用程序中简单地引用它们。此更改带来的另一个好处是，您现在可以创建易于在应用程序之间重用的样式，只需将样式资源文件复制到您的新解决方案中即可。本节中的代码展示了一个使用合并资源字典的示例。

您可以通过在解决方案资源管理器中右键单击项目，然后选择“添加”>“新建项”，将资源字典添加到 Visual Studio 中的 Silverlight 应用程序。在“添加新项”屏幕上，选择名为“Silverlight 资源字典”的模板，并为字典输入一个名称，如图 12-21 所示。

***图 12-21.** 添加资源字典*

然后，您可以将样式信息添加到资源字典中，如下面的代码所示：

```xml
<ResourceDictionary
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <Style x:Key="Heading1" TargetType="TextBlock">
        <Setter Property="FontSize" Value="22" />
        <Setter Property="Foreground" Value="Silver" />
    </Style>
    <Style x:Key="Heading2" TargetType="TextBlock">
        <Setter Property="FontSize" Value="18" />
    </Style>
</ResourceDictionary>
```

最后，要在应用程序中使用资源字典，您需要在`ResourceDictionary.MergedDictionaries`部分添加一个条目，如下面的代码所示。添加了`ResourceDictionary`的条目后，您就可以像往常一样使用这些样式了。

```xml
<UserControl.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <ResourceDictionary Source="Dictionary1.xaml" />
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</UserControl.Resources>

<StackPanel x:Name="LayoutRoot">
    <TextBlock Text="Heading 1" Style="{StaticResource Heading1}" />
    <TextBlock Text="Heading 2" Style="{StaticResource Heading2}" />
</StackPanel>
```

### Silverlight 样式层次结构



# Silverlight 中的样式设置

正如本章前面提到的，Silverlight 样式是分层的。当控件设置了样式时，Silverlight 首先在文档的 `<UserControl.Resources>` 中查找本地级别的样式。如果找到该样式，Silverlight 便不再继续查找。如果在本地未找到样式，则会查找应用程序级别的样式。如果在那里也未找到样式，则会抛出 `XamlParseException` 异常。

除了本地定义的样式会覆盖应用程序级别的样式外，在控件元素本身中内联定义的任何属性也会覆盖样式中的属性。例如，考虑以下 XAML：

```xml
<UserControl.Resources>
    <Style x:Key="TextBoxStyle" TargetType="TextBox">
        <Setter Property="FontSize" Value="22"/>
        <Setter Property="FontFamily" Value="Trebuchet MS"/>
        <Setter Property="Foreground" Value="#FFFF0000"/>
        <Setter Property="Margin" Value="5"/>
        <Setter Property="Width" Value="400"/>
    </Style>
    <Style x:Key="ButtonStyle" TargetType="Button">
        <Setter Property="FontSize" Value="20"/>
        <Setter Property="FontFamily" Value="Trebuchet MS"/>
        <Setter Property="FontWeight" Value="Bold"/>
        <Setter Property="Width" Value="200"/>
        <Setter Property="Foreground" Value="#FF0000FF"/>
        <Setter Property="Margin" Value="5"/>
    </Style>
</UserControl.Resources>

<Grid x:Name="LayoutRoot" Background="White">
    <StackPanel HorizontalAlignment="Left" VerticalAlignment="Top">
        <TextBox Text="TextBox" TextWrapping="Wrap"
                 Style="{StaticResource TextBoxStyle}" FontSize="10"/>
        <TextBox Text="TextBox" TextWrapping="Wrap"
                 Style="{StaticResource TextBoxStyle}"/>
        <Button Content="Button" Style="{StaticResource ButtonStyle}"/>
        <Button Content="Button" Style="{StaticResource ButtonStyle}"/>
    </StackPanel>
</Grid>
```

两个 `TextBox` 控件都设置为 `TextBoxStyle` 样式；但是，第一个 `TextBox` 为 `FontSize` 定义了一个内联属性。因此，当你运行此 XAML 时，其显示效果将如图 12-22 所示。

***图 12-22.** 内联属性覆盖样式属性的示例*

请注意，即使 `FontSize` 是内联定义的，该控件仍然从 `TextBoxStyle` 中获取了其余属性。但是，本地定义的样式会阻止应用程序级别样式的任何属性被应用。

## 使用 `BasedOn` 继承样式

Silverlight 3 中首次出现的一个功能是能够创建基于另一种样式的样式。这允许你创建基础样式，有助于在整个应用程序中组织和管理样式。例如，考虑以下源代码。请注意，这里定义了三种样式。

`BaseButtonStyle` 定义了基础样式，`RedButton` 派生自 `BaseButtonStyle`，继承了基础样式的所有属性——包括 `FontSize`、`FontFamily` 和 `Margin`——并额外将 `Foreground` 设置为红色。还有第三种样式 `RedButtonBigFont`，它派生自 `RedButton` 样式并覆盖了 `FontSize`。

```xml
<UserControl.Resources>
    <Style x:Key="BaseButtonStyle" TargetType="Button">
        <Setter Property="FontSize" Value="22" />
        <Setter Property="FontFamily" Value="Trebuchet MS" />
        <Setter Property="Margin" Value="5" />
    </Style>
    <Style x:Key="RedButton" TargetType="Button"
           BasedOn="{StaticResource BaseButtonStyle}">
        <Setter Property="Foreground" Value="Red" />
    </Style>
    <Style x:Key="RedButtonBigFont" TargetType="Button"
           BasedOn="{StaticResource RedButton}">
        <Setter Property="FontSize" Value="28" />
    </Style>
</UserControl.Resources>

<StackPanel x:Name="LayoutRoot">
    <Button Style="{StaticResource BaseButtonStyle}"
            Content="Base Button" />
    <Button Style="{StaticResource RedButton}"
            Content="Red Button" />
    <Button Style="{StaticResource RedButtonBigFont}"
            Content="Red Button Big Font" />
</StackPanel>
```

如果运行此源代码，你将得到如图 12-23 所示的结果。请注意，红色按钮具有基础按钮的所有属性，但此外其字体颜色为红色。类似地，红色大字体按钮具有红色按钮的所有属性，但覆盖了 `FontSize` 以使用更大的字体。

***图 12-23.** 使用 `BasedOn` 的派生样式结果*

## 隐式样式

Silverlight 中的另一个功能是能够创建隐式样式，该样式会自动应用于给定 `TargetType` 的所有控件。这意味着，如果你希望所有 `Button` 控件都具有默认外观，你可以创建一个隐式样式，该样式将应用于所有按钮，而无需在实际的 `Button` 控件定义上设置 `Style` 属性。

考虑以下包含五个按钮的 `StackPanel` 示例。前四个按钮仅包含基本的 `<Button />` 定义，而最后一个 `Button` 还包含一个样式引用。由于前四个按钮没有指定样式，它们都将使用在 `UserControl.Resources` 中定义的隐式 `Button` 样式。然而，最后一个 `Button` 不会使用隐式样式中定义的任何 `Style` 属性，因为它指定了一个显式样式。相反，它将从 `OverrideStyle` 样式中获取其样式。以下示例的结果如图 12-24 所示。

```xml
<UserControl.Resources>
    <Style TargetType="Button">
        <Setter Property="FontSize" Value="10" />
        <Setter Property="Width" Value="200" />
        <Setter Property="Foreground" Value="Red" />
        <Setter Property="Content" Value="Default Style" />
        <Setter Property="Margin" Value="5" />
    </Style>
    <Style x:Key="OverrideStyle" TargetType="Button">
        <Setter Property="FontSize" Value="14" />
        <Setter Property="Width" Value="300" />
        <Setter Property="FontWeight" Value="Bold" />
        <Setter Property="Content" Value="Overridden Style" />
    </Style>
</UserControl.Resources>

<StackPanel x:Name="LayoutRoot" Background="White">
    <Button />
    <Button />
    <Button />
    <Button />
    <Button Style="{StaticResource OverrideStyle}" />
</StackPanel>
```

***图 12-24.** 使用隐式样式的结果*

## 总结

在本章中，你了解了为 Silverlight 应用程序设置样式的选项。你看到了如何使用 Visual Studio 和 Expression Blend 内联定义样式属性。然后，你探索了在文档级别和应用程序级别使用 Silverlight 样式定义样式。在下一章中，你将学习如何使用 Expression Blend 定义 Silverlight 变换和动画。

---

# 变换与动画

在 Web 应用程序中融入对象的动画可以极大地增强用户界面。过去，要在网站中实现这种类型的动画，你很可能需要求助于 Adobe Flash。对于 Microsoft .NET 开发者来说，很酷的一点是，现在你可以使用你所熟悉的技术来完成这一切，而且更好的是，可以使用 .NET 来编写代码。就我个人而言，我认为这是 Silverlight 最令人兴奋的方面。多年来，我一直渴望将动画放入我的应用程序中，但一直没有这样做，因为我不想转向 Flash。但现在不再需要了。朋友们，你现在可以在 .NET 中完成这一切了！本章将向你展示如何做到这一点。

## Silverlight 动画简介

*动画*一词通常会让人联想到卡通片或像迪士尼在大银幕上赋予生命的动画长片。艺术家们创作出许多略有不同的图像，当这些图像快速连续播放时，就呈现出流畅的运动效果。任何类型动画的基础都是对象某个属性随时间的变化。



# Silverlight 动画实现

对于 Silverlight 而言，动画的实现非常直观。你通过随时间逐渐改变对象的某个属性，使该对象看起来从一个点平滑地移动到下一个点。

例如，图 13-1 展示了我为某个 Silverlight 应用程序创建的一个图标栏。当鼠标悬停在栏中的某个图标上时，该图标会放大；当鼠标离开图标时，它会缩小回初始大小。当你点击其中一个图标时，图标会弹跳，就像在 Mac OS X Dock 上的效果一样。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00287.jpeg)

![](img/00220.jpeg)

# 第 13 章 变换与动画

**图 13-1.** 使用 Silverlight 创建的动画应用程序栏

在图 13-1 的示例中，对于其中一个图标，当鼠标悬停在图标上时创建的动画有两个基本位置：在时间戳 0.00 处，图标的 `Width` 和 `Height` 属性设置为 50 像素；在时间戳 0.25 处，`Width` 和 `Height` 属性设置为 75 像素。

为了使从时间戳 0.00 到 0.25 的过渡平滑，Silverlight 会创建一个*样条曲线*，该曲线将生成沿途的所有“帧”，使移动在人眼看来流畅自然。

## Silverlight 分镜

在电影或卡通动画中，*分镜*是一系列草图，描绘了电影或卡通片持续时间内动作的变化。因此，本质上，分镜就是一个时间线。同样地，Silverlight 中的分镜也是时间线。例如，图 13-2 展示了一个应用程序的分镜，该应用程序对一个圆形和两个矩形的变换进行了动画处理。

**图 13-2.** 分镜示例

在图 13-2 的分镜中，表示了三个对象：一个圆形、一个小矩形和一个大矩形。在分镜时间线的开始，所有三个对象都位于文档的左侧。

2 秒后，圆形和小矩形开始向文档右侧移动。大矩形开始将其背景从白色变为黑色。在时间线的 4 秒处，圆形和小矩形将到达文档的右侧。此时，小矩形将开始变成一个正方形。在 8 秒时，小矩形将变成一个正方形，大矩形将完全变为黑色。

如果你将这个分镜转换为 Silverlight 动画，你将得到四个动画：

*   两个动画使圆形和小正方形从文档左侧移动到右侧
*   一个动画将大矩形的背景从白色变为黑色
*   一个动画将小矩形变为正方形

接下来，你将了解 Silverlight 中不同类型的动画。

## Silverlight 中的动画类型

Silverlight 中有两种基本的动画类型：

*   **线性插值动画**：这种类型的动画随时间平滑且连续地变化属性值。
*   **关键帧动画**：使用这种类型的动画，值会根据添加到时间线中给定点的关键帧而变化。最常见的是，关键帧动画与某种形式的插值结合使用，以使动画平滑。

Silverlight 中所有类型的动画都派生自 `System.Windows.Media.Animation` 命名空间中的 `Timeline` 类。可用的动画类型如下：

*   `ColorAnimation`
*   `ColorAnimationUsingKeyFrames`
*   `DoubleAnimation`
*   `DoubleAnimationUsingKeyFrames`
*   `ObjectAnimationUsingKeyFrames`
*   `PointAnimation`
*   `PointAnimationUsingKeyFrames`

每种类型都动画处理不同类型的对象。例如，`ColorAnimation` 在两个目标值之间动画处理 `Color` 属性的值。类似地，`DoubleAnimation` 动画处理 `Double` 属性的值，`PointAnimation` 动画处理 `Point` 属性的值，而 `ObjectAnimation` 动画处理 `Object` 属性的值。开发人员根据他们想要动画处理的内容来决定使用哪种动画类型。

例如，让我们看一个简单的动画，你随时间增加一个矩形的大小，如图 13-3 所示。这个例子将使我们能够剖析动画涉及的一些属性。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00127.jpeg)

**图 13-3.** 矩形增长的动画

要执行此动画，你需要使用 `DoubleAnimationUsingKeyFrames` 动画，因为你正在修改矩形的 `Width` 和 `Height` 属性，这两个属性都是 `Double` 类型。让我们看看用于执行此动画的 XAML：

```xml
<UserControl.Resources>
    <Storyboard x:Name="Storyboard1">
        <DoubleAnimationUsingKeyFrames
            BeginTime="00:00:00"
            Storyboard.TargetName="rectangle"
            Storyboard.TargetProperty="Width">
            <SplineDoubleKeyFrame KeyTime="00:00:02" Value="400"/>
        </DoubleAnimationUsingKeyFrames>
        <DoubleAnimationUsingKeyFrames
            BeginTime="00:00:00"
            Storyboard.TargetName="rectangle"
            Storyboard.TargetProperty="Height">
            <SplineDoubleKeyFrame KeyTime="00:00:02" Value="240"/>
        </DoubleAnimationUsingKeyFrames>
    </Storyboard>
</UserControl.Resources>

<Grid x:Name="LayoutRoot" Background="White" >
    <Rectangle
        Height="120"
        Width="200"
        HorizontalAlignment="Left"
        VerticalAlignment="Top"
        Stroke="#FF000000"
        x:Name="rectangle"/>
</Grid>
```

需要多个元素。首先，矩形本身定义了一个名称。这是必需的，因为动画需要能够通过其名称引用该矩形。

接下来，在分镜中，你有两个动画：一个用于动画处理宽度，一个用于动画处理高度。

`BeginTime` 属性告诉 Silverlight 动画应在分镜的哪个时间点开始。在这两种情况下，你都在分镜启动时立即开始动画（`BeginTime="00:00:00"`）。

`TargetName` 属性告诉动画正在动画处理哪个控件。在这种情况下，两个动画都针对矩形。

最后设置的属性是 `TargetProperty`。这是一个附加属性，指的是正在被动画处理的属性。对于第一个动画，`TargetProperty` 设置为矩形的 `Width` 属性。随着动画值的变化，该值将被设置到矩形的 `Width` 属性。

最后，因为这是一个关键帧动画，所以在动画内部定义了关键帧。在你的例子中，只定义了一个关键帧，位于分镜开始后的 2 秒（`KeyTime="00:00:02"`）。在第一个动画中，在分镜时间线的 2 秒处，`Width` 属性的值将更改为 400：

```xml
<SplineDoubleKeyFrame KeyTime="00:00:02" Value="400"/>
```

## 以编程方式控制动画

一旦创建了动画，Silverlight 需要知道何时触发给定的动画或分镜。Silverlight 提供了许多函数，允许你以编程方式控制分镜动画。表 13-1 列出了一些常见的分镜方法。

**表 13-1.** 常见分镜动画方法

| 方法 | 描述 |
| --- | --- |
| `Begin()` | 启动分镜 |
| `Pause()` | 暂停分镜 |
| `Resume()` | 恢复已暂停的分镜 |
| `Stop()` | 停止分镜 |
| `Seek()` | 跳转到分镜动画的特定部分 |

例如，考虑一个简单的动画，其中矩形无限重复地增长和缩小。



您希望允许用户通过简单的 UI 控制动画。单击“开始”按钮启动动画，单击“停止”按钮停止动画。此外，如果用户单击矩形，动画将暂停和恢复。以下是设置应用程序的 XAML：

```xml
<UserControl.Resources>
    <Storyboard x:Name="MoveRect" RepeatBehavior="Forever">
        <DoubleAnimationUsingKeyFrames BeginTime="00:00:00"
            Storyboard.TargetName="rectangle" Storyboard.TargetProperty="Width">
            <SplineDoubleKeyFrame KeyTime="00:00:00" Value="200"/>
            <SplineDoubleKeyFrame KeyTime="00:00:03" Value="600"/>
            <SplineDoubleKeyFrame KeyTime="00:00:06" Value="200"/>
        </DoubleAnimationUsingKeyFrames>
        <DoubleAnimationUsingKeyFrames BeginTime="00:00:00"
            Storyboard.TargetName="rectangle" Storyboard.TargetProperty="Height">
            <SplineDoubleKeyFrame KeyTime="00:00:00" Value="100"/>
            <SplineDoubleKeyFrame KeyTime="00:00:03" Value="300"/>
            <SplineDoubleKeyFrame KeyTime="00:00:06" Value="100"/>
        </DoubleAnimationUsingKeyFrames>
    </Storyboard>
</UserControl.Resources>

<Grid x:Name="LayoutRoot" Background="White">
    <Rectangle Height="100" Width="200" Fill="#FF000AFF"
        Stroke="#FF000000" StrokeThickness="3" x:Name="rectangle" />
    <Button Height="24" Margin="200,416,340,40"
        Content="Start" Width="100" x:Name="btnStart" />
    <Button Height="24" Margin="340,416,200,40"
        Content="Stop" Width="100" x:Name="btnStop" />
</Grid>
```

UI 如图 13-4 所示。

为了实现所需的行为，您将在 `Page` 构造函数中连接三个事件处理程序。

**图 13-4.** 以编程方式控制动画的示例设置

当用户单击“开始”按钮时，使用情节提要的 `Begin()` 方法启动动画。要停止动画，请使用情节提要的 `Stop()` 方法。通过单击矩形触发的暂停/恢复行为稍微复杂一些，但也不难。您包含一个名为 `Paused` 的私有布尔属性，用于告知代码隐藏动画是否已暂停。要暂停和恢复动画，请使用 `Pause()` 和 `Resume()` 方法。代码如下所示：

```csharp
private bool Paused;

public Page()
{
    // Required to initialize variables
    InitializeComponent();
    this.btnStart.Click += new RoutedEventHandler(btnStart_Click);
    this.btnStop.Click += new RoutedEventHandler(btnStop_Click);
    this.rectangle.MouseLeftButtonUp +=
        new MouseButtonEventHandler(rectangle_MouseLeftButtonUp);
}

void rectangle_MouseLeftButtonUp(object sender, MouseButtonEventArgs e)
{
    if (Paused)
    {
        this.MoveRect.Resume();
        Paused = false;
    }
    else
    {
        this.MoveRect.Pause();
        Paused = true;
    }
}

void btnStop_Click(object sender, RoutedEventArgs e)
{
    this.MoveRect.Stop();
}

void btnStart_Click(object sender, RoutedEventArgs e)
{
    this.MoveRect.Begin();
}
```

就是这样！

到目前为止，在本章中，您已经了解了一些非常简单的动画。当然，实际上动画可能会复杂得多。作为开发人员，您的一个关键优势是有工具可以帮助您处理这些动画。Expression Blend 是设计 Silverlight 动画时使用的工具。

## 使用 Expression Blend 创建动画

虽然您可以使用 Visual Studio 2010 在 Silverlight 中创建动画，但 Visual Studio 不包含设计器工具来帮助您。如果您要以编程方式构建动画，Visual Studio 是合适的选择。但如果您在设计模式下创建动画，Expression Blend 提供了让您轻松完成此操作的工具。

### 在 Expression Blend 时间线中查看情节提要



Expression Blend 中动画的主要工具是“对象和时间线”面板。到目前为止，你一直关注的是“对象和时间线”面板的对象侧。对于动画而言，一切都与时间线有关。当选中一个情节提要时，时间线就会出现，如图 13-5 所示。

***图 13-5.** Expression Blend 中一个情节提要的时间线*

图 13-5 中的时间线实际上是前面图 13-2 中所示情节提要的实现时间线。该情节提要中的三个对象列在“对象和时间线”面板中。在每个对象的右侧，你可以看到时间线，水平方向显示的时间略超过 10 秒。在零时刻，添加了三个关键帧，表明在该时刻正在发生某些动画动作。

然后，在时间线的 4 秒处，你会看到两个关键帧，它们提供了圆形和小矩形从左向右移动的终点。在时间线的 8 秒处，有两个最终关键帧：一个为小矩形变成正方形提供终点，另一个将大矩形变为黑色。

为了更好地理解 Expression Blend 如何帮助你构建动画，让我们通过一个练习来实践。

**动手试一试：使用 Expression Blend 创建动画**

在本练习中，你将使用 Expression Blend 创建经典的弹跳球动画。你将创建一个动画，使一个红球下落并在一个黑色矩形上弹跳，直到它静止。你将从一个非常简单的动画开始，然后逐步添加内容，使其越来越逼真。

1.  在 Expression Blend 中创建一个名为`Ch13_BlendAnimations`的新 Silverlight 应用程序。
2.  在网格顶部中心附近添加一个填充为红色、边框为黑色的`Ellipse`控件。接下来，在网格的最底部添加一个`Rectangle`控件，使其从左到右完全伸展。将填充颜色和边框颜色都设置为黑色。你的应用程序应类似于图 13-6。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00074.jpeg)

![](img/00291.jpeg)

第 13 章 变换和动画

***图 13-6.** 初始应用程序布局*

3.  创建动画的第一步是创建一个新的情节提要。在“对象和时间线”面板上，点击“（未打开情节提要）”文本右侧的加号按钮，如图 13-7 所示。这将打开“创建情节提要资源”对话框。

***图 13-7.** 点击加号按钮创建一个新的情节提要。*

4.  在“创建情节提要资源”对话框中，在“名称（键）”文本框中输入`BounceBall`，然后点击“确定”，如图 13-8 所示。这将是你的情节提要的名称。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00195.jpeg)

![](img/00200.jpeg)

第 13 章 变换和动画

***图 13-8.** 在“创建情节提要资源”对话框中为你的情节提要命名。*

5.  创建情节提要后，时间线将在“对象和时间线”面板的右侧可见。为了更好地查看，请通过选择“窗口” -> “工作区” -> “动画工作区”切换到 Expression Blend 中的“动画”工作区。你的工作区现在应类似于图 13-9。

***图 13-9.** Expression Blend 中的“动画”工作区*

6.  你的动画将包含许多关键帧，因为球在矩形上“弹跳”时会上下移动。为简化操作，每次方向改变都需要一个新的关键帧。对于你的第一个关键帧，你只需让球落到矩形的顶部。为此，你需要添加一个新的关键帧，并将球移动到其在网格上的新位置。
7.  确保画板被红色边框包围，并且左上角显示“时间线录制已打开”。如果不是这种情况，请确保



`BounceBall`被选中用于“对象和时间线”面板中的情节提要，您可以单击左上角的红色圆圈在录制和未录制之间切换。

8. 将播放头（时间线上带有向下箭头的黄色垂直线）移动到 3 秒位置，如图 13-10 所示。

***图 13-10.** 在时间线上移动播放头*

9. 播放头位于 3 秒时，选中椭圆并将其向下移动，使其直接位于起始点下方，但接触黑色矩形，如图 13-11 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00076.jpeg)

第 13 章 变换与动画

***图 13-11.** 在网格上重新定位的球*

10. 如果仔细观察时间线，您会注意到“对象和时间线”面板中`Ellipse`控件的左侧出现了一个红色圆圈，带有一个白色箭头，表示该对象包含动画。此外，在时间线上 3 秒位置，`Ellipse`控件的右侧出现了一个白色椭圆。这就是`Expression Blend`可视化表示关键帧的方式。

11. 在时间线顶部，您会看到用于在动画帧之间向前和向后导航的按钮。此外，还有一个播放按钮，可让您查看动画。

12. 单击播放按钮查看动画。如果您正确执行了步骤，您将看到球从网格顶部开始，缓慢向下移动到矩形的顶部。

13. 您刚刚创建了第一个动画！然而，它并不十分逼真。在真实环境中，球在落向矩形时会加速。因此，它的运动开始时缓慢，然后加速。您可以通过修改关键帧并添加样条线来模拟这种行为。

14. 在时间线中选中新添加的关键帧。（选中关键帧时，它会变为灰色而不是白色。）

15. 选中关键帧后，在“属性”面板中，您将看到一个名为`Easing`的部分。此部分允许您调整`KeySpline`属性。默认情况下，两个关键帧之间的插值是线性的。但是，对于此示例，您希望球在接近第二个关键帧时加速。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00252.jpeg)

第 13 章 变换与动画

16. 单击并拖动`KeySpline`网格右上角的点（线条右侧的终点），将其向下拖动，使其如图 13-12 所示。

17. 单击时间线顶部的播放按钮。这次，您将看到圆圈开始缓慢下落，然后随着它靠近矩形而加速。这使得动画更加逼真。

18. 接下来，圆圈在接触矩形后将弹回。在录制仍处于开启状态时，将播放头移动到时间线上的 6 秒位置，然后将圆圈从其当前位置直接向上移动到其初始起始点的大约四分之三处。

19. 选中创建的新关键帧，然后导航到“属性”面板的`Easing`部分。这次，您希望运动开始时快，并在圆圈到达顶点时减慢。要获得此效果，请将左下角的点向上移动，使`KeySpline`曲线如图 13-13 所示。

***图 13-12.** 调整球下落时的`KeySpline`属性* 327

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00033.jpeg)

第 13 章 变换与动画

***图 13-13.** 调整球上升时的`KeySpline`属性*

20. 单击时间线上方的播放按钮，查看您到目前为止创建的动画。圆圈将以递增的速度下落，然后以递减的速度弹回。到目前为止一切顺利，但上升的物体必然会下落。

21. 将播放头移动到 8 秒位置，将圆圈向上移动其初始位置的大约四分之一，并调整`KeySpline`属性以匹配图 13-12。



# 遵循模式

遵循该模式，将播放头移动到 10 秒处，并将圆形向下移动到矩形的顶部。`KeySpline`曲线应与图 13-13 匹配。在 11 秒和 11.5 秒处重复此模式。

22. 单击播放按钮。您应该会看到圆形按预期在矩形上弹跳。最终的时间线将如图 13-14 所示。

**图 13-14.** 弹跳球的最终时间线

23. 接下来，您需要告诉 Silverlight 动画应在何时发生。您将保持简单，让动画在页面加载时开始。

24. 导航到`MainPage.xaml`文件的后台代码。在`Page()`构造函数中，为`Loaded`事件添加事件处理程序，如下所示：

```csharp
public MainPage()
{
    // 初始化变量所需
    InitializeComponent();
    this.Loaded += new RoutedEventHandler(Page_Loaded);
}

void Page_Loaded(object sender, RoutedEventArgs e)
{
    this.BounceBall.Begin();
}
```

25. 运行应用程序。此时，您应该会看到球在矩形上弹跳。您可能会看到类似图 13-15 所示的效果。

**图 13-15.** 完成的弹跳球动画应用程序

在本节中，您讨论了 Silverlight 中的动画。您应该能够熟练地在 Expression Blend 中为应用程序创建新动画，并在 Visual Studio 2010 中修改这些动画并对其进行编程。下一节将介绍 Silverlight 中的变换。

# 在 Silverlight 中创建变换

Silverlight 包含许多 2D*变换*，用于更改对象的外观。

Silverlight 中的变换是使用变换矩阵定义的，这是一种数学结构，用于将点从一个坐标空间映射到另一个坐标空间。如果这听起来有点令人困惑，请不要担心，Silverlight 对此矩阵进行了抽象。

Silverlight 支持四种变换类型：旋转、缩放、倾斜和平移。

**注意：** 如果您需要修改或组合这四种变换类型，也可以定义自己的变换矩阵。有关如何执行此操作的详细信息，请参阅 Matthew MacDonald（Apress，2012）的*Pro Silverlight 5*。

## 变换类型

图 13-16 显示了一个 Silverlight 应用程序，该应用程序被划分为四个网格单元格。每个单元格包含两个宽度和高度均设置为 100 像素的矩形。每个单元格中的一个矩形的边框宽度设置为 1 像素，另一个矩形的边框宽度设置为 5 像素。然后对边框较粗的矩形进行变换，以便您可以看到每种变换的结果。

**图 13-16.** 四种变换类型的示例

### ScaleTransform

`ScaleTransform`类型允许您变换 Silverlight 对象的大小。`ScaleX`属性用于在水平轴上缩放对象，`ScaleY`属性用于在垂直轴上缩放对象。这些属性的值是对象原始大小的倍数。例如，将`ScaleX`属性设置为 2 将使对象在水平轴上的大小加倍。以下 XAML 用于创建图 13-16 中的`ScaleTransform`：

```xml
<Rectangle Height="100" Width="100" Stroke="#FF000000" Grid.Row="1" Grid.Column="0"
StrokeThickness="5" RenderTransformOrigin="0.5,0.5">
    <Rectangle.RenderTransform>
        <TransformGroup>
            <ScaleTransform ScaleX="1.25" ScaleY="1.25"/>
        </TransformGroup>
    </Rectangle.RenderTransform>
</Rectangle>
```

### SkewTransform



`SkewTransform`类型允许您水平和垂直倾斜 Silverlight 对象。`SkewTransform`最常用于为对象创建 3D 效果。`AngleX`属性用于水平倾斜对象，`AngleY`属性用于垂直倾斜对象。以下 XAML 用于创建图 13-16 中的`SkewTransform`：

```
<Rectangle Height="100" Width="100" Stroke="#FF000000" Grid.Row="1" Grid.Column="1"
StrokeThickness="5" RenderTransformOrigin="0.5,0.5">
<Rectangle.RenderTransform>
<TransformGroup>
<SkewTransform AngleX="20" AngleY="15"/>
</TransformGroup>
</Rectangle.RenderTransform>
</Rectangle>
```

`RotateTransform`类型允许您围绕指定的中心点按指定角度旋转 Silverlight 对象。角度由`Angle`属性指定，中心点由`RenderTransformOrigin`属性指定。当您在 Expression Blend 中为矩形创建`RotateTransform`时，默认情况下会将`RenderTransformOrigin`设置为`0.5, 0.5`，即对象的中心。您也可以使用`RotateTransform`元素上的`CenterX`和`CenterY`属性指定中心点。

以下是生成图 13-16 中`RotateTransform`的 XAML：

```
<Rectangle Height="100" Width="100" Stroke="#FF000000" Grid.Row="0" Grid.Column="1"
StrokeThickness="5" RenderTransformOrigin="0.5,0.5">
<Rectangle.RenderTransform>
<TransformGroup>
<RotateTransform Angle="45"/>
</TransformGroup>
</Rectangle.RenderTransform>
</Rectangle>
```

`TranslateTransform`类型允许您水平和垂直更改 Silverlight 对象的位置。`X`属性控制水平轴上的位置变化，`Y`属性控制垂直轴上的变化。以下 XAML 用于创建图 13-16 中的`TranslateTransform`：

```
<Rectangle Height="100" Width="100" Stroke="#FF000000" Grid.Row="0" Grid.Column="0"
StrokeThickness="5" RenderTransformOrigin="0.5,0.5">
<Rectangle.RenderTransform>
<TransformGroup>
<TranslateTransform X="10" Y="10"/>
</TransformGroup>
</Rectangle.RenderTransform>
</Rectangle>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 13 章 变换与动画

现在您已经了解了 Silverlight 中变换的基础知识，让我们快速进行一个练习，让您有机会亲自尝试。

### 动手实践：使用 Expression Blend 变换 Silverlight 对象

在本练习中，您将使用 Expression Blend 添加和动画化变换。

1. 在 Expression Blend 中创建一个名为`Ch13_BlendTransforms`的新 Silverlight 应用程序。添加两个`ColumnDefinition`元素和两个`RowDefinition`元素，使根`Grid`均匀分为四个单元格，如下所示：

```
<Grid x:Name="LayoutRoot" Background="White" >
<Grid.RowDefinitions>
<RowDefinition/>
<RowDefinition/>
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition/>
<ColumnDefinition/>
</Grid.ColumnDefinitions>
</Grid>
```

2. 接下来，在刚创建的每个单元格中添加两个矩形。创建两组矩形：一组`StrokeThickness="1"`，另一组`StrokeThickness="5"`。同时，将第二组矩形命名为`recTrans`。添加以下代码：

```
<Grid x:Name="LayoutRoot" Background="White" >
<Grid.RowDefinitions>
<RowDefinition/>
<RowDefinition/>
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition/>
<ColumnDefinition/>
</Grid.ColumnDefinitions>
<Rectangle Grid.Row="0" Grid.Column="0" Height="100"
Width="100" Stroke="#FF000000" StrokeThickness="1" />
<Rectangle Grid.Row="0" Grid.Column="1" Height="100"
Width="100" Stroke="#FF000000" StrokeThickness="1" />
<Rectangle Grid.Row="1" Grid.Column="0" Height="100"
Width="100" Stroke="#FF000000" StrokeThickness="1" />
<Rectangle Grid.Row="1" Grid.Column="1" Height="100"
Width="100" Stroke="#FF000000" StrokeThickness="1" />
<Rectangle Grid.Row="0" Grid.Column="0" Height="100"
Width="100" Stroke="#FF000000" StrokeThickness="5" x:Name="recTrans" />
<Rectangle Grid.Row="0" Grid.Column="1" Height="100"
Width="100" Stroke="#FF000000" StrokeThickness="5" x:Name="recRotate" />
<Rectangle Grid.Row="1" Grid.Column="0" Height="100"
Width="100" Stroke="#FF000000" StrokeThickness="5" x:Name="rectScale" />
<Rectangle Grid.Row="1" Grid.Column="1" Height="100"
Width="100" Stroke="#FF000000" StrokeThickness="5" x:Name="rectSkew" />
</Grid>
```

3. 此时，您的应用程序应有四个正方形均匀分布在四个单元格中。下一步是引入变换，但不仅仅是添加变换，您将动画化变换过程。

4. 使用本章前面讨论的技术，创建一个名为`TransformElements`的新情节提要。

5. 您将在 2 秒内执行变换，因此将时间线上的播放头移动到 2 秒处。选择名为`recTrans`的矩形。在“属性”面板中找到“变换”部分。单击“平移”选项卡。将`X`和`Y`设置为 25。这将使左上角的正方形向右下移动，如图 13-17 所示。

6. 突出显示名为`recRotate`的矩形。在“属性”面板的“变换”部分中，单击“旋转”选项卡。将`Angle`属性设置为 45。右上角的正方形将旋转 45 度，如图 13-18 所示。

**图 13-17.** 添加`TranslateTransform`

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00042.png)

![](img/00264.jpeg)

**图 13-18.** 添加`RotateTransform`

7. 选择名为`rectScale`的矩形。在“属性”面板的“变换”部分中，单击“缩放”选项卡。将`X`和`Y`属性的值设置为 1.5，这将左下角的正方形缩放 1.5 倍（即 150%），如图 13-19 所示。

**图 13-19.** 添加`ScaleTransform`

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00167.jpeg)

8. 选择名为`rectSkew`的矩形。在“属性”面板的“变换”部分中，单击“倾斜”选项卡。将`X`和`Y`属性的值设置为 20。这将使正方形倾斜成菱形，如图 13-20 所示。

**图 13-20.** 添加`SkewTransform`

9. 单击时间线顶部的播放按钮，观察对象从其原始形状和位置进行变换。

正如您在本练习中所见，应用变换非常简单。

## 总结

本章介绍了在 Silverlight 中创建动画。您从高层次了解了动画，探索了构成 Silverlight 动画的不同元素，并学习了如何在代码后台以编程方式控制动画。您还了解了 Expression Blend 如何帮助您创建复杂的动画。然后，您将重点转向 Silverlight 中的变换。您了解了四种变换类型，并创建了一个使用变换的简单 Silverlight 应用程序。

在下一章中，您将学习更高级的主题：创建自己的 Silverlight 自定义控件。自定义控件允许您创建可在不同 Silverlight 应用程序中轻松重用的 Silverlight 功能。

[www.it-ebooks.info](http://www.it-ebooks.info/)

# 第 14 章 自定义控件

到目前为止，本书中您已经了解了 Silverlight 的许多元素以及如何使用它们构建富互联网应用程序（RIA）。但如果 Silverlight 没有提供应用程序所需的特定功能怎么办？在这种情况下，您可能需要创建一个自定义控件来提供该额外功能。



# 创建自定义控件的实际流程

创建自定义控件的实际流程并不特别困难，但理解这一过程却可能颇具挑战。在底层，Silverlight 会执行一些复杂的操作，但大多数 Silverlight 开发者无需了解这些细节。然而，要理解自定义控件及其构建流程，你必须深入探究 Silverlight 的运行机制。

在本章中，你将了解何时适合在 Silverlight 中编写自定义控件，并探讨 Silverlight 控件模型的不同方面。随后，你将构建一个 Silverlight 自定义控件。

## 何时编写自定义控件

当你发现现有的 Silverlight 控件都无法完全满足需求时，创建自定义控件并非总是解决方案。事实上，在大多数情况下，你无需编写自定义控件也能解决问题。由于 Silverlight 控件内置了灵活性，你通常可以修改现有控件来满足需求。

一般来说，如果你的目标是修改控件的外观，则无需编写自定义控件。遵循微软最佳实践正确构建的 Silverlight 控件会采用"部件与状态"模型，该模型要求将控件的逻辑与视觉方面完全分离。由于这种分离，开发者无需编写自定义控件即可更改控件的外观，甚至改变控件在不同状态之间的过渡效果。

那么，何时才是创建自定义控件的正确选择呢？以下是编写自定义控件的主要原因：

- **功能抽象化**：在开发应用程序时，你可能需要实现某些可通过 Silverlight 原生支持完成的功能。但如果该功能需要在应用中频繁复用，你可以选择创建自定义控件来抽象该功能，以简化应用程序。例如，若你想让两个文本框并排显示姓氏和名字，与其总是在 XAML 中包含两个 `TextBox` 控件，不如编写一个自定义控件，自动包含这两个文本框并抽象其相关行为。

- **功能修改**：如果你想改变 Silverlight 控件的行为方式，可以编写一个实现该行为的自定义控件（可能通过继承现有控件实现）。例如，创建一个点击后弹出菜单而非仅触发单击方法的按钮。

- **创建新功能**：在 Silverlight 中编写自定义控件最明显的原因，是添加 Silverlight 当前不具备的功能。例如，你可以编写一个可作为可拖拽、可调整大小的浮动窗口的控件。

尽管这些是创建自定义控件的合理理由，但在动手之前，你还应检查另外两个资源：Silverlight 控件工具包和第三方控件。

## Silverlight 控件模型

在开始为 Silverlight 构建自定义控件之前，你应该了解 Silverlight 控件模型的关键概念。在本节中，你将探讨其中两个概念：

- "部件与状态"模型
- 依赖属性

### "部件与状态"模型

遵循微软最佳实践，Silverlight 控件在构建时严格区分了控件的视觉方面与逻辑方面。这使得开发者能够为现有控件创建模板，从而在不编写任何代码的情况下大幅改变控件的外观和视觉行为。这种分离正是"部件与状态"模型所要求的。

控件的视觉方面由 Silverlight 的可视状态管理器（VSM）管理。



**注意** 在开发自定义控件时，你无需严格遵循“部件与状态”模型。

但微软建议开发者遵循此模型，以践行其推荐的最佳实践。

“部件与状态”模型使用以下术语：

- **部件**：控件模板中包含的、通过代码以某种方式操作的元素称为*部件*。例如，一个简单的`Button`控件可能由一个作为按钮主体的矩形和一个表示控件文本的文本块组成。
- **状态**：控件始终处于某种*状态*。对于`Button`控件，不同的状态包括鼠标悬停在按钮上时、鼠标按下时，以及两者皆非时（即默认或正常状态）。控件的视觉外观由其特定状态定义。
- **过渡**：当控件从一种状态切换到另一种状态时——例如，`Button`控件从正常状态变为鼠标悬停状态——其视觉外观可能会发生变化。在某些情况下，这种变化可以通过动画实现，以提供平滑的视觉过渡。这些动画在“部件与状态”模型中由*过渡*定义。
- **状态组**：根据“部件与状态”模型，控件状态可以分组为互斥的组。控件在同一状态组内不能同时处于多个状态。

## 依赖属性

属性是面向对象编程的常见组成部分，.NET 开发者对此并不陌生。

以下是一个典型的属性定义：

```
private string _name;

public string Name
{
    get { return _name; }
    set { _name = value; }
}
```

在 Silverlight 和 Windows Presentation Foundation (WPF) 中，微软为属性系统增加了一些功能。这个新系统被称为*Silverlight 属性系统*。基于此新系统创建的属性称为*依赖属性*。

简而言之，依赖属性允许 Silverlight 从多个输入（如数据绑定或模板绑定）中动态确定属性的值。一般来说，如果你希望能够设置属性的样式，或使其参与数据绑定或模板绑定，则必须将其定义为依赖属性。

你可以使用`DependencyProperty`对象将属性定义为依赖属性，如下代码片段所示：

```
public static readonly DependencyProperty NameProperty =
    DependencyProperty.Register(
        "Name",
        typeof(string),
        typeof(MyControl),
        null
    );

public string Name
{
    get
    {
        return (string)GetValue(NameProperty);
    }
    set
    {
        SetValue(NameProperty, value);
    }
}
```

此示例将`Name`属性定义为依赖属性。它声明了一个名为`NameProperty`的新`DependencyProperty`类型对象，遵循微软详述的命名约定。

`NameProperty`被设置为`DependencyProperty.Register()`方法的返回值，该方法在 Silverlight 属性系统中注册一个依赖属性。

`DependencyProperty.Register()`方法接收多个参数：

- 你正在注册为依赖属性的属性名称——在此示例中为`Name`。
- 你正在注册的属性数据类型——在此示例中为`string`。
- 正在注册该属性的对象数据类型——在此示例中为`MyControl`。
- 应与依赖属性一起注册的元数据。大多数情况下，这将用于挂接一个回调方法，该方法会在属性值发生变化时被调用。此示例仅传递了`null`。在下一节中，你将看到最后一个参数是如何使用的。

现在，我已经从较高层面讨论了 Silverlight 中的自定义控件，是时候看看如何构建你自己的控件了。

## 在 Silverlight 中创建自定义控件



# 自定义控件

正如我在本章开头提到的，创建自定义控件并不一定困难。

当然，具体的工作量取决于你的控件需要有多复杂。正如你将看到的，本章中创建的自定义控件相对简单。在开始练习之前，让我们快速了解一下创建自定义控件的两种选择。

## 实现自定义功能

在 Silverlight 中创建自定义功能主要有两种选择：

- **使用 `UserControl`**：创建自定义功能最简单的方法是使用 `UserControl` 实现。一旦创建了 `UserControl`，你就可以在整个应用程序中重复使用它。
- **作为自定义控件**：呈现的内容由开发者从头开始构建。这是创建自定义控件最复杂的选择。

当你需要实现 Silverlight 现有控件无法提供的功能时，就需要这样做。

在本章的练习中，你将采用自定义控件的方法。

## 动手试一试：构建自定义控件

在本练习中，你将构建自己的“冷却”按钮。这个按钮在被点击后，会在设定的秒数内（即冷却持续时间）处于禁用状态。如果你将冷却时间设置为三秒，那么点击按钮后，三秒内你将无法再次点击它。

为了演示目的，你不会使用标准的 Silverlight `Button` 控件作为基础控件。相反，你将创建一个实现 `Control` 的自定义控件。这样，我可以向你展示如何创建一个具有多种状态的控件。

冷却按钮将有五种状态，分布在两个状态组中：`NormalStates` 和 `CoolDownStates`。`NormalStates` 状态组将包含以下状态：

- **Pressed**：按钮正在被按下。处于此状态时，按钮边框的厚度会减小。
- **MouseOver**：鼠标悬停在按钮上。当按钮处于此状态时，按钮边框的厚度会增加。
- **Normal**：按钮处于正常状态。

冷却按钮还将有一个名为 `CoolDownStates` 的状态组，其中包含两种状态：

- **Available**：按钮处于活动状态，可以点击。
- **CoolDown**：按钮处于冷却状态，因此不处于活动状态。为了指示按钮处于此状态，你将在按钮上方放置一个不透明度为 75% 的矩形。此外，当按钮处于此状态时，你将禁用所有其他事件。

请记住，这只是一个示例，它有许多可以改进的地方。本练习的目标不是生成一个你将在应用程序中使用的控件，而是演示在 Silverlight 中创建自定义控件的基本步骤。

## 设置控件项目

让我们开始为自定义控件创建一个新项目。

1. 在 Visual Studio 2010 中，创建一个名为 `CoolDownButtonTest` 的新 Silverlight 应用程序，并允许 Visual Studio 创建一个 Web 应用程序项目来托管你的应用程序。

2. 在解决方案资源管理器中，右键单击解决方案，然后选择 **添加** ➤ **新建项目**。

3. 在 **添加新项目** 对话框中，选择 **Silverlight 类库** 模板，并将库命名为 `CoolDownButton`，如图 14-1 所示。如果提示选择要使用的 Silverlight 版本，请选择 **Silverlight 5** 并单击 **确定**，如图 14-2 所示。

   ![](img/00043.jpeg)

   ![](img/00265.jpeg)

   **图 14-1.** 将 Silverlight 类库添加到项目

   **图 14-2.** Silverlight 版本选择界面

4. 默认情况下，Visual Studio 会创建一个名为 `Class1.cs` 的类。从项目中删除此文件。

   ![](img/00243.jpeg)

5. 右键单击 `CoolDownButton` 项目，然后选择 **添加** ➤ **新建项**。



6. 在“添加新项”对话框中，选择“类”模板，将类命名为`CoolDownButtonControl.cs`，然后单击“添加”，如图 14-3 所示。

***图 14-3.** 向项目添加新类*

### 定义属性和状态

现在可以开始创建控件了。让我们从编写属性和状态开始。

1. 在`CoolDownButtonControl.cs`文件中，将控件类设置为继承自`Control`，以获得基本的 Silverlight 控件功能，如下所示：
```csharp
namespace CoolDownButton
{
    public class CoolDownButtonControl : Control
    {
    }
}
```

2. 现在，按如下方式添加控件的公共属性：
```csharp
namespace CoolDownButton
{
    public class CoolDownButtonControl : Control
    {
        public static readonly DependencyProperty CoolDownSecondsProperty =
            DependencyProperty.Register(
                "CoolDownSeconds",
                typeof(int),
                typeof(CoolDownButtonControl),
                new PropertyMetadata(
                    new PropertyChangedCallback(
                        CoolDownButtonControl.OnCoolDownSecondsPropertyChanged
                    )
                )
            );

        public int CoolDownSeconds
        {
            get
            {
                return (int)GetValue(CoolDownSecondsProperty);
            }
            set
            {
                SetValue(CoolDownSecondsProperty, value);
            }
        }

        private static void OnCoolDownSecondsPropertyChanged(
            DependencyObject d, DependencyPropertyChangedEventArgs e)
        {
            CoolDownButtonControl cdButton = d as CoolDownButtonControl;
            cdButton.OnCoolDownButtonChange(null);
        }

        public static readonly DependencyProperty ButtonTextProperty =
            DependencyProperty.Register(
                "ButtonText",
                typeof(string),
                typeof(CoolDownButtonControl),
                new PropertyMetadata(
                    new PropertyChangedCallback(
                        CoolDownButtonControl.OnButtonTextPropertyChanged
                    )
                )
            );

        public string ButtonText
        {
            get
            {
                return (string)GetValue(ButtonTextProperty);
            }
            set
            {
                SetValue(ButtonTextProperty, value);
            }
        }

        private static void OnButtonTextPropertyChanged(
            DependencyObject d, DependencyPropertyChangedEventArgs e)
        {
            CoolDownButtonControl cdButton = d as CoolDownButtonControl;
            cdButton.OnCoolDownButtonChange(null);
        }

        protected virtual void OnCoolDownButtonChange(RoutedEventArgs e)
        {
        }
    }
}
```

3. 正如本章前面所解释的，为了让你的属性支持数据绑定、模板绑定、样式设置等，它们必须是依赖项属性。除了依赖项属性之外，你还添加了两个回调方法，当属性更新时会调用这些方法。按照命名约定，`CoolDownSeconds`属性有一个名为`CoolDownSecondsProperty`的`DependencyProperty`对象和一个名为`onCoolDownSecondsPropertyChanged()`的回调方法。所以你需要小心，否则你的名称会变得非常长，就像这里一样。

4. 添加一些私有成员来包含状态信息，如下所示：
```csharp
namespace CoolDownButton
{
    public class CoolDownButtonControl : Control
    {
        private FrameworkElement corePart;
        private bool isPressed, isMouseOver, isCoolDown;
        private DateTime pressedTime;
        ...
    }
}
```

5. `corePart`成员的类型为`FrameworkElement`，它持有主部件的实例，该部件响应鼠标事件。`isPressed`、`isMouseOver`和`isCoolDown`布尔成员用于帮助跟踪当前按钮状态。而`pressedTime`成员记录按钮被点击的时间，以便确定何时应移除冷却状态。

6. 添加一个名为`GoToState()`的辅助方法，该方法将协助在控件的状态之间进行切换：
```csharp
private void GoToState(bool useTransitions)
{
    // Go to states in NormalStates state group
    if (isPressed)
    {
        VisualStateManager.GoToState(this, "Pressed", useTransitions);
    }
    else if (isMouseOver)
    {
        VisualStateManager.GoToState(this, "MouseOver", useTransitions);
    }
    else
    {
        VisualStateManager.GoToState(this, "Normal", useTransitions);
    }

    // Go to states in CoolDownStates state group
    if (isCoolDown)
    {
        VisualStateManager.GoToState(this, "CoolDown", useTransitions);
    }
    else
    {
        VisualStateManager.GoToState(this, "Available", useTransitions);
    }
}
```



7. 此方法会检查你在上一步中添加的私有成员，以确定控件应处于哪种状态。确定适当状态后，会调用 `VisualStateManager.GoToState()` 方法，并向其传递控件、状态名称，以及控件在从当前状态切换到新状态时是否应使用过渡（即是否应显示动画）。

现在，让我们转向控件的视觉方面。

## 定义控件外观

默认控件模板位于名为 `generic.xaml` 的文件中，该文件存放在名为 `themes` 的文件夹内。这些名称是必需的。`generic.xaml` 是一个资源字典，用于定义控件的内置样式。你需要添加该文件夹和文件，对文件进行一些调整，然后添加 XAML 来设置控件的外观。

1. 要添加所需文件夹，请右键单击 `CoolDownButton` 项目，然后选择 **添加 ➤ 新建文件夹**。将文件夹命名为 `themes`。

2. 右键单击新添加的 `themes` 文件夹，然后选择 **添加 ➤ 新建项**。

3. 在 **添加新项** 对话框中，选择 **Silverlight 资源字典** 模板，并将文件命名为 `generic.xaml`，如图 14-4 所示。单击 **添加**，确认 `generic.xaml` 文件已添加到 `themes` 文件夹中。

   ***图 14-4.** 添加 `generic.xaml` 资源字典*

4. 右键单击 `generic.xaml` 文件，然后选择 **属性**。将 **生成操作** 更改为 **Resource**，如图 14-5 所示。

   ***图 14-5.** `generic.xaml` 的属性面板*

5. 打开 `generic.xaml` 文件。你会看到，默认情况下，该文件包含以下内容：

   ```xml
   <ResourceDictionary
   >
   </ResourceDictionary>
   ```

6. 接下来，你需要添加对 `CoolDownButton` 命名空间的引用：

   ```xml
   <ResourceDictionary
   >
   </ResourceDictionary>
   ```

7. 现在，你可以添加构成控件的实际 XAML。首先，添加一个 `Style` 标签，并将 `TargetType` 设置为 `CoolDownButtonControl`。然后为控件模板添加一个 `Setter`，并在其中添加 `ControlTemplate` 定义，同样将 `TargetType` 设置为 `CoolDownButtonControl`。该控件将由两个 `Rectangle` 组件组成：一个用于按钮本身，命名为 `coreButton`；另一个用于按钮处于 `CoolDown` 状态时显示的 75% 不透明度覆盖层。它还将包含一个 `TextBlock` 组件来容纳按钮的文本。这定义了控件在默认状态下的外观。因此，覆盖层矩形的不透明度初始设置为 0%，因为默认情况下覆盖层不应可见。添加内容如下：

   ```xml
   <ResourceDictionary
   >
       <Style TargetType="bsl:CoolDownButtonControl">
           <Setter Property="Template">
               <Setter.Value>
                   <ControlTemplate TargetType=" bsl:CoolDownButtonControl">
                       <Grid x:Name="LayoutRoot">
                           <Rectangle
                               StrokeThickness="4"
                               Stroke="Navy"
                               Fill="AliceBlue"
                               RadiusX="4"
                               RadiusY="4"
                               x:Name="innerButton" />
                           <TextBlock
                               HorizontalAlignment="Center"
                               VerticalAlignment="Center"
                               Text="Test"
                               TextWrapping="Wrap"/>
                           <Rectangle
                               Opacity="0"
                               Fill="#FF000000"
                               Stroke="#FF000000"
                               RenderTransformOrigin="0.5,0.5"
                               RadiusY="4" RadiusX="4"
                               x:Name="corePart">
                               <Rectangle.RenderTransform>
                                   <TransformGroup>
                                       <ScaleTransform
                                           ScaleX="1"
                                           ScaleY="1"/>
                                   </TransformGroup>
                               </Rectangle.RenderTransform>
                           </Rectangle>
                       </Grid>
                   </ControlTemplate>
               </Setter.Value>
           </Setter>
       </Style>
   </ResourceDictionary>
   ```

8. 既然已经定义了控件的默认外观，接下来需要添加 `VisualStateGroups` 以及控件的不同状态。为此，请在第一个 `Rectangle` 之前添加以下代码。请注意，对于每个状态，都使用一个 `Storyboard` 来定义该状态的视觉外观：



```xml
<VisualStateManager.VisualStateGroups>
  <VisualStateGroup Name="NormalStates">
    <VisualState Name="Normal"/>
    <VisualState Name="MouseOver">
      <Storyboard>
        <DoubleAnimation Storyboard.TargetName="innerButton" Storyboard.TargetProperty="(UIElement.StrokeThickness)" Duration="0" To="6"/>
      </Storyboard>
    </VisualState>
    <VisualState x:Name="Pressed">
      <Storyboard>
        <DoubleAnimation Storyboard.TargetName="innerButton" Storyboard.TargetProperty="(UIElement.StrokeThickness)" Duration="0" To="2"/>
      </Storyboard>
    </VisualState>
  </VisualStateGroup>
  <VisualStateGroup Name="CoolDownStates">
    <VisualState Name="Available"/>
    <VisualState Name="CoolDown">
      <Storyboard>
        <DoubleAnimation Storyboard.TargetName="corePart" Storyboard.TargetProperty="(UIElement.Opacity)" Duration="0" To=".75"/>
      </Storyboard>
    </VisualState>
  </VisualStateGroup>
</VisualStateManager.VisualStateGroups>

现在，让我们将注意力转回到 `CoolDownButtonControl.cs` 文件，完成控件背后的逻辑。

## 处理控件事件

要完成该控件，你需要处理其事件并定义其控件协定。

1. 首先，你必须获取核心部件的实例。回顾“定义控件外观”部分的第 8 步，你会看到这是一个名为 `corePart` 的覆盖矩形。该控件位于其他控件之上，因此它负责接收鼠标事件。要获取 `corePart` 的实例，请使用 `GetChildElement()` 方法。在 `OnApplyTemplate()` 方法中调用此方法，每当模板应用于控件时都会调用该方法，如下所示：

    ```csharp
    public override void OnApplyTemplate()
    {
        base.OnApplyTemplate();
        CorePart = (FrameworkElement)GetTemplateChild("corePart");
        GoToState(false);
    }

    private FrameworkElement CorePart
    {
        get
        {
            return corePart;
        }
        set
        {
            corePart = value;
        }
    }
    ```

2. 请注意，此方法调用了基类的 `OnApplyTemplate()` 方法，然后调用了 `GoToState()` 方法，并向其传递了 `false`。这是第一次调用 `GoToState()` 方法，你传递 `false` 是为了让它在更改状态时不使用任何过渡效果。控件的初始视图不应有任何动画来使其进入初始状态。

3. 此时，你需要连接事件处理程序来处理鼠标事件。首先，创建事件处理程序本身，如下所示：

    ```csharp
    void corePart_MouseEnter(object sender, MouseEventArgs e)
    {
        isMouseOver = true;
        GoToState(true);
    }

    void corePart_MouseLeave(object sender, MouseEventArgs e)
    {
        isMouseOver = false;
        GoToState(true);
    }

    void corePart_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
    {
        isPressed = true;
        GoToState(true);
    }

    void corePart_MouseLeftButtonUp(object sender, MouseButtonEventArgs e)
    {
        isPressed = false;
        isCoolDown = true;
        pressedTime = DateTime.Now;
        GoToState(true);
    }
    ```

4. 接下来，将处理程序连接到事件。你可以在 `CorePart` 属性的 setter 中执行此操作，如下所示。请注意，在应用了多个模板的情况下，在连接事件处理程序之前，你需要确保移除任何现有的事件处理程序。

    ```csharp
    private FrameworkElement CorePart
    {
        get
        {
            return corePart;
        }
        set
        {
            FrameworkElement oldCorePart = corePart;
            if (oldCorePart != null)
            {
                oldCorePart.MouseEnter -= new MouseEventHandler(corePart_MouseEnter);
                oldCorePart.MouseLeave -= new MouseEventHandler(corePart_MouseLeave);
                oldCorePart.MouseLeftButtonDown -= new MouseButtonEventHandler(corePart_MouseLeftButtonDown);
                oldCorePart.MouseLeftButtonUp -= new MouseButtonEventHandler(corePart_MouseLeftButtonUp);
            }

            corePart = value;
            if (corePart != null)
            {
                corePart.MouseEnter += new MouseEventHandler(corePart_MouseEnter);
                corePart.MouseLeave += new MouseEventHandler(corePart_MouseLeave);
                corePart.MouseLeftButtonDown += new MouseButtonEventHandler(corePart_MouseLeftButtonDown);
                corePart.MouseLeftButtonUp += new MouseButtonEventHandler(corePart_MouseLeftButtonUp);
            }
        }
    }
    ```

5. 回想一下，当按钮被点击时，你需要确保按钮处于



```markdown
`disabled` 状态将持续设定的冷却时间秒数。为此，

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 14 章 — 自定义控件

首先，创建一个方法来检查冷却时间是否已过期，如下所示：

```
private bool CheckCoolDown()
{
    if (!isCoolDown)
    {
        return false;
    }
    else
    {
        if (DateTime.Now > pressedTime.AddSeconds(CoolDownSeconds))
        {
            isCoolDown = false;
            return false;
        }
        else
        {
            return true;
        }
    }
}
```

6. 此方法的逻辑非常简单。如果 `isCoolDown` 标志为 `true`，则只需检查当前时间是否大于 `pressedTime` 加上冷却时间。如果是，则重置 `isCoolDown` 标志并返回 `false`；否则返回 `true`。

7. 现在，你需要在每个事件处理程序中用对 `CheckCoolDown()` 方法的调用来包裹代码，如下所示。如果冷却时间尚未过期，则任何事件处理程序都不应执行任何操作。

```
void corePart_MouseEnter(object sender, MouseEventArgs e)
{
    if (!CheckCoolDown())
    {
        isMouseOver = true;
        GoToState(true);
    }
}

void corePart_MouseLeave(object sender, MouseEventArgs e)
{
    if (!CheckCoolDown())
    {
        isMouseOver = false;
        GoToState(true);
    }
}

void corePart_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
    if (!CheckCoolDown())
    {
        isPressed = true;
        GoToState(true);
    }
}

void corePart_MouseLeftButtonUp(object sender, MouseButtonEventArgs e)
{
    if (!CheckCoolDown())
    {
        isPressed = false;
        isCoolDown = true;
        pressedTime = DateTime.Now;
        GoToState(true);
    }
}
```

8. 回想一下，在“定义属性和状态”一节的步骤 2 中，你创建了一个名为 `OnCoolDownButtonChange()` 的方法。当时，你并未在此方法中放置任何内容。每当依赖属性发生通知更改时，就会调用此方法。当发生更改时，你需要调用 `GoToState()`，以便控件能够反映这些更改，如下所示：

```
protected virtual void OnCoolDownButtonChange(RoutedEventArgs e)
{
    GoToState(true);
}
```

9. 接下来，为你的控件创建一个构造函数，并应用默认样式键。在许多情况下，这仅仅是控件本身的类型。

```
public CoolDownButtonControl()
{
    DefaultStyleKey = typeof(CoolDownButtonControl);
}
```

10. 创建控件的最后一步是定义一个描述控件的控件协定。这是为了让你的控件能够被诸如 Expression Blend 之类的工具修改所必需的。此协定由直接放置在控件类中的一系列属性组成，如下所示。这些属性仅由工具使用，运行时不会使用它们。

```
namespace CoolDownButton
{
    [TemplatePart(Name = "Core", Type = typeof(FrameworkElement))]
    [TemplateVisualState(Name = "Normal", GroupName = "NormalStates")]
    [TemplateVisualState(Name = "MouseOver", GroupName = " NormalStates")]
    [TemplateVisualState(Name = "Pressed", GroupName = " NormalStates")]
    [TemplateVisualState(Name = "CoolDown", GroupName = "CoolDownStates")]
    [TemplateVisualState(Name = "Available", GroupName = "CoolDownStates")]
    public class CoolDownButtonControl : Control
    {
        ...
    }
}
```

至此，自定义控件的创建完成。

## 编译和测试控件

现在，你可以尝试使用你的新控件了。

1. 编译你的控件。
2. 如果一切编译正确，你需要在 `CoolDownButtonTest` 项目中创建控件的一个实例。为此，请在解决方案资源管理器中右键单击 `CoolDownButtonTest` 项目，然后选择“添加引用”。在“添加引用”对话框中，选择“项目”选项卡，然后选择 `CoolDownButton`，如图 14-6 所示。然后点击“确定”。

***图 14-6.** 为控件添加引用*

3. 在 `CoolDownButtonTest` 项目中导航到你的 `MainPage.xaml` 文件。首先，在 `UserControl` 定义中添加一个新的 `xmlns`，然后添加控件的一个实例，如下所示：

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00123.jpeg)
```


