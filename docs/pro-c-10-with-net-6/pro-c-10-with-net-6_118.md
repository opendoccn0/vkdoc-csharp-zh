# 框架数据绑定

该框架提供了丰富的数据绑定生态系统，几乎可以完全在标记中处理。这还能让你确保当源或目标的值发生变化时，两者保持同步。

###### 构建数据绑定选项卡

使用文档大纲编辑器，将第二个选项卡的 `Grid` 更改为 `StackPanel`。现在，使用 Visual Studio 的工具箱和属性编辑器构建以下初始布局：

```xml
<TabItem x:Name="tabDataBinding" Header="数据绑定">
    <StackPanel Width="250">
        <Label Content="移动滚动条以查看当前值"/>
        <!-- 滚动条的值是此数据绑定的源。 -->
        <ScrollBar x:Name="mySB" Orientation="Horizontal" Height="30"
            Minimum = "1" Maximum = "100" LargeChange="1" SmallChange="1"/>
        <!-- 标签的内容将绑定到滚动条！ -->
        <Label x:Name="labelSBThumb" Height="30" BorderBrush="Blue"
            BorderThickness="2" Content = "0"/>
    </StackPanel>
</TabItem>
```

请注意，`ScrollBar` 对象（此处命名为 `mySB`）已配置为范围在 1 到 100 之间。目标是确保当你重新定位滚动条的滑块（或单击左/右箭头）时，`Label` 会自动更新为当前值。目前，`Label` 控件的 `Content` 属性设置为值 `"0"`；但你将通过数据绑定操作来更改它。

###### 建立数据绑定

在 XAML 中定义绑定的关键要素是 `{Binding}` 标记扩展。虽然你可以通过 Visual Studio 定义绑定，但直接在标记中操作也同样简单。将名为 `labelSBThumb` 的 `Label` 的 `Content` 属性编辑为以下内容：

```xml
<Label x:Name="labelSBThumb" Height="30" BorderBrush="Blue" BorderThickness="2"
    Content = "{Binding Path=Value, ElementName=mySB}"/>
```

注意分配给 `Label` 的 `Content` 属性的值。`{Binding}` 语句表示一个数据绑定操作。`ElementName` 值代表数据绑定操作的源（`ScrollBar` 对象），而 `Path` 指示要绑定的属性，在此例中为滚动条的 `Value`。

如果再次运行程序，你会发现当你移动滑块时，标签的内容会根据滚动条的值进行更新！

###### DataContext 属性

你可以在 XAML 中使用另一种格式定义数据绑定操作，通过显式地将 `DataContext` 属性设置为绑定操作的源，来分解 `{Binding}` 标记扩展指定的值，如下所示：

```xml
<!-- 通过 DataContext 分解对象/值 -->
<Label x:Name="labelSBThumb" Height="30" BorderBrush="Blue" BorderThickness="2"
    DataContext = "{Binding ElementName=mySB}" Content = "{Binding Path=Value}" />
```

在当前示例中，如果你以这种方式修改标记，输出结果将是相同的。鉴于此，你可能会想知道何时需要显式设置 `DataContext` 属性。这样做很有用，因为子元素可以在标记树中继承其值。

通过这种方式，你可以轻松地为一系列控件设置相同的数据源，而不必为多个控件重复编写一堆冗余的 `"{Binding ElementName=X, Path=Y}"` XAML 值。例如，假设你已向此选项卡的 `StackPanel` 中添加了以下新的 `Button`（稍后你会明白它为什么这么大）：

```xml
<Button Content="点击" Height="200"/>
```

你可以使用 Visual Studio 为多个控件生成数据绑定，但不如尝试使用 XAML 编辑器手动输入修改后的标记，如下所示：

```xml
<!-- 注意 StackPanel 设置了 DataContext 属性。 -->
<StackPanel Background="#FFE5E5E5" DataContext = "{Binding ElementName=mySB}">
    ...
    <!-- 现在两个 UI 元素都以独特的方式使用滚动条的值。 -->
    <Label x:Name="labelSBThumb" Height="30" BorderBrush="Blue" BorderThickness="2"
        Content = "{Binding Path=Value}"/>
    <Button Content="点击" Height="200" FontSize = "{Binding Path=Value}"/>
</StackPanel>
```

在这里，你直接在 `StackPanel` 上设置了 `DataContext` 属性。因此，当你移动滑块时，不仅会看到 `Label` 上显示的当前值，还会看到 `Button` 的字体大小根据相同的值相应地增大或缩小（图 26-22 显示了一种可能的输出结果）。

