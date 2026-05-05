# Silverlight 中的数据绑定

Silverlight 中的数据绑定是通过使用 `Binding` 类来实现的。`Binding` 类包含两个组件——源和目标——以及一个定义两者绑定方式的属性，称为*绑定模式*。源是要绑定的数据，目标是控件中要绑定数据的属性，而模式则定义了数据在源和目标之间传递的方式（单向、一次性或双向）。你将在接下来的练习中了解其工作原理。

要定义控件属性的绑定，你需要使用 XAML 标记扩展，例如 `{Binding <*路径*>}`。例如，要将 `TextBox` 的 `Text` 属性绑定到数据源的 `FirstName` 元素，可以使用以下 XAML：

```
<TextBox Text="{Binding FirstName }" />
```

## 动手试一试：Silverlight 中的简单数据绑定

为了帮助解释 Silverlight 中的数据绑定，让我们构建一个非常简单的应用程序。该应用程序将包含一个 `Book` 对象，该对象包含两个属性：`Title` 和 `ISBN`。这些属性将绑定到两个 `TextBox` 控件。图 5-2 显示了该示例的最终结果。

**图 5-2.** 简单数据绑定示例

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 5 章 — 数据绑定与 Silverlight 列表控件

1. 在 Visual Studio 2010 中创建一个新的 Silverlight 应用程序。将项目命名为 `BasicDataBinding`，并允许 Visual Studio 创建一个 Web 应用程序项目来托管你的应用程序。

2. 编辑 `MainPage.xaml` 文件，定义两列和六行网格。在第 1 列的每一行放置一个 `TextBlock`，在第 2 列的每一行放置一个 `TextBox`。同时，添加一些边距和对齐设置以改善布局。页面代码如下：

```
<Grid x:Name="LayoutRoot" Background="White">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition />
        <RowDefinition />
        <RowDefinition />
        <RowDefinition />
        <RowDefinition />
        <RowDefinition />
    </Grid.RowDefinitions>
    <TextBlock Text="Book Title"
               VerticalAlignment="Center"
               Margin="5" />
    <TextBlock Text="ISBN-13"
               VerticalAlignment="Center"
               Margin="5"
               Grid.Row="1" />
    <TextBox Text="{Binding Title}"
             Height="24"
             Margin="5"
             Grid.Column="1" />
    <TextBox Text="{Binding ISBN}"
             Height="24"
             Margin="5"
             Grid.Column="1" Grid.Row="1" />
    <TextBlock Text="Book Title"
               VerticalAlignment="Center"
               Margin="5"
               Grid.Row="2" />
    <TextBlock Text="ISBN-13"
               VerticalAlignment="Center"
               Margin="5"
               Grid.Row="3" />
    <TextBox Text="{Binding Title}"
             Height="24"
             Margin="5"
             Grid.Column="1" Grid.Row="2" />
    <TextBox Text="{Binding ISBN}"
             Height="24"
             Margin="5"
             Grid.Column="1" Grid.Row="3" />
</Grid>
```

3. 接下来，编辑代码隐藏文件 `MainPage.xaml.cs`。为应用程序添加一个 `Loaded` 事件处理程序，该处理程序将在客户端加载应用程序时触发。通过以下源代码实现：

```
public partial class MainPage : UserControl
{
    public MainPage()
    {
        InitializeComponent();
        this.Loaded += new RoutedEventHandler(Page_Loaded);
    }

    void Page_Loaded(object sender, RoutedEventArgs e)
    {
    }
}
```

4. 现在你需要添加一个类来定义 `Book` 对象。在 `MainPage` 类下方，添加以下类定义：

```
namespace BasicDataBinding
{
    public partial class MainPage : UserControl
    {
        public MainPage()
        {
            InitializeComponent();
            this.Loaded += new RoutedEventHandler(Page_Loaded);
        }

        void Page_Loaded(object sender, RoutedEventArgs e)
        {
        }
    }

    public class Book
    {
        public string Title { get; set; }
        public string ISBN { get; set; }
    }
}
```

