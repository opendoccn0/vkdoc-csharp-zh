# 第 5 章 — 数据绑定与 Silverlight 列表控件

**图 5-13.** 向 Silverlight 项目添加新类

3. 现在定义`StartingHands`类。该类将包含四个属性：`Nickname`（字符串）、`Notes`（字符串）、`Card1`（字符串）和`Card2`（字符串）。同时，在类中创建一个名为`GetHands()`的静态方法，该方法返回一个包含`StartingHands`实例的`ObservableCollection`。代码如下：

```csharp
using System;
using System.Net;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Documents;
using System.Windows.Ink;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Animation;
using System.Windows.Shapes;
using System.Collections.ObjectModel;

namespace DataGridCustomColumns
{
    public class StartingHands
    {
        public string Nickname { get; set; }
        public string Notes { get; set; }
        public string Card1 { get; set; }
        public string Card2 { get; set; }

        public static ObservableCollection<StartingHands> GetHands()
        {
            ObservableCollection<StartingHands> hands =
                new ObservableCollection<StartingHands>();

            hands.Add(
                new StartingHands()
                {
                    Nickname = "Big Slick",
                    Notes = "Also referred to as Anna Kournikova.",
                    Card1 = "As",
                    Card2 = "Ks"
                });

            hands.Add(
                new StartingHands()
                {
                    Nickname = "Pocket Rockets",
                    Notes = "Also referred to as Bullets.",
                    Card1 = "As",
                    Card2 = "Ad"
                });

            hands.Add(
                new StartingHands()
                {
                    Nickname = "Blackjack",
                    Notes = "The casino game blackjack.",
                    Card1 = "As",
                    Card2 = "Js"
                });

            hands.Add(
                new StartingHands()
                {
                    Nickname = "Cowboys",
                    Notes = "Also referred to as King Kong",
                    Card1 = "Ks",
                    Card2 = "Kd"
                });

            hands.Add(
                new StartingHands()
                {
                    Nickname = "Doyle Brunson",
                    Notes = "Named after poker great Doyle Brunson",
                    Card1 = "Ts",
                    Card2 = "2s"
                });

            return hands;
        }
    }
}
```

4. 类构建完成后，在`MainPage.xaml`文件中，通过双击工具箱中的`DataGrid`控件，向根`Grid`添加一个名为`grdData`的`DataGrid`。为`DataGrid`添加 15 像素的外边距以留出间距，并将`AutoGenerateColumns`属性设置为`False`。代码如下：

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <sdk:DataGrid AutoGenerateColumns="False" Name="grdData" />
</Grid>
```

5. 接下来，在`DataGrid`中定义列。为此，添加`DataGrid.Columns`集合，如下所示：

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <sdk:DataGrid AutoGenerateColumns="False" Name="grdData">
        <sdk:DataGrid.Columns>
        </sdk:DataGrid.Columns>
    </sdk:DataGrid>
</Grid>
```

6. 回顾图 5-12，网格中的第一列包含手牌中的两张牌。为此，你需要使用`DataGridTemplateColumn`。在`DataGridTemplateColumn`内部，添加一个包含两列`Grid`的`CellTemplate`，每列包含一个`Border`、`Rectangle`和`TextBlock`，这些元素将相互重叠。将两个`TextBlock`控件绑定到数据源中的`Card1`和`Card2`属性。输入以下代码：

```xml
<sdk:DataGrid AutoGenerateColumns="False" Name="grdData">
    <sdk:DataGrid.Columns>
        <sdk:DataGridTemplateColumn Header="Hand">
            <sdk:DataGridTemplateColumn.CellTemplate>
                <DataTemplate>
                    <Grid>
                        <Grid.ColumnDefinitions>
                            <ColumnDefinition />
                            <ColumnDefinition />
                        </Grid.ColumnDefinitions>
                        <Border
                            Margin="2" CornerRadius="4"
                            BorderBrush="Black" BorderThickness="1" />
                        <Rectangle
                            Margin="4" Fill="White" Grid.Column="0" />
                        <Border
                            Margin="2" CornerRadius="4" BorderBrush="Black"
                            BorderThickness="1" Grid.Column="1" />
                        <Rectangle
                            Margin="4" Fill="White" Grid.Column="1" />
                        <TextBlock
                            Text="{Binding Card1}" HorizontalAlignment="Center"
                            VerticalAlignment="Center" Grid.Column="0" />
                        <TextBlock
                            Text="{Binding Card2}" HorizontalAlignment="Center"
                            VerticalAlignment="Center" Grid.Column="1" />
                    </Grid>
                </DataTemplate>
            </sdk:DataGridTemplateColumn.CellTemplate>
        </sdk:DataGridTemplateColumn>
    </sdk:DataGrid.Columns>
</sdk:DataGrid>
```



</sdk:DataGridTemplateColumn>

</sdk:DataGrid.Columns>

</sdk:DataGrid>

7. 再次参考图 5-12，接下来的两列包含起手牌的昵称和备注。要实现这一点，请使用两个`DataGridTextColumn`列。将列的`Headers`分别设置为`Nickname`和`Notes`：

```xml
<sdk:DataGrid AutoGenerateColumns="False" Name="grdData">
    <sdk:DataGrid.Columns>
        <sdk:DataGridTemplateColumn Header="Hand">
            <sdk:DataGridTemplateColumn.CellTemplate>
                <DataTemplate>
                    <Grid>
                        <Grid.ColumnDefinitions>
                            <ColumnDefinition />
                            <ColumnDefinition />
                        </Grid.ColumnDefinitions>
                        <Border
                            Margin="2" CornerRadius="4"
                            BorderBrush="Black" BorderThickness="1" />
                        <Rectangle
                            Margin="4" Fill="White" Grid.Column="0" />
                        <Border
                            Margin="2" CornerRadius="4" BorderBrush="Black"
                            BorderThickness="1" Grid.Column="1" />
                        <Rectangle
                            Margin="4" Fill="White" Grid.Column="1" />
                        <TextBlock
                            Text="{Binding Card1}" HorizontalAlignment="Center"
                            VerticalAlignment="Center" Grid.Column="0" />
                        <TextBlock
                            Text="{Binding Card2}" HorizontalAlignment="Center"
                            VerticalAlignment="Center" Grid.Column="1" />
                    </Grid>
                </DataTemplate>
            </sdk:DataGridTemplateColumn.CellTemplate>
        </sdk:DataGridTemplateColumn>
        <sdk:DataGridTextColumn
            Header="Nickname"
            Binding="{Binding Nickname}" />
        <sdk:DataGridTextColumn
            Header="Notes"
            Binding="{Binding Notes}" />
    </sdk:DataGrid.Columns>
</sdk:DataGrid>
```

8. 最后，将控件连接到数据源。为此，请导航到`MainPage.xaml.cs`文件，并为`Page Loaded`事件添加一个事件处理程序。在该`Loaded`事件中，只需将`DataGrid`的`ItemsSource`属性设置为`StartingHands.GetHands()`静态方法的返回值。代码如下：

```csharp
public partial class MainPage : UserControl
{
    public MainPage()
    {
        InitializeComponent();
        this.Loaded += new RoutedEventHandler(Page_Loaded);
    }

    void Page_Loaded(object sender, RoutedEventArgs e)
    {
        this.grdData.ItemsSource = StartingHands.GetHands();
    }
}
```

9. 编译并运行你的应用程序。如果一切顺利，你的应用程序应该会显示出来，如图 5-12 所示。

至此，我们完成了带有自定义列的`DataGrid`示例。当然，在实际应用中，你会从外部数据源（如 Web 服务或 XML 文件）获取这些手牌的数据。我们将在第 6 章中讨论这一点。现在，让我们来看看`ListBox`控件。

## ListBox 控件

在过去，列表框类型的控件一直被认为是编程中的常见控件之一——并不比下拉列表更特殊。然而，在 Silverlight 中，这一切都发生了变化。`ListBox`或许是用于显示数据列表的最灵活的控件之一。实际上，与 ASP.NET 控件相比，Silverlight 的`ListBox`更像是`DataList`控件的表亲，而非 ASP.NET 的`ListBox`控件。让我们来一窥这个强大的控件。

### 默认和自定义 ListBox 项

如果你将`ListBox`连接到前面`DataGrid`示例中的`Person`数据，你会看到，默认情况下，`ListBox`确实只是一个标准的`ListBox`：

```xml
<ListBox Margin="10" x:Name="list" DisplayMemberPath="Name" />
```

你可能在这个`ListBox`定义中注意到的另一个属性是`DisplayMemberPath`。如果你正在定义一个简单的基于文本的`ListBox`，那么`ListBox`需要知道要显示哪个数据成员。

因为`Person`类包含三个属性（`Name`、`Age`和`Male`），你需要告诉它你想要显示`Name`。图 5-14 显示了结果。

**图 5-14.** 一个简单的默认`ListBox`

然而，`ListBox`控件可以包含的远不止纯文本。事实上，如果你为`ListBox`定义了一个自定义的`ItemTemplate`，你可以以更有趣的方式呈现这些项。以下是使用相同`Person`数据的示例：

```xml
<ListBox Margin="10" x:Name="list">
    <ListBox.ItemTemplate>
        <DataTemplate>
```



```xml
<StackPanel Margin="5" Orientation="Vertical">

<TextBlock

FontSize="17"

FontWeight="Bold"

Text="{Binding Name}" />

<StackPanel Margin="5,0,0,0" Orientation="Horizontal">

<TextBlock Text="年龄：" />

<TextBlock Text="{Binding Age}" />

<TextBlock Text="，男性：" />

<TextBlock Text="{Binding Male}" />

</StackPanel>

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00192.jpeg)

第 5 章  数据绑定与 Silverlight 列表控件

</StackPanel>

</DataTemplate>

</ListBox.ItemTemplate>

</ListBox>

图 5-15 展示了这个自定义的`ListBox`在浏览器中的显示效果。

***图 5-15.** 自定义 ListBox 示例*

## 动手实践：构建带自定义内容的 ListBox

让我们沿用上一练习中显示扑克起手牌的相同数据，看看你能用它构建出怎样酷炫的`ListBox`。图 5-16 展示了本练习中将要创建的自定义`ListBox`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00083.jpeg)

第 5 章  数据绑定与 Silverlight 列表控件

***图 5-16.** 自定义 ListBox 应用程序*

1. 首先创建一个名为`ListBoxCustom`的新 Silverlight 应用程序，并让 Visual Studio 创建一个托管网站。

2. 你将使用之前在`DataGrid`练习中构建的同一个类。右键点击 Silverlight 项目，选择“添加现有项”，然后浏览到`StartingHands.cs`文件，将该类添加到项目中。

3. 当你添加现有的`StartingHands.cs`类时，它位于与当前项目不同的命名空间中。你可以通过在 Silverlight 应用程序顶部添加一条`using`语句来引用该命名空间，或者直接修改命名空间，如下所示：

```csharp
namespace ListBoxCustom
{
    public class StartingHands
    {
        public string Nickname { get; set; }
        public string Notes { get; set; }
        public string Card1 { get; set; }
        public string Card2 { get; set; }
        ...
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 5 章  数据绑定与 Silverlight 列表控件

4. 接下来，你需要定义`ListBox`的`ItemTemplate`。`ItemTemplate`将包含一个水平方向的`StackPanel`，其中包含用于显示两张卡牌的网格。它还将包含一个嵌套的垂直方向`StackPanel`，其中包含两个`TextBlock`控件，用于显示`Nickname`和`Notes`数据。代码如下：

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <ListBox Margin="10" x:Name="list">
        <ListBox.ItemTemplate>
            <DataTemplate>
                <StackPanel Margin="5" Orientation="Horizontal">
                    <Grid>
                        <Grid.ColumnDefinitions>
                            <ColumnDefinition />
                            <ColumnDefinition />
                        </Grid.ColumnDefinitions>
                        <Border
                            Margin="2" CornerRadius="4"
                            BorderBrush="Black" BorderThickness="1" />
                        <Rectangle Margin="4" Fill="White"
                            Grid.Column="0" Width="20" />
                        <Border
                            Margin="2" CornerRadius="4" BorderBrush="Black"
                            BorderThickness="1" Grid.Column="1" />
                        <Rectangle Margin="4" Fill="White"
                            Grid.Column="1" Width="20" />
                        <TextBlock
                            Text="{Binding Card1}" HorizontalAlignment="Center"
                            VerticalAlignment="Center" Grid.Column="0" />
                        <TextBlock
                            Text="{Binding Card2}" HorizontalAlignment="Center"
                            VerticalAlignment="Center" Grid.Column="1" />
                    </Grid>
                    <StackPanel Orientation="Vertical">
                        <TextBlock
                            Text="{Binding Nickname}"
                            FontSize="16"
                            FontWeight="Bold" />
                        <TextBlock
                            Text="{Binding Notes}" />
                    </StackPanel>
                </StackPanel>
            </DataTemplate>
        </ListBox.ItemTemplate>
    </ListBox>
</Grid>
```

5. 剩下的唯一工作就是将`ListBox`连接到数据源。为此，请导航到`MainPage.xaml.cs`代码隐藏文件，并为页面加载事件添加一个事件处理程序。然后，在该加载事件处理程序中，添加以下代码，将`ListBox`的`ItemsSource`设置为`StartingHands.GetHands()`方法的返回值，就像之前在`DataGrid`示例中所做的那样：

```csharp
public partial class MainPage : UserControl
{
    public MainPage()
    {
        InitializeComponent();
        this.Loaded += new RoutedEventHandler(Page_Loaded);
    }

    void Page_Loaded(object sender, RoutedEventArgs e)
    {
        list.ItemsSource = StartingHands.GetHands();
    }
}
```



6.  运行应用程序。如果一切顺利，你将看到如图 5-16 所示的`ListBox`。

如你所见，`ListBox`控件的灵活性让开发者能够以一些非常酷的方式显示数据列表。

## 数据绑定与字符串格式化

为了简化需要格式化的绑定的创建过程，Silverlight 允许你在 XAML 中直接格式化数据。添加字符串格式化只需在数据绑定的 XAML 标记中添加一个`StringFormat`扩展即可。`StringFormat`扩展支持与`String`的`Format`方法相同的格式化选项。

考虑以下 XAML 代码。其中显示了四个文本框，它们都绑定到后台代码中的同一个属性。但区别在于，每个`TextBox`根据绑定的`StringFormat`扩展以不同方式显示数据。第一个`TextBox`显示原始数据，第二个`TextBox`将数据格式化为三位小数，第三个`TextBox`以科学计数法显示数值，第四个`TextBox`将数据显示为货币格式。结果如图 5-17 所示。

```
<Grid x:Name="LayoutRoot" Background="White">
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="*" />
        <RowDefinition Height="*" />
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>
    <TextBox
        Margin="5"
        Grid.Row="0"
        Text="{Binding DecimalValue}" />
    <TextBox
        Margin="5"
        Grid.Row="1"
        Text="{Binding DecimalValue, StringFormat='##.###'}" />
    <TextBox
        Margin="5"
        Grid.Row="2"
        Text="{Binding DateValue, StringFormat='MMM dd, yyyy'}" />
    <TextBox
        Margin="5"
        Grid.Row="3"
        Text="{Binding DecimalValue, StringFormat='c'}" />
</Grid>
```

**图 5-17.** 使用带有`StringFormat`的数据绑定

从这个示例可以看出，你可以通过 XAML 轻松更改数据的格式。

## 隐式数据模板

在之前的`ListBox`示例中，你创建了一个`DataTemplate`来格式化扑克起手牌。这相当直接，因为`ListBox`中包含的所有对象都是同一类型。如果你遇到一个包含不同对象集合的实例，每个对象都需要不同的`DataTemplate`，那该怎么办？这将带来相当多的额外工作。隐式模板是与特定数据类型关联的数据模板。当该模板位于试图显示该模板数据类型的控件作用域内时，它将根据隐式模板进行渲染。

为了了解隐式模板的实际应用，让我们来看一个示例。

### 动手实践：使用隐式数据模板

在本示例中，你将创建一个利用隐式数据模板的 Silverlight 应用程序。该应用程序将包含一个`ListBox`，用于显示不同类型的联系人，每种联系人将以略有不同的方式显示。

1.  打开 Visual Studio 2010，创建一个名为`ImplicitTemplates`的新 Silverlight 项目。允许 Visual Studio 创建一个 Web 应用程序项目来托管该应用程序。

2.  项目创建完成后，你应该会看到`MainPage.xaml`文件。如果你没有看到 XAML 源代码，请切换到该视图以便编辑 XAML。在 Silverlight 页面的根`Grid`中，添加一个名为`ContactList`的`ListBox`。

    ```
    <UserControl x:Class="ImplicitTemplates.MainPage"
        … >
        <Grid x:Name="LayoutRoot" Background="White">
            <ListBox Name="ContactList" />
        </Grid>
    </UserControl>
    ```

3.  接下来，你需要添加包含要绑定到`ListBox`的数据的类。为了演示隐式数据模板，你将显示公司或个人的联系信息。为了存储这些数据，你将有一个`Company`类和一个`Person`类，这两个类都将继承自基类`Contact`。要将此类添加到项目中，右键单击 Silverlight 应用程序项目，然后选择**添加** → **类**。当**添加新项**对话框



# 排版后的内容

确保已选中`Class`，并在名称字段中输入`Contact.cs`作为类名。点击`Add`将类添加到项目中。

4. 向类中添加以下类定义：

```csharp
using System;
using System.Net;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Documents;
using System.Windows.Ink;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Animation;
using System.Windows.Shapes;
using System.Collections.Generic;

namespace ImplicitTemplates
{
    public class Contact
    {
        public string PhoneNumber { get; set; }
    }

    public class Person : Contact
    {
        public string FirstName { get; set; }
        public string LastName { get; set; }
    }

    public class Company : Contact
    {
        public string Name { get; set; }
    }
}
```

5. 接下来，您需要创建一些示例数据。为此，您将添加一个名为`Contacts`的新类，该类将包含一个名为`GetContacts()`的静态方法，该方法将返回一个`List<Contact>`。将`Contacts`类添加到`Contact.cs`文件中：

```csharp
using System;
using System.Net;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Documents;
using System.Windows.Ink;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Animation;
using System.Windows.Shapes;
using System.Collections.Generic;

namespace ImplicitTemplates
{
    public class Contact
    {
        public string PhoneNumber { get; set; }
    }

    public class Person : Contact
    {
        public string FirstName { get; set; }
        public string LastName { get; set; }
    }

    public class Company : Contact
    {
        public string Name { get; set; }
    }

    public class Contacts
    {
        public static List<Contact> GetContacts()
        {
            var contactList = new List<Contact>()
            {
                new Company() {
                    PhoneNumber = "123-456-7890",
                    Name = "Company One" },
                new Person() {
                    PhoneNumber = "111-111-1111",
                    FirstName="John",
                    LastName="Doe" },
                new Person() {
                    PhoneNumber = "222-222-2222",
                    FirstName="Jane",
                    LastName="Doe" },
                new Company() {
                    PhoneNumber = "333-333-3333",
                    Name = "Company Two" }
            };
            return contactList;
        }
    }
}
```

6. 接下来，您需要将联系人数据绑定到`ListBox`。在`MainPage`用户控件的代码隐藏中，添加以下代码，将`ListBox`的`ItemsSource`设置为您的`GetContacts()`方法：

```csharp
namespace ImplicitTemplates
{
    public partial class MainPage : UserControl
    {
        public MainPage()
        {
            InitializeComponent();
            Loaded += new RoutedEventHandler(MainPage_Loaded);
        }