**图 26-22.** 将 ScrollBar 值绑定到 Label 和 Button

###### 格式化绑定数据

`ScrollBar` 类型使用 `double` 来表示滑块的值，而不是预期的整数（例如，整型）。因此，当你拖动滑块时，会发现 `Label` 中显示各种浮点数（例如 61.0576923076923）。最终用户会觉得这相当不直观，因为他很可能期望看到整数（例如 61、62 和 63）。

如果你想要格式化数据，可以添加一个 `ContentStringFormat` 属性，传入一个自定义字符串和一个 .NET Core 格式说明符，如下所示：

```xml
<Label x:Name="labelSBThumb" Height="30" BorderBrush="Blue"
    BorderThickness="2" Content = "{Binding Path=Value}" ContentStringFormat="值为: {0:F0}"/>
```

如果格式规范中没有文本，则需要以一对空花括号开头，这是 XAML 的转义序列。这可以让处理器知道接下来的字符是字面量，而不是绑定语句。以下是更新后的 XAML：

```xml
<Label x:Name="labelSBThumb" Height="30" BorderBrush="Blue"
    BorderThickness="2" Content = "{Binding Path=Value}" ContentStringFormat="{}{0:F0}"/>
```

> **注意：** 如果你绑定的是控件的 `Text` 属性，可以直接在绑定语句中添加 `StringFormat` 名称-值对。它仅对于 `Content` 属性需要单独设置。

###### 使用 IValueConverter 进行数据转换

如果你需要做的不仅仅是格式化数据，可以创建一个实现 `System.Windows.Data` 命名空间中 `IValueConverter` 接口的自定义类。该接口定义了两个成员，允许你在目标和源之间执行转换（在双向数据绑定的情况下）。

定义此类后，你可以使用它来进一步限定数据绑定操作的处理过程。

你可以使用值转换器在 `Label` 控件中显示整数，而不是使用格式属性。为此，向项目类中添加一个新类（命名为 `MyDoubleConverter`）。接下来，添加以下内容：

```csharp
using System.Windows.Data;

namespace WpfControlsAndAPIs;

public class MyDoubleConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, System.Globalization.CultureInfo culture)
    {
        // 将 double 转换为 int。
        double v = (double)value;
        return (int)v;
    }

    public object ConvertBack(object value, Type targetType, object parameter, System.Globalization.CultureInfo culture)
    {
        // 此处不关心“双向”绑定，因此直接返回值。
        return value;
    }
}
```

当值从源（`ScrollBar`）传输到目标（`TextBox` 的 `Text` 属性）时，会调用 `Convert()` 方法。你会收到许多传入参数，但对于此转换，你只需要操作传入的对象，即当前的 `double` 值。你可以使用此类型将类型转换为整数并返回新数字。

当值从目标传递到源时（如果你启用了双向绑定模式），会调用 `ConvertBack()` 方法。在这里，你只需直接返回值。



`so` 让你可以在 `TextBox` 中输入一个浮点数值（例如 `99.9`），并在用户通过 `Tab` 键移出该控件时，自动将其转换为整数值（例如 `99`）。这种“免费”转换之所以发生，是因为在调用 `ConvertBack()` 之后，`Convert()` 方法被再次调用。如果你只是简单地从 `ConvertBack()` 返回 `null`，你的绑定就会看起来不同步，因为文本框仍然会显示一个浮点数。

要在标记中使用这个转换器，你首先需要创建一个本地资源，代表你刚刚构建的自定义类。不用担心添加资源的机制；接下来的几章会深入探讨这个主题。在 `Window` 开始标签之后添加以下内容：

```
<Window.Resources>
    <local:MyDoubleConverter x:Key="DoubleConverter"/>
</Window.Resources>
```

接下来，将 `Label` 控件的绑定语句更新为以下内容：

```
<Label x:Name="labelSBThumb" Height="30" BorderBrush="Blue"
BorderThickness="2" Content = "{Binding Path=Value,Converter={StaticResource
DoubleConverter}}" />
```

现在当你运行应用程序时，你只会看到整数。

###### 在代码中建立数据绑定

你也可以在代码中注册你的数据转换类。首先，清理数据绑定标签中 `Label` 控件的当前定义，使其不再使用 `{Binding}` 标记扩展。