5. 既然已经定义了 `Book`，你需要创建一个 `Book` 实例并将其设置为 `LayoutRoot` 的 `DataContext`，如下所示：

```
void Page_Loaded(object sender, RoutedEventArgs e)
{
    Book b = new Book()
    {
        Title = "Beginning Silverlight: From Novice to Professional",
        ISBN = "978-1430229889"
    };
    this.LayoutRoot.DataContext = b;
}
```



6. 当您为不同控件设置绑定定义时，这些控件并不知道它们将从何处获取数据。`DataContext` 属性为参与数据绑定的控件设置数据上下文。`DataContext` 属性可以直接在控件上设置。如果某个控件没有指定 `DataContext` 属性，它将向其父级查找数据上下文。

这种模型的好处在于，如果您查看页面前面的 XAML，几乎看不出控件从哪里获取数据。这实现了极高程度的代码分离，允许设计人员设计 XAML 用户界面，而开发人员则与设计人员协同工作，定义控件如何绑定到其数据源的具体细节。

7. 此时，您可以继续并开始调试应用程序。如果一切顺利，您将看到四个文本框填充了来自 `Book` 实例的数据。（参见图 5-2。）

8. 在应用程序运行时，将第一个文本框中的书名改为“Beginning Silverlight”，即删除“From Novice to Professional”部分。

9. 您可能会认为，由于第三个文本框绑定到相同的数据，它会自动更新以反映此更改。然而，要使这种双向绑定生效，还需要完成几项工作。

10. 一个问题是，当前 `Book` 类不支持通知绑定的客户端其属性的更改。换句话说，当 `Book` 中的属性发生变化时，该类不会通知绑定到该类的 `TextBox` 实例。您可以通过为每个属性创建更改事件来解决此问题。但这远非理想方案；幸运的是，有一个接口可以让类实现，从而为您处理此问题。这个接口就是 `INotifyPropertyChanged`。让我们使用它。

11. 修改 `Book` 类定义，使其继承自 `INotifyPropertyChanged`。请注意，当您继承自 `INotifyPropertyChanged` 时，需要添加 `using System.ComponentModel`。幸运的是，Visual Studio 会帮助您完成此操作，如图 5-3 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00035.jpeg)

第 5 章  数据绑定与 Silverlight 列表控件

***图 5-3.** 当您需要添加 `System.ComponentModel` 命名空间时，Visual Studio 会提供帮助。*

12. 接下来，您可以让 Visual Studio 为您做更多工作。添加 `using System.ComponentModel` 语句后，右键单击 `INotifyPropertyChanged`，然后从弹出菜单中选择 **实现接口** ➤ **实现接口**，如图 5-4 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00257.jpeg)

第 5 章  数据绑定与 Silverlight 列表控件

***图 5-4.** Visual Studio 还会帮助实现 `INotifyPropertyChanged` 接口。*

13. 现在 Visual Studio 已向您的类添加了一个新的公共事件：

```
public class Book : INotifyPropertyChanged
{
    public string Title { get; set; }
    public string ISBN { get; set; }
    public event PropertyChangedEventHandler PropertyChanged;
}
```

14. 接下来，您需要创建一个便捷方法来触发 `PropertyChanged` 事件。将其命名为 `FirePropertyChanged`，如下代码所示：

```
public class Book : INotifyPropertyChanged
{
    public string Title { get; set; }
    public string ISBN { get; set; }
    public event PropertyChangedEventHandler PropertyChanged;

    void FirePropertyChanged(string property)
    {
        if (PropertyChanged != null)
        {
            PropertyChanged(this,
                new PropertyChangedEventArgs(property));
        }
    }
}
```

15. 现在，您需要通过添加私有成员和完整的 get/set 定义来扩展简化属性，以定义 get 和 set 操作，如下代码所示。`get` 就像普通的 get 操作，只需返回内部成员值。对于 `set`，您首先设置内部成员值，然后调用 `FirePropertyChanged` 方法，并将属性名称传递给它。