        void MainPage_Loaded(object sender, RoutedEventArgs e)
        {
            this.ContactList.ItemsSource = Contacts.GetContacts();
        }
    }
}
```

7. 现在您可以按`F5`测试应用程序。您将看到`ListBox`显示不同对象的类型名称，如图 5-18 所示。

**图 5-18.** 包含多种对象类型的`ListBox`

8. 现在让我们实现隐式数据模板。在`MainPage.xaml`文件中，您首先需要添加对`ImplicitTemplates`命名空间的引用。您将给该引用命名为`model`：

```xml
<UserControl x:Class="ImplicitTemplates.MainPage"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <Grid x:Name="LayoutRoot" Background="White">
        <ListBox Name="ContactList" />
    </Grid>
</UserControl>
```

9. 现在您已经引用了命名空间，可以添加隐式数据模板了。定义这些模板的位置有很多，只要需要它们的控件在模板的作用域内，它们就会被使用。在本例中，您将在`UserControl`级别定义模板。为此，在`MainPage.xaml`文件的根网格上方添加`UserControl.Resources`标签。然后添加以下模板定义。结果应如下所示。请注意，您正在使用命名空间名称`model`。



`model` 正如你在第 8 步的命名空间引用中所定义的那样。

```xml
<UserControl x:Class="ImplicitTemplates.MainPage"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <UserControl.Resources>
        <DataTemplate DataType="model:Company">
            <TextBlock Text="Company Contact" />
        </DataTemplate>
        <DataTemplate DataType="model:Person">
            <TextBlock Text="Person Contact" />
        </DataTemplate>
    </UserControl.Resources>
    <Grid x:Name="LayoutRoot" Background="White">
        <ListBox Name="ContactList" />
    </Grid>
</UserControl>
```

10. 如果再次运行应用程序，你会看到 `ListBox` 现在使用了隐式模板来显示不同的项目，如图 5-19 所示。

***图 5-19.** 使用隐式模板的 ListBox*

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 5 章 数据绑定与 Silverlight 列表控件

11. 现在隐式模板已经生效，让我们修改它们，使显示更加实用。按如下所示更新模板：

```xml
<UserControl.Resources>
    <DataTemplate DataType="model:Company">
        <StackPanel Orientation="Horizontal">
            <Border Width="30" Height="30" Background="Red" CornerRadius="5" >
                <Viewbox Stretch="Uniform">
                    <TextBlock Foreground="White" Text="C" />
                </Viewbox>
            </Border>
            <StackPanel Margin="5" Orientation="Vertical">
                <TextBlock Text="{Binding Name}" />
                <TextBlock Text="{Binding PhoneNumber}" />
            </StackPanel>
        </StackPanel>
    </DataTemplate>
    <DataTemplate DataType="model:Person">
        <StackPanel Orientation="Horizontal">
            <Border Width="30" Height="30" Background="Blue" CornerRadius="5" >
                <Viewbox Stretch="Uniform">
                    <TextBlock Foreground="White" Text="P" />
                </Viewbox>
            </Border>
            <StackPanel Margin="5" Orientation="Vertical">
                <StackPanel Orientation="Horizontal">
                    <TextBlock Text="{Binding LastName}" />
                    <TextBlock Text=", " />
                    <TextBlock Text="{Binding FirstName}" />
                </StackPanel>
                <TextBlock Text="{Binding PhoneNumber}" />
            </StackPanel>
        </StackPanel>
    </DataTemplate>
</UserControl.Resources>
```

12. 大功告成！如果运行应用程序，你将看到如图 5-20 所示的最终效果。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00040.jpeg)

第 5 章 数据绑定与 Silverlight 列表控件

***图 5-20.** 使用最终隐式模板的 ListBox*

## 总结

在本章中，你学习了如何将数据列表绑定到 Silverlight 控件。然后重点介绍了两个通常用于数据绑定的控件：`DataGrid` 控件和 `ListBox` 控件。你看到了这些控件如何灵活地以独特方式展示数据。然而，在所有这些示例中，类都包含静态数据。在实际示例中，你通常在 `DataGrid` 或 `ListBox` 中列出的数据将来自某个外部数据源，例如 XML 文件或 Web 服务。在下一章中，你将学习如何从这些外部数据源获取数据，以及如何使用这些数据绑定到你的 Silverlight 应用程序。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 6 章**

**Silverlight 工具包**

当 Silverlight 的第一个版本发布时，它只包含两个控件：`TextBlock` 和 `Rectangle`。Silverlight 开发者必须从这两个控件构建所有其他控件。幸运的是，每个新版本的 Silverlight 都增加了一些控件，以至于 Silverlight 内置的控件集现在相当可观。然而，一些常用的控件仍然没有包含在 Silverlight 中。

基础 Silverlight 控件集中缺少的一个例子是树形视图控件。想要使用树形视图创建应用程序的开发者面临一个选择。他们可以自己构建树形视图控件，购买第三方控件，或者寻找一个免费或开源的树形视图控件。

虽然这三种选择都完全可行，但在本章中，我们将重点放在最后一种——而找到这些控件的地方就是 Silverlight 工具包。

Silverlight 工具包是一个开源项目，包含一系列 Silverlight 控件、组件和实用工具。该工具包包含完整的开源代码、单元测试、示例和文档。在 Silverlight 5 发布时发布的最新工具包包含超过 30 个 Silverlight 控件，包括多个主题和图表控件。

在本章中，我们将详细探讨 Silverlight 工具包中的几个不同组件。

让我们开始吧！

## Silverlight 工具包概述

由于 Silverlight 工具包中的组件在不同时间发布，它们的成熟度级别也不同。这些组件被分为多个质量等级，用于定义不同组件的成熟度级别。

### 成熟/SDK 质量等级

达到成熟质量级别的控件被包含在成熟质量等级中。这些控件不仅被认为极其稳定，而且随 Silverlight 软件开发工具包（SDK）一起发布。当控件达到这个质量级别时，它们会被添加到 Silverlight SDK 中。此时，它们仍然被视为 Silverlight 工具包的一部分，但当开发者安装 Silverlight SDK 时，它们会被安装在工作站上。在 Silverlight 5 发布时，以下十个控件被包含在成熟质量等级中：

- `AutoCompleteBox`
- `Calendar`
- `ChildWindow`
- `DataGrid`
- `DataPager`
- `DatePicker`
- `GridSplitter`
- `HeaderedItemsControl`
- `TabControl`
- `TreeView`

### 稳定质量等级

尚未达到成熟质量级别的稳定控件被放置在稳定质量等级中。该等级包含以下控件：

- `DockPanel`
- `Expander`
- `HeaderedContentControl`
- `Label`
- `NumericUpDown`
- `Viewbox`
- `WrapPanel`

### 预览质量等级

尚未经过足够测试以达到稳定质量的控件属于预览质量等级。以下控件（以及 11 个主题）属于该等级：

- `Accordion`
- `Charting`
- `ContextMenu`
- `DataForm`
- `DomainUpDown`
- `ImplicitStyleManager`
- `LayoutTransformer`
- `Rating`
- `TimePicker`
- `TimeUpDown`
- 11 个 Silverlight 主题

### 实验性质量等级

Silverlight 工具包的新增内容被放置在实验性质量等级中。这些组件应谨慎使用，因为它们仍在开发中，并且尚未经过测试以达到预览质量级别。该等级中的控件和组件包括以下内容：

- `GlobalCalendar`
- `TransitioningContentControl`
- `TreeMap`
- 对项目控件的拖放支持
- `BusyIndicator`

## 安装工具包

你可以在 CodePlex 上找到该工具包，网址为 [`silverlight.codeplex.com`](http://silverlight.codeplex.com)。（见图 6-1。）

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00233.jpeg)

第 6 章 Silverlight 工具包

***图 6-1.** Silverlight 5 工具包网站*

你可以通过点击“下载”选项卡并选择 MSI 安装程序或包含源代码的压缩包来获取最新的工具包。就本书而言，只需下载并安装 MSI；本书内容基于 2011 年 12 月发布的 Silverlight 5 工具包，如图 6-2 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00166.jpeg)

第 6 章 Silverlight 工具包

***图 6-2.** Silverlight 5 工具包的 MSI 安装程序*

## 工具包控件

Silverlight 工具包包含许多控件。我们在本书前面已经讨论过其中一些——`DataGrid`（第 5 章）、`GridSplitter`（第 4 章）和 `WrapPanel`（第 3 章）。在本节中，我们将介绍其他几个控件。

### Accordion



# 手风琴控件

`Accordion` 控件允许您包含一组可展开和折叠的面板，用于展示分组内容。每个手风琴包含一个标题项和一个内容项。当用户点击标题项时，该部分会展开或折叠，从而显示或隐藏其内容项。

类似手风琴的控件在许多常见应用程序中都有使用，但开发者最熟悉的可能是 Visual Studio 的“工具箱”，如图 6-3 所示。工具箱中的每个选项卡可视为标题项，而每个标题下的控件则可视为内容项。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00070.jpeg)

**图 6-3.** *Visual Studio 工具箱*

## 动手实践：使用手风琴控件

在本示例中，您将使用 `Accordion` 控件来显示按类别分组的书籍列表。图 6-4 展示了您将要实现的效果。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00002.jpeg)

**图 6-4.** *完成后的手风琴示例*

1. 在 Visual Studio 2010 中创建一个名为 `AccordionControl` 的新 Silverlight 应用程序。允许 Visual Studio 创建一个 Web 应用程序项目来承载该应用程序。

2. 选中 `MainPage.xaml` 文件后，将光标定位在布局网格的源代码中。在工具箱中找到 `Accordion` 控件并双击。这会将控件以及正确的命名空间引用添加到页面中：

3. 添加 `Accordion` 后，在设计视图中右键单击该控件，选择 **重置布局** ➤ **全部**，如图 6-5 所示。然后将 `Accordion` 命名为 `BookList`，将其 `Width` 设置为 200，并指定 `Margin` 为 10。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00183.jpeg)

**图 6-5.** *重置手风琴控件的布局*

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <toolkit:Accordion Name="BookList" Width="200" Margin="10" />
</Grid>
```

4. 切换到文件 `MainPage.xaml.cs` 的后台代码。您需要定义要绑定到 `Accordion` 的数据。为简单起见，直接在后台代码文件中定义数据。添加两个类，一个用于 `Categories`，一个用于 `Books`。

```csharp
namespace AccordionControl
{
    public partial class MainPage : UserControl
    {
        public MainPage()
        {
            InitializeComponent();
        }
    }

    public class BookCategory
    {
        public string CategoryName { get; set; }
        public List<Book> Books { get; set; }
    }

    public class Book
    {
        public string Title { get; set; }
    }
}
```

5. 接下来，您需要用一些数据填充这些类。为此，首先连接 `Loaded` 事件并插入以下代码：

```csharp
public partial class MainPage : UserControl
{
    public MainPage()
    {
        InitializeComponent();
        this.Loaded += new RoutedEventHandler(MainPage_Loaded);
    }

    void MainPage_Loaded(object sender, RoutedEventArgs e)
    {
        List<BookCategory> Library = new List<BookCategory>();

        BookCategory cat1 = new BookCategory() {
            CategoryName = "Silverlight",
            Books = new List<Book>() };
        cat1.Books.Add(new Book() { Title = "Beginning Silverlight 5" });
        cat1.Books.Add(new Book() { Title = "Pro Silverlight 5" });
        Library.Add(cat1);

        BookCategory cat2 = new BookCategory() {
            CategoryName = "ASP.NET",
            Books = new List<Book>() };
        cat2.Books.Add(new Book() { Title = "Pro ASP.NET 5" });
        Library.Add(cat2);
    }
}

public class BookCategory
{
    public string CategoryName { get; set; }
    public List<Book> Books { get; set; }
}

public class Book
{
    public string Title { get; set; }
}
```

6. 现在，您需要使用 `ItemTemplate` 定义标题项，使用 `ContentTemplate` 定义内容项。对于 `ItemTemplate`，只需定义一个 `TextBlock` 来显示 `BookCategory`。对于 `ContentTemplate`，定义一个包含 `TextBlock` 列表的 `ListBox` 控件。

[www.it-ebooks.info](http://www.it-ebooks.info/)



每个都显示一个书籍标题。切换回 Visual Studio 中的 XAML 视图，并添加以下代码：

```
<toolkit:Accordion
    Name="BookList"
    Margin="10"
    Width="200">
    <toolkit:Accordion.ContentTemplate>
        <DataTemplate>
            <ListBox ItemsSource="{Binding Books}" BorderThickness="0">
                <ListBox.ItemTemplate>
                    <DataTemplate>
                        <TextBlock FontWeight="Bold" Text="{Binding Title}" />
                    </DataTemplate>
                </ListBox.ItemTemplate>
            </ListBox>
        </DataTemplate>
    </toolkit:Accordion.ContentTemplate>
    <toolkit:Accordion.ItemTemplate>
        <DataTemplate>
            <TextBlock Text="{Binding CategoryName}" />
        </DataTemplate>
    </toolkit:Accordion.ItemTemplate>
</toolkit:Accordion>
```

7. 接下来，你需要将 Library 数据源绑定到 Accordion 控件：

```
void MainPage_Loaded(object sender, RoutedEventArgs e)
{
    List<BookCategory> Library = new List<BookCategory>();
    BookCategory cat1 = new BookCategory() {
        CategoryName = "Silverlight",
        Books = new List<Book>() };
    cat1.Books.Add(new Book() { Title = "Beginning Silverlight 4" });
    cat1.Books.Add(new Book() { Title = "Pro Silverlight 4" });
    Library.Add(cat1);
    BookCategory cat2 = new BookCategory() {
        CategoryName = "ASP.NET",
        Books = new List<Book>() };
    cat2.Books.Add(new Book() { Title = "Pro ASP.NET 4" }) ;
    Library.Add(cat2);
    this.BookList.ItemsSource = Library;
}
```

8. 按 `F5` 运行解决方案。如果一切顺利，你应该会看到 Accordion 显示出来。如果你点击 ASP.NET，Silverlight 部分将折叠并隐藏这些书籍，而 ASP.NET 部分将展开并显示其书籍，如图 6-6 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00034.jpeg)

第 6 章  SILVERLIGHT TOOLKIT

**图 6-6.** 在 Accordion 示例中更改标题

## AutoCompleteBox

`AutoCompleteBox` 是另一个成熟版的工具包控件，现在可通过 Silverlight SDK 获得。它的功能对用户来说并不新鲜，因为自动完成文本框已经存在多年。当你在文本框中开始输入时，匹配你输入内容的项目会显示在下方。

你可以从列表中选择一个项目，而不必自己完成输入。由于 `AutoCompleteBox` 包含在 SDK 中，因此需要引用 SDK 命名空间才能访问该控件：

在 XAML 中定义 `AutoCompleteBox` 与定义其他控件（如按钮）没有区别：

```
<sdk:AutoCompleteBox Name="FavoriteColor" Width="200" Height="25" />
```

在后台代码中，你可以通过将集合绑定到 `ItemsSource` 属性，轻松添加用户输入时显示的项目。例如，你可以绑定到一个包含颜色的简单字符串数组。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00242.jpeg)

第 6 章  SILVERLIGHT TOOLKIT

```
public MainPage()
{
    InitializeComponent();
    this.FavoriteColor.ItemsSource = new string[]
    {
        "aqua", "azure", "beige", "black", "blue", "brown", "cyan",
        "gold", "gray", "ivory", "lime", "magenta", "maroon", "navy",
        "olive", "orange", "pink", "purple", "red", "tan", "teal",
        "violet", "wheat", "white", "yellow"
    };
}
```

当此控件显示并且用户开始在文本框中输入时，与输入文本匹配的颜色会显示在下方列表中，如图 6-7 所示。

**图 6-7.** 一个 AutoCompleteBox

你可能还注意到，许多自动完成文本框会在你输入时自动为你完成文本。你需要启用此功能，因为它默认未设置。这可以通过将属性 `IsTextCompletionEnabled` 设置为 `True` 来完成：

```
<sdk:AutoCompleteBox
    Name="FavoriteColor"
    Width="200" Height="35"
    FontSize="18"
    IsTextCompletionEnabled="True" />
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00175.jpeg)

第 6 章  SILVERLIGHT TOOLKIT

一旦设置了此属性，你将看到文本在你输入时自动完成，如图 6-8 所示。

**图 6-8.** 将 `IsTextCompletionEnabled` 设置为 `True` 的 AutoCompleteBox

## TabControl



`TabControl`提供了一种将应用程序的用户界面分隔到不同选项卡的方式。使用该控件非常直接——只需为每个选项卡创建一个`TabItem`，并在`TabItem`标签内定义选项卡的内容。仅此而已。考虑以下示例：

```
<Grid x:Name="LayoutRoot" Background="White">
    <sdk:TabControl Height="100" Width="200">
        <sdk:TabItem Header="Tab #1">
            <TextBlock Text="Content for Tab #1" />
        </sdk:TabItem>
        <sdk:TabItem Header="Tab #2">
            <TextBlock Text="Content for Tab #2" />
        </sdk:TabItem>
    </sdk:TabControl>
</Grid>
```

此代码创建了两个选项卡，并为每个选项卡显示一个`TextBlock`，如图 6-9 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00080.jpeg)

**图 6-9.** `TabControl`示例

### ViewBox

`ViewBox`是一个最初通过工具包提供、现已成为标准 Silverlight 控件库一部分的控件。因此，你无需定义任何额外的命名空间引用。放置在`ViewBox`内的任何内容都会自动调整大小以填充整个`ViewBox`。如果你希望自动按所需方式在`ViewBox`内定位元素，这非常理想。当需要改变项目大小时，无需单独调整每个项目，只需更改`ViewBox`的大小，所有项目便会自动调整大小以适应。快速示例如下：创建一个带有下方文本的图标，如图 6-10 所示。

```
<StackPanel>
    <Image Width="175" Source="cherry.jpg" />
    <TextBlock Text="Cherry" FontSize="30"
               HorizontalAlignment="Center" />
</StackPanel>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00011.jpeg)

**图 6-10.** 带有文本标签的图标

如果不使用`ViewBox`来调整这两个项目的大小，你需要分别更改每个项目的大小。然而，通过将两个项目都放入`ViewBox`，你只需调整`ViewBox`的大小即可。为了演示这一点，将相同的图标和文本源放入三个不同大小的`ViewBox`控件中：

```
<StackPanel Orientation="Horizontal" HorizontalAlignment="Center">
    <Viewbox Width="40" Margin="5">
        <StackPanel>
            <Image Width="175" Source="cherry.jpg" />
            <TextBlock Text="Cherry" FontSize="30"
                       HorizontalAlignment="Center" />
        </StackPanel>
    </Viewbox>
    <Viewbox Width="100" Margin="5">
        <StackPanel>
            <Image Width="175" Source="cherry.jpg" />
            <TextBlock Text="Cherry" FontSize="30"
                       HorizontalAlignment="Center" />
        </StackPanel>
    </Viewbox>
    <Viewbox Width="200" Margin="5">
        <StackPanel>
            <Image Width="175" Source="cherry.jpg" />
            <TextBlock Text="Cherry" FontSize="30"
                       HorizontalAlignment="Center" />
        </StackPanel>
    </Viewbox>
</StackPanel>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00275.jpeg)

结果如图 6-11 所示。可以看到，图标和文本会调整大小以适应每个`ViewBox`，并且比例和位置保持不变。

**图 6-11.** 三个`ViewBox`控件中的图标和文本标签

### 模态窗口

Silverlight 工具包中的另一个功能是模态子窗口。它提供了弹出一个窗口的功能，该窗口会禁用应用程序的其他部分，直到窗口关闭——这在 Windows 桌面开发中非常常见。Silverlight 模态窗口的视觉外观和内容由 XAML 定义，就像 Silverlight 中的其他所有内容一样，这给了你很大的控制权。

**重构子窗口**

默认情况下，`ChildWindow`只能作为模态对话框运行，这意味着它在打开时必须禁用应用程序的内容。然而，有时你可能更希望子窗口的行为像标准窗口一样。好消息是！`ChildWindow`是从 CodePlex 上的 Silverlight 工具包项目开发而来的，因此你可以根据 Ms-PL 许可证访问整个源代码。你可以从[`silverlight.codeplex.com`](http://silverlight.codeplex.com)下载源代码并进行任何修改。



# 第 6 章 — SILVERLIGHT 工具包

`您可能希望进行的修改，包括将子窗口重构为不仅可作为模态对话框运行，还可作为标准的浮动可拖拽窗口。`

[www.it-ebooks.info](http://www.it-ebooks.info/)

要显示一个模态对话框，我们创建一个窗口实例并调用其 `Show()` 方法。`Show()` 方法是一个异步调用，它会立即返回，因此你无法通过此方法获取对话框的结果。相反，你需要处理窗口的 `Closed` 事件，并在其中检查 `DialogResult`：

```
Confirm confirmDlg = new Confirm();

confirmDlg.Closed += new EventHandler(confirmDlg_Closed);

confirmDlg.Show();

void confirmDlg_Closed(object sender, EventArgs e)
{
    Confirm confirmDlg = (Confirm)sender;
    if (confirmDlg.DialogResult == true)
    {
        // 用户点击了“确定”
    }
    else if (confirmDlg.DialogResult == false)
    {
        // 用户点击了“取消”
    }
}
```

请注意，`DialogResult` 并非标准的 `Boolean` 类型；它是一个可为 null 的 `Boolean`。因此，它有三种可能的值：`true`、`false` 和 `null`。在 C# 中，可为 null 的 `Boolean` 使用语法 `bool?` 来指定。

```
void confirmDlg_Closed(object sender, EventArgs e)
{
    Confirm confirmDlg = (Confirm)sender;
    bool? Result = confirmDlg.DialogResult;
}
```

除了从 `Child Window` 获取简单的 `true`/`false`/`null` 响应之外，你还可以实现自己的属性，以便从对话框传递数据。要检索这些属性值，在 `Closed()` 事件处理程序中，将 `sender` 对象强制转换为子窗口的类型，然后直接访问该属性：

```
void confirmDlg_Closed(object sender, EventArgs e)
{
    Confirm confirmDlg = (Confirm)sender;
    string myPropValue = confirmDlg.MyProperty;
}
```

让我们快速演练一下，看看如何在 Silverlight 中创建一个模态弹出窗口。

## 动手试一试：使用模态子窗口

在本练习中，你将创建一个简单的注册表单，用于接收名字和姓氏。当有人按下注册按钮时，将出现一个模态窗口，其中包含用户必须同意才能继续的条款和条件通知。你不会完整编写注册表单的代码；只需将结果发送到 `TextBlock`，以便了解发生了什么。让我们开始吧。

1. 在 Visual Studio 2010 中创建一个名为 `ModalWindow` 的新 Silverlight 应用程序。允许 Visual Studio 创建一个 Web 应用程序项目来托管该应用程序。

[www.it-ebooks.info](http://www.it-ebooks.info/)

2. 在 `MainPage.xaml` 文件中，将根 `Grid` 划分为五行两列。前四行的高度应为 40 像素，第五行占据应用程序的剩余空间。第一列的宽度应为 150 像素，第二列占据应用程序的剩余空间。此外，将 `UserControl` 的 `d:DesignWidth` 更改为 600。

```
<UserControl x:Class="ModalWindow.MainPage"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="600">
    <Grid x:Name="LayoutRoot" Background="White">
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="150" />
            <ColumnDefinition Width="*" />
        </Grid.ColumnDefinitions>
        <Grid.RowDefinitions>
            <RowDefinition Height="40" />
            <RowDefinition Height="40" />
            <RowDefinition Height="40" />
            <RowDefinition Height="40" />
            <RowDefinition Height="40" />
        </Grid.RowDefinitions>
    </Grid>