```
<Label x:Name="labelSBThumb" Height="30" BorderBrush="Blue" BorderThickness="2" />
```

确保有一个 `using System.Windows.Data;`，然后在你的窗口构造函数中，调用一个名为 `SetBindings()` 的新私有辅助函数。在这个方法中，添加以下代码（并确保从构造函数中调用它）：

```
using System.Windows.Data;
...
namespace WpfControlsAndAPIs;
public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
        //ommitted for brevity
        SetBindings();
    }
    //ommited for brevity
    private void SetBindings()
    {
        // Create a Binding object.
        Binding b = new Binding
        {
            // Register the converter, source, and path.
            Converter = new MyDoubleConverter(),
            Source = this.mySB,
            Path = new PropertyPath("Value")
        };
        // Call the SetBinding method on the Label.
        this.labelSBThumb.SetBinding(Label.ContentProperty, b);
    }
}
```

这个函数中唯一看起来有点奇怪的部分是对 `SetBinding()` 的调用。注意，第一个参数调用了 `Label` 类的一个名为 `ContentProperty` 的静态只读字段。正如你将在本章后面学到的，你正在指定一个所谓的*依赖属性*。目前，你只需要知道，当你在代码中设置绑定时，第一个参数几乎总是要求你指定需要绑定的类名（在本例中是 `Label`），后跟对带有 `Property` 后缀的底层属性的调用。无论如何，运行应用程序表明 `Label` 只打印出整数。

## 构建 `DataGrid` 标签

前面的数据绑定示例说明了如何配置两个（或更多）控件以参与数据绑定操作。虽然这很有帮助，但也可以绑定来自 XML 文件、数据库数据和内存对象的数据。为了完成这个示例，你将设计标签控件的最后一个标签，使其显示从 `AutoLot` 数据库的 `Inventory` 表中获取的数据。

与其他标签一样，你首先将当前的 `Grid` 更改为 `StackPanel`。通过直接使用 Visual Studio 更新 XAML 来执行此操作。现在，在你的新 `StackPanel` 中定义一个名为 `gridInventory` 的 `DataGrid` 控件，如下所示：

```
<TabItem x:Name="tabDataGrid" Header="DataGrid">
    <StackPanel>
        <DataGrid x:Name="gridInventory" Height="288"/>
    </StackPanel>
</TabItem>
```

使用 NuGet 包管理器将以下包添加到你的项目中：

- `Microsoft.EntityFrameworkCore`
- `Microsoft.EntityFrameworkCore.SqlServer`
- `Microsoft.Extensions.Configuration`
- `Microsoft.Extensions.Configuration.Json`



如果你更倾向于使用 .NET Core 命令行界面（CLI）来添加包，请在解决方案目录下输入以下命令：

```
dotnet add WpfControlsAndAPIs package Microsoft.EntityFrameworkCore
dotnet add WpfControlsAndAPIs package Microsoft.EntityFrameworkCore.SqlServer
dotnet add WpfControlsAndAPIs package Microsoft.Extensions.Configuration
dotnet add WpfControlsAndAPIs package Microsoft.Extensions.Configuration.Json
```

