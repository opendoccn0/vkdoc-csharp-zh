# 2. 将 `DataGrid` 添加到你的应用程序中
为此，只需在 XAML 中将 `DataGrid` 添加到根 `Grid`，并将 `Margin` 属性设置为 10，以便在网格周围留出一些间距。此外，将 `DataGrid` 命名为 `grid`。请注意，默认情况下，`Grid` 的 `AutoGenerateColumns` 属性设置为 `true`。如果你打算手动定义列，则需要将此属性设置为 `false`。但是，由于你希望网格自动创建列，因此可以简单地省略该属性。`DataGrid` 定义如下：
```xml
<Grid x:Name="LayoutRoot" Background="White">
    <sdk:DataGrid Name="grid" Margin="10" />
</Grid>
```

### 注意
为什么要使用 `<sdk:DataGrid>`？如第 4 章所述，`DataGrid` 包含在名为 `System.Windows.Controls.Data` 的程序集中，该程序集默认不会添加到 Silverlight 应用程序中。这样一来，如果你的应用程序不需要任何扩展控件，Silverlight 应用程序的文件体积就可以更小。

然而，若要在应用程序中添加 `DataGrid`，你需要引用该新程序集，并在 `UserControl` 定义中添加对该程序集的 `xmlns` 引用：
`xmlns:sdk="http://schemas.microsoft.com/winfx/2006/xaml/presentation/sdk"`

正如你所料，Visual Studio 可以为你完成所有工作。要在 Visual Studio 中使用此功能，请将 `DataGrid` 控件从工具箱拖放到应用程序中（或直接在工具箱中双击 `DataGrid`）。Visual Studio 会在 `.xaml` 页面顶部的 `UserControl` 中添加一个名为 `data` 的新 `xmlns` 引用。

# 3. 构建将绑定到 `DataGrid` 的类
接下来，构建将绑定到 `DataGrid` 的类。为简单起见，将该类命名为 `GridData`，并为其提供三个属性：`Name`（字符串）、`Age`（整数）和 `Male`（布尔值）。同样为简单起见，创建一个静态方法，该方法将返回一个包含示例数据的 `ObservableCollection`（这需要为 `System.Collections.ObjectModel` 添加 `using` 子句），这些数据将绑定到网格。此外，直接在 `MainPage.xaml.cs` 文件中定义该类。在实际项目中这并非好做法，但就示例而言，这样做完全可行。理想情况下，你应将类定义在单独的文件中，甚至完全独立的项目和程序集中。`GridData` 类的代码如下：
```csharp
namespace SimpleDataGrid
{
    public partial class MainPage : UserControl
    {
        public MainPage()
        {
            InitializeComponent();
        }
    }

    public class GridData
    {
        public string Name { get; set; }
        public int Age { get; set; }
        public bool Male { get; set; }

        public static ObservableCollection<GridData> GetData()
        {
            ObservableCollection<GridData> data = new ObservableCollection<GridData>();

            data.Add(new GridData()
            {
                Name = "John Doe",
                Age = 30,
                Male = true
            });

            data.Add(new GridData()
            {
                Name = "Jane Doe",
                Age = 32,
                Male = false
            });

            data.Add(new GridData()
            {
                Name = "Jason Smith",
                Age = 54,
                Male = true
            });

            data.Add(new GridData()
            {
                Name = "Kayli Jayne",
                Age = 25,
                Male = false
            });

            return data;
        }
    }
}
```

### 注意
当将数据集合绑定到 `DataGrid` 或 `ListBox` 时，你可能会倾向于使用 `List` 泛型类。使用 `List` 类的问题在于它没有内置的集合更改通知。要将 `DataGrid` 和 `ListBox` 绑定到会动态更新的数据，应使用 `ObservableCollection` 泛型类。`ObservableCollection` 类表示一个动态数据集合，当集合中的项被添加、移除或刷新时，它会提供内置通知。

# 4. 连接 XAML 和类
现在你已经定义了 XAML 和类，可以将它们连接起来。为此，首先为页面的 `Loaded` 事件创建一个事件处理程序，如下所示：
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
    }
}
```

# 5. 在页面加载时绑定数据
当页面加载时，你需要调用 `GridData` 类中的 `GetData()` 方法，并将其绑定到 `DataGrid` 的 `ItemsSource` 属性，如下所示：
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
        this.grid.ItemsSource = GridData.GetData();
    }
}
```