</UserControl>
```

3. 在第一行中，添加一个 `TextBlock` 作为标题，其 `Text` 为“Register for a new Account”，并跨越两列。在第二行中，在第一列添加一个 `TextBlock`，其 `Text` 为“First Name”，并在第二列添加一个 `TextBox`。添加一些 `Margin` 和 `Padding` 以改善外观。

```
<Grid x:Name="LayoutRoot" Background="White">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="150" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition Height="40" />
        <RowDefinition Height="40" />
        <RowDefinition Height="40" />
        <RowDefinition Height="40" />
        <RowDefinition Height="40" />
    </Grid.RowDefinitions>
    <TextBlock Text="Register for a New Account"
               FontSize="20"
               FontWeight="Bold"
```



`Margin="5"`

[www.it-ebooks.info](http://www.it-ebooks.info/)

# 第 6 章  SILVERLIGHT TOOLKIT

`Grid.ColumnSpan="2" />`

```
<TextBlock Padding="5"
Margin="5"
Text="First Name"
FontSize="12"
Grid.Row="1" />
<TextBox Padding="5"
Margin="5"
FontSize="12"
Grid.Column="1"
Grid.Row="1" />
</Grid>
```

4. 在第三行中，在第一列添加另一个`TextBlock`，其`Text`属性设为"Last Name"，并在第二列添加一个`TextBox`。添加一些`Margin`和`Padding`以改善外观。在第四行中，在第二列添加一个`Button`，其`Text`属性设为"Register"。最后，在第五行中，在第二列添加一个`TextBlock`，其`Text`属性设为空白。将该`TextBlock`命名为"Result"。你的 XAML 应类似于以下代码，结果如图 6-12 所示：

```
<Grid x:Name="LayoutRoot" Background="White">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="150" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition Height="40" />
        <RowDefinition Height="40" />
        <RowDefinition Height="40" />
        <RowDefinition Height="40" />
        <RowDefinition Height="40" />
    </Grid.RowDefinitions>
    <TextBlock Text="Register for a New Account"
               FontSize="20"
               FontWeight="Bold"
               Margin="5"
               Grid.ColumnSpan="2" />
    <TextBlock Padding="5"
               Margin="5"
               Text="First Name"
               FontSize="12"
               Grid.Row="1" />
    <TextBox Padding="5"
             Margin="5"
             FontSize="12"
             Grid.Column="1"
             Grid.Row="1" />
    <TextBlock Padding="5"
               Margin="5"
               Text="Last Name"
               FontSize="12"
               Grid.Row="2" />
    <TextBox Padding="5"
             Margin="5"
             FontSize="12"
             Grid.Column="1"
             Grid.Row="2" />
    <Button Content="Register"
            Padding="5"
            Margin="5"
            FontSize="12"
            Grid.Column="1"
            Grid.Row="3"
            Click="Button_Click" />
    <TextBlock Text=""
               FontSize="14"
               FontWeight="Bold"
               Grid.Column="1"
               Grid.Row="4"
               Margin="5"
               Name="Result" />
</Grid>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00119.jpeg)

**图 6-12.** 完成 XAML 布局后的模态窗口示例

5. 现在主窗体布局已完成，将注意力转向子窗口。要向项目添加子窗口，请右键单击 Silverlight 项目（`ModalWindow`），然后选择**添加 ➤ 新建项**。在**添加新项**对话框中，选择**Silverlight 子窗口**，并将窗口命名为`Confirm.xaml`，如图 6-13 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00037.jpeg)

**图 6-13.** 添加 Silverlight 子窗口

6. 当子窗口添加到项目后，默认会包含以下 XAML：

```
<controls:ChildWindow x:Class="ChildWindow.Confirm"
                      xmlns:controls="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls"
                      Width="400" Height="300"
                      Title="Confirm">
    <Grid x:Name="LayoutRoot" Margin="2">
        <Grid.RowDefinitions>
            <RowDefinition />
            <RowDefinition Height="Auto" />
        </Grid.RowDefinitions>
        <Button
            x:Name="CancelButton"
            Content="Cancel"
            Click="CancelButton_Click"
            Width="75"
            Height="23"
            HorizontalAlignment="Right"
            Margin="0,12,0,0"
            Grid.Row="1" />
        <Button
            x:Name="OKButton"
            Content="OK"
            Click="OKButton_Click"
            Width="75"
            Height="23"
            HorizontalAlignment="Right"
            Margin="0,12,79,0"
            Grid.Row="1" />
    </Grid>
</controls:ChildWindow>
```

7. 注意，已经为你添加了两个按钮：一个用于取消，一个用于确定。如果你查看窗口的后台代码，还会发现已经存在一些代码：

```
namespace ModalWindow
{
    public partial class Confirm : ChildWindow
    {
        public Confirm()
        {
            InitializeComponent();
        }

        private void OKButton_Click(object sender, RoutedEventArgs e)
        {
            this.DialogResult = true;
        }

        private void CancelButton_Click(object sender, RoutedEventArgs e)
        {
            this.DialogResult = false;
        }
    }
}
```

8. 两个事件处理程序（每个按钮对应一个）已经连接好，但请注意，代码只是设置了窗口的`DialogResult`属性。在属性设置器中，它会自动设置响应并执行对话框的`Close()`方法，因此这就是你需要的全部代码。



9. 现在，暂时保持子窗口不变，但你需要从 Silverlight 应用程序中调用它。打开 `MainPage.xaml.cs` 代码隐藏文件。添加 `Button_Click` 事件以及创建子窗口实例并执行 `Show()` 方法的代码：

```
private void Button_Click(object sender, RoutedEventArgs e)
{
    Confirm confirmDlg = new Confirm();
    confirmDlg.Show();
}
```

10. 现在运行应用程序，并点击“注册”按钮。你会看到子窗口出现，如图 6-14 所示。你可以拖动窗口，但请注意应用程序的主用户界面将无法访问。点击“确定”或“取消”，你会发现子窗口关闭，应用程序的用户界面重新恢复功能。

**图 6-14.** 默认的子窗口

11. 非常酷，但我们不要止步于此。让我们修改子窗口，通过编辑窗口的 XAML 来展示其内容可以按任意方式自定义。为此，在 XAML 设计模式下打开 `Confirm.xaml` 文件。将窗口的标题改为“条款和条件”。我们还将窗口的高度改为 200 像素，并将两个按钮的文本分别改为“我接受”和“我不接受”。由于更改了文本，你还必须调整按钮的宽度和边距。（请注意，你也可以轻松地将这两个按钮放在一个水平的 `StackPanel` 中，而不是使用边距来间隔它们。）最后，在根 `Grid` 的第一行添加两个 `TextBlock` 控件作为标题，并在其下方添加一个用于显示条款和条件文本的控件。更新后的 XAML 现在应类似于以下内容：

```
<Grid x:Name="LayoutRoot" Margin="2">
    <Grid.RowDefinitions>
        <RowDefinition />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <StackPanel>
        <TextBlock
            Text="请接受条款和条件以继续"
            FontWeight="Bold"
            FontSize="12" />
        <TextBlock
            Text="以下是条款和条件..." />
    </StackPanel>
    <Button
        x:Name="CancelButton"
        Content="我不接受" Click="CancelButton_Click"
        Width="125"
        Height="23" HorizontalAlignment="Right"
        Margin="0,12,0,0" Grid.Row="1" />
    <Button
        x:Name="OKButton"
        Content="我接受" Click="OKButton_Click"
        Width="100"
        Height="23" HorizontalAlignment="Right"
        Margin="0,12,134,0" Grid.Row="1" />
</Grid>
```

12. 继续运行应用程序，然后点击“注册”按钮打开子窗口。注意内容变化已生效，如图 6-15 所示。请记住，这些窗口控件的内容完全可以通过 XAML 进行自定义。你可以添加任意想要的控件和布局。

**图 6-15.** 修改后的子窗口

13. 现在让我们添加代码以从对话框中检索结果。打开 `MainPage.xaml.cs` 文件，在 `Button_Click` 事件处理程序中，为子窗口的 `Closed()` 事件连接另一个事件处理程序。在这个新的事件处理程序中，你需要获取子窗口的实例，该实例通过 `sender` 对象传递给处理程序。一旦获得窗口实例，你就可以检索 `DialogResult` 属性，该属性将包含 `true`、`false` 或 `null`。

```
public partial class MainPage : UserControl
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void Button_Click(object sender, RoutedEventArgs e)
    {
        Confirm confirmDlg = new Confirm();
        confirmDlg.Closed += new EventHandler(confirmDlg_Closed);
        confirmDlg.Show();
    }

    void confirmDlg_Closed(object sender, EventArgs e)
    {
        Confirm confirmDlg = (Confirm)sender;
        if (confirmDlg.DialogResult == true)
        {
            this.Result.Text = "条款和条件已接受";
        }
        else if (confirmDlg.DialogResult == false)
        {
            this.Result.Text = "条款和条件未接受";
        }
    }
}
```

14. 运行应用程序。点击“注册”按钮显示子窗口，然后按下子窗口中的“我接受”按钮。你会看到 `Result` `TextBlock` 更新为显示“条款和条件已接受”，如图 6-16 所示。

**图 6-16.** 从子窗口检索 `DialogResult`

## 总结

在本章中，我们了解了 Silverlight Toolkit，这是一个优秀的资源，提供了许多 Silverlight 开发人员可以使用的丰富控件。更棒的是，该工具包提供了完整的源代码，因此开发人员可以扩展控件并根据特定需求进行修改。在下一章中，我们将探讨 Silverlight 中的数据访问和网络功能。

## 第 7 章：数据访问与网络功能

Silverlight 应用程序中的数据访问方式与传统应用程序不同。你需要了解其工作原理和限制。在本章中，你将了解数据访问的不同之处，然后探讨在 Silverlight 应用程序中访问数据的机制。

### Silverlight 应用程序中的数据访问

如第 1 章所述，富互联网应用程序（RIA）弥合了基于 Windows 的智能客户端与基于 Web 的应用程序之间的差距。当迁移到这种环境时，数据访问和网络功能可能会令人困惑。

在基于 Windows 的智能客户端中，应用程序可以随时访问数据库。它可以创建与数据库的连接，维护与数据库的状态，并保持连接。

另一方面，Web 应用程序被称为*伪对话*环境，这在很大程度上是一个完全无状态且断开连接的环境。当客户端向 Web 服务器发出请求时，Web 服务器处理该请求并向客户端返回响应。发送响应后，客户端与服务器之间的连接断开，服务器继续处理下一个客户端请求。两者之间不维护任何连接或状态。

在 Silverlight 应用程序中，还有一层额外的复杂性。应用程序在客户端计算机上运行。然而，由于它托管在 Web 浏览器中，它仍然是一个断开连接的环境。不存在为每个请求回发或创建到服务器的往返以进行数据处理的概念。因此，数据访问仅限于少数几种选项。

此外，Silverlight 应用程序受到许多安全限制，以保护用户免受应用程序对其计算机过度控制的影响。例如，Silverlight 应用程序只能访问独立的存储空间来存储其断开连接的数据。它完全无法访问其*沙箱*之外的客户端硬盘。Silverlight 的独立存储将在第 9 章中更详细地讨论。

在 Silverlight 应用程序中访问数据有哪些选项？以下是可用的主要机制：

- 从 Silverlight 应用程序访问数据的最常见机制是通过 Web 服务，通常是 Windows Communication Foundation（WCF）服务。
- Silverlight 应用程序可以使用 ADO.NET 数据服务访问数据，该服务通过 URI 语法提供对数据的访问。
- Silverlight 还内置了对套接字的支持，允许应用程序通过 TCP 套接字直接连接到服务器。
- Silverlight 开箱即用地支持 JavaScript 对象表示法（JSON），以及 RSS 2.0 和 Atom 1.0 联合订阅源格式。



# 通过 Web 服务访问数据

在这些机制中，我将深入探讨如何从 Silverlight 访问 WCF 服务，然后简要介绍如何使用套接字。有关访问其他数据服务的示例和更多信息，请参阅 Matthew MacDonald 所著的 *Pro Silverlight 5 in C#*（Apress，2012 年）。

Silverlight 应用程序访问数据的方式之一是通过 Web 服务。这些服务可以是 ASP.NET Web 服务（ASMX）、Windows Communication Foundation（WCF）服务或表述性状态转移（REST）服务。在此，你将重点学习如何使用 WCF 服务，这是通过 Web 服务在 Silverlight 应用程序中访问数据的首选方式。

## 动手试一试：通过 WCF 服务访问数据

为了演示如何从 WCF 服务访问数据，你将构建与第 5 章中相同的应用程序，以试用 `DataGrid`。（有关本练习中涉及 `DataGrid` 的任何部分的更多信息，请参阅第 5 章。）不同之处在于，该应用程序将通过 Web 服务获取数据。

你或许还记得，这个应用程序显示了扑克中常见的起手牌以及这些起手牌的昵称。用户界面将包含三列：第一列显示手牌中两张牌的图像，第二列显示昵称，第三列包含关于该手牌的备注。完成的应用程序如图 7-1 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00267.jpeg)

**图 7-1.** *扑克起手牌应用程序*

1. 在 Visual Studio 2010 中创建一个新的 Silverlight 应用程序。将应用程序命名为 `WCFService`，并允许 Visual Studio 创建一个名为 `WCFService.Web` 的 Web 应用程序项目来托管你的应用程序。

2. 右键单击 `WCFService.Web` 项目，然后选择 **添加 ➤ 新建项**。使用类图模板创建一个新类（如第 2 章所示），或者创建一个新的空代码文件。将新类命名为 `StartingHands.cs`，如图 7-2 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00013.jpeg)

**图 7-2.** *将 `StartingHands.cs` 类添加到项目中*

3. 现在你需要实现 `StartingHands.cs` 类。它与第 5 章 `DataGrid` 示例中使用的类非常相似。为了节省输入时间，你可以从该项目中复制代码。如下面代码中粗体所示，唯一的区别是命名空间和 `GetHands()` 方法的返回类型。它不再使用 `ObservableCollection`，而是返回一个简单的 `List<StartingHands>`。

> **注意** 在实际示例中，`StartingHands.cs` 类会执行诸如从 SQL Server 数据库检索数据并对数据执行某些业务逻辑规则等操作。为简单起见，本示例仅返回一个静态集合。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace WCFService.Web
{
    public class StartingHands
    {
        public string Nickname { get; set; }
        public string Notes { get; set; }
        public string Card1 { get; set; }
        public string Card2 { get; set; }

        public static List<StartingHands> GetHands()
        {
            List<StartingHands> hands = new List<StartingHands>();

            hands.Add(
                new StartingHands()
                {
                    Nickname = "Big Slick",
                    Notes = "Also referred to as Anna Kournikova.",
                    Card1 = "As",
                    Card2 = "Ks"
                });

            hands.Add(
                new StartingHands()
                {
                    Nickname = "Pocket Rockets",
                    Notes = "Also referred to as Bullets.",
                    Card1 = "As",
                    Card2 = "Ad"
                });

            hands.Add(
                new StartingHands()
                {
                    Nickname = "Blackjack",
                    Notes = "The casino game blackjack.",
                    Card1 = "As",
                    Card2 = "Js"
                });

            hands.Add(
                new StartingHands()
                {
                    Nickname = "Cowboys",
                    Notes = "Also referred to as King Kong",
                    Card1 = "Ks",
                    Card2 = "Kd"
                });

            hands.Add(
                new StartingHands()
                {
                    Nickname = "Doyle Brunson",
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00266.jpeg)


```csharp
Notes = "以扑克传奇 Doyle Brunson 命名",
Card1 = "Ts",
Card2 = "2s"
});
return hands;
}
```

4. 接下来，你需要添加一个 WCF 服务，该服务将调用 `StartingHands.GetHands()` 方法。右键单击 `WCFService.Web` 项目，然后选择 **添加 ➤ 新建项**。在 **添加新项** 对话框中，选择名为“支持 Silverlight 的 WCF 服务”的模板，并将其命名为 `StartingHandService.svc`，如图 7-3 所示。然后点击 **添加** 按钮。

**图 7-3.** 添加支持 Silverlight 的 WCF 服务

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 7 章 — 数据访问与网络

5. 这会将一个名为 `StartingHandService.svc` 的服务添加到项目中，并附带一个名为 `StartingHandService.svc.cs` 的代码隐藏文件。查看该代码隐藏文件。你会看到 Visual Studio 已经创建了基础的 WCF 服务，包括一个名为 `DoWork()` 的示例方法，如下所示：

```csharp
namespace WCFService.Web
{
    [ServiceContract(Namespace = "")]
    [SilverlightFaultBehavior]
    [AspNetCompatibilityRequirements(
        RequirementsMode = AspNetCompatibilityRequirementsMode.Allowed)]
    public class StartingHandService
    {
        [OperationContract]
        public void DoWork()
        {
            // 在此处添加你的操作实现
            return;
        }

        // 在此处添加更多操作，并用 [OperationContract] 标记它们
    }
}
```

6. 将 `DoWork()` 方法替换为返回 `List<StartingHands>` 集合的 `GetHands()` 方法，如下所示：

```csharp
namespace WCFService.Web
{
    [ServiceContract(Namespace = "")]
    [AspNetCompatibilityRequirements(RequirementsMode =
        AspNetCompatibilityRequirementsMode.Allowed)]
    public class StartingHandService
    {
        [OperationContract]
        public List<StartingHands> GetHands() {
            return StartingHands.GetHands();
        }

        // 在此处添加更多操作，并用
        // [OperationContract] 标记它们
    }
}
```

此方法仅返回调用 `StartingHands.GetHands()` 方法的结果。请注意，你需要为 `System.Collections.Generic` 添加一条 `using` 语句。

7. 现在你已经有了一个支持 Silverlight 的 WCF 服务，你需要在 Silverlight 项目中添加一个引用，以便你的 Silverlight 应用程序能够访问该服务。为此，在 **解决方案资源管理器** 中右键单击 `WCFService` 项目中的 **引用**，然后选择 **添加服务引用**，如图 7-4 所示。这将打开 **添加服务引用** 对话框。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00066.jpeg)

第 7 章 — 数据访问与网络

**图 7-4.** 选择添加服务引用

8. 在 **添加服务引用** 对话框中，点击 **发现** 按钮，如图 7-5 所示。

9. Visual Studio 将找到 `StartingHandService.svc` 并填充 **添加服务引用** 对话框中的 **服务** 列表。请注意，你可能需要先生成解决方案，Visual Studio 才能找到你的服务。展开 `StartingHandService.svc` 节点以显示 `StartingHandService`。点击 `StartingHandService` 以在 **操作** 列表中看到 `GetHands()` Web 方法，如图 7-6 所示。在 **命名空间** 字段中输入 `StartingHandServiceReference`，然后点击 **确定** 继续。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00172.jpeg)

第 7 章 — 数据访问与网络

**图 7-5.** 在解决方案中查找服务

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00078.jpeg)

第 7 章 — 数据访问与网络

**图 7-6.** 为 `StartingHandService` 添加服务引用

10. 通过从主菜单中选择 **视图 ➤ 对象浏览器** 打开 Visual Studio **对象浏览器**。导航到 `WCFService` 条目，并展开树。你将在项目下找到 `WCFService.StartingHandServiceReference`。在其中，你将看到一个名为 `StartingHandServiceClient` 的对象。选择此对象以检查它，如图 7-7 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00270.jpeg)

第 7 章 — 数据访问与网络

**图 7-7.** `StartingHandService` 的对象浏览器

11. 查看 **对象浏览器** 右侧列出的成员。其中添加了许多项，但请特别注意名为


`GetHandsAsync()`方法和名为`GetHandsCompleted`的事件。你需要同时使用这两者，以便从 Silverlight 调用你的 Web 服务。