接下来，右键点击解决方案，选择**添加** ➤ **现有项目**，然后从[第 23 章](https://doi.org/10.1007/978-1-4842-7869-7_23)添加 `AutoLot.Dal` 和 `AutoLot.Dal.Models` 项目，并添加对这些项目的项目引用。你也可以使用 CLI 通过以下命令添加引用（你需要根据项目位置和计算机操作系统调整路径）：

```
dotnet sln .\Chapter26_AllProjects.sln add ..\Chapter_23\AutoLot.Models
dotnet sln .\Chapter26_AllProjects.sln add ..\Chapter_23\AutoLot.Dal
dotnet add WpfControlsAndAPIs reference ..\Chapter_23\AutoLot.Models
dotnet add WpfControlsAndAPIs reference ..\Chapter_23\AutoLot.Dal
```

确认 `AutoLot.Dal` 对 `AutoLot.Dal.Models` 的项目引用仍然存在。将以下命名空间添加到 `MainWindow.xaml.cs` 中：

```csharp
using System.Linq;
using AutoLot.Dal.EfStructures;
using AutoLot.Dal.Repos;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
```

在 `MainWindow.cs` 中添加两个模块级属性，用于保存 `IConfiguration` 和 `ApplicationDbContext` 的实例。

```csharp
private IConfiguration _configuration;
private ApplicationDbContext _context;
```

添加一个名为 `GetConfigurationAndContext()` 的新方法来创建这些实例，并在构造函数中调用它。完整的方法如下所示：

```csharp
private void GetConfigurationAndDbContext()
{
    _configuration = new ConfigurationBuilder()
        .SetBasePath(Directory.GetCurrentDirectory())
        .AddJsonFile("appsettings.json", true, true)
        .Build();
    var optionsBuilder =
        new DbContextOptionsBuilder<ApplicationDbContext>();
    var connectionString =
        _configuration.GetConnectionString("AutoLot");
    optionsBuilder.UseSqlServer(connectionString,
        sqlOptions => sqlOptions.EnableRetryOnFailure());
    _context = new ApplicationDbContext(optionsBuilder.Options);
}
```

向项目添加一个名为 `appsettings.json` 的新 JSON 文件，并将其生成状态设置为**始终复制**。这可以通过在解决方案资源管理器中右键点击该文件，选择属性，然后在**复制到输出目录**设置中输入**始终复制**来完成。你也可以通过向项目文件添加以下内容来实现相同的效果：

```xml
<ItemGroup>
  <None Update="appsettings.json">
    <CopyToOutputDirectory>Always</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

将 JSON 文件更新为以下内容（根据你的环境更新连接字符串）：

```json
{
  "ConnectionStrings": {
    "AutoLotFinal": "server=.,5433;Database=AutoLot;User Id=sa;Password=P@ssw0rd;"
  }
}
```

打开 `MainWindow.xaml.cs`，添加一个名为 `ConfigureGrid()` 的最终辅助函数，并在配置好 `ApplicationDbContext` 之后从构造函数中调用它。你只需添加几行代码，如下所示：

```csharp
private void ConfigureGrid()
{
    using var repo = new CarRepo(_context);
    gridInventory.ItemsSource = repo.GetAllIgnoreQueryFilters().ToList()
        .Select(x=> new { x.Id, Make=x.MakeName, x.Color, x.PetName });
}
```

现在运行项目时，你会看到数据填充到网格中。如果你想让网格更美观一些，可以使用 Visual Studio 的属性窗口编辑网格，使其更具吸引力。

至此，当前示例就结束了。在后续章节中，你还会看到其他控件的实际应用；不过，现在你应该已经对在 Visual Studio 中构建 UI 以及手动使用 XAML 和 C# 代码的过程感到得心应手了。

##### 理解依赖属性的作用



与任何 .NET Core API 一样，WPF 在其实现中使用了 .NET Core 类型系统的每个成员（类、结构、接口、委托、枚举）以及每个类型成员（属性、方法、事件、常量数据、只读字段等）。然而，WPF 还支持一种独特的编程概念，称为*依赖属性*。

与“普通”的 .NET Core 属性（在 WPF 文献中通常称为 *CLR 属性*）类似，依赖属性可以使用 XAML 声明式地设置，也可以在代码文件中以编程方式设置。此外，依赖属性（像 CLR 属性一样）最终是为了封装类的数据字段而存在，并且可以配置为只读、只写或读写。

更有趣的是，在几乎所有情况下，你都会毫无察觉地发现自己实际上设置（或访问）的是一个依赖属性，而不是一个 CLR 属性！例如，WPF 控件从 `FrameworkElement` 继承的 `Height` 和 `Width` 属性，以及从 `ControlContent` 继承的 `Content` 成员，实际上都是依赖属性。

```
<!-- 设置三个依赖属性！ -->
<Button x:Name = "btnMyButton" Height = "50" Width = "100" Content = "OK"/>
```

鉴于这些相似之处，为什么 WPF 要为这样一个熟悉的概念定义一个新术语呢？答案在于依赖属性在类中是如何实现的。稍后你将看到一个编码示例；不过，从高层次来看，所有依赖属性都是按以下方式创建的：

- 首先，定义依赖属性的类在其继承链中必须包含 `DependencyObject`。
- 单个依赖属性在类中表示为 `DependencyProperty` 类型的公共、静态、只读字段。按照惯例，该字段的命名方式是在 CLR 包装器名称后加上 `Property` 后缀（参见最后一点）。
- `DependencyProperty` 变量通过静态调用 `DependencyProperty.Register()` 进行注册，这通常发生在静态构造函数中，或者在声明变量时内联进行。
- 最后，该类将定义一个对 XAML 友好的 CLR 属性，该属性调用 `DependencyObject` 提供的方法来获取和设置值。

一旦实现，依赖属性将提供许多强大的功能，这些功能被各种 WPF 技术所使用，包括数据绑定、动画服务、样式、模板等。简而言之，依赖属性的动机是提供一种基于其他输入值来计算属性值的方法。以下是其中一些关键优势的列表，这些优势远远超出了 CLR 属性中简单的数据封装：

- 依赖属性可以从父元素的 XAML 定义中继承其值。例如，如果你在 `Window` 的开始标签中为 `FontSize` 属性定义了一个值，那么该 `Window` 中的所有控件默认都会具有相同的字体大小。
- 依赖属性支持其 XAML 作用域内的元素设置值，例如 `Button` 设置 `DockPanel` 父元素的 `Dock` 属性。（回想一下，*附加属性*正是做这件事的，因为附加属性是依赖属性的一种形式。）
- 依赖属性允许 WPF 基于多个外部值计算一个值，这对于动画和数据绑定服务可能很重要。
- 依赖属性为 WPF 触发器提供基础设施支持（在处理动画和数据绑定时也经常使用）。

现在请记住，在许多情况下，你会以与普通 CLR 属性相同的方式与现有的依赖属性进行交互（这要归功于 XAML 包装器）。在上一节关于数据绑定的内容中，你看到如果需要在代码中建立数据绑定，必须在作为操作目标的对象上调用 `SetBinding()` 方法，并指定它将操作的*依赖属性*，如下所示：



`private void SetBindings()`

```
{
    Binding b = new Binding
    {
        // 注册转换器、源和路径。
        Converter = new MyDoubleConverter(),
        Source = this.mySB,
        Path = new PropertyPath("Value")
    };

    // 指定依赖属性！
    this.labelSBThumb.SetBinding(Label.ContentProperty, b);
}
```

在第 [28](https://doi.org/10.1007/978-1-4842-7869-7_28) 章中，当你研究如何通过代码启动动画时，会看到类似的代码。

```
// 指定依赖属性！
rt.BeginAnimation(RotateTransform.AngleProperty, dblAnim);
```

只有在编写自定义 WPF 控件时，才需要构建自己的自定义依赖属性。例如，如果你正在构建一个定义了四个自定义属性的 `UserControl`，并且希望这些属性能够很好地集成到 WPF API 中，那么你应该使用依赖属性逻辑来编写它们。

具体来说，如果你的属性需要成为数据绑定或动画操作的目标，如果属性必须在发生变化时广播通知，如果它必须能够作为 WPF 样式中的 `Setter` 工作，或者如果它必须能够从父元素接收值，那么普通的 CLR 属性是*不够*的。如果你使用普通的 CLR 属性，其他程序员确实可以获取和设置值；然而，如果他们尝试在 WPF 服务的上下文中使用你的属性，事情将不会按预期工作。因为你永远无法知道其他人可能希望如何与你的自定义 `UserControl` 类的属性进行交互，所以你应该养成在构建自定义控件时*始终*定义依赖属性的习惯。

## 检查现有的依赖属性

在学习如何构建自定义依赖属性之前，让我们先看看 `FrameworkElement` 类的 `Height` 属性在内部是如何实现的。相关代码如下所示（包含我添加的注释）：

```
// FrameworkElement 是 DependencyObject 的子类。
public class FrameworkElement : UIElement, IFrameworkInputElement,
    IInputElement, ISupportInitialize, IHaveResources, IQueryAmbient
{
    ...
    // 一个类型为 DependencyProperty 的静态只读字段。
    public static readonly DependencyProperty HeightProperty;

    // DependencyProperty 字段通常在类的静态构造函数中注册。
    static FrameworkElement()
    {
        ...
        HeightProperty = DependencyProperty.Register(
            "Height",
            typeof(double),
            typeof(FrameworkElement),
            new FrameworkPropertyMetadata((double) 1.0 / (double) 0.0,
                FrameworkPropertyMetadataOptions.AffectsMeasure,
                new PropertyChangedCallback(FrameworkElement.OnTransformDirty)),
            new ValidateValueCallback(FrameworkElement.IsWidthHeightValid));
    }

    // CLR 包装器，使用继承的 GetValue()/SetValue() 方法实现。
    public double Height
    {
        get { return (double) base.GetValue(HeightProperty); }
        set { base.SetValue(HeightProperty, value); }
    }
}
```

如你所见，依赖属性比普通的 CLR 属性需要更多的额外代码！实际上，依赖属性甚至可能比这里看到的更复杂（值得庆幸的是，许多实现比 `Height` 要简单）。

首先，请记住，如果一个类想要定义依赖属性，它必须在继承链中包含 `DependencyObject`，因为该类定义了 CLR 包装器中使用的 `GetValue()` 和 `SetValue()` 方法。由于 `FrameworkElement` *是* `DependencyObject` 的子类，因此满足了这一要求。

接下来，回想一下，保存属性实际值（在 `Height` 的情况下是 `double`）的实体被表示为一个类型为 `DependencyProperty` 的公共、静态、只读字段。按照惯例，该字段的名称应始终通过在相关 CLR 包装器的名称后添加 `Property` 后缀来命名，如下所示：`public static readonly DependencyProperty HeightProperty;`

鉴于依赖属性被声明为静态字段，它们通常是在类的静态构造函数中创建（并注册）的。



在类的静态构造函数中注册依赖属性。`DependencyProperty`对象通过调用静态方法`DependencyProperty.Register()`创建。该方法已被多次重载；然而，在`Height`属性的情况下，`DependencyProperty.Register()`的调用方式如下：

```
HeightProperty = DependencyProperty.Register(

"Height",

typeof(double),

typeof(FrameworkElement),

new FrameworkPropertyMetadata((double)0.0,

FrameworkPropertyMetadataOptions.AffectsMeasure,

new PropertyChangedCallback(FrameworkElement.OnTransformDirty)),

new ValidateValueCallback(FrameworkElement.IsWidthHeightValid));
```

`DependencyProperty.Register()`的第一个参数是类上普通 CLR 属性的名称（此处为`Height`），第二个参数是其所封装的基础数据类型（`double`）的类型信息。第三个参数指定了该属性所属类的类型信息（此处为`FrameworkElement`）。虽然这看起来有些冗余（毕竟`HeightProperty`字段已经定义在`FrameworkElement`类中），但这是 WPF 的一个巧妙之处，它允许一个类在另一个类上注册属性（即使该类定义已被密封！）。

在此示例中，传递给`DependencyProperty.Register()`的第四个参数才是真正赋予依赖属性独特风味的关键。这里传递了一个`FrameworkPropertyMetadata`对象，它描述了 WPF 应如何处理该属性的各种细节，包括回调通知（当属性值变化时是否需要通知其他对象）以及各种选项（由`FrameworkPropertyMetadataOptions`枚举表示），这些选项控制该属性会影响什么（它是否支持数据绑定？能否被继承？）。在本例中，`FrameworkPropertyMetadata`的构造函数参数分解如下：

```
new FrameworkPropertyMetadata(

// 属性的默认值。

(double)0.0,

// 元数据选项。

FrameworkPropertyMetadataOptions.AffectsMeasure,

// 指向属性变化时调用的方法的委托。

new PropertyChangedCallback(FrameworkElement.OnTransformDirty)

)
```

由于`FrameworkPropertyMetadata`构造函数的最后一个参数是一个委托，请注意其构造函数参数指向了`FrameworkElement`类上一个名为`OnTransformDirty()`的静态方法。我不打算展示此方法背后的代码，但请注意，每当您构建自定义依赖属性时，都可以指定一个`PropertyChangedCallback`委托，使其指向一个在属性值发生变化时被调用的方法。

这引出了传递给`DependencyProperty.Register()`方法的最后一个参数，即第二个类型为`ValidateValueCallback`的委托，它指向`FrameworkElement`类上的一个方法，该方法被调用来确保分配给属性的值是有效的。

```
new ValidateValueCallback(FrameworkElement.IsWidthHeightValid)
```

第 26 章 ■ WPF 控件、布局、事件和数据绑定

该方法包含了你通常期望在属性的`set`块中看到的逻辑（下一节将对此进行更详细的说明）。

```
private static bool IsWidthHeightValid(object value)

{

double num = (double) value;

return ((!DoubleUtil.IsNaN(num) && (num >= 0.0))

&& !double.IsPositiveInfinity(num));

}
```

在`DependencyProperty`对象注册完成后，最后一步是将该字段包装在一个普通的 CLR 属性中（此处为`Height`）。但请注意，`get`和`set`作用域并非简单地返回或设置一个类级别的`double`成员变量，而是通过`System.Windows.DependencyObject`基类中的`GetValue()`和`SetValue()`方法间接完成，如下所示：

```
public double Height

{

get { return (double) base.GetValue(HeightProperty); }

set { base.SetValue(HeightProperty, value); }

}
```

关于 CLR 属性包装器的重要说明


好的，这是根据您的要求和注意事项排版后的 Markdown 文档。

---

那么，简单回顾一下到目前为止的故事：依赖属性在 XAML 或代码中获取或设置值时，看起来就像普通的日常属性，但在幕后，它们是通过更复杂的编码技术实现的。请记住，进行这一系列操作的根本原因是为了构建一个自定义控件，该控件拥有需要与 WPF 服务（例如动画、数据绑定和样式）集成的自定义属性，而这些服务要求与依赖属性进行通信。

尽管实现依赖属性的一部分包括定义一个 CLR 包装器，但你绝不应在 set 块中放置验证逻辑。就此而言，依赖属性的 CLR 包装器除了调用 `GetValue()` 或 `SetValue()` 之外，不应执行任何其他操作。原因是 WPF 运行时的构建方式决定了，当你编写看似设置属性的 XAML 时，例如：

```xml
<Button x:Name="myButton" Height="100" .../>
```

运行时将完全绕过 `Height` 属性的 set 块，并*直接*调用 `SetValue()`！这种奇怪行为的原因与一种简单的优化技术有关。如果 WPF 运行时调用 `Height` 属性的 set 块，它必须执行运行时反射来确定 `DependencyProperty` 字段（由 `SetValue()` 的第一个参数指定）的位置，在内存中引用它，等等。如果你编写检索 `Height` 属性值的 XAML，情况也是如此——`GetValue()` 会被直接调用。

既然如此，为什么还需要构建这个 CLR 包装器呢？嗯，WPF XAML 不允许你在标记中调用函数，因此以下标记将是一个错误：

```xml
<!-- 不行！不能在 WPF XAML 中调用方法！ -->
<Button x:Name="myButton" this.SetValue("100") .../>
```

实际上，当你在标记中使用 CLR 包装器设置或获取值时，可以将其视为一种告诉 WPF 运行时的方式：“嘿！去帮我调用 `GetValue()`/`SetValue()`，因为我不能在标记中直接这样做！” 那么，如果你在代码中像这样调用 CLR 包装器呢：

```csharp
Button b = new Button();
b.Height = 10;
```

在这种情况下，如果 `Height` 属性的 set 块包含除调用 `SetValue()` 之外的代码，它*会*执行，因为 WPF XAML 解析器的优化并未参与其中。

要记住的基本规则是，在注册依赖属性时，使用 `ValidateValueCallback` 委托指向执行数据验证的方法。这确保了无论你是使用 XAML 还是代码来获取/设置依赖属性，都会发生正确的行为。

###### 构建自定义依赖属性

如果你在阅读本章节时感到有些头疼，这是完全正常的反应。构建依赖属性可能需要一些时间来适应。然而，无论好坏，这都是构建许多自定义 WPF 控件过程的一部分，所以让我们来看看如何构建一个依赖属性。

首先，创建一个名为 `CustomDependencyProperty` 的新 WPF 应用程序。现在，使用“项目”菜单，激活“添加用户控件 (WPF)”菜单选项，并创建一个名为 `ShowNumberControl.xaml` 的控件。

> **注意** 你将在第 [28](https://doi.org/10.1007/978-1-4842-7869-7_28) 章中了解更多关于 WPF `UserControl` 的详细信息，所以现在请按照所示步骤操作。

与窗口一样，WPF `UserControl` 类型有一个 XAML 文件和一个相关的代码文件。更新用户控件的 XAML，在 `Grid` 中定义一个单独的 `Label` 控件，如下所示：

```xml
<UserControl x:Class="CustomDepProp.ShowNumberControl"
             mc:Ignorable="d"
             d:DesignHeight="300" d:DesignWidth="300">
    <Grid>
        <Label x:Name="numberDisplay" Height="50" Width="200" Background="LightBlue"/>
    </Grid>
</UserControl>
```

在这个自定义控件的代码文件中，创建一个普通的、日常的 .NET Core 属性，该属性包装一个 `int` 并使用新值设置 `Label` 的 `Content` 属性，如下所示：

```csharp
public partial class ShowNumberControl : UserControl
{
    public ShowNumberControl()
    {
```


```csharp
InitializeComponent();
```

![](img/index-1232_1.jpg)