# 6. 生成并运行应用程序
生成并运行应用程序。如果一切正常，你应该会看到 `DataGrid` 显示出来。（参见图 5-8。）

让我们花点时间操作一下这个 `DataGrid`，探索它的一些功能。首先，如果你点击任意列标题，会发现排序功能是自动启用的，如图 5-9 所示。

接下来，如果将光标放在某一列的边缘，就可以用鼠标点击并拖动该列的边缘来调整列宽，如图 5-10 所示。同样，这一功能也是 `DataGrid` 丰富的客户端功能中免费提供的。

最后，如果你在某个列标题上按住鼠标左键，然后向左或向右拖拽到另一个列标题的边缘，你会看到列标题移动，并且列之间会出现一条深灰色边框。例如，将 `Male` 列点击并拖拽到 `Age` 列的左侧，如图 5-11 所示。当两列之间出现深灰色边框时，松开鼠标，你就会看到 `Male` 列现在出现在 `DataGrid` 中 `Age` 列的左侧。

## 图片引用
[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00110.jpeg)

![](img/00072.jpeg)

第 5 章 — 数据绑定与 Silverlight 列表控件

**图 5-9.** `DataGrid` 中的排序功能

**图 5-10.** 在 `DataGrid` 中调整列宽

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00292.jpeg)

第 5 章 — 数据绑定与 Silverlight 列表控件

**图 5-11.** 列重排操作

你会同意，仅通过以下代码定义一个 `DataGrid` 就能获得如此开箱即用的功能，确实非常出色：

```
<sdk:DataGrid x:Name="grid" Margin="10" />
```

现在你已经实现了一个简单的 `DataGrid` 示例，让我们探索一些其他可用的选项。

## 列集合

在前面的示例中，你允许 `DataGrid` 根据绑定的数据自动生成列。这并非新概念——自 `ASP.NET` 最初发布以来，数据网格组件就一直具备此功能。但如果你希望对 `DataGrid` 中创建的列拥有更多控制权呢？如果你想添加一个包含更复杂信息（如图像）的列呢？你可以通过先将网格的 `AutoGenerateColumns` 属性设置为 `false` 来实现。然后，你需要手动生成列。

在 `DataGrid` 中，列是通过 `Columns` 集合来定义的。以下是在 XAML 中设置 `Columns` 集合的示例。请注意，它将 `AutogenerateColumns` 属性设置为 `False`。如果忽略此设置，除了在 `Columns` 集合中定义的列之外，你还会得到所有自动生成的列。

```
<sdk:DataGrid x:Name="grid" Margin="10" AutoGenerateColumns="False">
    <sdk:DataGrid.Columns>
    </sdk:DataGrid.Columns>
</sdk:DataGrid>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 5 章 — 数据绑定与 Silverlight 列表控件

你可以在 `Columns` 集合中放置三种类型的列：文本列（`DataGridTextColumn`）、复选框列（`DataGridCheckBoxColumn`）和模板列（`DataGridTemplateColumn`）。所有列类型都继承自 `DataGridColumn` 类型。表 5-1 列出了适用于所有三种列类型的一些重要属性。

**表 5-1.** `DataGridColumn` 属性

| 属性 | 描述 |
| --- | --- |
| `CanUserReorder` | 开启或关闭用户拖拽列以重新排序的功能 |
| `CanUserResize` | 开启或关闭用户用鼠标调整列宽的功能 |
| `DisplayIndex` | 确定列在 `DataGrid` 中显示的顺序 |
| `Header` | 定义列标题的内容 |
| `IsReadOnly` | 确定列是否可由用户编辑 |
| `MaxWidth` | 设置列的最大宽度（以像素为单位） |
| `MinWidth` | 设置列的最小宽度（以像素为单位） |
| `Visibility` | 确定列是否对用户可见 |
| `Width` | 设置列的宽度，或可设置为自动调整大小模式 |

`DataGridTextColumn`