12. 现在，是时候创建 Silverlight 应用程序的 UI 了。在 Visual Studio 中打开`MainPage.xaml`文件。将光标放在根`Grid`内，然后双击工具箱中的`DataGrid`控件。添加`DataGrid`后，在设计器中右键单击它，选择“重置布局” ➤ “全部”。这将添加以下 XAML：

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <sdk:DataGrid AutoGenerateColumns="False" Name="dataGrid1" />
</Grid>
```

13. 将`DataGrid`重命名为`grdData`，并将`Margin`属性设置为`15`。接下来，添加以下列定义，这些定义来自第 5 章之前的`DataGrid`练习。`DataGrid`包含三列：一个包含手中两张牌的模板列，以及两个分别包含手牌昵称和备注的文本列。

```xml
<sdk:DataGrid AutoGenerateColumns="False" Name="grdData" Margin="15">
    <sdk:DataGrid.Columns>
        <sdk:DataGridTemplateColumn Header="Hand">
            <sdk:DataGridTemplateColumn.CellTemplate>
                <DataTemplate>
                    <Grid>
                        <Grid.ColumnDefinitions>
                            <ColumnDefinition />
                            <ColumnDefinition />
                        </Grid.ColumnDefinitions>
                        <Border
                            Margin="2" CornerRadius="4"
                            BorderBrush="Black"
                            BorderThickness="1" />
                        <Rectangle
                            Margin="4" Fill="White"
                            Grid.Column="0" />
                        <Border
                            Margin="2" CornerRadius="4"
                            BorderBrush="Black"
                            BorderThickness="1"
                            Grid.Column="1" />
                        <Rectangle
                            Margin="4" Fill="White"
                            Grid.Column="1" />
                        <TextBlock
                            Text="{Binding Card1}"
                            HorizontalAlignment="Center"
                            VerticalAlignment="Center"
                            Grid.Column="0" />
                        <TextBlock
                            Text="{Binding Card2}"
                            HorizontalAlignment="Center"
                            VerticalAlignment="Center"
                            Grid.Column="1" />
                    </Grid>
                </DataTemplate>
            </sdk:DataGridTemplateColumn.CellTemplate>
        </sdk:DataGridTemplateColumn>
        <sdk:DataGridTextColumn
            Header="Nickname"
            Binding="{Binding Nickname}" />
        <sdk:DataGridTextColumn
            Header="Notes"
            Binding="{Binding Notes}" />
    </sdk:DataGrid.Columns>
</sdk:DataGrid>
```

14. 保存`MainPage.xaml`文件，并导航到应用程序的代码隐藏文件`MainPage.xaml.cs`。为页面连接`Loaded`事件处理程序，如下所示：

```csharp
public partial class MainPage : UserControl
{
    public MainPage()
    {
        InitializeComponent();
        this.Loaded += new RoutedEventHandler(Page_Loaded);
    }

    void Page_Loaded(object sender, RoutedEventArgs e)
    {
        throw new NotImplementedException();
    }
}
```

15. 接下来，你需要调用 WCF 服务。在 Silverlight 中，Web 服务只能异步调用，这样浏览器的执行不会被事务阻塞。为此，你需要获取服务引用（通常称为 *Web 服务代理类*）`StartingHandService`的实例，你之前已添加了该引用。然后，为服务的`GetHandsCompleted`事件连接一个事件处理程序，你已在对象浏览器（第 8 步）中检查过该事件。当服务完成执行时，将调用此事件处理程序。最后，执行`GetHandsAsync()`方法。

> **提示** 在实际场景中，由于 Web 服务调用的持续时间可能较长，你需要在调用服务时向用户显示进度条或动画。

16. 在`Page_Loaded`事件处理程序中，首先获取`StartingHandService`的实例。然后，在`GetHandsCompleted`事件处理程序中，将`DataGrid`的`ItemsSource`绑定到服务调用返回的结果，如下面的代码所示。请注意，通常你需要检查结果以确保 Web 服务调用成功，并在失败时相应地提醒用户。

```csharp
using WCFService.StartingHandServiceReference;
...
public partial class MainPage : UserControl
{
    public MainPage()
    {
        InitializeComponent();
        this.Loaded += new RoutedEventHandler(Page_Loaded);
    }
```


```csharp
void Page_Loaded(object sender, RoutedEventArgs e)
{
    StartingHandServiceClient service = new StartingHandServiceClient();
    service.GetHandsCompleted += new EventHandler<GetHandsCompletedEventArgs>(service_GetHandsCompleted);
    service.GetHandsAsync();
}

void service_GetHandsCompleted(object sender, GetHandsCompletedEventArgs e)
{
    this.grdData.ItemsSource = e.Result;
}
```

17. 测试你的应用程序。如果一切顺利，你应该会看到填充了数据的 `DataGrid`，如图 7-1 所示。

此示例演示了如何使用 Visual Studio 提供的支持 Silverlight 的 WCF 服务，让你的 Silverlight 应用程序能够远程访问数据。正如本章前面“Silverlight 应用程序中的数据访问”一节所述，这是 Silverlight 中最常用的数据访问方法之一。

## 从其他域访问服务

在前面的示例中，Web 服务与你的 Silverlight 应用程序位于同一个域中。如果你想调用位于不同域的服务，该怎么办？

如果你尝试在 Silverlight 中访问来自不同域的服务，你会发现它会失败。

这是因为，默认情况下，Silverlight 应用程序无法调用位于不同域的服务，除非服务主机允许这样做。Silverlight 通过查找目标域根目录下的两个文件之一来确定是否有权限访问某个域上的服务：`clientaccesspolicy.xml` 或 `crossdomain.xml`。

首先，Silverlight 会在域的根目录中查找名为 `clientaccesspolicy.xml` 的文件。这是 Silverlight 的客户端访问策略文件。如果你要发布自己的服务并希望 Silverlight 应用程序能够访问，那么你应该使用此文件，因为它为 Silverlight 应用程序的策略权限提供了最多的选项。以下是一个 `clientaccesspolicy.xml` 文件的示例：

```xml
<?xml version="1.0" encoding="utf-8"?>
<access-policy>
  <cross-domain-access>
    <policy>
      <allow-from http-request-headers="*">
        <domain uri="*"/>
      </allow-from>
      <grant-to>
        <resource path="/" include-subpaths="true"/>
      </grant-to>
    </policy>
  </cross-domain-access>
</access-policy>
```

重要的元素是 `<allow-from>` 和 `<grant-to>`。`<allow-from>` 元素定义了哪些域被允许访问 `<grant-to>` 元素中指定的资源。

如果 Silverlight 在你要访问服务的域的根目录中找不到 `clientaccesspolicy.xml` 文件，它就会在根目录中查找名为 `crossdomain.xml` 的文件。这是用于为 Flash 应用程序提供跨域服务访问权限的 XML 策略文件，Silverlight 也支持此文件。以下是一个 `crossdomain.xml` 文件的示例：

```xml
<?xml version="1.0"?>
<!DOCTYPE cross-domain-policy
  [SYSTEM "http://www.macromedia.com/xml/dtds/cross-domain-policy.dtd">]>
<cross-domain-policy>
  <allow-http-request-headers-from domain="*" headers="*"/>
</cross-domain-policy>
```

再次强调，尽管 Silverlight 支持 `crossdomain.xml`，但对于 Silverlight 应用程序，使用 `clientaccesspolicy.xml` 是首选且最佳的做法。

## 通过套接字访问数据

在大多数情况下，你的 Silverlight 应用程序通过 Web 服务访问数据。然而，Silverlight 提供了另一种机制，虽然很少使用，但功能相当强大。这种机制就是套接字通信。在本节中，你将看到一个通过套接字和 TCP 与服务器通信的极大简化示例。这里的主要目的是让你初步了解如何在 Silverlight 中使用套接字，以便你对这个过程有一个基本的认识，并考虑是否要采用这种方法。如果是这样，你可以参考更高级的资源，例如 Matthew MacDonald 所著的 *Pro Silverlight 5 in C#*（Apress，2012 年）。


在本示例中，假设你有一个套接字服务器运行在 IP 地址 `192.168.1.100` 的 `4500` 端口上。该套接字服务器仅接收文本输入并对其进行处理。在 Silverlight 中，你需要连接到该套接字服务器，并从 `TextBox` 控件发送文本。

首先，你需要建立与套接字服务器的连接。为此，请创建一个用于 IP 版本 4（`AddressFamily.InterNetwork`）的 `System.Net.Sockets.Socket` 对象实例。其类型为 `Stream`，表示它将接受字节流，协议为 `TCP`。

```
Socket socket;

socket = new Socket(
    AddressFamily.InterNetwork,
    SocketType.Stream,
    ProtocolType.Tcp);
```

你需要执行套接字的 `ConnectAsync()` 方法，但首先必须创建一个 `SocketAsyncEventArgs` 实例以传递给该方法，使用类似以下的语句：

```
SocketAsyncEventArgs socketArgs = new SocketAsyncEventArgs()
{
    RemoteEndPoint = new IPEndPoint(
        IPAddress.Parse("192.168.1.100"),
        4500)
};
```

该语句将套接字连接的目标设置为 `192.168.1.100` 的 `4500` 端口。

此外，由于这是一个异步连接，你需要在连接建立时收到通知。要获取此通知，你需要挂接一个事件处理程序，该处理程序将在 `SocketAsyncEventArgs.Completed` 事件上触发。完成挂接后，只需调用 `ConnectAsync()` 方法，并将你的 `SocketAsyncEventArgs` 实例传递给它：

```
socketArgs.Completed += new
    EventHandler<SocketAsyncEventArgs>(socketArgs_Completed);

socket.ConnectAsync(socketArgs);
```

此事件处理程序的方法首先移除事件处理程序，然后检查来自套接字服务器的响应。如果成功，它将通过已建立的连接，从你的 `TextBox` 控件向套接字服务器发送一个字节流。

```
void socketArgs_Completed(object sender, SocketAsyncEventArgs e)
{
    e.Completed -= socketArgs_Completed;
    if (e.SocketError == SocketError.Success)
    {
        SocketAsyncEventArgs args = new SocketAsyncEventArgs();
        args.SetBuffer(bytes, 0, bytes.Length);
        args.Completed += new EventHandler<SocketAsyncEventArgs>(OnSendCompleted);
        socket.SendAsync(args);
    }
}
```

同样，由于对套接字的调用是异步的，你需要挂接另一个名为 `OnSendCompleted` 的事件处理程序，该处理程序会在你的 `SendAsync()` 方法完成时触发。此事件处理程序仅执行关闭套接字的操作：

```
void OnSendCompleted(object sender, SocketAsyncEventArgs e)
{
    socket.Close();
}
```

虽然这看起来相当简单，但客户端访问策略权限使其变得复杂。正如 Silverlight 应用程序只有在拥有适当的客户端访问策略权限时才能调用单独域上的 Web 服务一样，Silverlight 应用程序只有在服务器包含适当的客户端访问策略权限时才能调用套接字服务器。以下是套接字服务器的客户端访问策略示例：

```
<?xml version="1.0" encoding ="utf-8"?>
<access-policy>
    <cross-domain-access>
        <policy>
            <allow-from>
                <domain uri="*" />
            </allow-from>
            <grant-to>
                <socket-resource port="4500-4550" protocol="tcp" />
            </grant-to>
        </policy>
    </cross-domain-access>
</access-policy>
```

回想一下，当使用 Web 服务时，客户端访问策略包含在名为 `clientaccesspolicy.xml` 的文件中，该文件放置在域的根目录下。在套接字访问场景中，情况则更为复杂。

在 Silverlight 向应用程序请求的任何端口上的服务器发出套接字请求之前，它会先自行向服务器的 `943` 端口发出套接字请求，以请求策略文件。

因此，你的服务器必须设置一个套接字服务来监听 `943` 端口上的请求，并提供客户端访问策略的内容，以便 Silverlight 应用程序能够建立套接字连接。



在本章中，你重点学习了如何通过 WCF 服务从 Silverlight 应用程序中访问数据。我还讨论了从不同域和跨域策略文件访问数据的方法。此外，你还从较高层面了解了如何在 Silverlight 中使用套接字。

在下一章中，你将学习 Silverlight 的导航框架。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00204.jpeg)

## 第 8 章

## 导航框架

导航框架是 Silverlight 的一项功能，它允许开发者实现一种在 Silverlight 应用程序的不同页面间导航的方式，从而创造出类似于浏览网站不同页面的体验。该框架还允许开发者创建能与浏览器集成的历史记录，使用户能够通过浏览器的后退和前进按钮在历史记录中前后导航。

在本章中，你将探索 Silverlight 的导航框架，并尝试几个涉及该框架不同方面的示例。

### Frame 和 Page 对象

导航框架中包含的两个主要对象是 `Frame` 和 `Page` 对象。

（见图 8-1。）`Frame` 对象与 ASP.NET 母版页中的 `ContentPlaceHolder` 非常相似，它是用于加载不同视图到页面上的占位符。

***图 8-1.** Frame 和 Page 对象*

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00126.jpeg)

### 动手试一试：创建 Silverlight 导航应用程序

本练习演示了如何使用导航框架从头开始创建一个具有导航功能的 Silverlight 应用程序。在练习中，你将构建一个包含两个 `HyperlinkButton` 元素和一个 `Frame` 的简单应用程序。点击链接会将两个页面之一加载到 `Frame` 中。让我们开始吧：

1. 启动 Visual Studio 2010，然后从主菜单中选择 **文件** ➤ **新建** ➤ **项目**。

2. 在 **新建项目** 对话框中，选择 **Silverlight** 作为项目类型，并选择 **Silverlight 应用程序** 作为模板。将项目命名为 `NavAppFromScratch`，如图 8-2 所示。

***图 8-2.** 创建新的 Silverlight 应用程序*

3. 当 **新建 Silverlight 应用程序** 对话框出现时，选择默认选项，将 Silverlight 应用程序托管在一个名为 `NavAppFromScratch.Web` 的新 ASP.NET Web 应用程序中。点击 **确定** 继续。

4. 默认情况下，会创建并打开 `MainPage.xaml` 文件进行编辑。你将从此文件开始编辑。在 `Grid` 定义中，添加 `ShowGridLines="True"`，以便你能看到单元格的布局方式。稍后可以关闭此属性，使应用程序更简洁。

5. 接下来，你需要定义 `Grid` 单元格。你将简单地设置两行：一行用于链接，一行用于导航内容。

```
<Grid ShowGridLines="True" x:Name="LayoutRoot" Background="White">
    <Grid.RowDefinitions>
        <RowDefinition Height="30" />
        <RowDefinition></RowDefinition>
    </Grid.RowDefinitions>
</Grid>
```

6. 现在你已经有了两行，接下来要添加用于导航到不同视图的 `HyperlinkButton` 元素。你将在一个水平方向的 `StackPanel` 中完成此操作。对于 `Click` 属性，创建一个名为 `LinkClick` 的事件处理程序：

```
<Grid ShowGridLines="True" x:Name="LayoutRoot" Background="White">
    <Grid.RowDefinitions>
        <RowDefinition Height="30" />
        <RowDefinition></RowDefinition>
    </Grid.RowDefinitions>
    <StackPanel Orientation="Horizontal" HorizontalAlignment="Center">
        <HyperlinkButton Content="视图 1"
                         Click="LinkClick"
                         Padding="5" />
        <HyperlinkButton Content="视图 2"
                         Click="LinkClick"
                         Padding="5" />
    </StackPanel>
</Grid>
```

7. 下一步是在你的项目中添加对导航框架的支持。首先，右键单击 Silverlight 项目中的 **引用** 文件夹，选择 **添加引用**，添加对 `System.Windows.Controls.Navigation.dll` 的引用，如图 8-3 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)



# 第 8 章 — 导航框架

***图 8-3.** Silverlight 导航应用程序内容*

8. 当出现“添加引用”对话框时，请确保选中了“.NET”选项卡，然后浏览列表，直到找到 `System.Windows.Controls.Navigation`，如图 8-4 所示。选中该项，单击“确定”将该引用添加到项目中。

[www.it-ebooks.info](http://www.it-ebooks.info/)

***图 8-4.** Silverlight 导航应用程序引用*

9. 添加程序集后，您会看到它出现在“解决方案资源管理器”的 `References` 下，如图 8-5 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

***图 8-5.** 包含引用的 Silverlight 导航应用程序内容*

10. 现在您已向导航框架添加了引用，接下来需要将导航对象添加到应用程序中。首先，将 `System.Windows.Controls.Navigation` 的 XML 命名空间添加到 `UserControl` 定义中：

```xml
<UserControl x:Class="NavAppFromScratch.MainPage"
    xmlns:nav="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Navigation"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

```xml
<Grid x:Name="LayoutRoot" Background="White" ShowGridLines="True">
    <Grid.RowDefinitions>
        <RowDefinition Height="30" />
        <RowDefinition></RowDefinition>
    </Grid.RowDefinitions>
    <StackPanel Orientation="Horizontal" HorizontalAlignment="Center">
        <HyperlinkButton Content="视图 1"
            Click="LinkClick"
            Padding="5" />
        <HyperlinkButton Content="视图 2"
            Click="LinkClick"
            Padding="5" />
    </StackPanel>
</Grid>
</UserControl>
```

11. 现在，在根 `Grid` 的底部行中添加一个名为 `ContentFrame` 的 `Frame`。将 `HorizontalContentAlignment` 和 `VerticalContentAlignment` 设置为 `Stretch`，以便 `Frame` 占据整个 `Grid` 单元格。同时，为 `Frame` 设置 10 像素的 `Margin` 和 2 像素的 `BorderThickness`：

```xml
<Grid x:Name="LayoutRoot" Background="White" ShowGridLines="True">
    <Grid.RowDefinitions>
        <RowDefinition Height="30" />
        <RowDefinition></RowDefinition>
    </Grid.RowDefinitions>
    <StackPanel Orientation="Horizontal" HorizontalAlignment="Center">
        <HyperlinkButton Content="视图 1"
            Click="LinkClick"
            Tag="/View1.xaml"
            Padding="5" />
        <HyperlinkButton Content="视图 2"
            Click="LinkClick"
            Tag="/View2.xaml"
            Padding="5" />
    </StackPanel>
    <nav:Frame x:Name="ContentFrame"
        HorizontalContentAlignment="Stretch"
        VerticalContentAlignment="Stretch"
        Margin="10"
        Grid.Row="1"
        BorderThickness="2"
        BorderBrush="Black" />
</Grid>
```

12. 接下来，将不同的视图添加到项目中。右键单击 Silverlight 项目，然后选择 `添加` ➤ `新建项`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

***图 8-6.** 添加 Silverlight 页面*

13. 在“新建项”对话框中，选择 `Silverlight 页面` 模板，将页面命名为 `View1.xaml`，然后单击 `添加` 按钮。（见图 8-6。）

14. 添加 `View1.xaml` 后，重复步骤 12 和 13，添加另一个名为 `View2.xaml` 的 Silverlight 页面。

15. 在设计模式下打开 `View1.xaml`，并将以下 XAML 添加到根 `Grid` 中：

```xml
<Grid x:Name="LayoutRoot">
    <TextBlock Text="视图 1"
        FontSize="60"
        Foreground="Green"
        HorizontalAlignment="Center"
        VerticalAlignment="Center" />
</Grid>
```

16. 在设计模式下打开 `View2.xaml`，并将以下 XAML 添加到根 `Grid` 中：

[www.it-ebooks.info](http://www.it-ebooks.info/)

```xml
<Grid x:Name="LayoutRoot">
    <TextBlock Text="视图 2"
        FontSize="60"
        Foreground="Red"
        HorizontalAlignment="Center"
        VerticalAlignment="Center" />
</Grid>
```

17. 现在您已拥有包含 `Frame` 的主页面，以及将加载到 `Frame` 中的两个视图。接下来，您需要实际将视图加载到 `Frame` 中。这通过您在步骤 6 中添加的两个 `HyperlinkButtons` 的点击事件来完成。



虽然你可以通过两个点击事件处理程序轻松实现这一点，但实际上你会用一个处理程序来完成。将 `HyperlinkButton` 的 `Tag` 属性设置为页面视图源文件。然后，点击事件处理程序就能从 `Tag` 中检索源文件：

```
<StackPanel Orientation="Horizontal" HorizontalAlignment="Center">
    <HyperlinkButton Content="视图 1"
                     Click="LinkClick"
                     Tag="/View1.xaml"
                     Padding="5" />
    <HyperlinkButton Content="视图 2"
                     Click="LinkClick"
                     Tag="/View2.xaml"
                     Padding="5" />
</StackPanel>
```

18. 右键单击 `Click` 属性中的 `LinkClick`，然后选择**导航到事件处理程序**来创建 `LinkClick` 事件处理程序。在事件中，添加以下代码以检索视图的源文件：

```
private void LinkClick(object sender, RoutedEventArgs e)
{
    HyperlinkButton button = (HyperlinkButton)sender;
    string viewSource = button.Tag.ToString();
}
```

19. 现在你已经有了视图的源文件，可以使用 `Frame` 的 `Navigate` 方法导航到相应的视图：

```
private void LinkClick(object sender, RoutedEventArgs e)
{
    HyperlinkButton button = (HyperlinkButton)sender;
    string viewSource = button.Tag.ToString();
    ContentFrame.Navigate(new Uri(viewSource, UriKind.Relative));
}
```

20. 现在可以运行解决方案了。选择**调试 ➤ 开始调试**，或按 `F5` 运行应用程序。Internet Explorer 将打开并显示应用程序，如图 8-7 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00006.jpeg)

第 8 章 导航框架

***图 8-7.** 测试 Silverlight 导航应用程序*

21. 单击屏幕顶部的**视图 1** `HyperlinkButton`。`ContentFrame` 会导航到 `View1.xaml` 内容，如图 8-8 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00238.jpeg)