```csharp
public class Book : INotifyPropertyChanged
{
    private string _title;
    private string _isbn;

    public string Title
    {
        get { return _title; }
        set
        {
            _title = value;
            FirePropertyChanged("Title");
        }
    }

    public string ISBN
    {
        get { return _isbn; }
        set
        {
            _isbn = value;
            FirePropertyChanged("ISBN");
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    void FirePropertyChanged(string property)
    {
        if (PropertyChanged != null)
        {
            PropertyChanged(this, new PropertyChangedEventArgs(property));
        }
    }
}
```

16. 完成上述步骤后，你的类已配置好，可以通知绑定的客户端有关 `Title` 和 `ISBN` 属性的更改。但你还需要再执行一步。默认情况下，当你将源绑定到目标时，`BindingMode` 设置为 `OneWay` 绑定，这意味着源会将数据发送到目标，但目标不会将数据更改发送回源。要让目标更新源，你需要实现双向（`TwoWay`）绑定。

> **注意：** 之前我提到 `BindingMode` 有三种选项。第三种选项是 `OneTime` 绑定。在此模式下，当对象被设置为 `DataContext` 时，值会被发送到目标控件属性。但是，当源值更改时，目标属性的值不会更新。

17. 要更改为双向绑定，请在控件上定义 `{Binding}` 时添加 `Mode=TwoWay` 参数，如下所示：

```xml
<TextBlock Text="Book Title"
          VerticalAlignment="Center"
          Margin="5" />
<TextBlock Text="ISBN-13"
          VerticalAlignment="Center"
          Margin="5"
          Grid.Row="1" />
<TextBox Text="{Binding Title, Mode=TwoWay}"
         Height="24"
         Margin="5"
         Grid.Column="1" />
<TextBox Text="{Binding ISBN, Mode=TwoWay}"
         Height="24"
         Margin="5"
         Grid.Column="1" Grid.Row="1" />
<TextBlock Text="Book Title"
          VerticalAlignment="Center"
          Margin="5"
          Grid.Row="2" />
<TextBlock Text="ISBN-13"
          VerticalAlignment="Center"
          Margin="5"
          Grid.Row="3" />
<TextBox Text="{Binding Title, Mode=TwoWay}"
         Height="24"
         Margin="5"
         Grid.Column="1" Grid.Row="2" />
<TextBox Text="{Binding ISBN, Mode=TwoWay}"
         Height="24"
         Margin="5"
         Grid.Column="1" Grid.Row="3" />
```

18. 重新生成并运行你的应用程序。更新任意字段，并将焦点保持在控件上。你会看到双向绑定被触发，相应的字段也会更新，如图 5-5 所示。

**图 5-5.** 双向绑定效果

恭喜！你刚刚创建了一个支持双向数据绑定的 Silverlight 应用程序。接下来，我们将继续学习如何将数据列表绑定到 Silverlight 提供的两个列表控件：`DataGrid` 和 `ListBox`。

## 元素到元素绑定

除了将元素绑定到数据之外，你还可以将它们直接绑定到其他元素，这可以显著提高代码的可读性和效率。绑定到元素的语法与绑定到数据项的语法非常相似——唯一的区别在于绑定中指定了 `ElementName`，这很像将 `ItemsSource` 设置为 `Element`。例如，如果你想将控件的 `IsEnabled` 属性绑定到复选框的 `IsChecked` 属性，假设复选框名为 `EnableButton`，则绑定语法如下：

```xml
IsEnabled="{Binding IsChecked, Mode=OneWay, ElementName=EnableButton}"
```

请注意，该绑定与绑定到数据源时的绑定相同，只是我们添加了 `ElementName=EnableButton`。让我们在练习中尝试一下。

### 动手试一试：元素到元素绑定

为了帮助解释 Silverlight 中的元素到元素绑定，让我们构建一个简单的应用程序。该应用程序将包含一个按钮和一个复选框。当复选框被选中时，按钮启用；当复选框取消选中时，按钮禁用。让我们开始吧。