第 8 章 导航框架

***图 8-8.** 测试 Silverlight 导航应用程序模板视图 1*

22. 然后点击**视图 2** 链接查看类似结果，如图 8-9 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00178.jpeg)

第 8 章 导航框架

***图 8-9.** 测试 Silverlight 导航应用程序模板视图 2*

23. 请注意，你可以单击浏览器的后退按钮，从视图 2 向后导航到视图 1，再返回到默认视图。

## 导航框架的优势

虽然导航框架的功能在 Silverlight 的早期版本中也能实现，但所需的工作量很大，而且通常需要购买第三方控件或库。显然，将这一功能内置到 Silverlight 中是一个重大优势。

它减少了实现相同效果所需的代码量，并生成更简洁、更易于维护的代码。此外，它还提供了许多额外的好处，例如浏览器历史记录支持和深度链接。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00065.jpeg)

![](img/00301.png)

第 8 章 导航框架

## 深度链接

Silverlight 中导航框架的另一个好处是深度链接支持。*深度链接*是指能够链接到特定状态的应用程序。

为了说明深度链接，考虑一个应用程序加载并显示主页时的场景。

当用户单击主页上的链接时，应用程序会导航到产品列表页面。然后，用户可以单击某个产品，导航到包含该产品详细信息的页面。

此应用程序可以用图 8-10 所示的图表表示。

***图 8-10.** Silverlight 中的深度链接*

假设你想生成一个直接指向应用程序中“产品 B 详细信息”页面的链接。借助导航框架，Silverlight 允许开发者链接到应用程序中的不同状态。

## NavigationService 对象

正如本章前面所见，你可以使用 `Frame` 对象的 `Navigate` 方法更改不同的视图。



有时您需要从页面内部访问 `Frame`。例如，考虑图 8-11 中的示意图，您可以从主页的导航框架轻松导航到视图 1。但是，如果您想从视图 1 的后台代码导航到内部视图 1，则需要访问承载视图 1 的导航框架，以便导航到不同的视图。

**图 8-11.** Silverlight 中的 `NavigationService` 对象

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 8 章 — 导航框架

幸运的是，导航框架包含一个允许视图访问其宿主框架的对象。该对象就是 `NavigationService`。让我们通过完成以下练习来探索 `NavigationService` 对象的用法。

### 动手试一试：使用 `NavigationService` 对象

在本练习中，您将扩展本章前面构建的示例。您在视图 1 页面上添加一个按钮，并在该按钮的单击事件中，使用 `NavigationService` 对象导航到一个名为内部视图 1 的新页面。让我们开始吧：

1. 首先打开上一节中刚刚完成的 `NavAppFromScratch` 项目。

2. 打开 `View1.xaml` 的 XAML 文件，并修改源代码，在 `TextBlock` 下方添加一个按钮：

```xml
<Grid x:Name="LayoutRoot">
    <StackPanel>
        <TextBlock Text="View 1"
                   FontSize="60"
                   Foreground="Green"
                   HorizontalAlignment="Center"
                   VerticalAlignment="Center" />
        <Button Click="Button_Click"
                Padding="10"
                Content="Navigate to Inner View"
                HorizontalAlignment="Center" />
    </StackPanel>
</Grid>
```

3. 现在您需要添加将使用 `NavigationService` 导航到的新视图。右键单击 Silverlight 项目，然后选择 **添加** ➤ **新建项**。选择 **Silverlight 页面** 作为模板，并将文件命名为 `InnerView1.xaml`。

4. 在 `InnerView1.xaml` 的 XAML 中，添加一个简单的 `TextBlock`：

```xml
<Grid x:Name="LayoutRoot">
    <TextBlock Text="Inner View 1"
               FontSize="40"
               Foreground="Blue"
               HorizontalAlignment="Center"
               VerticalAlignment="Center" />
</Grid>
```

5. 接下来，在 `View1.xaml` 的后台代码中添加 `Button_Click` 事件处理程序，并添加以下代码：

```csharp
private void Button_Click(object sender, RoutedEventArgs e)
{
    NavigationService.Navigate(
        new Uri("/InnerView1.xaml", UriKind.Relative));
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00168.jpeg)

## 第 8 章 — 导航框架

6. 现在您可以运行解决方案了。选择 **调试** ➤ **开始调试**，或按 **F5** 运行应用程序。当 Internet Explorer 打开应用程序时，单击顶部的 **View 1** 链接。应用程序应如图 8-12 所示。

**图 8-12.** 测试 `NavigationService` 对象

7. 如果您单击 **Navigate To Inner View** 按钮，应用程序现在会在顶部框架中显示 `InnerView1.xaml` 的内容，如图 8-13 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00134.jpeg)

## 第 8 章 — 导航框架

**图 8-13.** 使用 `NavigationService` 的内部视图 1

在本节中，您学习了如何使用 `NavigationService` 对象从 Silverlight 页面访问导航框架。在下一节中，您将学习如何使用导航框架中包含的另一个对象 `NetworkContext` 对象将数据传递到导航页面。

### 将数据传递到导航页面

在本节中，您将讨论在导航框架解决方案中将数据传递到页面视图。在 HTML 页面中，数据使用 `QueryString` 传递到其他页面。通过使用 `NavigationContext` 对象，Silverlight 导航应用程序中的页面也是如此。例如，如果您想检索 `QueryString` 属性 `ProductID`，可以使用以下语法：`string productId = NavigationContext.QueryString["ProductID"].ToString();` 让我们探索如何使用 `NavigationContext` 对象将数据传递到视图。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 8 章 — 导航框架

### 动手试一试：将数据传递到导航页面



在本练习中，你将基于上一节中继续开发的项目进行扩展。你需要向 `InnerView1.xaml` 文件传递一些额外数据，使用 `NavigationContext` 对象检索这些数据，然后根据数据内容显示视图内容。

1. 首先打开上一节中处理的 `NavAppFromScratch` 项目。
2. 打开 `View1.xaml` 的 XAML 文件，修改源代码，在 `Button` 下方添加一个 `ComboBox`：

```xml
<Grid x:Name="LayoutRoot">
    <StackPanel>
        <TextBlock Text="视图 1"
                   FontSize="60"
                   Foreground="Green"
                   HorizontalAlignment="Center"
                   VerticalAlignment="Center" />
        <Button Click="Button_Click"
                Padding="10"
                Content="导航到内部视图"
                HorizontalAlignment="Center" />
        <ComboBox Padding="10" Margin="10" x:Name="Color" Width="100">
            <ComboBoxItem Content="蓝色" IsSelected="True" />
            <ComboBoxItem Content="红色" />
            <ComboBoxItem Content="绿色" />
        </ComboBox>
    </StackPanel>
</Grid>
```

3. 接下来打开 `View1.xaml` 的后台代码，编辑 `Button_Click` 事件处理程序，将选中的颜色通过 URI 查询字符串传递给 `Navigate` 方法：

```csharp
private void Button_Click(object sender, RoutedEventArgs e)
{
    string color = Color.SelectionBoxItem.ToString();
    NavigationService.Navigate(
        new Uri(string.Format("/InnerView1.xaml?Color={0}", color),
        UriKind.Relative));
}
```

4. 打开 `InnerView1.xaml` 文件，使用 `StackPanel` 在现有 `TextBlock` 下方添加第二个 `TextBlock`：

```xml
<Grid x:Name="LayoutRoot">
    <StackPanel Orientation="Vertical">
        <TextBlock Text="内部视图 1"
                   x:Name="ViewHeader"
                   FontSize="40"
                   Foreground="Blue"
                   HorizontalAlignment="Center"
                   VerticalAlignment="Center" />
        <TextBlock Text="(蓝色)"
                   x:Name="ViewColor"
                   FontSize="30"
                   Foreground="Blue"
                   HorizontalAlignment="Center"
                   VerticalAlignment="Center" />
    </StackPanel>
</Grid>
```

5. 打开 `InnerView1.xaml` 的后台代码，使用 `NavigationContext` 对象检索传递的颜色。然后添加 `switch` 语句更改 `TextBlocks` 的颜色，并编辑第二个 `TextBlock` 的文本：

```csharp
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    string color = NavigationContext.QueryString["Color"].ToString();
    Brush b;
    switch (color)
    {
        case "Red":
            b = new SolidColorBrush(Color.FromArgb(255, 255, 0, 0));
            ViewHeader.Foreground = b;
            ViewColor.Foreground = b;
            ViewColor.Text = "(红色)";
            break;
        case "Green":
            b = new SolidColorBrush(Color.FromArgb(255, 0, 255, 0));
            ViewHeader.Foreground = b;
            ViewColor.Foreground = b;
            ViewColor.Text = "(绿色)";
            break;
        default:
            b = new SolidColorBrush(Color.FromArgb(255, 0, 0, 255));
            ViewHeader.Foreground = b;
            ViewColor.Foreground = b;
            ViewColor.Text = "(蓝色)";
            break;
    }
}
```

6. 现在可以运行解决方案了。选择 **调试** ➤ **开始调试**，或按 `F5` 运行应用程序。当 Internet Explorer 打开应用程序后，点击顶部的 **视图 1** 链接。应用程序应如图 8-14 所示。

![图 8-14](img/00061.jpeg)

**图 8-14.** 测试传递数据的导航应用程序

7. 在组合框中选择 **红色**，然后点击 **导航到内部视图** 按钮。你将看到 `InnerView1.xaml` 的内容以红色文本显示，并显示文本“(红色)”，如图 8-15 所示。

![图 8-15](img/00054.jpeg)

**图 8-15.** 传递数据后的导航结果

在本节中，你学习了如何使用 `NavigationContext` 对象通过查询字符串向导航视图传递数据。下一节将讨论 URI 映射，以及如何使用它为导航视图创建用户友好的 URI。

## URI 映射

在前面的示例中，你可能已经注意到，当你在框架中导航到不同视图时，URL 会发生变化。你可能还注意到这些 URL 不够美观，并且包含一些你可能不想显示的信息。例如，考虑以下 URL：



[`www.domain.com/Catalog.aspx#ProductDetails.xaml?ID=4`](http://www.domain.com/Catalog.aspx#ProductDetails.xaml%3fID%3d4)

首先，这个 URL 看起来不太美观，对用户也不够友好。它还可能会包含你不想让用户知道的信息，比如确切的文件名和查询字符串名称。一个更合适的 URL 应该像下面这样：

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 8 章 — 导航框架

[`www.domain.com/Catalog.aspx#Product/4`](http://www.domain.com/Catalog.aspx#Product/4)

这个 URL 更容易阅读，也更友好。此外，它不会泄露你解决方案的任何细节。你可以通过一种称为 URI 映射的功能来获得这个 URL。让我们通过一个示例来进一步探索导航框架中的 URI 映射。

## 动手试一试：URI 映射与导航框架

在本示例中，你将使用本章前面一直在处理的项目来实现 URI 映射。

1. 首先，打开你在上一节中使用的项目 `NavAppFromScratch`。

2. 你的解决方案中有三个视图需要添加 URI 映射：`View1.xaml`、`View2.xaml` 和 `InnerView1.xaml`。为这些视图添加简单的 URI 映射，将它们分别指向 `View1`、`View2` 和 `InnerView`。首先打开 `App.xaml` 文件，并添加导航框架的 xml 命名空间：

```
<Application
    xmlns:nav="clr-namespace:System.Windows.Navigation;assembly=System.Windows.Controls.Navigation"
    x:Class="NavAppFromScratch.App"
>
    <Application.Resources>
    </Application.Resources>
</Application>
```

3. 添加命名空间后，你需要在应用程序资源中添加 `UriMapper` 部分：

```
<Application.Resources>
    <nav:UriMapper x:Key="uriMapper">
    </nav:UriMapper>
</Application.Resources>
```

4. 现在，在 `UriMapper` 部分中，你需要添加两个 `UriMapping` 元素：一个用于 `View1.xaml`，另一个用于 `View2.xaml`。每个映射包含两个属性：`Uri` 属性是代表映射的名称，将显示在浏览器地址栏中；`MappedUri` 属性代表 `UriMapping` 实际映射到的 URI：

```
<Application.Resources>
    <nav:UriMapper x:Key="uriMapper">
        <nav:UriMapping Uri="View1" MappedUri="/View1.xaml" />
        <nav:UriMapping Uri="View2" MappedUri="/View2.xaml" />
    </nav:UriMapper>
</Application.Resources>
```

5. 更新 `MainPage.xaml`，使用 `UriMappings` 导航到这些视图：

```
<StackPanel Orientation="Horizontal" HorizontalAlignment="Center">
    <HyperlinkButton Content="视图 1"
                     Click="LinkClick"
                     Tag="View1"
                     Padding="5" />
    <HyperlinkButton Content="视图 2"
                     Click="LinkClick"
                     Tag="View2"
                     Padding="5" />
</StackPanel>
```

6. 接下来，将注意力转向 `InnerView1.xaml`。如果你还记得上一节关于向导航视图传递数据的内容，你是通过 `QueryString` 将颜色传递给 `InnerView1.xaml` 的。因此，你需要在 `UriMapping` 中考虑到这一点。打开 `View1.xaml` 的后台代码，修改 `Button_Click` 方法，使其导航到 `InnerView/{0}`：

```
private void Button_Click(object sender, RoutedEventArgs e)
{
    string color = Color.SelectionBoxItem.ToString();
    NavigationService.Navigate(
        new Uri(string.Format("InnerView/{0}", color),
        UriKind.Relative));
}
```

7. 为了使导航正常工作，你需要在 `App.xaml` 文件的 `Application.Resources` 中添加一个额外的 `UriMapping`：

```
<Application.Resources>
    <nav:UriMapper x:Key="uriMapper">
        <nav:UriMapping Uri="View1" MappedUri="/View1.xaml" />
        <nav:UriMapping Uri="View2" MappedUri="/View2.xaml" />
        <nav:UriMapping Uri="InnerView/{c}"
                        MappedUri="/InnerView1.xaml?Color={c}" />
    </nav:UriMapper>
</Application.Resources>
```

8. 接下来，在 `MainPage.xaml` 中，为导航框架对象添加 `UriMapper` 属性：

```
<nav:Frame x:Name="ContentFrame"
           HorizontalContentAlignment="Stretch"
           VerticalContentAlignment="Stretch"
```



`Margin="10"`

`Grid.Row="1"`

`BorderThickness="2"`

`BorderBrush="Black"`

`UriMapper="{StaticResource uriMapper}" />`

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 8 章 — 导航框架

9. 现在可以运行解决方案了。选择**调试 ➤ 启动调试**，或按`F5`运行应用程序。当 Internet Explorer 打开应用程序后，点击顶部的**视图 1**链接。注意，URL 现在显示如下：

`NavAppFromScratchTestPage.aspx#`

10. 现在选择**红色**，点击**导航到内部视图**，再次检查 URL：

`NavAppFromScratchTestPage.aspx#InnerView/Red`

如本例所示，`UriMapping`提供了一种创建更友好的 URL 地址的方法，并避免应用程序特定信息出现在 URL 中。

## URI 路由

除了 URI 映射，Silverlight 的导航框架还支持 URI 路由。例如，如果将所有导航视图放在名为`Views`的子目录中，可以遵循自己设定的命名约定。然后设置如下 URI 路由：

`<nav:UriMapping Uri="{}{p}" MappedUri="/Views/{p}.xaml" />`

此映射会将`Views`目录中的所有文件映射到其文件名（不含扩展名）。例如，`/Views/View1.xaml`将映射到`View1`，`/Views/AboutPage.xaml`将映射到`AboutPage`。

如您所见，如果能够设定并遵循命名约定，URI 路由确实可以帮助您处理导航框架中的默认映射。

## Silverlight 导航应用程序模板

虽然可以在标准 Silverlight 应用程序中使用导航框架，但 Visual Studio 2010 包含一个项目模板，可创建基础的 Silverlight 导航应用程序。

### 动手实践：使用 Silverlight 导航应用程序模板

在本例中，您将使用 Visual Studio 2010 内置的 Silverlight 导航应用程序模板，创建一个支持导航的基础 Silverlight 应用程序：

1. 启动 Visual Studio 2010，从主菜单中选择**文件 ➤ 新建 ➤ 项目**。

2. 在**新建项目**对话框中，选择**Silverlight**作为项目类型，**Silverlight 导航应用程序**作为模板。将项目命名为`NavTemplate`，如图 8-16 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00190.jpeg)

***图 8-16.** Silverlight 导航应用程序项目模板*

3. 当**新建 Silverlight 应用程序**对话框出现时，选择默认选项，将 Silverlight 应用程序托管在名为`NavTemplate.Web`的新 ASP.NET Web 应用程序中。点击**确定**继续。

4. 当 Visual Studio 创建项目后，您会注意到已经为您创建了许多页面，如图 8-17 所示。基础导航项目包含一个名为`MainPage.xaml`的主页面，该页面承载导航框架，并在`Views`文件夹中包含两个导航页面：`About.xaml`和`Home.xaml`。此外，还创建了一个`ErrorWindow.xaml`页面视图。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00094.jpeg)

***图 8-17.** 基础导航项目*

5. 选择**调试 ➤ 启动调试**，或按`F5`运行应用程序。Internet Explorer 将打开并显示应用程序，如图 8-18 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00298.jpeg)

***图 8-18.** 创建托管应用程序*

6. 注意应用程序右上角有两个链接：**主页**和**关于**。点击**关于**按钮，导航框架会将`AboutPage.xaml`页面加载到白色内容框中，如图 8-19 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00260.jpeg)

***图 8-19.** 测试导航应用程序*

如您所见，Silverlight 导航应用程序模板可用于为您提供一个支持导航的基础应用程序，以便在此基础上进行开发。

## 使用多个框架



# 排版后的内容

在本章的所有示例中，您只处理了单个`Frame`。

但是，应用程序中可以包含的`Frame`数量没有限制。不过，存在一些限制。首先，只有一个`Frame`可以与浏览器集成。因此，如果使用多个`Frame`，您需要指明哪个`Frame`将与浏览器集成。这可以通过`Frame`对象上的`JournalOwnership`属性来实现。请考虑以下示例：

```xml
<navigation:Frame x:Name="ContentFrame" />

<navigation:Frame x:Name="BottomFrame" JournalOwnership="OwnsJournal" />
```

在前面的示例中，`ContentFrame`与浏览器完全集成，但`BottomFrame`没有。让我们在下面的练习中看看实际效果。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 8 章 导航框架

### 动手实践：使用多个 Frame

在此示例中，您将向本章一直在处理的项目中添加第二个`Frame`：

1. 首先打开您在前一节中处理的`NavAppFromScratch`项目。

2. 向项目添加一个新视图。右键单击 Silverlight 项目，然后选择**添加** ➤ **新建项**。选择**Silverlight 页面**作为模板，并将文件命名为`BottomView.xaml`。

3. 在`BottomView.xaml`的 XAML 中，添加一个简单的`TextBlock`：

```xml
<Grid x:Name="LayoutRoot">
    <TextBlock Text="Bottom View 1"
               FontSize="30"
               Foreground="Green"
               HorizontalAlignment="Center"
               VerticalAlignment="Center" />
</Grid>
```

4. 创建新视图后，您现在需要编辑`MainPage.xaml`文件，为`Grid`添加第三行，并在该新行中添加一个新的`Frame`。第二个`Frame`不会与浏览器集成，因此将`JournalOwnership`属性设置为`OwnsJournal`：

```xml
<Grid x:Name="LayoutRoot" Background="White" ShowGridLines="True">
    <Grid.RowDefinitions>
        <RowDefinition Height="30" />
        <RowDefinition></RowDefinition>
        <RowDefinition Height="65" />
    </Grid.RowDefinitions>
    <StackPanel Orientation="Horizontal" HorizontalAlignment="Center">
        <HyperlinkButton Content="View 1"
                         Click="LinkClick"
                         Tag="View1"
                         Padding="5" />
        <HyperlinkButton Content="View 2"
                         Click="LinkClick"
                         Tag="View2"
                         Padding="5" />
    </StackPanel>
    <nav:Frame x:Name="ContentFrame"
               HorizontalContentAlignment="Stretch"
               VerticalContentAlignment="Stretch"
               Margin="10"
               Grid.Row="1"
               BorderThickness="2"
               BorderBrush="Black"
               UriMapper="{StaticResource uriMapper}" />
    <nav:Frame x:Name="BottomFrame"
               HorizontalContentAlignment="Stretch"
               VerticalContentAlignment="Stretch"
               Margin="10"
               Grid.Row="2"
               JournalOwnership="OwnsJournal"
               BorderThickness="2"
               BorderBrush="Black" />
</Grid>
```

5. 接下来，查看`MainPage.xaml`的代码隐藏，并为`BottomFrame`添加一个`Navigate`调用：

```csharp
private void LinkClick(object sender, RoutedEventArgs e)
{
    HyperlinkButton button = (HyperlinkButton)sender;
    string viewSource = button.Tag.ToString();
    ContentFrame.Navigate(new Uri(viewSource, UriKind.Relative));
    BottomFrame.Navigate(new Uri("/BottomView.xaml", UriKind.Relative));
}
```

6. 现在可以运行解决方案了。选择**调试** ➤ **开始调试**，或按`F5`运行应用程序。单击顶部的**View 1**链接，应用程序将显示，如图 8-20 所示，底部有第二个`Frame`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00194.jpeg)

**图 8-20.** 多个导航框架

## 总结

在本章中，您深入研究了导航框架，并了解了如何使用它来构建包含多个页面视图的 Silverlight 应用程序。您探索了导航框架中的不同对象，例如`NavigationContext`和`NavigationService`，以及如何在应用程序中实现 URI 映射。

[www.it-ebooks.info](http://www.it-ebooks.info/)

# 第 9 章 Silverlight 中的独立存储



# Silverlight 中的本地存储

Silverlight 中的本地存储由其*独立存储*功能处理，这是一个虚拟文件系统，可用于在客户端计算机上存储应用程序数据。仅举几个例子，你可以在应用程序中使用本地存储来保存用户设置、撤销信息或购物车内容，或者将其用作常用对象的本地缓存。此功能的实现实际上只受限于你的想象力。

在本章中，你将探索 Silverlight 的独立存储。我将引导你构建一个虚拟存储浏览器，以查看应用程序独立存储中包含的目录和文件。此外，你还将了解独立存储配额以及如何为你的 Silverlight 应用程序增加配额大小。

> **注意** Silverlight 允许开发人员创建具有提升安全性的浏览器外应用程序。这种提升的访问权限带来了访问客户端本地硬盘的能力。在本章中，我们仅讨论 Silverlight 的独立存储功能。有关创建具有提升安全性的应用程序的更多信息，请参阅第 16 章。

## 使用独立存储

对于传统 Web 应用程序的开发人员来说，存储应用程序信息一直是一个挑战。通常，实现此类存储意味着将信息存储在 Cookie 或服务器上，这需要使用回传来检索数据。对于桌面应用程序而言，为应用程序信息实现存储要容易得多，因为开发人员对用户硬盘的访问权限更大。Silverlight 再次通过提供独立存储来弥合桌面应用程序和 Web 应用程序之间的差距。

使用 Silverlight 的类来处理独立存储，你不仅可以在本地存储设置，还可以创建文件和目录，以及在独立存储中读写文件。

## 使用独立存储 API

用于访问独立存储的类包含在 `System.IO.IsolatedStorage` 命名空间中。此命名空间包含以下三个类：

- `IsolatedStorageFile`
- `IsolatedStorageFileStream`
- `IsolatedStorageSettings`

你将逐一查看每个类，了解它们代表什么。

### `IsolatedStorageFile`

`IsolatedStorageFile` 类代表独立存储区域及其包含的文件和目录。此类提供了在 Silverlight 中使用独立存储时所需的大部分属性和方法。例如，要获取给定应用程序的用户独立存储实例，请使用静态方法 `GetUserStoreForApplication()`，如下所示：

```
using (var store = IsolatedStorageFile.GetUserStoreForApplication())
{
    //...
}
```

一旦检索到存储实例，就可以执行许多操作，包括 `CreateDirectory()`、`CreateFile()`、`GetDirectoryNames()` 和 `GetFileNames()`。此外，该类还具有一些属性，例如 `Quota` 和 `AvailableFreeSpace`。以下示例在独立存储中创建一个名为 `Directory1` 的目录，然后检索独立存储中的总可用空间和可用空间：

```
using (var store = IsolatedStorageFile.GetUserStoreForApplication())
{
    store.CreateDirectory("Directory1");
    long quota = store.Quota;
    long availableSpace = store.AvailableFreeSpace;
}
```

### `IsolatedStorageFileStream`

`IsolatedStorageFileStream` 类代表一个给定的文件。它用于在独立存储中读取、写入和创建文件。该类扩展了 `FileStream` 类，在大多数情况下，开发人员会使用 `StreamReader` 和 `StreamWriter` 来处理流。例如，以下代码创建一个名为 `TextFile.txt` 的新文件，并将一个字符串写入该文件：

```
using (var store = IsolatedStorageFile.GetUserStoreForApplication())
{
    IsolatedStorageFileStream stream = store.CreateFile("TextFile.txt");
    System.IO.StreamWriter sw = new System.IO.StreamWriter(stream);
}
```



# Silverlight 中的独立存储

## `IsolatedStorageSettings`

`IsolatedStorageSettings` 类允许开发人员在独立存储中存储键/值对。这些键/值对是特定于用户的，为本地存储设置提供了一种非常便捷的方式。以下示例演示了如何在 `IsolatedStorageSettings` 中存储用户名：

```
public partial class MainPage : UserControl
{
    private IsolatedStorageSettings isSettings =
        IsolatedStorageSettings.ApplicationSettings;

    public MainPage()
    {
        InitializeComponent();
        this.Loaded += new RoutedEventHandler(Page_Loaded);
        this.cmdSave.Click += new RoutedEventHandler(cmdSave_Click);
    }

    void cmdSave_Click(object sender, RoutedEventArgs e)
    {
        isSettings["name"] = this.txtName.Text;
        SetWelcomeMessage();
    }

    void Page_Loaded(object sender, RoutedEventArgs e)
    {
        SetWelcomeMessage();
    }

    private void SetWelcomeMessage()
    {
        if (isSettings.Contains("name"))
        {
            string name = (string)isSettings["name"];
            this.txtWelcome.Text = "Welcome " + name;
        }
        else
        {
            txtWelcome.Text =
                "Welcome! Enter Your Name and Press Save.";
        }
    }
}
```

用户首次访问应用程序时，会看到消息“Welcome! Enter Your Name and Press Save.”。然后，他们可以输入姓名并点击“保存姓名”按钮。该姓名将以名为 `name` 的键/值对形式保存在本地存储中。下次用户访问应用程序时，其姓名仍会存储在本地存储中，并且会看到友好的欢迎消息，如图 9-1 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00022.jpeg)

**图 9-1.** 使用 `IsolatedStorageSettings` 保存用户名

现在，您已经简要了解了与 Silverlight 独立存储相关的一些关键类，接下来让我们尝试构建一个使用此存储的应用程序。

## 动手实践：为独立存储创建文件资源管理器

在此示例中，您将创建一个文件资源管理器，允许用户在 Silverlight 独立存储中浏览应用程序的虚拟存储。该文件资源管理器将允许用户在指定目录中查看、修改和创建新文件。请记住，每个 Silverlight 应用程序都有自己的独立存储，因此该文件资源管理器将是该应用程序独有的。最终结果如图 9-2 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00224.jpeg)

**图 9-2.** 独立存储文件资源管理器演示

### 创建应用程序布局

让我们从设置应用程序布局开始。

1. 在 Visual Studio 2010 中创建一个新的 Silverlight 应用程序。将其命名为 `ISExplorer`，并允许 Visual Studio 创建一个名为 `ISExplorer.Web` 的 ASP.NET Web 应用程序来托管您的应用程序。

2. 接下来，您需要定义 Grid 布局。您将使用默认添加的 `LayoutRoot` 网格，然后添加两列和三行。将第一列的 `Width` 属性设置为 `1*`，第二列的 `Width` 设置为 `3*`。将行的 `Height` 从上到下设置为 `75`、`*` 和 `30`。

```
<Grid x:Name="LayoutRoot" Background="White" ShowGridLines="True">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="250" />
        <ColumnDefinition />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition Height="75" />
        <RowDefinition />
        <RowDefinition Height="30" />
    </Grid.RowDefinitions>
</Grid>
```

3. 接下来，双击工具箱中的 `GridSplitter` 以添加一个 `GridSplitter`（详见第 4 章），允许用户调整左右列的尺寸。将 `Grid.RowSpan` 设置为 `3`，`HorizontalAlignment` 设置为 `Right`。

```
<Grid x:Name="LayoutRoot" Background="White" ShowGridLines="True">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="250" />
        <ColumnDefinition />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition Height="75" />
        <RowDefinition />
        <RowDefinition Height="30" />
    </Grid.RowDefinitions>
</Grid>
```



```xml
<RowDefinition Height="30" />
</Grid.RowDefinitions>
<sdk:GridSplitter Grid.RowSpan="3" HorizontalAlignment="Right" />
</Grid>

4. 现在，你将开始用控件填充网格单元格。你将添加相当多的控件，使用嵌套的`StackPanel`组件来帮助你获得所需的布局。这些控件在第 4 章和第 5 章中已详细讨论过，你可以参考那些章节以获取有关此处使用的任何控件的更多信息。

5. 运行你的应用程序。它应该看起来像图 9-3。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00163.jpeg)

**第 9 章 — SILVERLIGHT 中的独立存储**

***图 9-3.** 文件资源管理器应用程序的网格布局*

6. 在`Grid.Row`和`Grid.Column` (0,0) 中，放置一个`StackPanel`，其中包含几个装饰性的`TextBlock`控件，这些控件将作为你的应用程序标题，如下所示（为简洁起见，省略了部分现有代码）：

```xml
<Grid x:Name="LayoutRoot" Background="White" ShowGridLines="True">
    ...
    <basics:GridSplitter ...
    <StackPanel
        VerticalAlignment="Bottom"
        Orientation="Vertical"
        Margin="5">
        <TextBlock
            FontSize="18"
            FontWeight="Bold"
            Text="Silverlight">
        </TextBlock>
        <TextBlock
            FontSize="18"
            FontWeight="Bold"
            Text="Isolated Storage Demo">
        </TextBlock>
    </StackPanel>
</Grid>
```

7. 参考图 9-2，注意内容分为两个部分：一个用于目录（顶部），一个用于文件（底部）。我们先处理目录部分。

8. 在`Grid.Row`和`Grid.Column` (1,0) 中，放置另一个`StackPanel`，它跨越两行，包含几个`TextBlock`控件、三个`Button`控件和两个`ListBox`控件。XAML 应如下所示（同样，省略了部分源代码，但显示了更改）：

```xml
<Grid x:Name="LayoutRoot" Background="White" ShowGridLines="True">
    ...
    <basics:GridSplitter ...
    <StackPanel
        VerticalAlignment="Bottom"
        Orientation="Vertical"
        Margin="5">
        <TextBlock
            FontSize="18"
            FontWeight="Bold"
            Text="Silverlight 2">
        </TextBlock>
        <TextBlock
            FontSize="18"
            FontWeight="Bold"
            Text="Isolated Storage Demo">
        </TextBlock>
    </StackPanel>
    <StackPanel
        Grid.Row="1"
        Grid.RowSpan="2"
        Orientation="Vertical">
        <TextBlock
            FontSize="15"
            Text="Directories"
            Margin="5">
        </TextBlock>
        <TextBlock
            x:Name="lblCurrentDirectory"
            FontSize="13"
            Text="Selected Directory"
            Margin="5">
        </TextBlock>
        <StackPanel Orientation="Horizontal">
            <Button
                x:Name="btnUpDir"
                Margin="5"
                Click="btnUpDir_Click"
                Content="Up Directory"
                Width="100"
                Height="20" />
            <Button
                x:Name="btnOpenDir"
                Margin="5"
                Click="btnOpenDir_Click"
                Content="Open Directory"
                Width="100"
                Height="20" />
        </StackPanel>
        <ListBox Height="150"
            x:Name="lstDirectoryListing"
            Margin="5,5,13,5">
        </ListBox>
    </StackPanel>
</Grid>
```

9. 首先是一个简单的装饰性`TextBlock`，用于显示部分标题。接着是名为`lblCurrentDirectory`的`TextBlock`，它将填充当前目录。当用户在目录中导航时，告知他们当前所在的目录非常重要。

10. 接下来是两个`Button`控件（`btnUpDir`和`btnOpenDir`），它们将用于在目录中导航。此功能简化为两个基本任务：向上移动一级目录和打开当前选中的目录。为了使按钮在视觉上达到预期效果，它们被包含在一个水平方向的`StackPanel`中。

11. 最后的`ListBox`将填充名为`lstDirectoryListing`的目录。当用户使用`btnUpDir`和`btnOpenDir`按钮在目录中导航时，此`ListBox`将自动重新填充用户当前位置所包含的目录。

12. 接下来，仍在`Grid.Row`和`Grid.Column` (1,0) 中，添加文件部分，如下所示：

```xml
<Grid x:Name="LayoutRoot" Background="White" ShowGridLines="True">
    ...
    <ListBox Height="100"
```



```xml
<x:Name="lstDirectoryListing"
Margin="5,5,13,5">
</ListBox>

<TextBlock
FontSize="15"
Text="Files"
Margin="5">
</TextBlock>

<StackPanel Orientation="Horizontal">
<Button
x:Name="btnOpenFile"
Margin="5"
Click="btnOpenFile_Click"
Content="Show File"
Width="100"
Height="20" />
</StackPanel>

<ListBox Height="150"
x:Name="lstFileListing"
Margin="5,5,13,5">
</ListBox>
</StackPanel>
</Grid>
```

13. 与上一节类似，第一个`TextBlock`包含章节标题。接下来是一个名为`btnOpenFile`的`Button`控件。注意，即使只有一个按钮，为了保持一致性，它仍然被放置在`StackPanel`中。将来，如果你想扩展此应用程序（例如，添加文件删除功能），你可能需要向此`StackPanel`添加按钮。这纯粹是用户偏好问题；在此实例中，`StackPanel`并非必需。

14. 最后，你有一个`ListBox`，它将像顶部部分的目录`ListBox`一样，填充当前目录中的文件。

15. 要查看目前的效果，请按`F5`（或从菜单栏选择“调试”>“开始调试”）启动你的 Silverlight 应用程序。

16. 注意，Visual Studio 编译成功并打开了浏览器实例。然而，就在你认为一切顺利，并兴奋地看到你的漂亮表单即将呈现时，你遇到了一个`XamlParseException`，并显示以下神秘消息：

    `AG_E_PARSER_BAD_PROPERTY_VALUE [Line: 66 Position: 34]`

17. 这是因为在代码隐藏中，你尚未声明 XAML 中引用的事件处理程序（`delegates`）。

    [www.it-ebooks.info](http://www.it-ebooks.info/)

    ![](img/00081.jpeg)

    **第 9 章  Silverlight 中的独立存储**

    > **注意** 你看到的错误消息中注明的行和位置可能与此处显示略有不同，具体取决于你在向代码添加控件时使用的间距。

18. 单击“停止”按钮停止调试。按`F7`，或选择“视图”>“查看代码”。果然，没有事件处理程序。

19. 此时，你可以手动在代码中添加处理程序。但我认为你已经输入了足够多的内容，所以让 Visual Studio 为你代劳吧。

20. 通过单击“文件”选项卡中的`MainPage.xaml`文件返回到你的 XAML。查看你添加的控件。注意，代码引用了三个事件处理程序，每个按钮一个：`btnUpDir_Click`、`btnOpenDir_Click`和`btnOpenFile_Click`。

21. 找到第一个引用`btnUpDir_Click`。右键单击它，然后选择“导航到事件处理程序”选项，如图 9-4 所示。Visual Studio 会自动在代码隐藏中创建事件处理程序，如下所示：

    ```csharp
    public partial class MainPage : UserControl
    {
        public MainPage()
        {
            InitializeComponent();
        }

        private void btnUpDir_Click(object sender, RoutedEventArgs e)
        {
        }
    }
    ```

    ***图 9-4.** 在 Visual Studio 中选择“导航到事件处理程序”选项* 215

    [www.it-ebooks.info](http://www.it-ebooks.info/)

    **第 9 章  Silverlight 中的独立存储**

22. 对另外两个事件处理程序重复步骤 11。此时，你的代码隐藏应如下所示：

    ```csharp
    public partial class MainPage : UserControl
    {
        public MainPage()
        {
            InitializeComponent();
        }

        private void btnUpDir_Click(object sender, RoutedEventArgs e)
        {
        }

        private void btnOpenDir_Click(object sender, RoutedEventArgs e)
        {
        }

        private void btnOpenFile_Click(object sender, RoutedEventArgs e)
        {
        }
    }
    ```

23. 运行应用程序。再次按`F5`开始调试。如果没有输入错误，Silverlight 应用程序应如图 9-5 所示。

    [www.it-ebooks.info](http://www.it-ebooks.info/)

    ![](img/00299.jpeg)

    **第 9 章  Silverlight 中的独立存储**

    ***图 9-5.** 具有左侧部分布局的应用程序*

24. 到目前为止看起来不错！你几乎完成了应用程序布局。现在，让我们继续处理右侧列并添加最终控件。



25\. 在`Grid.Row`和`Grid.Column`(0,1)内的`Grid`定义底部，放置另一个`StackPanel`。在其中，添加一个名为`txtFileName`的`TextBox`，它将包含正在编辑的文件名，以及一个名为`btnSave`的`Button`控件，它将保存`txtFileName`中引用的文件。你的 XAML 应如下所示：

```xml
<Grid x:Name="LayoutRoot" Background="White" ShowGridLines="True">
    ...
</StackPanel>
<StackPanel
    VerticalAlignment="Bottom"
    Orientation="Horizontal"
    Grid.Row="0"
    Grid.Column="1">
    <TextBox
        x:Name="txtFileName"
        Text="File1.txt"
        Margin="5"
        Width="300"
        Height="30"
        FontSize="15">
    </TextBox>
    <Button
        x:Name="btnSave"
        Margin="5"
        Content="Save"
        Width="100"
        Height="30"
        Click="btnSave_Click">
    </Button>
</StackPanel>
</Grid>
```

26\. 趁此机会，让 Visual Studio 为`btnSave_Click`创建事件处理程序。右键单击它，选择“导航到事件处理程序”选项，以添加以下处理程序：

```csharp
public partial class MainPage : UserControl
{
    ...
    private void btnSave_Click(object sender, RoutedEventArgs e)
    {
    }
}
```

27\. 导航回 XAML。在`Grid.Row`和`Grid.Column`(1,1)内，添加一个名为`txtContents`的`TextBox`，它将显示打开文件的内容，如下所示：

```xml
<Grid x:Name="LayoutRoot" Background="White" ShowGridLines="True">
    ...
</StackPanel>
<TextBox
    x:Name="txtContents"
    VerticalScrollBarVisibility="Visible"
    HorizontalScrollBarVisibility="Auto"
    AcceptsReturn="True"
    BorderBrush="Black" BorderThickness="2"
    Margin="5" Grid.Column="1" Grid.Row="1"
    FontSize="15" FontFamily="Courier">
</TextBox>
</Grid>
```

28\. 由于这应该是一个多行`TextBox`，你将`AcceptsReturn`属性设置为`True`。你还将`VerticalScrollBarVisibility`属性设置为`Visible`，使其始终显示，并将`HorizontalScrollBarVisibility`属性设置为`Auto`，使其仅在文本足够多需要左右滚动时显示。

29\. 在`Grid.Row`和`Grid.Column`(1,2)内，放置一个包含五个`TextBlock`控件的`StackPanel`——其中一些仅用于装饰，另一些将在应用程序代码中填充数据——如下所示：

```xml
<Grid x:Name="LayoutRoot" Background="White" ShowGridLines="True">
    ...
</StackPanel>
<TextBox
    x:Name="txtContents"
    VerticalScrollBarVisibility="Visible"
    HorizontalScrollBarVisibility="Auto"
    AcceptsReturn="True"
    BorderBrush="Black" BorderThickness="2"
    Margin="5" Grid.Column="1" Grid.Row="1"
    FontSize="15" FontFamily="Courier">
</TextBox>
<StackPanel
    VerticalAlignment="Bottom" Orientation="Horizontal"
    Margin="5" Grid.Column="1" Grid.Row="2">
    <TextBlock FontSize="13"
        Text="独立存储中的可用空间：" />
    <TextBlock x:Name="txtAvalSpace" FontSize="13" Text="123" />
    <TextBlock FontSize="13" Text="kb / " />
    <TextBlock x:Name="txtQuota" FontSize="13" Text="123" />
    <TextBlock FontSize="13" Text="kb" />
</StackPanel>
</Grid>
```

至此，你已完成应用程序布局的创建！现在可以将注意力转向代码隐藏部分。

## 编写文件资源管理器代码

现在让我们添加演示如何访问 Silverlight 独立存储的功能。

1\. 当文件资源管理器启动时，它会执行两项操作。首先，它在独立存储中加载一些示例目录和文件。其次，它填充`ListBox`控件并更新信息性`TextBlock`控件。你将把这些任务封装到两个方法中：`LoadFilesAndDirs()`和`GetStorageData()`。创建一个`Loaded`事件处理程序，并将这两个方法调用添加到该事件中：

```csharp
public partial class MainPage : UserControl
{
    public MainPage()
    {
        InitializeComponent();
        this.Loaded += new RoutedEventHandler(Page_Loaded);
    }

    void Page_Loaded(object sender, RoutedEventArgs e)
    {
        LoadFilesAndDirs();
        GetStorageData();
    }

    private void LoadFilesAndDirs()
    {
    }

    private void GetStorageData()
    {
    }

    private void btnUpDir_Click(object sender, RoutedEventArgs e)
    {
    }
}
```



```csharp
private void btnOpenDir_Click(object sender, RoutedEventArgs e)
{

}

private void btnOpenFile_Click(object sender, RoutedEventArgs e)
{

}

private void btnSave_Click(object sender, RoutedEventArgs e)
{

}
```

## 第 9 章 — SILVERLIGHT 中的独立存储

2. 接下来，为应用程序的两个命名空间添加 `using` 语句。同时，创建一个名为 `currentDir` 的全局字符串变量，用于存储当前目录：

```csharp
using ...
using System.IO;
using System.IO.IsolatedStorage;

namespace ISExplorer
{
    public partial class MainPage : UserControl
    {
        private string currentDir = "";

        public MainPage()
        {
            InitializeComponent();
            this.Loaded += new RoutedEventHandler(Page_Loaded);
        }
        ...
    }
}
```

3. 让我们实现 `LoadFilesAndDirs()` 方法。第一步是使用 `IsolatedStorageFile` 类的 `GetUserStoreForApplication()` 方法获取应用程序的用户独立存储实例。在 C# 的 `using` 语句中执行此操作，以便自动释放该实例：

```csharp
private void LoadFilesAndDirs()
{
    using (var store =
        IsolatedStorageFile.GetUserStoreForApplication())
    {
    }
}
```

4. 现在你已经有了独立存储的实例，创建三个根级目录和三个子目录，每个根级目录中各有一个子目录。使用 `CreateDirectory()` 方法创建目录，如下所示：

```csharp
private void LoadFilesAndDirs()
{
    using (var store =
        IsolatedStorageFile.GetUserStoreForApplication())
    {
        // 在根目录下创建三个目录。
        store.CreateDirectory("Dir1");
        store.CreateDirectory("Dir2");
        store.CreateDirectory("Dir3");

        // 在 Dir1 下创建三个子目录。
        string subdir1 = System.IO.Path.Combine("Dir1", "SubDir1");
        string subdir2 = System.IO.Path.Combine("Dir2", "SubDir2");
        string subdir3 = System.IO.Path.Combine("Dir3", "SubDir3");
        store.CreateDirectory(subdir1);
        store.CreateDirectory(subdir2);
        store.CreateDirectory(subdir3);
    }
}
```

5. 接下来，创建两个文件：一个在根目录中，一个在子目录中。为此，使用 `CreateFile()` 方法，该方法返回一个 `IsolatedStorageFileStream` 对象。目前，你将让文件保持为空，因此在创建文件后，直接关闭流即可。

```csharp
private void LoadFilesAndDirs()
{
    using (var store =
        IsolatedStorageFile.GetUserStoreForApplication())
    {
        // 在根目录下创建三个目录。
        store.CreateDirectory("Dir1");
        store.CreateDirectory("Dir2");
        store.CreateDirectory("Dir3");

        // 在 Dir1 下创建三个子目录。
        string subdir1 = System.IO.Path.Combine("Dir1", "SubDir1");
        string subdir2 = System.IO.Path.Combine("Dir2", "SubDir2");
        string subdir3 = System.IO.Path.Combine("Dir3", "SubDir3");
        store.CreateDirectory(subdir1);
        store.CreateDirectory(subdir2);
        store.CreateDirectory(subdir3);

        // 在根目录下创建一个文件。
        IsolatedStorageFileStream rootFile =
            store.CreateFile("InTheRoot.txt");
        rootFile.Close();

        // 在子目录中创建一个文件。
        IsolatedStorageFileStream subDirFile =
            store.CreateFile(
                System.IO.Path.Combine(subdir1, "SubDir1.txt"));
        subDirFile.Close();
    }
}
```

> **注意** 请注意，这里的 `Path.Combine()` 方法调用是完整限定的（带有命名空间）。这是因为在 `System.Windows.Shapes` 中还有另一个 `Path` 类。如果你没有完整限定 `Path`，这个歧义名称将导致错误。

6. 至此，`LoadFilesAndDirs()` 方法完成。接下来，你将实现 `GetStorageData()` 方法，该方法在应用程序中显示存储信息。

7. 由于你正在填充 `ListBox` 控件，因此需要确保每次调用 `GetStorageData()` 方法时都清空它们。通过调用两个 `ListBox` 控件的 `Items.Clear()` 方法来实现这一点。然后，以与 `LoadFilesAndDirs()` 方法相同的方式获取用户独立存储的实例：

```csharp
private void GetStorageData()
{
    this.lstDirectoryListing.Items.Clear();
    this.lstFileListing.Items.Clear();
```



```csharp
using (var store = IsolatedStorageFile.GetUserStoreForApplication())
{

}
```

8. 接下来，你需要列出传递给该方法目录中包含的所有子目录。为此，你将使用 `System.IO.Path.Combine()` 方法构造一个搜索字符串。然后，你将调用 `GetDirectoryNames()` 方法并传入该搜索字符串。这将返回一个字符串数组，你可以遍历该数组以手动填充 `ListBox`。

```csharp
private void GetStorageData()
{
    this.lstDirectoryListing.Items.Clear();
    this.lstFileListing.Items.Clear();

    using (var store = IsolatedStorageFile.GetUserStoreForApplication())
    {
        string searchString = System.IO.Path.Combine(currentDir, "*.*");
        string[] directories = store.GetDirectoryNames(searchString);

        foreach (string sDir in directories)
        {
            this.lstDirectoryListing.Items.Add(sDir);
        }
    }
}
```

9. 现在填充 `ListBox`。填充方式与之前填充 `ListBox` 的方式相同，只不过这次使用的是 `GetFileNames()` 方法，该方法同样返回一个字符串数组：

```csharp
private void GetStorageData()
{
    this.lstDirectoryListing.Items.Clear();
    this.lstFileListing.Items.Clear();

    using (var store = IsolatedStorageFile.GetUserStoreForApplication())
    {
        string searchString = System.IO.Path.Combine(currentDir, "*.*");
        string[] directories = store.GetDirectoryNames(searchString);

        foreach (string sDir in directories)
        {
            this.lstDirectoryListing.Items.Add(sDir);
        }

        string[] files = store.GetFileNames(searchString);

        foreach (string sFile in files)
        {
            this.lstFileListing.Items.Add(sFile);
        }
    }
}
```

10. 现在两个 `ListBox` 控件已填充完毕，你需要再填充三个额外的 `TextBlock` 控件。其中一个将显示当前目录。另外两个将分别显示独立存储中剩余的可用空间以及应用程序的可用配额。你可以通过使用 `Quota` 和 `AvailableFreeSpace` 属性来获取这些信息，这两个属性分别返回总空间和可用空间（以字节为单位）：

```csharp
private void GetStorageData()
{
    this.lstDirectoryListing.Items.Clear();
    this.lstFileListing.Items.Clear();

    using (var store = IsolatedStorageFile.GetUserStoreForApplication())
    {
        string searchString = System.IO.Path.Combine(currentDir, "*.*");
        string[] directories = store.GetDirectoryNames(searchString);

        foreach (string sDir in directories)
        {
            this.lstDirectoryListing.Items.Add(sDir);
        }

        string[] files = store.GetFileNames(searchString);

        foreach (string sFile in files)
        {
            this.lstFileListing.Items.Add(sFile);
        }

        long space = store.AvailableFreeSpace;
        txtAvalSpace.Text = (space / 1000).ToString();
        long quota = store.Quota;
        txtQuota.Text = (quota / 1000).ToString();
        this.lblCurrentDirectory.Text = String.Concat("\\", currentDir);
    }
}
```

> **注意：** 为简单起见，此处除以 1000 而非 1024。因此，计算结果并不精确，但对于本示例而言已足够接近。

11. 运行应用程序。你将看到当前目录设置为 `\`，并且在根级别创建的三个目录和一个文件会显示在 `ListBox` 控件中，如图 9-6 所示。

![图 9-6](img/00077.jpeg)

**图 9-6.** 显示根目录的文件资源管理器应用程序

12. 现在你可以实现 `Button` 事件，从“上一级目录”和“打开目录”按钮开始。

13. 当用户单击“上一级目录”按钮时，系统使用 `System.IO.Path.GetDirectoryName()` 查找当前目录的父目录，将当前目录设置为该父目录，并重新执行 `GetStorageData()` 方法：

```csharp
private void btnUpDir_Click(object sender, RoutedEventArgs e)
{
    if (currentDir != "")
    {
        currentDir = System.IO.Path.GetDirectoryName(currentDir);
    }
    GetStorageData();
}
```



14. 当用户点击“Open Directory”按钮时，你使用`System.IO.Path.Combine()`方法将当前目录与从目录`ListBox`中选择的目录组合起来，将当前目录设置为该新目录，并再次重新执行`GetStorageData()`方法：

```
private void btnOpenDir_Click(object sender, RoutedEventArgs e)
{
    if (this.lstDirectoryListing.SelectedItem != null)
    {
        currentDir =
            System.IO.Path.Combine(
                currentDir,
                this.lstDirectoryListing.SelectedItem.ToString());
    }
    GetStorageData();
}
```

15. 接下来，按如下方式实现“Show File”按钮的`Click`事件：

```
private void btnOpenFile_Click(object sender, RoutedEventArgs e)
{
    if (this.lstFileListing.SelectedItem != null)
    {
        this.txtFileName.Text =
            this.lstFileListing.SelectedItem.ToString();
        using (var store =
            IsolatedStorageFile.GetUserStoreForApplication())
        {
            string filePath =
                System.IO.Path.Combine(
                    currentDir,
                    this.lstFileListing.SelectedItem.ToString());
            IsolatedStorageFileStream stream =
                store.OpenFile(filePath, FileMode.Open);
            StreamReader sr = new StreamReader(stream);
            this.txtContents.Text = sr.ReadToEnd();
            sr.Close();
        }
    }
}
```

16. 当用户点击“Show File”按钮时，来自独立存储的文件会被打开，其内容显示在`txtContents`中。你通过首先获取用户独立存储的实例，然后将当前目录与`txtFileName`中提供的文件名组合来生成文件路径，从而实现这一点。构造完完整文件路径后，你使用`OpenFile()`打开文件，该方法返回一个包含文件内容的`Stream`。你将一个`StreamReader`附加到该`Stream`上以协助处理流，然后使用`StreamReader`的`ReadToEnd()`方法显示流的内容。

17. 最后，连接“Save”按钮，该按钮将把`txtContents`的内容保存到`txtFileName`中指定的文件名。你希望实现这样的功能：如果用户输入一个不存在的文件名，应用程序将创建一个新文件；如果用户输入一个已存在的文件名，应用程序将覆盖该文件的内容。虽然这在现实世界中并不完美，但作为使用独立存储的演示已经足够。

```
private void btnSave_Click(object sender, RoutedEventArgs e)
{
    string fileContents = this.txtContents.Text;
    using (var store =
        IsolatedStorageFile.GetUserStoreForApplication())
    {
        IsolatedStorageFileStream stream =
            store.OpenFile(
                System.IO.Path.Combine(
                    currentDir,
                    this.txtFileName.Text),
                FileMode.OpenOrCreate);
        StreamWriter sw = new StreamWriter(stream);
        sw.Write(fileContents);
        sw.Close();
        stream.Close();
    }
    GetStorageData();
}
```

18. 此方法与`ShowFile()`方法类似。基本上，你获取独立存储实例，并使用`OpenFile()`方法打开文件，传入完整文件路径。不过，这次你向`OpenFile()`方法传递了`FileMode.OpenOrCreate`。这样，如果文件不存在，应用程序将创建它。然后，你将返回的流附加到`StreamWriter`，并使用`StreamWriter`的`Write()`方法将内容写入流。

19. 写入文件后，你清理对象并调用`GetStorageData()`方法，这将使新创建的文件出现在文件`ListBox`中（如果创建了新文件）。

至此，你已经准备好测试完成的应用程序。

## 测试文件资源管理器

现在让我们尝试一下你的新文件资源管理器。

1. 按`F5`启动应用程序。如果一切顺利，你应该会看到应用程序。
2. 在“Directories”列表框中高亮选择`Dir1`，然后点击“Open Directory”按钮。应用程序将导航到该目录并刷新列表框，以显示该目录中包含的子目录和文件。



3. 在`txtFileName`文本框中输入文件名`SampleTextFile.txt`。对于内容，输入一些任意数据。如果你有 Microsoft Word，可以通过在空白文档中输入`=Rand(10,20)`生成大量随机文本，然后将结果粘贴到文本框中。

4. 输入内容后，单击`Save`按钮。你将看到文件出现在`Files`列表框中，如图 9-7 所示。

***图 9-7.** 测试完成的文件浏览器*

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 9 章 SILVERLIGHT 中的独立存储**

5. 单击`Up Directory`按钮导航回根目录。你会注意到当前目录发生了变化，列表框的内容也随之改变。为了验证，再次单击`Save`。这次，应用程序将相同的文件保存在根目录中。

6. 选中`InTheRoot.txt`文件，并单击`Show File`按钮。由于你之前将文件留空，`txtContents`框中不会显示任何内容。你可以在文本框中输入一些文本，然后单击`Save`。

7. 选中`SampleTextFile.txt`，并单击`Show File`。你的文件内容仍然存在。它真的有效！

8. 尝试添加一些文件（最好包含大量文本）。查看应用程序底部显示的当前可用空间和独立存储配额。你应该会看到可用空间减少。

9. 停止调试。然后重新启动调试。注意到什么了吗？你的文件仍然存在！这是因为独立存储是持久化数据，这些数据将一直保留，直到用户清除独立存储，如下一节所述。

本练习演示了 Silverlight 的独立存储如何工作以及如何访问它。在下一节中，你将学习如何管理独立存储，包括更改其配额。

## 管理独立存储

默认情况下，Silverlight 应用程序可用的独立存储空间为 1 MB。你可以查看可用存储空间、清除它以及增加其大小。

### 查看和清除独立存储

要查看保存在你机器上的独立存储，只需右键单击任何 Silverlight 应用程序，然后从弹出菜单中选择`Silverlight`。这将显示 Microsoft Silverlight 配置窗口。导航到`Application Storage`选项卡，如图 9-8 所示。在那里，你可以在列表中看到你的测试应用程序，并且根据你访问过的其他 Silverlight 应用程序，你可能还会看到其他网站列出。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00188.jpeg)

![](img/00108.jpeg)

**第 9 章 SILVERLIGHT 中的独立存储**

***图 9-8.** 在 Microsoft Silverlight 配置窗口中查看应用程序存储信息*

如果用户想要清除存储空间，他们只需选中要清除数据的网站，然后单击`Delete`。这将显示一个确认对话框，如图 9-9 所示。

***图 9-9.** 删除应用程序的独立存储*

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 9 章 SILVERLIGHT 中的独立存储**

如果你希望为应用程序获得更多存储空间怎么办？开发人员可以通过使用`TryIncreaseQuotaTo()`方法来请求额外的存储空间。此任务的一个限制是，它只能在用户触发的事件（例如`Button`控件的`Click`事件）中执行。此限制是为了防止应用程序在用户不知情的情况下增加配额。

### 动手实践：增加独立存储配额

为了演示如何增加独立存储配额，让我们在文件浏览器演示中添加一个按钮，将配额增加到 4 MB。

1. 打开你在上一个练习中创建的`ISExplorer`项目。

2. 在`MainPage.xaml`文件中，找到`Save`按钮的定义，并添加一个名为`btnIncreaseQuota`的新`Button`控件，其标题为`Increase Quota`，如下所示：

```
<StackPanel
    VerticalAlignment="Bottom"
    Orientation="Horizontal"
    Grid.Row="0"
    Grid.Column="1">
    <TextBox
        x:Name="txtFileName"
        Text="File1.txt"
```



`Margin="5"`

`Width="300"`

`Height="30"`

`FontSize="15">`

`</TextBox>`

`<Button`
`x:Name="btnSave"`
`Margin="5"`
`Content="保存"`
`Width="100"`
`Height="30"`
`Click="btnSave_Click">`
`</Button>`

`<Button`
`x:Name="btnIncreaseQuota"`
`Margin="5"`
`Content="增加配额"`
`Width="150"`
`Height="30"`
`Click="btnIncreaseQuota_Click">`
`</Button>`

`</StackPanel>`

3. 你已经将 `Click` 事件连接到了 Visual Studio 创建的新事件处理程序。导航到该事件处理程序的后台代码定义：

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 9 章 — SILVERLIGHT 中的独立存储

```
private void btnIncreaseQuota_Click(object sender, RoutedEventArgs e)
{
}
```

4. 接下来，你需要获取用户独立存储的实例，就像在创建文件浏览器时多次操作的那样。然后调用 `IncreaseQuotaTo()` 方法，并传入 `4000000`（大约 4 MB）。将以下代码添加到事件处理程序中：

```
private void btnIncreaseQuota_Click(object sender, RoutedEventArgs e)
{
    using (var store =
        IsolatedStorageFile.GetUserStoreForApplication())
    {
        if (store.IncreaseQuotaTo(4000000))
        {
            GetStorageData();
        }
        else
        {
            // 用户拒绝了增加配额大小的请求
        }
    }
}
```

**注意** 这些数字并不精确，但这对于本演示来说没有问题。你可以通过将 `1024` 乘以 `4` 来将配额精确增加到 4 MB。

5. 请注意，`IncreaseQuotaTo()` 方法返回一个 `Boolean` 值。根据用户是否接受应用程序增加配额大小的请求，将返回 `true` 或 `false`。如果用户接受了请求，你需要重新显示配额信息。最简单的方法是直接调用 `GetStorageData()` 方法，就像你在事件处理程序中所做的那样。

6. 运行你的应用程序并点击新的 `增加配额` 按钮，测试你新增的功能。你将看到如图 9-10 所示的对话框。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00303.jpeg)

第 9 章 — SILVERLIGHT 中的独立存储

***图 9-10.** 请求增加可用存储空间的对话框*

7. 点击 `是`。你会注意到应用程序中的可用配额已经增加，如图 9-11 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00234.jpeg)

第 9 章 — SILVERLIGHT 中的独立存储

***图 9-11.** 显示额外存储空间的文件浏览器*

至此，文件浏览器就完成了。现在，你可以将这些概念应用到 Silverlight 应用程序中你自己的持久化存储实现中。

## 总结

在本章中，你了解了 Silverlight 的独立存储功能。如你所见，为应用程序存储用户特定数据，并使这些数据在浏览器实例之间持久化，是非常直接的。这为开发者添加离线内容或保存用户设置提供了一种非常便捷的方式。

在下一章中，你将了解 Microsoft Expression Blend 4，这是一款专门用于可视化编辑 XAML 的应用程序。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 10 章：系统集成与设备支持

Silverlight 包含许多功能，允许开发者将其应用程序与用户的系统集成。这些功能包括通知、与旧版 COM 应用程序和库的交互、访问用户的网络摄像头和麦克风，以及更好地访问操作系统，例如将 Silverlight 应用程序设置为拖放目标。在本章中，我们将讨论并尝试其中一些功能。

### 通知（Toast）API

*Toast* 是一个小型信息窗口，你可以用它来通知用户各种事件，通常显示在屏幕的右下角（Windows 系统）和右上角（Mac OS 系统）。让我们来看看 Silverlight 中的 Toast 通知，并通过一个示例来实践。

#### 动手实践：实现 Toast 通知

在本示例中，你将创建一个包含单个按钮的应用程序。当按下按钮时，它会显示一个持续五秒的 Toast 窗口。



1. 在 Visual Studio 2010 中创建一个新的 Silverlight 应用程序。将其命名为 `NotifyApplication`，并允许 Visual Studio 创建一个名为 `NotifyApplication.Web` 的 ASP.NET Web 应用程序来托管你的应用程序。

2. 向 `LayoutRoot` 网格中添加一个 `Button`，并将其 `Width` 设置为 `200`，`Height` 设置为 `30`，`Content` 设置为 `Display Notify Window`。在 XAML 中右键单击事件名称，然后选择“导航到事件处理程序”以将单击事件连接到 `Button_Click`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00140.jpeg)

第 10 章 系统集成与设备支持

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <Button
        Height="30"
        Width="200"
        Content="Display Notify Window"
        Click="Button_Click" />
</Grid>
```

3. 现在你需要定义 Toast 通知窗口。为此，你将创建一个新的用户控件来定义窗口的布局。首先，通过右键单击 `NotifyApplication` 项目并选择“添加”>“新建项”，向 Silverlight 项目添加一个新的用户控件。当“添加新项”对话框出现时，选择“Silverlight 用户控件”，并将用户控件命名为 `NotifyWindow.xaml`，如图 10-1 所示。

***图 10-1.** 添加 NotifyWindow 用户控件*

4. 创建 `NotifyWindow` 后，你可以开始定义布局。首先，将用户控件的 `Height` 设置为 `75`，`Width` 设置为 `300`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 10 章 系统集成与设备支持

```xml
<UserControl x:Class="NotifyApplication.NotifyWindow"
    mc:Ignorable="d"
    Height="75" Width="300">
    <Grid x:Name="LayoutRoot" Background="White">
    </Grid>
</UserControl>
```

5. 接下来，向 `LayoutRoot` 网格中添加一个 `Border`，将其 `Background` 设置为 `#DDDDDD`，`BorderBrush` 设置为 `Black`，`BorderThickness` 设置为 `2`。在 `Border` 内部，添加另一个定义了三个行的 `Grid` 控件：

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <Border
        Background="#DDDDDD"
        BorderBrush="Black"
        BorderThickness="2">
        <Grid>
            <Grid.RowDefinitions>
                <RowDefinition Height="0.113*"/>
                <RowDefinition Height="0.306*"/>
                <RowDefinition Height="0.582*"/>
            </Grid.RowDefinitions>
        </Grid>
    </Border>
</Grid>
```

6. 现在，你将向嵌套的网格中添加另外四个控件：一个 `Rectangle` 和一个 `TextBlock`（它们完全是装饰性的），以及另外两个 `TextBlock`（一个用于 Toast 通知标题，一个用于描述）。添加这些控件，并按照以下代码指示设置属性。结果应如图 10-2 所示。

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <Border
        Background="#DDDDDD"
        BorderBrush="Black"
        BorderThickness="2">
        <Grid>
            <Grid.RowDefinitions>
                <RowDefinition Height="0.113*"/>
                <RowDefinition Height="0.306*"/>
                <RowDefinition Height="0.582*"/>
            </Grid.RowDefinitions>
            <Rectangle
                Fill="#FF747474"
                Stroke="White"
                StrokeThickness="0"
                Grid.ColumnSpan="2"/>
            <TextBlock
                TextWrapping="Wrap"
                Text="x"
                HorizontalAlignment="Right"
                Margin="0,0,5,0"
                Grid.Row="1"
                FontFamily="Verdana"
                FontWeight="Bold"
                FontSize="13"/>
            <TextBlock
                Name="Header"
                TextWrapping="Wrap"
                Text="Header Text"
                Grid.Row="1"
                FontWeight="Bold"
                VerticalAlignment="Bottom"
                FontSize="13"
                Margin="5,0,5,0"
                FontFamily="Tahoma"/>
            <TextBlock
                Name="Description"
                TextWrapping="Wrap"
                Text="Notification Text"
                Grid.Row="2"
                FontSize="11"
                FontFamily="Verdana"
                Margin="5,0,5,0"/>
        </Grid>
    </Border>
</Grid>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00305.jpeg)

第 10 章 系统集成与设备支持

***图 10-2.** 完成的 NotifyWindow 用户控件*

7. 现在，你可以将注意力转向 `MainPage.xaml.cs` 代码隐藏文件——特别是你之前连接的 `Button_Click` 委托。首先，你需要确保应用程序正在浏览器外运行。你可以通过检查布尔属性 `App.Current.IsRunningOutOfBrowser` 来实现这一点：

```csharp
private void Button_Click(object sender, RoutedEventArgs e)
{
    if (App.Current.IsRunningOutOfBrowser)
    {
    }
}
```



8. 接下来，你将创建一个 `NotificationWindow` 类的实例，然后创建一个 `NotifyWindow` 用户控件的实例，并设置 `Header` 和 `Description` 的 `Text` 属性。为确保 `NotificationWindow` 尺寸正确，请将其 `Height` 和 `Width` 设置为与 `NotifyWindow` 的高度和宽度相等。最后，将 `NotificationWindow` 的 `Content` 属性设置为 `NotifyWindow` 用户控件的实例，并执行 `NotificationWindow` 的 `Show` 方法，向其传递参数 `5000`，表示窗口应显示五秒钟。

```
private void Button_Click(object sender, RoutedEventArgs e)
{
    if (App.Current.IsRunningOutOfBrowser)
    {
        NotificationWindow notify = new NotificationWindow();
        NotifyWindow win = new NotifyWindow();
        win.Header.Text = "自定义消息标题";
        win.Description.Text = "这是一条自定义描述。";
        notify.Width = win.Width;
        notify.Height = win.Height;
        notify.Content = win;
        notify.Show(5000);
    }
}
```

9. 现在你可以测试应用程序了。但是，由于 Silverlight 通知仅适用于在浏览器外运行的应用程序，因此你必须为应用程序启用浏览器外支持。为此，请打开 `NotifyApplication` Silverlight 项目的项目属性，并选中 **启用浏览器外运行应用程序** 复选框，如图 10-3 所示。

![图 10-3](img/00210.jpeg)

**图 10-3.** `NotifyApplication` 项目的设置

10. 此时，如果你运行该项目，应用程序将自动安装以供浏览器外使用。要在浏览器外使用应用程序时进行调试，请单击项目属性对话框中的 **调试** 选项卡。在该屏幕上，为 **启动操作** 选择 **浏览器外应用程序**。接下来，保存项目设置，在 **解决方案资源管理器** 中右键单击 `NotifyApplication` 项目，然后选择 **设为启动项目**。按 `F5` 测试应用程序。当应用程序在浏览器外打开时，单击 **显示通知窗口** 按钮。如果一切顺利，你应该会在屏幕右下角看到通知窗口，如图 10-4 所示。请注意，通知消息右上角的“x”仅用于装饰——你需要添加额外的逻辑来实现实际的关闭功能。

![图 10-4](img/00132.jpeg)

**图 10-4.** 正在运行的 `NotifyApplication` 应用程序

## 网络摄像头/麦克风访问

Silverlight 支持从本地用户机器上安装的网络摄像头和麦克风进行捕获。在本节中，我们将探讨此功能并逐步完成一个示例。

### CaptureDeviceConfiguration 类

`CaptureDeviceConfiguration` 类为开发者提供了一些与网络摄像头和麦克风访问相关的辅助功能，包括列出用户机器上安装的不同音频和视频捕获设备的能力。此外，它还提供了验证和请求访问本地设备权限的函数。例如，如果你想请求设备访问权限，可以调用 `RequestDeviceAccess` 方法；或者，如果需要检查是否已授予访问权限，可以检查 `AllowedDeviceAccess` 属性。

### CaptureSource 类

`CaptureSource` 类提供来自给定捕获设备的音频和视频捕获功能，包括启动和停止捕获的方法，以及从捕获的视频中拍摄静态图像的方法。为了探索这些方法，让我们通过一个示例来实践。

#### 动手试一试：访问用户的网络摄像头和麦克风



在本示例中，你将访问本地用户机器上安装的摄像头和麦克风，从这些设备捕获源，并在 Silverlight 应用程序中显示。让我们开始吧！

1. 在 Visual Studio 2010 中创建一个新的 Silverlight 应用程序。将其命名为 `CameraAccess`，并允许 Visual Studio 创建一个名为 `CameraAccess.Web` 的 ASP.NET Web 应用程序来托管你的应用程序。

2. 按如下代码所示定义两列和两行，并将网格的 `Background` 设置为 `#333333`。

```xml
<Grid x:Name="LayoutRoot" Background="#333333">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition Height="240*" />
        <RowDefinition Height="60*" />
    </Grid.RowDefinitions>
</Grid>
```

3. 在第一行中添加一个跨越两列的 `Rectangle`。接着，在第二行的第一列中添加一个 `Content` 为“Start Capture”的 `Button`。在第二行的第二列中添加另一个 `Content` 为“Stop Capture”的 `Button`。将这三个控件的 `Margin` 都设置为 5，以便在控件之间提供一些间距。同时，将 `Click` 事件分别设置为 `StartCapture` 和 `StopCapture`。完成的用户界面应如图 10-5 所示。

```xml
<Grid x:Name="LayoutRoot" Background="#333333">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition Height="240*" />
        <RowDefinition Height="60*" />
    </Grid.RowDefinitions>
    <Rectangle
        Name="CaptureDisplay"
        Fill="White"
        Grid.ColumnSpan="2"
        Margin="5" />
    <Button
        Click="StartCapture"
        Content="Start Capture"
        Grid.Row="1"
        Grid.Column="0"
        Margin="5" />
    <Button
        Click="StopCapture"
        Content="Stop Capture"
        Grid.Row="1"
        Grid.Column="1"
        Margin="5" />
</Grid>
```

**图 10-5.** 完成的 `CameraAccess` 项目 UI

4. 确保两个点击事件在代码隐藏文件 `MainPage.xaml.cs` 中具有委托，如下所示。此外，添加一个名为 `source` 的 `CaptureSource` 变量。

```csharp
public partial class MainPage : UserControl
{
    CaptureSource source;

    public MainPage()
    {
        InitializeComponent();
    }

    private void StartCapture(object sender, RoutedEventArgs e)
    {
    }

    private void StopCapture(object sender, RoutedEventArgs e)
    {
    }
}
```

5. 现在，你将向 `StartCapture` 委托添加逻辑。首先检查是否已建立捕获源；如果是，则需要停止它。接着，创建一个新的 `CaptureSource` 实例，然后将 `VideoCaptureDevice` 设置为系统默认的视频捕获设备，将 `AudioCaptureDevice` 设置为默认的音频捕获设备。

```csharp
private void StartCapture(object sender, RoutedEventArgs e)
{
    if (source != null)
    {
        source.Stop();
    }

    source = new CaptureSource();
    source.VideoCaptureDevice =
        CaptureDeviceConfiguration.GetDefaultVideoCaptureDevice();
    source.AudioCaptureDevice =
        CaptureDeviceConfiguration.GetDefaultAudioCaptureDevice();
}
```

6. 设置好捕获设备后，现在需要创建一个 `VideoBrush`，它将用于填充你的 `Rectangle` 控件。将 `VideoBrush` 的源设置为捕获源，并将 `Fill` 属性设置为该 `VideoBrush`。

```csharp
private void StartCapture(object sender, RoutedEventArgs e)
{
    if (source != null)
    {
        source.Stop();
    }

    source = new CaptureSource();
    source.VideoCaptureDevice =
        CaptureDeviceConfiguration.GetDefaultVideoCaptureDevice();
    source.AudioCaptureDevice =
        CaptureDeviceConfiguration.GetDefaultAudioCaptureDevice();

    VideoBrush video = new VideoBrush();
    video.SetSource(source);
    CaptureDisplay.Fill = video;
}
```

7. 接下来，你需要检查是否有权限访问客户端的捕获设备。如果没有，你将尝试请求访问权限。如果获得访问权限，你将启动捕获源。



```csharp
private void StartCapture(object sender, RoutedEventArgs e)
{
    if (source != null)
    {
        source.Stop();
    }
    source = new CaptureSource();
    source.VideoCaptureDevice =
        CaptureDeviceConfiguration.GetDefaultVideoCaptureDevice();
    source.AudioCaptureDevice =
        CaptureDeviceConfiguration.GetDefaultAudioCaptureDevice();
    VideoBrush video = new VideoBrush();
    video.SetSource(source);
    CaptureDisplay.Fill = video;
    if (CaptureDeviceConfiguration.AllowedDeviceAccess ||
        CaptureDeviceConfiguration.RequestDeviceAccess())
    {
        source.Start();
    }
}
```

8. 现在你已经有了启动捕获的逻辑，但还需要一种方法来停止它。这要简单得多。首先，检查 `source` 是否存在；如果存在，则执行 `Stop` 方法。

```csharp
private void StopCapture(object sender, RoutedEventArgs e)
{
    if (source != null)
    {
        source.Stop();
    }
}
```

9. 按 `F5` 启动应用程序。当应用程序显示如图 10-6 所示时，单击 **开始捕获** 按钮。

***图 10-6.** 网络摄像头捕获应用程序*

10. 如果尚未授予访问权限，系统将提示你显示如图 10-7 所示的同意对话框，请求允许访问摄像头和麦克风。

***图 10-7.** 摄像头和麦克风访问的同意对话框*

11. 如果一切顺利，你应该会看到如图 10-8 所示的捕获视频。当你准备停止捕获时，只需单击 **停止捕获** 按钮。

***图 10-8.** CameraAccess 应用程序捕获音频和视频*

## 处理捕获的流

如果你希望实际处理原始音频和视频流，或者想要保存流数据，则需要创建一个实现 `AudioSink` 和 `VideoSink` 类的类。在实现这些类时，你需要提供多个回调的重写，包括 `OnCaptureStarted`、`OnCaptureStopped`、`OnFormatChange` 和 `OnSample`。处理来自音频或视频捕获的原始流的具体细节超出了本书的范围。有关此主题的更多信息，我推荐 Matthew MacDonald 所著的 *Pro Silverlight 5 in C#*（Apress，2012 年）。

## COM 互操作性

在构建富客户端应用程序时，有时你可能希望利用本地用户计算机上安装的现有应用程序和库。在 Silverlight 中，你可以访问本地安装的 COM 对象。大多数情况下，这是通过一个名为 `AutomationFactory` 的新类公开的，该类允许你执行 `CreateObject` 操作，该操作会激活并返回对已注册 COM 对象的引用。

让我们通过一个示例来了解。

### 动手实践：执行 EXE

在此示例中，你将使用新的 COM 互操作性功能通过 Silverlight 执行一个可执行文件。为了演示，请打开记事本应用程序。

1. 在 Visual Studio 2010 中创建一个新的 Silverlight 应用程序。将其命名为 `InvokeNotepad`，并允许 Visual Studio 创建一个名为 `InvokeNotepad.Web` 的 ASP.NET Web 应用程序来托管你的应用程序。

2. 创建项目后，你应该会看到 `MainPage.xaml` 文件。在 Silverlight 页面的 `LayoutRoot` 网格中，添加一个 `Button` 并设置其属性如下，同时连接 `Click` 事件：

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <Button
        Content="调用记事本"
        Width="100"
        Height="30"
        Name="button1"
        Click="button1_Click" />
</Grid>
```

3. 在 Silverlight 项目中添加对 `Microsoft.CSharp` 的引用，然后在代码隐藏文件 `MainPage.xaml.cs` 中，检查应用程序是否具有提升的权限。接下来，在代码顶部添加一个 `using` 语句，指向 `System.Runtime.InteropServices.Automation`。现在，你将使用 `AutomationFactory` 的 `CreateObject` 创建一个 `WScript.Shell` COM 对象的实例。


```csharp
private void button1_Click(object sender, RoutedEventArgs e)
{
    if (App.Current.HasElevatedPermissions)
    {
        using (dynamic cmd = AutomationFactory.CreateObject("WScript.Shell"))
        {
            cmd.Run(@"C:\WINDOWS\NOTEPAD.EXE", 1, true);
        }
    }
}
```

4. 由于 COM 互操作功能需要提升的权限，请打开你的 Silverlight 项目 `InvokeNotepad` 的属性。在项目属性中，选中 **在浏览器中运行时需要提升信任** 复选框，如图 10-9 所示。

***图 10-9.** InvokeNotepad 的项目属性*

5. 按 `F5` 测试应用程序。当应用程序显示后，点击 **调用记事本** 按钮。如果一切顺利，你应该会看到记事本打开，如图 10-10 所示。

***图 10-10.** 从 Silverlight 打开记事本*

## 将文件拖放到 Silverlight 应用程序上

桌面应用程序中用户已经非常习惯的一个功能是能够将文件直接拖放到应用程序上并执行某些操作。相比之下，在 Web 应用程序中，你一直受限于浏览功能，这对用户来说既不高效也不直观。然而，Silverlight 支持将文件直接拖放到 Silverlight 应用程序上的能力。目前，这仅限于文件，但从 API 可以看出，Silverlight 的未来版本很可能支持其他类型。

要在你的应用程序中启用拖放功能，你只需要在你的 UI 元素上启用一个属性：`AllowDrop`。如果你将 `AllowDrop` 设置为 `true`，你的应用程序就可以立即访问拖放目标功能。

一旦设置了 `AllowDrop`，你将拥有多个事件，这些事件允许你处理拖放到应用程序上的文件。`DragEnter`、`DragLeave` 和 `DragOver` 事件在拖放过程中触发，但你主要关注的是当文件实际拖放到控件上时发生的 `Drop` 事件。

### Drop 事件

当文件被拖放到启用了 `AllowDrop` 的控件上时，会触发 `Drop` 事件。这是启用 Silverlight 作为拖放目标时使用的主要事件。在 `Drop` 事件中，你可以通过 `DropEventArgs.Data` 属性获取有关文件列表的信息。

让我们通过一个示例来更详细地了解如何在 Silverlight 应用程序中启用文件拖放。

## 动手实践：将应用程序启用为拖放目标

在这个示例中，你将创建一个包含 `TextBlock` 的简单 Silverlight 应用程序。然后，你将启用该应用程序作为拖放目标。当文件被拖放时，如果它是一个扩展名为 `*.txt` 的文本文档，你将在 `TextBlock` 控件中显示文件的内容。让我们开始吧。

1. 在 Visual Studio 2010 中创建一个新的 Silverlight 应用程序。将其命名为 `SilverlightDropTarget`，并允许 Visual Studio 创建一个名为 `SilverlightDropTarget.Web` 的 ASP.NET Web 应用程序来托管你的应用程序。

2. 项目创建后，你应该会看到 `MainPage.xaml` 文件。首先，将网格的 `AllowDrop` 属性设置为 `True`。然后，在 Silverlight 页面的 `LayoutRoot` 网格中，添加一个名为 `FileContents` 的 `TextBlock`，并将 `Margin` 设置为 `10`，`TextWrapping` 属性设置为 `Wrap`。

```xml
<Grid AllowDrop="True" x:Name="LayoutRoot" Background="White">
    <TextBlock
        Margin="10"
        TextWrapping="Wrap"
        Name="FileContents" />
</Grid>
```

3. 现在将注意力转向代码隐藏文件 `MainPage.xaml.cs`。首先添加对 `System.IO` 命名空间的 `using` 引用，然后在构造函数中挂接 `Drop` 事件。

```csharp
public MainPage()
{
    InitializeComponent();
    LayoutRoot.Drop += new DragEventHandler(LayoutRoot_Drop);
}
```


4. 接下来，在 `LayoutRoot_Drop` 事件中，你将开始处理拖放的文件。首先，确保拖放到应用程序上的数据不为空。然后，创建一个 `IDataObject`，并将其设置为传入事件的 `DragEventArgs.Data` 属性。接着，你可以使用 `GetData` 方法获取拖放的文件集合。

```
void LayoutRoot_Drop(object sender, DragEventArgs e)
{
    if (e.Data != null)
    {
        IDataObject obj = e.Data;
        FileInfo[] files = obj.GetData(DataFormats.FileDrop) as FileInfo[];
    }
}
```

5. 获取文件集合后，你可以创建一个 `foreach` 语句来遍历集合中的每个文件。对于每个实例，你将检查文件扩展名。如果扩展名是 `.txt`，则使用 `StreamReader` 打开文件并读取其内容。读取内容后，将其设置为 `FileContents` `TextBlock` 的 `Text` 属性。

```
void LayoutRoot_Drop(object sender, DragEventArgs e)
{
    if (e.Data != null)
    {
        IDataObject obj = e.Data;
        FileInfo[] files = obj.GetData(DataFormats.FileDrop) as FileInfo[];
        foreach (FileInfo file in files)
        {
            if (file.Extension.Equals(".txt"))
            {
                using (Stream stream = file.OpenRead())
                {
                    using (StreamReader reader = new StreamReader(stream))
                    {
                        FileContents.Text = reader.ReadToEnd();
                    }
                }
            }
        }
    }
}
```

6. 现在你将测试应用程序，但首先检查要拖放到应用程序上的文件。文件名为 `DropMe.txt`，其内容如图 10-11 所示。

![图 10-11. DropMe.txt 文件的内容](img/00150.jpeg)

7. 按 `F5` 启动应用程序。应用程序打开后，将 `DropMe.txt` 拖放到应用程序上。你应该会看到光标显示如图 10-12 所示。

![图 10-12. 将 DropMe.txt 拖放到 Silverlight 应用程序上](img/00075.jpeg)

8. 拖放文件后，如果一切顺利，你应该会看到文件内容显示在 `TextBlock` 中，如图 10-13 所示。

![图 10-13. 文件成功拖放到 Silverlight 应用程序上](img/00069.jpeg)

## 总结

在本章中，你了解了 Silverlight 中的一些新功能，这些功能使开发者能够访问用户机器设备和操作系统功能。这些特性让开发者能够使他们的 Silverlight 应用程序非常丰富且用户友好。在下一章中，我们将开始介绍 Expression Blend，这是一个用于设计基于 XAML 的应用程序的新工具。

## 第 11 章：Expression Blend 简介

到目前为止，本书主要关注使用 Visual Studio 2010 创建 Silverlight 应用程序。Visual Studio 为开发者提供了一个强大的集成开发环境（IDE），用于开发丰富的交互式（或互联网）应用程序（RIA）。然而，你可能希望你的 Silverlight 应用程序包含一些复杂的设计元素，在这种情况下，手动编辑 XAML 并不有趣。为了解决这个问题，微软创建了 Expression Blend，这是一个专为可视化编辑 XAML 文档而构建的产品。

Visual Studio 旨在满足开发者的需求，而 Expression Blend 则是为设计师打造的。正如你所见，Silverlight 在分离应用程序的外观和逻辑方面做得非常出色，因此开发者和设计师可以并肩工作。ASP.NET 在实现这种分离方面取得了一些进展，但在许多方面仍有不足。我认为你会发现 Silverlight 在这种分离上达到了一个新的层次，使得设计师和开发者能够真正并行地设计应用程序，这变得更加实用。



