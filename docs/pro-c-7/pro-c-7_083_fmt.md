# WPF MVVM 框架与数据绑定通知系统

## MVVM 框架概述

WPF 有多种 MVVM 框架可用，例如 `MVVMLite`、`Caliburn.Micro` 和 `Prism`（尽管 `Prism` 的功能远不止 MVVM 框架）。本章讨论 MVVM 模式以及 WPF 中支持实现该模式的特性。我将留给读者您去研究不同的框架，并选择最适合您应用需求的框架。

## WPF 绑定通知系统

WinForms 绑定系统的一个显著缺点是缺乏通知机制。如果视图中表示的数据通过编程方式更新，UI 也必须通过编程方式刷新以保持同步。这导致对控件的 `Refresh()` 调用过多，通常为了安全起见，调用次数会超过绝对必要的次数。虽然包含过多的 `Refresh()` 调用通常不会造成显著的性能问题，但如果调用不足，可能会对用户体验产生负面影响。

基于 XAML 的应用程序中内置的绑定系统通过将数据对象和集合开发为可观察对象，使您能够将它们连接到通知系统，从而解决了这个问题。每当可观察模型上的属性值发生变化，或可观察集合发生更改（例如，添加、删除或重新排序项目）时，都会引发一个事件（`NotifyPropertyChanged` 或 `NotifyCollectionChanged`）。绑定框架会自动监听这些事件的发生，并在它们触发时更新绑定的控件。更棒的是，作为开发人员，您可以控制哪些属性引发通知。听起来很完美，对吧？嗯，它并不完美。如果您完全手动设置可观察模型，可能会涉及相当多的代码。幸运的是，有一个开源框架可以使这个过程简单得多，您很快就会看到。

## 可观察模型和集合

在本节中，您将创建一个使用可观察模型和集合的应用程序。首先，创建一个名为 `WpfNotifications` 的新 WPF 应用程序。该应用程序将是一个主从表单，允许用户使用 `ComboBox` 选择特定的汽车，然后该汽车的详细信息将显示在下面的 `TextBox` 控件中。将 `MainWindow.xaml` 更新为以下标记：

您的窗口将类似于图 28-1。

![A340876_8_En_28_Fig1_HTML.jpg](img/A340876_8_En_28_Fig1_HTML.jpg)

**图 28-1.** 显示库存详细信息的主从窗口

`Grid` 控件上的 `IsSharedSizeScope` 标签设置子网格共享尺寸。标记为 `SharedSizeGroup` 的 `ColumnDefinitions` 将自动调整为相同的宽度，无需任何编程。在此示例中，如果 `Pet Name` 标签变得更长，`Vehicle` 列（位于不同的 `Grid` 控件中）将调整大小以匹配它，从而保持窗口外观整洁美观。

接下来，在解决方案资源管理器中右键单击项目名称，选择 **添加 ➤ 新建文件夹**，并将文件夹命名为 `Models`。在此新文件夹中，创建一个名为 `Inventory` 的类。初始类如下所示：

```csharp
public class Inventory
{
    public int CarId { get; set; }
    public string Make { get; set; }
    public string Color { get; set; }
    public string PetName { get; set; }
}
```

## 添加绑定和数据

下一步是为控件添加绑定语句。请记住，数据绑定语句围绕数据上下文展开，并且可以在控件本身或父控件上设置。在这里，您将把上下文设置在 `DetailsGrid` 上，因此包含的每个控件都将继承该数据上下文。将 `DataContext` 设置为 `ComboBox` 的 `SelectedItem` 属性。将包含详细控件的 `Grid` 更新为以下内容：

`DetailsGrid` 中的文本框将显示所选汽车的各个属性。为 `TextBox` 控件添加适当的文本属性和相关绑定，如下所示：

最后，向 `ComboBox` 添加数据。在 `MainWindow.xaml.cs` 中，创建一个新的 `Inventory` 记录列表，并将 `ComboBox` 的 `ItemsSource` 设置为该列表。同时，添加 `Notifications.Models` 命名空间的 `using` 语句。

```csharp
using WpfNotifications.Models;
// 为简洁起见省略
public partial class MainWindow : Window
{
    readonly IList _cars = new List();
    public MainWindow()
    {
        InitializeComponent();
        _cars.Add(new Inventory {CarId = 1, Color = "Blue", Make = "Chevy", PetName = "Kit"});
        _cars.Add(new Inventory {CarId = 2, Color = "Red", Make = "Ford", PetName = "Red Rider"});
        cboCars.ItemsSource = _cars;
    }
}
```

运行应用程序。您将看到车辆选择器中有两辆车可供选择。选择其中一辆，文本框将自动填充车辆详细信息。更改其中一辆车的颜色，选择另一辆车，然后返回您编辑过的车辆。您将看到新颜色确实仍然附加到该车辆上。这并不稀奇；您已经在之前的示例中见识过 XAML 数据绑定的强大功能。

## 以编程方式更改车辆数据

虽然前面的示例按预期工作，但如果数据以编程方式更改，UI 将不会反映这些更改，除非您对应用程序进行编程以刷新数据。为了演示这一点，为 `btnChangeColor Button` 添加一个事件处理程序，如下所示：

在 `BtnChangeColor_Click()` 事件处理程序中，使用 `ComboBox` 的 `SelectedItem` 属性从汽车列表中定位所选记录，并将颜色更改为 `Pink`。代码如下所示：

```csharp
private void BtnChangeColor_Click(object sender, RoutedEventArgs e)
{
    _cars.First(x => x.CarId == ((Inventory)cboCars.SelectedItem)?.CarId).Color = "Pink";
}
```

运行应用程序，选择一辆车，然后单击 **Change Color** 按钮。没有任何可见的变化。选择另一辆车，然后返回最初选择的车辆。现在您将看到更新后的值。这对用户来说体验非常糟糕！

现在为 `btnAddCar` 按钮添加一个事件处理程序，如下所示：

在 `BtnAddCar_Click` 事件处理程序中，向 `Inventory` 列表添加一条新记录。

```csharp
private void BtnAddCar_Click(object sender, RoutedEventArgs e)
{
    var maxCount = _cars?.Max(x => x.CarId) ?? 0;
    _cars?.Add(new Inventory { CarId=++maxCount,Color="Yellow",Make="VW",PetName="Birdie"});
}
```

运行应用程序，单击 **Add Car** 按钮，然后检查 `ComboBox` 的内容。即使您知道列表中有三辆车，也只显示了两辆！要解决这两个问题，您需要将 `Inventory` 类转换为可观察模型，并使用可观察集合来保存所有 `Inventory` 实例。

## 可观察模型

模型中属性数据更改但未在 UI 中显示的问题，可以通过在 `Inventory` 模型类上实现 `INotifyPropertyChanged` 接口来解决。`INotifyPropertyChanged` 接口包含一个事件：`PropertyChangedEvent`。XAML 绑定引擎会监听实现了 `INotifyPropertyChanged` 接口的类上每个绑定属性的此事件。该接口如下所示：

```csharp
public interface INotifyPropertyChanged
{
    event PropertyChangedEventHandler PropertyChanged;
}
```

将以下 `using` 语句添加到 `Inventory.cs` 类中：

```csharp
using System.ComponentModel;
using System.Runtime.CompilerServices;
```

接下来，在类上实现 `INotifyPropertyChanged` 接口，如下所示：

```markdown
# C# 数据绑定与可观察模型

## 实现 INotifyPropertyChanged

```csharp
public class Inventory : INotifyPropertyChanged
{
    // 为简洁起见省略
    public event PropertyChangedEventHandler PropertyChanged;
}
```

`PropertyChanged` 事件接受一个对象引用和一个 `PropertyChangedEventArgs` 类的新实例，如下例所示：

```csharp
PropertyChanged?.Invoke(this, new PropertyChangedEventArgs("Model"));
```

第一个参数是引发事件的对象实例。`PropertyChangedEventArgs` 构造函数接收一个字符串，用于指示已更改且需要更新的属性。当事件被引发时，绑定引擎会查找该实例上绑定到指定属性的所有控件。如果向 `PropertyChangedEventArgs` 传入 `String.Empty`，则该实例的所有绑定属性都会被更新。

你可以控制哪些属性参与自动更新。只有在 setter 中引发 `PropertyChanged` 事件的属性才会被自动更新。这通常包括模型类中的所有属性，但你可以根据应用程序需求选择省略某些属性。一种常见模式是创建一个辅助方法（通常命名为 `OnPropertyChanged`），由该方法代表各属性引发事件，而不是在每个参与属性的 setter 中直接引发事件。通常，这个辅助方法会放在模型的基类中。将以下方法和代码添加到 `Inventory.cs` 类中：

```csharp
protected void OnPropertyChanged([CallerMemberName] string propertyName = "")
{
    PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}
```

在 .NET 4.5 之前的版本中，你必须将属性的字符串名称传递给辅助方法。如果类的属性名发生了更改，你必须记得更新传递给辅助方法的字符串，否则更新将无法生效。从 .NET 4.5 开始，你可以利用 `[CallerMemberName]` 特性。该特性会将调用该方法的成员名称赋值给标记了该特性的参数，在本例中即 `propertyName` 参数。

接下来，更新 `Inventory` 类中的每个自动属性，使其拥有完整的 getter 和 setter，并包含一个支持字段。当值发生更改时，调用 `OnPropertyChanged` 辅助方法。以下是更新后的 `CarId` 属性：

```csharp
private int _carId;
public int CarId
{
    get => _carId;
    set
    {
        if (value == _carId) return;
        _carId = value;
        OnPropertyChanged();
    }
}
```

确保对类中的所有属性都执行相同的操作，然后重新运行应用程序。选择一辆车，点击“更改颜色”按钮。你将立即在 UI 中看到更改。第一个问题解决了！

## 使用 nameof

C# 6 中新增了 `nameof` 运算符，它可以提供传入 `nameof` 方法的项目的字符串名称。你可以在 setter 中调用 `OnPropertyChanged()` 时使用它，如下所示：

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

请注意，当你使用 `nameof` 方法时，不必从 `OnPropertyChanged` 中移除 `CallerMemberName` 特性（尽管它已变得不必要）。最终，是使用 `nameof` 方法还是 `CallerMemberName` 特性，取决于个人选择。

## 可观察集合

下一个要解决的问题是当集合内容发生变化时更新 UI。这通过实现 `INotifyCollectionChanged` 接口来完成。与 `INotifyPropertyChanged` 接口类似，该接口也公开一个事件，即 `CollectionChanged` 事件。与 `INotifyPropertyChanged` 事件不同，手动实现此接口不仅仅是调用 setter 中的方法。你需要创建一个完整的 `List` 实现，并在列表发生任何更改时引发 `CollectionChanged` 事件。

### 使用 ObservableCollections

幸运的是，有一种比创建自己的集合类简单得多的方法。`ObservableCollection<T>` 类实现了 `INotifyCollectionChanged`、`INotifyPropertyChanged` 和 `Collection<T>`，并且是 .NET Framework 的一部分。无需额外工作！要查看效果，请为 `System.Collections.ObjectModel` 添加一条 `using` 语句，然后将 `_cars` 的私有字段更新为以下内容：

```csharp
private readonly IList _cars = new ObservableCollection();
```

重新运行应用程序，点击“添加汽车”按钮。你将看到新记录正确显示。

## 实现脏标记

可观察模型的另一个优势是能够跟踪状态变化。虽然某些对象关系映射（ORM）工具（如 Entity Framework）提供了一些基本的状态跟踪，但使用可观察模型时，脏跟踪（跟踪对象的一个或多个值何时发生更改）变得非常简单。向 `Inventory` 类添加一个名为 `IsChanged` 的 `bool` 属性。确保像 `Inventory` 类中的其他属性一样调用 `OnPropertyChanged()`。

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

你需要在 `OnPropertyChanged()` 方法中将 `IsChanged` 属性设置为 `true`。同时，你还需要确保在更新 `IsChanged` 本身时不会将其设置为 `true`，否则会导致堆栈溢出异常！将 `OnPropertyChanged` 方法更新为以下内容（使用了前面讨论过的 `nameof` 方法）：

```csharp
protected virtual void OnPropertyChanged([CallerMemberName] string propertyName = "")
{
    if (propertyName != nameof(IsChanged))
    {
        IsChanged = true;
    }
    PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}
```

打开 `MainWindow.xaml`，向 `DetailsGrid` 添加一个额外的 `RowDefinition`。在 `Grid` 的末尾添加以下内容，其中包含一个 `Label` 和一个绑定到 `IsChanged` 属性的 `CheckBox`，如下所示：

如果你现在运行应用程序，你会看到每条记录都显示为已更改，即使你实际上没有更改任何内容！这是因为对象的创建会设置属性值，而设置任何值都会调用 `OnPropertyChanged()`。这会将对象的 `IsChanged` 属性设置为 `true`。要纠正此问题，请在对象初始化代码中将 `IsChanged` 属性设置为最后一个属性。打开 `MainWindow.xaml.cs`，将创建列表的代码更改为以下内容：

```csharp
_cars.Add(
    new Inventory {CarId = 1, Color = "Blue", Make = "Chevy", PetName = "Kit", IsChanged = false});
_cars.Add(
    new Inventory {CarId = 2, Color = "Red", Make = "Ford", PetName = "Red Rider", IsChanged = false});
```

重新运行应用程序，选择一辆车，点击“更改颜色”按钮。你将看到复选框被选中，同时颜色也更新了。

## 通过 UI 交互更新源

你可能会注意到，如果在 UI 中输入文本，“Is Changed”复选框实际上不会立即被选中，直到你从正在编辑的控件中跳出。这是因为 `TextBox` 绑定上的 `UpdateSourceTrigger` 属性。`UpdateSourceTrigger` 决定了什么事件（例如更改值、跳出等）会导致 UI 更新底层数据。有四个选项，如表 28-1 所示。

**表 28-1.** `UpdateSourceTrigger` 值

| 成员 | 含义 |
| --- | --- |
| `Default` | 设置为控件的默认值（例如，`TextBox` 控件为 `LostFocus`）。 |
| `Explicit` | 仅在调用 `UpdateSource` 方法时更新源对象。 |
| `LostFocus` | 当控件失去焦点时更新。这是 `TextBox` 控件的默认值。 |
| `PropertyChanged` | 属性更改后立即更新。这是 `CheckBox` 控件的默认值。 |

`TextBox` 的默认源触发器是 `LostFocus` 事件。通过将 Color `TextBox` 的绑定更新为以下 XAML，将其更改为 `PropertyChanged`：

现在，当你运行应用程序并开始在“颜色”文本框中输入时，复选框会立即被选中。你可能会问，为什么 `TextBox` 控件的默认值设置为 `LostFocus`。任何模型验证（稍后会介绍）都会与 `UpdateSourceTrigger` 协同触发。对于 `TextBox` 来说，这可能会导致错误持续闪烁，直到用户输入正确的值。例如，如果验证规则不允许 `TextBox` 中的字符少于五个，那么每次按键都会显示错误，直到用户输入五个或更多字符。在这种情况下，最好等待用户跳出 `TextBox`（完成文本更改后）再更新源。

## 使用 PropertyChanged.Fody 实现可观察模型

你可以想象，如果你有复杂的模型，实现 `INotifyPropertyChanged` 可能会相当繁琐。幸运的是，一些聪明的人已经解决了这个难题。有一个名为 `PropertyChanged.Fody` 的开源项目解决了这个问题。该项目是 `Fody` 项目（[`https://github.com/Fody/Fody/`](https://github.com/Fody/Fody/)）的扩展，`Fody` 是一个用于编织 .NET 程序集的开源工具。编织是在构建过程中操作生成的 IL 的过程。`PropertyChanged.Fody` 为你添加了 `INotifyPropertyChanged` 的所有样板代码，并且如果你有一个名为 `IsChanged` 的属性，当另一个属性发生变化时，它会被更新，就像你在本章前面的示例中手动操作一样。

> **注意**
>
> 你可以在 [`https://github.com/Fody/PropertyChanged`](https://github.com/Fody/PropertyChanged) 找到关于 `PropertyChanged` 项目的更多信息。

要安装必要的包，请右键单击你的项目名称，选择“管理 NuGet 包”，然后搜索并安装 `propertychanged.fody`。完成后，将你的 `Inventory` 类重命名为 `InventoryManual`，并创建一个新的 `Inventory` 类，如下所示：

```csharp
public class Inventory : INotifyPropertyChanged
{
    public bool IsChanged { get; set; }
    public int CarId { get; set; }
    public string Make { get; set; }
    public string Color { get; set; }
    public string PetName { get; set; }
    public event PropertyChangedEventHandler PropertyChanged;
}
```

当你的项目被编译时，任何实现了`INotifyPropertyChanged`的类都将拥有所有样板代码（包括更新 setter、处理`IsChanged`以及添加`OnPropertyChanged()`方法）。再次运行项目，你将看到所有更新和`IsChanged`功能按预期工作！

## 更新 Fody 包可能会破坏 PropertyChanged.Fody

PropertyChanged.Fody NuGet 包依赖于 Fody NuGet 包。PropertyChanged.Fody 清单中指定的 Fody 版本是 2.0.0，然而，当前版本的 Fody 是 2.1.2。如果你将 Fody 包更新到 2.1.2 版本，将会破坏 PropertyChanged.Fody 包，至少在撰写本文时是这样。这是因为 Fody 更新会覆盖`FodyWeavers.xml`文件并移除所有已添加的包。幸运的是，修复起来很容易。

打开`FodyWeavers.xml`文件，并确保其内容如下：

这将把 PropertyChanged.Fody 重新添加回你的项目中。

## 总结：通知与可观察对象

在你的模型上使用`INotifyPropertyChanged`，并在你的列表中使用`ObservableCollections`类，通过保持数据和 UI 同步来改善用户体验。虽然这两个接口都不复杂，但它们确实需要对代码进行更新。幸运的是，微软已经包含了`ObservableCollection`类来处理创建可观察集合的所有样板代码。同样幸运的是，Fody 项目的更新可以自动添加`INotifyPropertyChanged`功能。有了这两个工具，没有理由不在你的 WPF 应用程序中实现可观察对象。

### 源代码

你可以在`Chapter` `28`子目录中找到`WpfNotifications`项目。

# WPF 验证

现在你已经实现了`INotifyPropertyChanged`并使用了`ObservableCollection`，是时候为你的应用程序添加验证了。应用程序需要验证用户输入，并在输入的数据不正确时向用户提供反馈。本节涵盖了现代 WPF 应用程序中最常见的验证机制，但这些仍然只是 WPF 内置功能的一部分。

> **注意**
>
> 关于 WPF 中所有验证方法的完整解释，请参阅 Matthew McDonald 的《Pro WPF in C# 4.5》，该书可从 Apress 网站[`www.apress.com/9781430243656`](http://www.apress.com/9781430243656)获取。

当数据绑定尝试更新数据源时，就会发生验证。除了内置验证（例如属性 setter 中的异常）之外，你还可以创建自定义验证规则。如果任何验证规则（内置或自定义）失败，`Validation`类就会发挥作用，稍后将对此进行讨论。

> **注意**
>
> 对于本章中的每个部分，你可以继续使用上一部分的同一个项目，也可以为每个新部分创建一个项目的副本。对于本章的每个部分，我都创建了一个单独的应用程序，从上一部分结束的地方开始。这样你就可以在不同的项目中看到本章的进展。请注意，每个部分中特定于项目的命名空间将引用我正在使用的新项目，因此如果你只使用一个项目进行学习，请确保添加正确的命名空间。

## 为验证示例更新示例

我已将上一部分的代码复制到一个名为`WpfValidations`的新项目中。如果你使用的是上一部分的同一个项目，则只需注意以下代码示例中的命名空间更改。更新`MainWindow.xaml`，为`DetailsGrid`添加一个额外的`RowDefinition`，并在该行中添加一个用于`CarId`属性的`Label`和`TextBox`，如下所示（你需要将所有其他`Grid.Row`属性的值加 1）：

当你运行应用程序并选择一条记录时，`Id`文本框会自动填充主键值（如预期）。现在你已经更新了核心应用程序，是时候探索 WPF 中的验证了。

## Validation 类

在向项目添加验证之前，理解`Validation`类很重要。该类是验证框架的一部分，它提供了可用于显示验证结果的方法和附加属性。在处理验证错误时，`Validation`类有三个常用的主要属性（如表 28-2 所示）。在本节的其余部分，你将使用到每一个属性。

**表 28-2. Validation 类的关键成员**

| 成员 | 含义 |
| :--- | :--- |
| `HasError` | 附加属性，指示验证规则在过程中的某处失败 |
| `Errors` | 所有活动`ValidationError`对象的集合 |
| `ErrorTemplate` | 当`HasError`设置为`true`时，变得可见并装饰绑定元素的控件模板 |

## 验证选项

如前所述，XAML 技术有几种机制可以将验证逻辑合并到你的应用程序中。在接下来的部分中，你将研究三种最常用的验证选择。

### 异常通知

虽然异常不应被用于强制执行业务逻辑，但异常确实可能发生，并且应该得到适当处理。如果代码中没有处理它们，用户应该收到问题的视觉反馈。与 WinForms 相比，一个重要的变化是，WPF 绑定异常默认不会作为异常传播给用户。但是，它们会使用装饰器（位于控件上方的视觉层）进行视觉指示。

要测试这一点，请运行应用程序，从 `ComboBox` 中选择一条记录，然后清除 `Id` 值。由于 `CarId` 属性被定义为 `int`（而非 `nullable int`），因此需要一个数值。当您从 `Id` 字段移开焦点时，绑定框架会向 `CarId` 属性发送一个空字符串，由于空字符串无法转换为 `int`，因此在 setter 中会抛出异常。通常情况下，未处理的异常会向用户生成一个消息框，但在此例中，并未发生类似情况。如果您查看“输出”窗口的“调试”部分，将会看到以下内容：

```
System.Windows.Data Error: 7 : ConvertBack cannot convert value '' (type 'String'). BindingExpression:Path=CarId; DataItem='Inventory' (HashCode=24111608); target element is 'TextBox' (Name=''); target property is 'Text' (type 'String') FormatException:'System.FormatException: Input string was not in a correct format.
```

异常的视觉显示是控件周围出现一个细红色框，如图 28-2 所示。

![A340876_8_En_28_Fig2_HTML.jpg](img/A340876_8_En_28_Fig2_HTML.jpg)

图 28-2. 默认错误模板

这个红色框是 `Validation` 对象的 `ErrorTemplate` 属性，它充当绑定控件的装饰器。虽然默认外观表明确实存在错误，但没有任何关于错误原因的指示。好消息是，`ErrorTemplate` 是完全可自定义的，您将在本章后面看到这一点。

## IDataErrorInfo

`IDataErrorInfo` 接口为您提供了一种向模型类添加自定义验证的机制。此接口直接添加到您的模型（或视图模型）类中，验证代码放置在您的模型类内部（最好在分部类中）。这会将验证代码集中到您的项目中，这与 WinForms 项目形成鲜明对比，在 WinForms 项目中，验证通常是在 UI 本身中完成的。

此处显示的 `IDataErrorInfo` 接口包含两个属性：一个索引器和一个名为 `Error` 的字符串属性。请注意，WPF 绑定引擎不使用 `Error` 属性。

```csharp
public interface IDataErrorInfo
{
    string this[string columnName] { get; }
    string Error { get; }
}
```

您很快就会添加 `Inventory` 分部类，但首先需要更新 `Inventory.cs` 类并将其标记为 `partial`。接下来，向 `Models` 目录添加另一个名为 `InventoryPartial.cs` 的文件。将此类重命名为 `Inventory`，确保该类被标记为 `partial`，并添加 `IDataErrorInfo` 接口。最后，实现该接口的 API。初始代码如下所示：

```csharp
public partial class Inventory : IDataErrorInfo
{
    private string _error;

    public string this[string columnName]
    {
        get { return string.Empty; }
    }

    public string Error => _error;
}
```

要使绑定控件选择加入 `IDataErrorInfo` 接口，它必须将 `ValidatesOnDataErrors` 添加到绑定表达式中。将 `Make` 文本框的绑定表达式更新为以下内容（并以相同方式更新其余绑定语句）：

一旦对绑定语句进行了此更新，每次引发 `PropertyChanged` 事件时，都会调用模型上的索引器。事件中的属性名称用作索引器中的 `columnName` 参数。如果索引器返回 `string.Empty`，则框架假定所有验证均已通过，并且不存在错误条件。如果索引器返回除 `string.Empty` 之外的任何内容，则假定该对象实例的属性上存在错误，并且绑定到该类此特定实例上正在验证的属性的每个控件都被认为存在错误，`Validation` 对象的 `HasError` 属性被设置为 `true`，并且受影响的控件的 `ErrorTemplate` 装饰器被激活。

接下来，您将在 `InventoryPartial.cs` 的索引器中添加一些简单的验证逻辑。验证规则很简单。

*   如果 `Make` 等于 `ModelT`，则将错误设置为 `"Too Old"`。
*   如果 `Make` 等于 `Chevy` 且 `Color` 等于 `Pink`，则将错误设置为 `$"{Make}'s don't come in {Color}"`。

首先为每个属性添加一个 `switch` 语句。为了避免在 `case` 语句中使用魔字符串，您将再次使用 `nameof` 方法。如果代码贯穿 `switch` 语句，则返回 `string.Empty`。接下来，添加验证规则。在适当的 `case` 语句中，根据前面列出的规则添加对属性值的检查。在 `Make` 属性的 `case` 语句中，首先检查确保该值不是 `ModelT`。如果是，则返回错误。如果通过，则下一行将调用一个辅助方法，如果违反了第二条规则，该方法将返回错误，否则返回 `string.Empty`。在 `Color` 属性的 `case` 语句中，也调用该辅助方法。代码如下：

```csharp
public string this[string columnName]
{
    get
    {
        switch (columnName)
        {
            case nameof(CarId):
                break;
            case nameof(Make):
                if (Make == "ModelT")
                {
                    return "Too Old";
                }
                return CheckMakeAndColor();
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

运行应用程序，选择 Red Rider 车辆（福特），并将 `Make` 更改为 `ModelT`。一旦您从该字段移开焦点，红色错误装饰器就会出现。现在从下拉列表中选择 Kit（这是一辆雪佛兰），然后单击“更改颜色”按钮将颜色更改为 `Pink`。红色错误装饰器会立即出现在 `Color` 字段上，但不会出现在 `Make` 文本框上。现在，将 `Make` 更改为 `Ford`，从文本框中移开焦点，请注意红色装饰器并没有消失！

这是因为索引器仅在为某个属性触发 `PropertyChanged` 事件时运行。正如“WPP 绑定通知系统”中所讨论的，当源对象的属性发生更改时，会触发 `PropertyChanged` 事件，这要么通过代码（例如单击“更改颜色”按钮）发生，要么通过用户交互发生（其时机由 `UpdateSourceTrigger` 控制）。当您更改颜色时，`Make` 属性并未更改，因此 `Make` 属性的事件并未触发。由于事件未触发，索引器未被调用，因此 `Make` 属性的验证未运行。

有两种方法可以解决这个问题。第一种是通过传入 `string.Empty` 而不是字段名称来更改 `PropertyChangedEventArgs`，以更新每个绑定的属性。如前所述，这会导致绑定引擎更新该实例上的每个属性。添加一个 `OnPropertyChanged` 方法，并像这样编写代码：

```csharp
protected virtual void OnPropertyChanged([CallerMemberName] string propertyName = "")
{
    if (propertyName != nameof(IsChanged))
    {
        IsChanged = true;
    }
    //PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(string.Empty));
}
```

**注意**

`PropertyChanged.Fody` 包会自动添加一个 `OnPropertyChanged()` 方法，除非它发现类中已经存在一个标记了 `INotifyPropertyChanged` 的方法。由于您想通过更新所有字段来更改默认实现，因此您自己添加该方法，它将被 `PropertyChanged.Fody` 包使用。

现在，当您运行相同的测试时，您会看到当其中一个文本框被更新时，`Make` 和 `Color` 文本框都装饰有错误模板。那么，为什么不总是以这种方式引发事件呢？这主要是性能问题。刷新对象上的每个属性可能会影响性能。当然，不经过测试是无法知道的，并且您的结果可能会（而且很可能）有所不同。

另一种解决方案是在一个属性发生变化时，为其他依赖字段引发 `PropertyChanged` 事件。使用这种机制的缺点是，你（或支持你应用的其他开发者）必须知道 `Make` 和 `Color` 属性通过验证代码相关联。

## `INotifyDataErrorInfo`

.NET 4.5 中引入的 `INotifyDataErrorInfo` 接口建立在 `IDataErrorInfo` 接口之上，并为验证增加了额外的功能。当然，功能越强大，工作量也越大！与之前必须主动选择加入的验证技术相比，这是一个巨大的转变，`ValidatesOnNotifyDataErrors` 绑定属性默认为 `true`，因此将属性添加到绑定语句中是可选的。

`INotifyDataErrorInfo` 接口非常小，但需要相当多的管道代码才能使其有效，你很快就会看到。该接口如下所示：

```csharp
public interface INotifyDataErrorInfo
{
    bool HasErrors { get; }
    event EventHandler<DataErrorsChangedEventArgs> ErrorsChanged;
    IEnumerable<string> GetErrors(string propertyName);
}
```

`HasErrors` 属性由绑定引擎用于确定实例的任何属性上是否存在任何错误。如果使用 `null` 或空字符串作为 `propertyName` 参数调用 `GetErrors()` 方法，它将返回实例中存在的所有错误。如果向该方法传递了 `propertyName`，则仅返回该特定属性的错误。`ErrorsChanged` 事件（类似于 `PropertyChanged` 和 `CollectionChanged` 事件）通知绑定引擎更新当前错误列表的 UI。

## 实现支持代码

在实现 `INotifyDataErrorInfo` 时，大部分代码通常被推送到基模型类中，因此只需编写一次。首先，将 `InventoryPartial.cs` 类中的 `IDataErrorInfo` 替换为 `INotifyDataErrorInfo`（你可以将 `IDataErrorInfo` 中的代码保留在类中；它不会造成干扰）。

添加接口成员后，添加一个 `Dictionary<string, List<string>>`，它将按属性名称分组保存任何错误。你还需要为 `System.Collections.Generic` 添加一个 `using` 语句。两者如下所示：

```csharp
using System.Collections.Generic;

private readonly Dictionary<string, List<string>> _errors = new Dictionary<string, List<string>>();
```

如果字典中有任何错误，`HasErrors` 属性应返回 `true`。这可以像这样轻松实现（你可以删除 `_hasErrors` 变量）：

```csharp
public bool HasErrors => _errors.Count != 0;
```

接下来，创建一个辅助方法来引发 `ErrorsChanged` 事件（就像引发 `PropertyChanged` 事件一样），如下所示：

# C# 数据验证实现

```csharp
private void OnErrorsChanged(string propertyName)
{
    ErrorsChanged?.Invoke(this, new DataErrorsChangedEventArgs(propertyName));
}
```

如前所述，如果参数为空或`null`，`GetErrors()`方法应返回字典中的所有错误。如果传递了`propertyName`值，它将返回为该属性找到的任何错误。如果参数不匹配（或者属性没有任何错误），则该方法将返回`null`。

```csharp
public IEnumerable GetErrors(string propertyName)
{
    if (string.IsNullOrEmpty(propertyName))
    {
        return _errors.Values;
    }
    return _errors.ContainsKey(propertyName) ? _errors[propertyName] : null;
}
```

最后一组辅助方法将为属性添加一个或多个错误，或者清除属性或所有属性的所有错误。每当字典发生变化时，记得调用`OnErrorsChanged()`辅助方法。

```csharp
private void AddError(string propertyName, string error)
{
    AddErrors(propertyName, new List<string> { error });
}

private void AddErrors(string propertyName, IList<string> errors)
{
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
    if (String.IsNullOrEmpty(propertyName))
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

现在的问题是，这段代码是如何激活的？绑定引擎监听`ErrorsChanged`事件，如果绑定语句的错误集合发生变化，它将更新 UI。但验证代码仍然需要一个触发器来执行。有两种机制可以实现这一点，接下来将讨论它们。

## 使用`INotifyDataErrorInfo`进行验证

检查错误的一个地方是在属性设置器中，如下面的示例所示，简化为仅检查`ModelT`验证：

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
        //OnPropertyChanged(nameof(Color));
    }
}
```

这种方法有几个问题。首先，它与你当前使用`PropertyChanged.Fody`注入`INotifyPropertyChanged`支持的方法不兼容。其次，你必须将验证逻辑与属性设置器结合起来，这使得代码更难阅读和维护。

## 结合`IDataErrorInfo`与`INotifyDataErrorInfo`进行验证

你在上一节中看到，`IDataErrorInfo`可以添加到分部类中，这意味着你不必更新设置器。你还看到，当在属性上引发`PropertyChanged`时，索引器会自动被调用。结合`IDataErrorInfo`和`INotifyDataErrorInfo`为你提供了来自`INotifyDataErrorInfo`的额外验证功能，以及来自`IDataErrorInfo`的与设置器的分离。

将`IDataErrorInfo`接口重新添加到`InventoryPartial.cs`中的`Inventory`类上。

```csharp
public partial class Inventory : IDataErrorInfo, INotifyDataErrorInfo
```

使用`IDataErrorInfo`的目的不是为了运行验证，而是为了确保利用`INotifyDataErrorInfo`的验证代码在每次对象上引发`PropertyChanged`时都被调用。由于你不使用`IDataErrorInfo`进行验证，因此始终返回`string.Empty`。将索引器和`CheckMakeAndColor()`辅助方法更新为以下代码：

```csharp
public string this[string columnName]
{
    get
    {
        bool hasError = false;
        switch (columnName)
        {
            case nameof(CarId):
                break;
            case nameof(Make):
                hasError = CheckMakeAndColor();
                if (Make == "ModelT")
                {
                    AddError(nameof(Make), "Too Old");
                    hasError = true;
                }
                if (!hasError)
                {
                    //This is not perfect logic, just illustrative of the pattern
                    ClearErrors(nameof(Make));
                    ClearErrors(nameof(Color));
                }
                break;
            case nameof(Color):
                hasError = CheckMakeAndColor();
                if (!hasError)
                {
                    ClearErrors(nameof(Make));
                    ClearErrors(nameof(Color));
                }
                break;
            case nameof(PetName):
                break;
        }
        return string.Empty;
    }
}

internal bool CheckMakeAndColor()
{
    if (Make == "Chevy" && Color == "Pink")
    {
        AddError(nameof(Make), $"{Make}'s don't come in {Color}");
        AddError(nameof(Color), $"{Make}'s don't come in {Color}");
        return true;
    }
    return false;
}
```

运行应用，选择 Chevy，然后将颜色更改为 Pink。除了 Make 和 Model 文本框周围的红色装饰器外，你还会看到整个包含`Inventory`详细信息字段的网格周围有一个红色框装饰器（如图 28-3 所示）。

![A340876_8_En_28_Fig3_HTML.jpg](img/A340876_8_En_28_Fig3_HTML.jpg)

**图 28-3.**

# 更新后的错误装饰器

这是使用 `INotifyDataErrorInfo` 的另一个优势。除了处于错误状态的控件外，定义数据上下文的控件也会被错误模板装饰。

## 显示所有错误

`Validation` 类上的 `Errors` 属性以 `ValidationError` 对象的形式返回特定对象上的所有验证错误。每个 `ValidationError` 对象都有一个 `ErrorContent` 属性，其中包含该属性的错误消息列表。这意味着你想要显示的错误消息位于这个列表中的列表内。为了正确显示它们，你需要创建一个包含另一个 `ListBox` 的 `ListBox` 来显示数据。这听起来有点递归，但当你看到它时就会明白。

首先，向 `DetailsGrid` 添加另一行，并将 `Window` 的 `Height` 增加到至少 300。在最后一行添加一个 `ListBox`，并将 `ItemsSource` 绑定到 `DetailsGrid`，路径使用 `Validation.Errors`，如下所示：

向 `ListBox` 添加一个 `DataTemplate`，并在 `DataTemplate` 中添加一个绑定到 `ErrorContent` 属性的 `ListBox`。在这种情况下，每个 `ListBoxItem` 的数据上下文是一个 `ValidationError` 对象，因此你不需要设置数据上下文，只需设置路径。将绑定路径设置为 `ErrorContent`，如下所示：

运行应用程序，选择 Chevy，并将颜色设置为 Pink。你将看到如图 28-4 所示的错误显示。

![A340876_8_En_28_Fig4_HTML.jpg](img/A340876_8_En_28_Fig4_HTML.jpg)

图 28-4. 显示错误集合

这只是对验证以及显示生成错误功能的初步探索，但它应该能让你很好地开始开发能够改善用户体验的信息丰富的 UI。

## 将支持代码移至基类

你可能已经注意到，`InventoryPartial.cs` 类中现在有大量代码。由于此示例只有一个模型类，这还不算太糟。但是，当你向实际应用程序添加模型时，你肯定不希望为每个模型的部分类都添加所有这些管道代码。最好的做法是将所有支持代码下推到基类中。现在就来完成这项工作。

在 `Models` 文件夹中添加一个名为 `EntityBase.cs` 的新类文件。添加 `System.Collections` 和 `System.ComponentModel` 的 `using` 语句。将类设为公共类，并添加 `INotifyDataErrorInfo` 接口，如下所示：

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.ComponentModel;
using System.Linq;

namespace Validations.Models
{
    public class EntityBase : INotifyDataErrorInfo
    {
    }
}
```

将 `InventoryPartial.cs` 中所有与 `INotifyDataErrorInfo` 相关的代码移动到新的基类中。任何私有方法都需要改为受保护方法。接下来，从 `InventoryPartial.cs` 类中移除 `INotifyDataErrorInfo` 接口，并添加 `EntityBase` 作为基类，如下所示：

```csharp
public partial class Inventory : EntityBase, IDataErrorInfo
{
    // 为简洁起见已省略
}
```

现在，你创建的任何其他模型类都将继承所有 `INotifyDataErrorInfo` 管道代码。

# 在 WPF 中利用数据注解

WPF 也可以利用数据注解进行 UI 验证。让我们向 `Inventory` 模型添加一些数据注解。

## 向模型添加数据注解

添加对 `System.ComponentModel.DataAnnotations` 的项目引用，然后打开 `Inventory.cs` 并添加 `System.ComponentModel.DataAnnotations` 的 `using` 语句。向 `CarId`、`Make` 和 `Color` 属性添加 `[Required]` 特性，并向 `Make`、`Color` 和 `PetName` 添加 `[StringLength(50)]`。`Required` 特性添加了一条验证规则，要求属性不能为 null（诚然，对于 `CarId` 属性来说这是多余的，因为它不是 `nullable int`）。`StringLength(50)` 特性添加了一条验证规则，要求属性值的长度不能超过 50 个字符。

## 检查基于数据注解的验证错误

与 ASP.NET（可以基于数据注解自动检查模型的验证错误）不同，在 WPF 中，你必须以编程方式检查基于数据注解的验证错误。用于基于注解的验证的两个关键类是 `ValidationContext` 和 `Validator` 类。`ValidationContext` 类提供了检查类验证错误的上下文。`Validator` 类允许你在 `ValidationContext` 内检查对象的基于特性的错误。

打开 `EntityBase.cs`，并添加以下 `using` 语句：

```csharp
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
```

接下来，创建一个名为 `GetErrorsFromAnnotations` 的新方法。此方法是泛型方法，接受一个字符串属性名称和一个类型为 `T` 的值作为参数，并返回一个字符串数组。确保该方法标记为受保护方法。其签名如下所示：

```csharp
protected string[] GetErrorsFromAnnotations(string propertyName, T value)
```

在该方法中，创建一个 `List<ValidationResult>` 变量来保存验证检查的结果，并创建一个作用域为传入方法的属性名称的 `ValidationContext`。准备好这两个项后，调用 `Validate.TryValidateProperty`，该方法返回一个 `bool`。如果所有检查都通过（就数据注解验证而言），则返回 `true`。否则，返回 `false` 并将错误填充到 `List<ValidationResult>` 中。完整代码如下所示：

```csharp
protected string[] GetErrorsFromAnnotations(string propertyName, T value)
{
    var results = new List<ValidationResult>();
    var vc = new ValidationContext(this, null, null) { MemberName = propertyName };
    var isValid = Validator.TryValidateProperty(value, vc, results);
    return (isValid)?null:Array.ConvertAll(results.ToArray(), o => o.ErrorMessage);
}
```

现在，你可以更新 `InventoryPartial.cs` 中的索引器方法，以检查基于数据注解的任何错误。如果发现任何错误，将它们添加到支持 `INotifyDataErrorInfo` 的错误集合中。更新后的索引器代码如下所示：

```csharp
bool hasError = false;
switch (columnName)
{
    case nameof(CarId):
        AddErrors(nameof(CarId),GetErrorsFromAnnotations(nameof(CarId),CarId));
        break;
    case nameof(Make):
        hasError = CheckMakeAndColor();
        if (Make == "ModelT")
        {
            AddError(nameof(Make), "Too Old");
            hasError = true;
        }
        if (!hasError)
        {
            // 此逻辑并非完美，仅用于说明模式
            ClearErrors(nameof(Make));
            ClearErrors(nameof(Color));
        }
        break;
}
```

AddErrors(nameof(Make), GetErrorsFromAnnotations(nameof(Make), Make));

break;

case nameof(Color):

hasError = CheckMakeAndColor();

if (!hasError)

{

ClearErrors(nameof(Make));

ClearErrors(nameof(Color));

}

AddErrors(nameof(Color), GetErrorsFromAnnotations(nameof(Color), Color));

break;

case nameof(PetName):

AddErrors(nameof(PetName), GetErrorsFromAnnotations(nameof(PetName), PetName));

break;

}

return string.Empty;

```

你还需要更新 `AddErrors()` 方法，以确保空列表不会被添加到 `_errors` 字典中。

```

protected void AddErrors(string propertyName, IList errors)

{

if (errors?.Count == 0)

{

return;

}

// 为简洁起见已省略

}

```

运行应用程序，选择其中一辆车，并为颜色添加超过 50 个字符的文本。当超过 50 个字符的限制时，`StringLength` 数据注解会创建一个验证错误，并将其报告给用户，如图 28-5 所示。

![A340876_8_En_28_Fig5_HTML.jpg](img/A340876_8_En_28_Fig5_HTML.jpg)

图 28-5. 验证必需的数据注解

## 自定义 ErrorTemplate

最后一个主题是创建一个样式，该样式将在控件处于错误状态时应用，并更新 `ErrorTemplate` 以显示更有意义的错误信息。正如你在第 27 章中学到的，控件可以通过样式和控件模板进行自定义。

首先，在 `MainWindow.xaml` 的 `Windows.Resources` 部分添加一个目标类型为 `TextBox` 的新样式。接着，在该样式中添加一个触发器，当 `Validation.HasError` 属性设置为 `true` 时设置相关属性。需要设置的属性及对应值分别为：`Background`（`Pink`）、`Foreground`（`Black`）以及将 `Tooltip` 设置为 `ErrorContent`。`Background` 和 `Foreground` 的设置器并无特别之处，但设置 `ToolTip` 的语法需要稍作解释。该绑定指向应用此样式的控件，在本例中即 `TextBox`。路径为 `Validation.Errors` 集合中的第一个 `ErrorContent` 值。标记代码如下：

运行应用程序并制造一个错误条件。结果将类似于图 28-6，并附带显示错误消息的工具提示。

![A340876_8_En_28_Fig6_HTML.jpg](img/A340876_8_En_28_Fig6_HTML.jpg)

图 28-6. 显示自定义 `ErrorTemplate`

之前的样式更改了任何存在错误条件的 `TextBox` 的外观。接下来，您将创建一个自定义控件模板，用于更新 `Validation` 类的 `ErrorTemplate`，以显示红色感叹号并设置该感叹号的工具提示。`ErrorTemplate` 是一个装饰器，位于控件之上。刚刚创建的样式更新的是控件本身，而 `ErrorTemplate` 将位于控件之上。

在刚创建的样式中，紧接 `Style.Triggers` 结束标签之后放置一个设置器。您将创建一个控件模板，该模板包含一个 `TextBlock`（用于显示感叹号）和一个用于包围包含错误的 `TextBox` 的 `BorderBrush`。在 XAML 中，有一个专门用于被 `ErrorTemplate` 装饰的控件的特殊标签，名为 `AdornedElementPlaceholder`。通过为该控件添加名称，您可以访问与该控件关联的错误。在此示例中，您需要访问 `Validation.Errors` 属性，以便获取 `ErrorContent`（就像在 `Style.Trigger` 中所做的那样）。以下是该设置器的完整标记：

运行应用程序并制造一个错误条件。结果将类似于图 28-7。

![A340876_8_En_28_Fig7_HTML.jpg](img/A340876_8_En_28_Fig7_HTML.jpg)

图 28-7. 显示自定义 `ErrorTemplate`

## 验证总结

至此，您已初步了解了 WPF 中的验证方法。当然，您还可以做更多事情。更多信息，请查阅 WPF 文档。

### 源代码

您可以在第 `28` 章的 `Chapter` 子目录中找到 `WpfValidations` 项目。

## 创建自定义命令

与验证部分类似，您可以继续在同一个项目中工作，或者创建一个新项目并将所有代码复制过去。我将创建一个名为 `WpfCommands` 的新项目。如果您使用同一个项目，请务必注意本节代码示例中的命名空间，并根据需要进行调整。

正如您在第 25 章所学，命令是 WPF 不可或缺的一部分。命令可以挂接到 WPF 控件（例如 `Button` 和 `MenuItem` 控件）上，以处理用户事件，例如 `Click` 事件。与直接创建事件处理程序并将代码直接添加到代码隐藏文件中不同，当点击事件触发时，会执行命令的 `Execute` 方法。`CanExecute()` 方法用于根据自定义代码启用或禁用控件。除了您在第 25 章中使用过的内置命令之外，您还可以通过实现 `ICommand` 接口来创建自己的自定义命令。通过使用命令而不是事件处理程序，您可以获得封装应用程序代码的好处，并且可以根据业务逻辑自动启用和禁用控件。

### 实现 ICommand 接口

快速回顾一下第 25 章的内容，`ICommand` 接口如下所示：

```

public interface ICommand

{

    event EventHandler CanExecuteChanged;

    bool CanExecute(object parameter);

    void Execute(object parameter);

}

```

### 添加 ChangeColorCommand

您的 `Button` 控件的事件处理程序将被命令替换，从“更改颜色”按钮开始。首先，在项目中添加一个新文件夹（命名为 `Cmds`）。添加一个名为 `ChangeColorCommand.cs` 的新类。将类设为公共类，并实现 `ICommand` 接口。添加以下 `using` 语句（第一个语句可能因您是否为此示例创建了新项目而有所不同）：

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

如果 `CanExecute()` 方法返回 `true`，则任何绑定的控件都将被启用；如果返回 `false`，则它们将被禁用。如果控件已启用（因为 `CanExecute()` 返回 `true`）并被点击，则会触发 `Execute()` 方法。传递给这两个方法的参数来自 UI，基于绑定语句上设置的 `CommandParameter` 属性。`CanExecuteChanged` 事件连接到绑定和通知系统，以通知 UI `CanExecute()` 方法的结果已更改（非常类似于 `PropertyChanged` 事件）。

在此示例中，“更改颜色”按钮仅在参数不为 null 且类型为 `Inventory` 时才应工作。将 `CanExecute()` 方法更新如下：

```

public bool CanExecute(object parameter) => (parameter as Inventory) != null;

```

`Execute()` 方法参数的值与 `CanExecute()` 方法相同。由于 `Execute()` 方法仅在对象类型为 `Inventory` 时才能执行，因此必须将参数强制转换为 `Inventory` 类型并更新颜色，如下所示：

```csharp
public void Execute(object parameter)
{
    ((Inventory)parameter).Color = "Pink";
}
```

### 将命令附加到命令管理器

命令类的最后一步更新是将命令键入命令管理器。`CanExecute()` 方法在 `Window` 首次加载时触发，然后在命令管理器指示其重新执行时触发。每个命令类都必须选择加入命令管理器。这通过更新与 `CanExecuteChanged` 事件相关的代码来完成，如下所示：

```csharp
public event EventHandler CanExecuteChanged
{
    add => CommandManager.RequerySuggested += value;
    remove => CommandManager.RequerySuggested -= value;
}
```

### 更新 MainWindow.xaml.cs

下一个更改是创建 `Button` 可以访问的此类实例。现在，您将把它放在 `MainWindow` 的代码隐藏文件中（在本章后面，您将把它移入 `view model`）。打开 `MainWindow.xaml.cs` 并删除“更改颜色”按钮的 `Click` 事件处理程序。在文件顶部添加以下 `using` 语句（同样，命名空间可能因您仍在使用同一个项目还是开始了一个新项目而有所不同）：

```csharp
using WpfCommands.Cmds;
using System.Windows.Input;
```

接下来，添加一个名为 `ChangeColorCmd` 的公共属性，类型为 `ICommand`，并带有一个支持字段。在属性的表达式主体中，返回支持属性（如果支持字段为 null，请确保实例化一个新的 `ChangeColorCommand` 实例）。

```csharp
private ICommand _changeColorCommand = null;
public ICommand ChangeColorCmd => _changeColorCommand ?? (_changeColorCommand = new ChangeColorCommand());
```

### 更新 MainWindow.xaml

正如你在第 25 章中所见，WPF 中的可点击控件（如 `Button` 控件）有一个 `Command` 属性，允许你向控件分配一个命令对象。首先，将你在代码后台实例化的命令连接到 `btnChangeColor` 按钮。由于该命令的属性位于 `MainWindow` 类上，你使用 `RelativeSourceMode` 绑定语法来定位包含 `Button` 的 `Window`，如下所示：

```xml
Command="{Binding Path=ChangeColorCmd,
    RelativeSource={RelativeSource Mode=FindAncestor, AncestorType={x:Type Window}}}"
```

`Button` 仍然需要将一个 `Inventory` 对象作为参数发送给 `CanExecute()` 和 `Execute()` 方法。这通过 `CommandParameter` 属性进行分配。你将其设置为 `cboCars ComboBox` 的 `SelectedItem`，如下所示：

```xml
CommandParameter="{Binding ElementName=cboCars, Path=SelectedItem}"
```

按钮的完整标记如下所示：

### 测试应用程序

运行应用程序。你会看到“更改颜色”命令未启用，如图 28-8 所示，因为当前没有选择任何车辆。

![A340876_8_En_28_Fig8_HTML.jpg](img/A340876_8_En_28_Fig8_HTML.jpg)

图 28-8. 未选择任何内容的窗口

现在，选择一辆车；按钮将变为启用状态，单击它将按预期更改颜色！

## 创建 CommandBase 类

如果你继续对 `AddCarCommand.cs` 使用此模式，则类之间将存在重复的代码。这是一个很好的迹象，表明基类可以提供帮助。在 `Cmds` 文件夹中创建一个名为 `CommandBase.cs` 的新类，并为 `System.Windows.Input` 命名空间添加一个 `using`。将类设置为 public 并实现 `ICommand` 接口。将类以及 `Execute()` 和 `CanExecute()` 方法更改为抽象方法。最后，添加来自 `ChangeColorCommand` 类的 `CanExecuteChanged` 事件的更新。完整实现如下所示：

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

向 `Cmds` 文件夹中添加一个名为 `AddCarCommand.cs` 的新类。将类设置为 public，并将 `CommandBase` 添加为基类。将以下 `using` 语句添加到文件顶部：

```csharp
using System.Collections.ObjectModel;
using System.Linq;
using WpfCommands.Models;
```

参数预期是一个 `ObservableCollection<Inventory>`，因此在 `CanExecute()` 方法中检查以确保这一点。如果是，则 `Execute()` 方法应添加一辆额外的汽车，就像 `Click` 事件处理程序一样。

```csharp
public class AddCarCommand : CommandBase
{
    public override bool CanExecute(object parameter)
    {
        return parameter != null && parameter is ObservableCollection<Inventory>;
    }

    public override void Execute(object parameter)
    {
        if (parameter is ObservableCollection<Inventory> cars)
        {
            var maxCount = cars?.Max(x => x.CarId) ?? 0;
            cars?.Add(new Inventory { CarId = ++maxCount, Color = "Yellow", Make = "VW", PetName = "Birdie" });
        }
    }
}
```

## 更新 MainWindow.xaml.cs

添加一个类型为 `ICommand` 的公共属性 `AddCarCmd`，并带有一个支持字段。在属性的表达式主体中，返回支持属性（如果支持字段为 null，请确保实例化一个新的 `AddCarCommand` 实例）。

```csharp
private ICommand _addCarCommand = null;
public ICommand AddCarCmd => _addCarCommand ?? (_addCarCommand = new AddCarCommand());
```

## 更新 MainWindow.xaml

更新 XAML 以移除 `Click` 属性并添加 `Command` 和 `CommandParameter` 属性。`AddCarCommand` 将从 `cboCars` 组合框接收汽车列表。整个按钮的 XAML 如下所示：

完成此操作后，你现在可以使用包含在独立类中的可重用代码来添加汽车和更新汽车颜色（我知道，功能非常有限）。

## 更新 ChangeColorCommand

最后一步是更新 `ChangeColorCommand` 以继承自 `CommandBase`。将 `ICommand` 更改为 `CommandBase`，为两个方法添加 `override` 关键字，并删除 `CanExecuteChanged` 代码。就是这么简单！新代码如下所示：

```csharp
public class ChangeColorCommand : CommandBase
{
    public override bool CanExecute(object parameter) => (parameter as Inventory) != null;

    public override void Execute(object parameter)
    {
        ((Inventory)parameter).Color = "Pink";
    }
}
```

## 中继命令

WPF 中命令模式的另一种实现是 `RelayCommand`。此模式不是为每个命令创建一个新类，而是使用委托来实现 `ICommand` 接口。这是一种轻量级的实现，因为每个命令没有自己的类。当命令的实现不需要任何重用时，通常使用 `RelayCommand`。

### 创建基础 RelayCommand

`RelayCommand` 通常分两个类实现。当 `CanExecute()` 和 `Execute()` 方法不需要任何参数时，使用基础的 `RelayCommand` 类；当需要参数时，使用 `RelayCommand<T>`。你将首先从基础的 `RelayCommand` 类开始，该类利用了 `CommandBase` 类。向 `Cmds` 文件夹中添加一个名为 `RelayCommand.cs` 的新类。将类设置为 public，并将 `CommandBase` 添加为基类。添加两个类级变量来保存 `Execute()` 和 `CanExecute()` 委托。

```csharp
private readonly Action _execute;
private readonly Func<bool> _canExecute;
```

创建三个构造函数。第一个是默认构造函数（`RelayCommand<T>` 派生类需要），第二个是接受一个 `Action` 参数的构造函数，第三个是接受一个 `Action` 参数和一个 `Func<bool>` 参数的构造函数，如下所示：

```csharp
public RelayCommand(){}
public RelayCommand(Action execute) : this(execute, null) { }
public RelayCommand(Action execute, Func<bool> canExecute)
{
    _execute = execute ?? throw new ArgumentNullException(nameof(execute));
    _canExecute = canExecute;
}
```

最后，实现 `CanExecute()` 和 `Execute()` 的重写。如果 `Func<bool>` 为 null，则 `CanExecute()` 返回 `true`；如果不为 null，则执行并返回 `true`。`Execute()` 执行 `Action` 参数。

```csharp
public override bool CanExecute(object parameter)
    => _canExecute == null || _canExecute();

public override void Execute(object parameter) { _execute(); }
```

### 创建 RelayCommand<T>

向 `Cmds` 文件夹中添加一个名为 `RelayCommandT.cs` 的新类。这个类几乎是基类的翻版，只是委托都接受一个参数。将类设置为 public 和泛型，并将 `RelayCommand` 添加为基类，如下所示：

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
public RelayCommand(Action<T> execute) : this(execute, null) { }
public RelayCommand(Action<T> execute, Func<T, bool> canExecute)
{
    _execute = execute ?? throw new ArgumentNullException(nameof(execute));
    _canExecute = canExecute;
}
```

最后，实现 `CanExecute()` 和 `Execute()` 的重写。如果 `Func<T, bool>` 为 null，则 `CanExecute()` 返回 true；如果不为 null，则执行并返回 `true`。`Execute()` 执行 `Action<T>` 参数。

```csharp
public override bool CanExecute(object parameter) => _canExecute == null || _canExecute((T)parameter);
public override void Execute(object parameter) { _execute((T)parameter); }
```

## 更新 MainWindow.xaml.cs

当你使用 `RelayCommand` 时，所有委托的方法都需要在构造新命令时指定。这并不意味着代码必须位于代码隐藏文件中（如这里所示）；它只需要可以从代码隐藏文件访问即可。它可以位于另一个类中（甚至另一个程序集中），从而提供创建自定义命令类的代码封装优势。

添加一个类型为 `RelayCommand<Inventory>` 的新私有变量和一个名为 `DeleteCarCmd` 的公共属性，如下所示：

```csharp
private RelayCommand<Inventory> _deleteCarCommand = null;
public RelayCommand<Inventory> DeleteCarCmd => _deleteCarCommand ??
    (_deleteCarCommand = new RelayCommand<Inventory>(DeleteCar,CanDeleteCar));
```

还必须创建 `DeleteCar()` 和 `CanDeleteCar()` 方法，如下所示：

```csharp
private bool CanDeleteCar(Inventory car) => car != null;
private void DeleteCar(Inventory car)
{
    _cars.Remove(car);
}
```

注意方法中的强类型——这是使用 `RelayCommand<T>` 的好处之一。

### 添加并实现“删除汽车”按钮

将所有内容整合在一起的最后一步是添加按钮并分配 `Command` 和 `CommandParameter` 绑定。添加以下标记：

现在，当您运行应用程序时，可以测试“删除汽车”按钮仅在从下拉列表中选择了一辆汽车时才启用，并且单击该按钮确实会从库存列表中删除该汽车。

### 总结：命令

这就结束了您对 WPF 命令的简要了解。通过将事件处理从代码隐藏文件移到单独的命令类中，您获得了代码封装、重用和改进的可维护性的好处。如果您不需要那么高的关注点分离，可以使用更轻量级的 `RelayCommand` 实现。目标是提高可维护性和代码质量，因此请选择最适合您的方法。

#### 源代码

您可以在 `Chapter` `28` 子目录中找到 `WpfCommands` 项目。

## 将代码和数据迁移到视图模型

与“WPF 验证”部分一样，您可以继续在同一个项目中工作，或者创建一个新项目并复制所有代码。我将创建一个名为 `WpfViewModel` 的新项目。如果您使用同一个项目，请务必注意本节代码示例中的命名空间，并根据需要进行调整。

在您的项目中创建一个名为 `ViewModels` 的新文件夹，并向该文件夹中添加一个名为 `MainWindowViewModel.cs` 的新类。添加以下命名空间：

# 为 MVVM 更新 AutoLotDAL

在本节中，您将把第 22 章的数据访问层插入到您的 WPF 应用程序中。首先创建一个名为`WpfMVVM`的新 WPF 应用程序。从第 22 章复制（不仅仅是引用）`AutoLotDAL`和`AutoLotDAL.Models`项目，并将它们粘贴到您的 WPF 应用程序旁边。本节不会对数据访问库中的所有模型进行更改，只会更改`Inventory`模型类。如果您想扩展示例，我将把其余更改留给您，读者。

您需要专门为 WPF 进行一些更改。从`WpfMVVM`添加对`AutoLotDAL`和`AutoLotDAL.Models`的引用，并从`AutoLotDAL`添加对`AutoLotDAL.Models`的引用（有时复制项目时项目引用会丢失）。

## 更新`EntityBase`类

## 使用验证代码更新模型

首先需要做的是，使用你创建的、支持 `IDataErrorInfo` 和 `INotifyDataErrorInfo` 的验证代码来更新所有模型。将 `WpfMvvm.EntityBase` 类中的所有代码移至 `AutoLotDAL.Base.EntityBase` 类中。此外，添加 `INotifyDataErrorInfo` 和 `INotifyPropertyChanged` 接口。添加 `PropertyChanged` 事件（该事件当前位于 WPF 项目的 `Inventory` 类中）。最后，添加一个 `bool IsChanged` 属性，并确保将其标记为 `NotMapped`，这样 EF 就不会尝试将其保存到数据库中。

```csharp
public class EntityBase : INotifyDataErrorInfo, INotifyPropertyChanged
{
    [Key]
    public int Id { get; set; }
    [Timestamp]
    public byte[] Timestamp { get; set; }
    [NotMapped]
    public bool IsChanged { get; set; }
    public event PropertyChangedEventHandler PropertyChanged;
    //来自 Wpf Entity Base 类的代码，此处为简洁起见已省略
}
```

## 更新 Inventory 分部类

复制 WPF 项目中 `InventoryPartial.cs` 文件的所有代码，并将其粘贴到 `AutoLotDAL.Models` 项目的 `InventoryPartial.cs` 文件中，确保保留目标文件中已有的任何代码。将 `IDataErrorInfo` 作为接口添加到该分部类中。将 `EntityBase` 和 `IDataErrorInfo` 接口添加到该分部类中。

```csharp
public partial class Inventory : EntityBase, IDataErrorInfo
```

## 注意

一个流行的约定是根据它们支持的窗口来命名视图模型。我通常遵循这个约定，并且在本章中也会这样做。但是，像任何模式或约定一样，这不是一条规则，您会发现对此有各种各样的意见。

### 移动`MainWindow.xaml.cs`代码

几乎所有来自代码隐藏文件的代码都将被移动到视图模型中。最后，只会剩下几行代码，包括对`InitializeComponent()`的调用以及为窗口设置数据上下文到视图模型的代码。

创建一个类型为`IList<Inventory>`、名为`Cars`的公共属性，如下所示：

```csharp
public IList Cars { get; } = new ObservableCollection();
```

创建一个默认构造函数，并将所有库存创建代码从`MainWindow.xaml.cs`文件移动过来，更新列表变量名称。您还可以从`MainWindow.xaml.cs`中删除`_cars`变量。以下是视图模型构造函数：

```csharp
public MainWindowViewModel()
{
    Cars.Add(
        new Inventory { CarId = 1, Color = "Blue", Make = "Chevy", PetName = "Kit", IsChanged = false });
    Cars.Add(
        new Inventory { CarId = 2, Color = "Red", Make = "Ford", PetName = "Red Rider", IsChanged = false });
}
```

接下来，将所有与命令相关的代码从窗口代码隐藏文件移动到视图模型，将`_cars`变量引用更新为`Cars`。以下是更改后的代码：

```csharp
//为简洁起见，省略了其余部分
private void DeleteCar(Inventory car)
{
    Cars.Remove(car);
}
```

### 更新`MainWindow`代码和标记

大部分代码已从`MainWindow.xaml.cs`文件中移除。删除为组合框分配`ItemsSource`的行，只保留对`InitializeComponent`的调用。现在它应该看起来像这样：

```csharp
public MainWindow()
{
    InitializeComponent();
}
```

在文件顶部添加以下`using`语句：

```csharp
using WpfViewModel.ViewModels;
```

接下来，创建一个强类型属性来保存视图模型的实例：

```csharp
public MainWindowViewModel ViewModel { get; set; } = new MainWindowViewModel();
```

最后，在 XAML 中为窗口的声明添加一个`DataContext`属性：

```xml
DataContext="{Binding ViewModel, RelativeSource={RelativeSource Self}}"
```

### 更新控件标记

现在`Window`的`DataContext`已设置为视图模型，需要更新控件的 XAML 绑定。从组合框开始，通过添加`ItemsSource`来更新标记：

```xml
<ComboBox ItemsSource="{Binding Cars}" ... />
```

这是因为`Window`的数据上下文是`MainWindowViewModel`，而`Cars`是视图模型上的一个公共属性。回想一下，绑定调用会沿着元素树向上查找，直到找到数据上下文。接下来，您需要更新`Button`控件的绑定。这很简单；由于绑定已经设置在窗口级别，您只需要更新绑定语句，使其以`DataContext`属性开头，如下所示：

```xml
<Button Content="Delete" Command="{Binding DataContext.DeleteCarCommand, RelativeSource={RelativeSource AncestorType=Window}}" ... />
```

### 总结：视图模型

信不信由你，您刚刚完成了您的第一个 MVVM WPF 应用程序。您可能会想——“这不是一个真正的应用程序。数据呢？这个例子中的数据是硬编码的。”您说得对。这不是一个真正的应用程序；它是演示软件。然而，这正是 MVVM 模式的美妙之处。视图不知道数据来自哪里；它只是绑定到视图模型上的一个属性。您可以交换视图模型的实现，也许在测试时使用硬编码数据的版本，在生产时使用连接数据库的版本。

还有很多其他要点可以讨论，包括各种开源框架、视图模型定位器模式，以及关于如何最好地实现该模式的各种不同意见。这就是软件设计模式的美妙之处——通常有许多正确的方法来实现它，您只需要根据您的业务和技术需求找到最佳方式。

#### 源代码

您可以在`Chapter 28`子目录中找到`WpfViewModel`项目。

# 将 `PropertyChanged.Fody` 添加到 Models 项目

必须将 `PropertyChanged.Fody` 包安装到任何需要将 `NotifyPropertyChanged` 代码注入到类中的项目，对于 WPF 来说，这包括所有模型，而对于你来说，则是 `AutoLotDAL.Models` 项目。使用 NuGet 包管理器，将该包安装到 `AutoLotDAL.Models` 项目中。

同时，将 Entity Framework 安装到 Models 项目中。你不需要更新 `App.config` 文件，因为连接字符串数据将存在于 WPF 项目中。

# 将 Entity Framework 和连接字符串添加到 WPF 项目

将 Entity Framework 安装到 WPF 应用程序中，并更新 `App.config` 以包含连接字符串（根据你的开发环境进行相应调整）。

## 更新 MainWindow XAML

示例 WPF 代码使用 `CarId` 作为 `Inventory` 类的主键，但 `AutoLotDAL` 项目将所有表的主键定义为 `Id`。打开 `MainWindow.XAML`，将绑定从 `CarID` 更改为 `Id`。

## 更新 ViewModel

现在是时候移除硬编码的数据，并为你的应用程序使用数据访问层了。打开 `MainWindowViewModel.cs`，并在文件顶部添加以下 `using` 语句：

```csharp
using AutoLotDAL.Models;
using AutoLotDAL.Repos;
```

将 `Cars` 属性更新为以下内容：

```csharp
public IList Cars { get; }
```

接下来，删除构造函数中的代码，并添加以下对 `InventoryRepo` 的调用：

```csharp
public MainWindowViewModel()
{
    Cars = new ObservableCollection(new InventoryRepo().GetAll());
}
```

## 更新 AddCarCommand

对 WPF 应用程序的最后一项更改是，在 `AddCarCommand.cs` 中将所有对 `CarId` 的引用替换为 `Id`。更新后的代码应如下所示：

```csharp
public override void Execute(object parameter)
{
    if (parameter is ObservableCollection cars)
    {
        var maxCount = cars?.Max(x => x.Id) ?? 0;
        cars?.Add(new Inventory { Id = ++maxCount, Color = "Yellow", Make = "VW", PetName = "Birdie" });
    }
}
```

## 在 Entity Framework 中使用 `ObjectMaterialized`

如果你现在运行该项目，你会看到每个加载的汽车都显示为已更改。这是因为当对象从数据存储中具体化时，EF 会调用属性的 setter。如果你还记得第 22 章的内容，`ObjectMaterialized` 事件会在 EF 每次完成从数据库重建对象后、但在对象返回给调用代码之前触发。这将用于解决此问题。

打开 `AutoLotEntities.cs`，在 `OnObjectMaterialized` 事件处理程序中，检查 `ObjectMaterializedEventArgs` 的 `Entity` 属性是否为 `EntityBase` 类型。如果是，则将 `IsChanged` 属性设置为 false。代码如下所示：

```csharp
private void OnObjectMaterialized(object sender, ObjectMaterializedEventArgs e)
{
    var model = (e.Entity as EntityBase);
    if (model != null)
    {
        model.IsChanged = false;
    }
}
```

确保构造函数使用上下文来挂接该事件。

```csharp
public AutoLotEntities(): base("name=AutoLotConnection")
{
    var context = (this as IObjectContextAdapter).ObjectContext;
    context.ObjectMaterialized += OnObjectMaterialized;
}
```

运行应用程序。从下拉列表中选择一条记录，你会看到在表单首次加载时，`IsChanged` 标志不再被设置。如果你编辑一个字段，`IsChanged` 标志仍然会被正确设置。

### 总结

本章探讨了支持 Model-View-ViewModel 模式的 WPF 主题。你首先学习了如何将模型类和集合绑定到绑定管理器中的通知系统。你实现了 `INotifyPropertyChanged`，并使用 `ObservableCollections` 类来保持 UI 与绑定数据的同步。你还学习了如何使用 `PropertyChanged.Fody` 来自动完成实现 `INotifyPropertyChanged` 的工作。

接下来，你使用 `IDataErrorInfo` 和 `INotifyDataErrorInfo` 向模型添加了验证代码，并检查了数据注解错误。然后，你在 UI 中显示了任何验证错误，以便用户知道问题所在以及如何修复，并且你创建了一个样式和自定义控件模板，以有意义的方式呈现错误。

最后，你通过添加视图模型将所有内容整合在一起，并清理了 UI 标记和代码隐藏文件，以增加关注点分离。你更新了 `AutoLotDAL` 以添加验证和通知，并使用 `ObjectMaterialized` 在对象具体化时对其进行清理。

# 第八部分 ASP.NET

## 29. 介绍 ASP.NET MVC

本章介绍 `ASP.NET MVC`，这是一个用于创建 Web 应用程序的 .NET 框架。`ASP.NET MVC` 源于用户社区（特别是 ALT.NET 运动）要求一个更严格遵循 HTTP 原则、更易于测试且遵循关注点分离的框架。

`注意：` 本书的上一版详细介绍了 `ASP.NET Web Forms`。在本版中，Web Forms 章节已移至附录供你参考。

本章首先简要解释 MVC 模式，然后直接进入创建 MVC 项目。在扎实理解 MVC 和生成的脚手架之后，你将构建 `CarLotMVC` 的库存页面。

### 介绍 MVC 模式

模型-视图-控制器（MVC）模式自 1970 年代以来就已存在，最初是作为 Smalltalk 中的一种模式而创建的。该模式最近重新兴起，在许多不同的语言中都有实现，包括 Java（Spring Framework）、Ruby（Ruby on Rails）以及许多 JavaScript 客户端框架，如 Angular 和 EmberJS。对于 .NET 开发人员来说，该模式实现为一个名为 `ASP.NET MVC` 的框架，该框架于 2007 年首次推出。

#### 模型

模型是你的应用程序的数据。数据通常由普通的 CLR 对象（POCO）表示，就像在前两章创建的数据访问库中使用的那样。视图模型由一个或多个模型组成，并针对使用它们的视图进行特定塑造。将模型和视图模型视为数据库表和数据库视图。这非常类似于第 28 章中介绍的概念，该章涵盖了 Windows Presentation Foundation 中的 Model-View-ViewModel。

从学术角度来说，模型应该非常纯净，不应包含验证或任何其他业务规则。但从实用角度来看，模型是否包含验证逻辑或其他业务规则完全取决于所使用的语言和框架，以及具体的应用需求。例如，`EF Core` 包含许多数据注解，这些注解既可作为塑造数据库表的机制，也可作为 `Core MVC` 中的验证手段。在本书中，示例侧重于减少代码重复，将数据注解和验证放在最合理的位置。

#### 视图

视图是应用程序的用户界面。视图接受命令并将这些命令的结果呈现给用户。视图应尽可能轻量，不实际处理任何工作；相反，它应将所有工作交给控制器。这一点你应该在第 28 章中已经熟悉。

#### 控制器

控制器是操作的大脑。控制器有两个职责：第一，接收来自用户的命令/请求（称为操作），并正确地将它们分派到适当的位置（例如存储库）；第二，将任何更改发送到视图。控制器（以及模型和视图）应保持轻量，并利用其他组件来维护关注点分离。这听起来很简单，不是吗？在深入构建 `MVC` 应用程序之前，有一个古老的问题……

### 为什么选择 MVC？

到 2007 年 `ASP.NET MVC` 发布时，`ASP.NET Web Forms` 已经投入生产六年了。成千上万个基于 `Web Forms` 构建的网站已投入生产，并且每天都有越来越多的新网站上线。那么，为什么微软要重新创建一个新框架呢？在回答这个问题之前，我们先简短回顾一下历史。

当微软首次发布 `ASP.NET Web Forms` 时，Web 开发并不像今天这样普及。无状态范式是一个难以掌握的概念，尤其是对于智能客户端开发者（例如那些使用 `Visual Basic 6`、`MFC` 和 `PowerBuilder` 开发桌面应用的开发者）来说。为了弥合知识差距，让开发者更容易构建网站，`Web Forms` 实现了许多桌面概念，例如状态（通过视图状态）和预构建控件。

这个计划奏效了。`Web Forms` 普遍受到好评，许多开发者成功转型为 Web 开发者。一个蓬勃发展的第三方生态系统，提供 `Web Forms` 控件（以及许多其他 `.NET` 控件），与 `Web Forms` 和 `.NET` 同步发展。一切看起来都欣欣向荣！

与此同时，开发者们对 Web 编程的无状态性、`HTTP` 协议、`HTML` 和 `JavaScript` 有了更多了解（并逐渐适应）。这些开发者对桥接技术的需求越来越少，而希望对渲染视图拥有更多控制权。

随着每个新版本的 `Web Forms` 发布，框架中都会添加更多特性和功能，每个版本都增加了应用程序的负担。正在开发的网站日益复杂，导致视图状态等项目似乎失控般地增长。更糟糕的是，在创建 `Web Forms` 时做出的一些早期决策（例如视图状态在渲染页面中的放置位置）引发了性能下降等问题。这导致一些高知名度的项目从 `.NET` “叛逃”到其他语言，例如 `Ruby`（使用 `Ruby on Rails`）。

但微软不能（也明智地不会）从 `ASP.NET` 核心中移除那些桥接技术和其他代码，而不危及数百万行代码。必须采取一些措施，而重新改造 `Web Forms` 并不是一个现实的选择，尽管在 `ASP.NET Web Forms 4.5` 上投入了大量工作来解决（或至少缓解）许多问题。微软面临一些艰难的决定：如何让现有的 Web 开发者（以及伴随 `Web Forms` 成长起来的控件生态系统）保持满意和高效，同时为那些希望更贴近 Web 底层的开发者提供一个平台。

### 进入 ASP.NET MVC

基于上述所有原因，一个新框架诞生了。`ASP.NET MVC` 被创建为 `ASP.NET Web Forms` 的替代方案。`ASP.NET Web Forms` 和 `ASP.NET MVC` 之间存在一些显著差异，例如移除了视图中的代码后置文件、控件支持和视图状态。除了支持可测试性、依赖注入、控制分离以及许多其他整洁代码概念之外，还创建了 `Razor` 视图引擎（从 `ASP.NET MVC` 版本 3 开始）。所有这些改进都伴随着一个代价：使用 `ASP.NET MVC` 需要对 `HTML`、`JavaScript` 以及 `HTTP` 的实际工作方式有更深入的了解。

### 约定优于配置

`ASP.NET MVC` 的原则之一是约定优于配置。这意味着 `MVC` 项目有特定的约定（例如命名约定和目录结构），可以减少应用程序所需的配置量。虽然这种减少手动（或模板化）配置的做法通常是好事，但这也意味着你需要了解这些约定。随着你深入学习本章，你将看到几个约定在实际中的应用。

### ASP.NET MVC 应用程序模板

理论已经足够。是时候看代码了。`Visual Studio` 附带了一个相当完整的项目模板，用于构建 `ASP.NET MVC` 应用程序，在构建 `CarLotMVC` 时你将充分利用这个模板。

#### 新建项目向导

启动 `Visual Studio`，选择 **文件** ➤ **新建** ➤ **项目**。在左侧边栏中，选择 **Visual C#** 下的 **Web**，选择 **ASP.NET Web 应用程序 (.NET Framework)**，并将 **名称** 更改为 `CarLotMVC`，如图 29-1 所示。

![A340876_8_En_29_Fig1_HTML.jpg](img/A340876_8_En_29_Fig1_HTML.jpg)

**图 29-1.** 创建新的 ASP.NET Web 应用程序

在下一个屏幕上，选择 **MVC** 模板。请注意，在“为以下项添加文件夹和核心引用”下，**MVC** 复选框已被选中，而其他复选框未被选中。如果你想创建一个同时支持 `MVC` 和 `Web Forms` 的混合应用程序，你也可以选中 **Web Forms** 复选框。对于此示例，只需选择 **MVC**，如图 29-2 所示。同时请注意“添加单元测试”复选框。如果选择此选项，将为你创建另一个项目，该项目为单元测试你的 `ASP.NET` 应用程序提供基本框架。由于篇幅限制，本书不涵盖 `ASP.NET MVC` 的单元测试。先不要点击 **确定**，因为你将检查项目的身份验证机制。

![A340876_8_En_29_Fig2_HTML.jpg](img/A340876_8_En_29_Fig2_HTML.jpg)

**图 29-2.** 选择 MVC 项目模板

#### 身份验证选项

点击 **更改身份验证** 按钮，你将看到如图 29-3 所示的对话框。将身份验证设置为 **无身份验证**（默认值），点击 **确定**，然后在“选择模板”对话框中点击 **确定**。

![A340876_8_En_29_Fig3_HTML.jpg](img/A340876_8_En_29_Fig3_HTML.jpg)

**图 29-3.** ASP.NET 项目的身份验证选项

表 29-1 讨论了 `MVC` 应用程序可用的四种身份验证选项。

**表 29-1.** 身份验证选项

| 选项 | 含义 |
| --- | --- |
| 无身份验证 | 没有登录机制、成员资格实体类或成员资格数据库。 |
| 个人用户账户 | 使用 `ASP.NET Identity`（原名为 `ASP.NET Membership`）进行用户身份验证。 |
| 工作与学校账户 | 适用于通过 Active Directory、Azure Active Directory 或 Office 365 进行身份验证的应用程序。 |
| Windows 身份验证 | 使用 Windows 身份验证。此方式适用于内部网站。 |

`注意` 由于篇幅限制，本书不涉及身份验证内容。有关 MVC 身份验证的更多信息，请参阅 Adam Freeman 的著作《Pro ASP.NET MVC 5》（[`www.apress.com/9781430265290?gtmf=s`](http://www.apress.com/9781430265290?gtmf=s)）。

完成上述操作后，您将看到大量生成的文件和文件夹。我们将在后续章节中逐一介绍这些内容。

### 项目概览

项目概览功能取代了旧版 Visual Studio `ASP.NET MVC` 模板中的 `Project_Readme.html` 文件。当项目首次加载时（初始创建后），项目概览会提供指向其他文档、培训资料、连接服务配置以及发布功能的链接，如图 29-4 所示。

![A340876_8_En_29_Fig4_HTML.jpg](img/A340876_8_En_29_Fig4_HTML.jpg)

**图 29-4.** 项目概览

如需再次打开项目概览，请在解决方案资源管理器中右键单击项目，然后选择“概览”。

### 项目根目录文件

虽然 MVC 项目中的大多数文件都有特定的存放位置，但仍有少数文件位于项目根目录中。表 29-2 列出了默认 MVC 站点根目录中的文件，并说明了它们是否会随应用程序一同部署。

**表 29-2.** 项目根目录中的文件

| 文件 | 作用说明 | 是否部署？ |
| --- | --- | --- |
| `favicon.ico` | 浏览器在地址栏中页面名称旁显示的图标。缺少此文件可能导致性能问题，因为浏览器会持续查找它。 | 是 |
| `Global.asax`/`Global.asax.cs` | 应用程序的入口点（类似于 `ASP.NET Web Forms`）。 | 是 |
| `packages.config` | 项目中使用的 NuGet 包的配置信息。 | 否 |
| `ApplicationInsights.config` | 用于配置 Application Insights（本书不涉及此内容）。 | 是 |
| `Startup.cs` | 用于 .NET 开放式 Web 接口（OWIN）的启动类——由 `ASP.NET Identity` 使用。 | 是（编译后） |
| `Web.config` | 项目配置文件。 | 是 |

### Global.asax.cs

`Global.asax.cs` 文件是您接入 `ASP.NET` 管道的地方。默认项目模板仅使用了 `Application_Start` 事件处理程序，但如果您需要，还可以接入更多事件。表 29-3 列出了最常用的事件。

**表 29-3.** 常用的 `Global.asax.cs` 事件

| 事件 | 作用说明 |
| --- | --- |
| `Application_Start` | 在应用程序的第一个请求时触发 |
| `Application_End` | 在应用程序结束时触发 |
| `Application_Error` | 在发生未处理的错误时触发 |
| `Session_Start` | 在新会话的第一个请求时触发 |
| `Session_End` | 在会话结束（或超时）时触发 |
| `Application_BeginRequest` | 在向服务器发出请求时触发 |
| `Application_EndRequest` | 在 `ASP.NET` 响应请求时，作为 HTTP 管道执行链中的最后一个事件触发 |

### Models 文件夹

顾名思义，这是放置模型类的地方。在大型应用程序中，您应使用数据访问库来存放数据访问模型。`Models` 文件夹最常用于存放视图专用模型，例如 Visual Studio 为 `ASP.NET Identity` 生成的模型类。

### Controllers 文件夹

同样，顾名思义，`Controllers` 文件夹是应用程序中控制器所在的位置。本章后续部分将详细介绍控制器。

### Views 文件夹

`Views` 文件夹是存放 MVC 视图的地方（顾名思义）。`Views` 文件夹中的目录结构遵循一种约定：每个控制器在主 `Views` 文件夹下拥有自己的子文件夹。控制器会在与其同名（去掉 `Controller` 字样）的文件夹中查找视图。例如，`Views/Home` 文件夹存放 `HomeController` 控制器类的所有视图。

在 `Views` 文件夹的根目录下，有一个 `Web.config` 文件和一个名为 `_ViewStart.cshtml` 的文件。`Web.config` 文件专用于此文件夹层级中的视图，它定义了基础页面类型（例如 `System.Web.Mvc.WebViewPage`），并且在基于 Razor 的项目中，会为 Razor 添加所有引用和 `using` 语句。

`_ViewStart.cshtml` 文件在向用户渲染任何视图之前执行。目前，该文件仅指定了未明确分配布局视图的视图所使用的默认布局视图。布局视图类似于 Web Forms 中的母版页，将在本章后面更详细地介绍。

#### Shared 文件夹

`Views` 下的一个特殊文件夹名为 `Shared`。此文件夹对所有视图可访问。该文件夹包含两个文件：第一个是 `_Layout.cshtml` 文件，第二个是 `Error.cshtml`。`_Layout.cshtml` 文件是在 `_ViewStart.cshtml` 中指定的默认布局。`Error.cshtml` 文件是应用程序的默认错误模板。

`注意` 为什么 `_ViewStart.html`（以及 `_Layout.cshtml`）要加下划线前缀？Razor 视图引擎最初是为 WebMatrix 创建的，WebMatrix 允许渲染任何不以 `_` 开头的文件，因此核心文件（如布局和配置文件）的名称都以 `_` 开头。你也会在分部视图中看到这种命名约定。然而，MVC 并不关心此约定，因为 MVC 没有 WebMatrix 的相同问题，但下划线的传统仍然延续。

#### ASP.NET 文件夹

还有一些为 `ASP.NET` 保留的文件夹。例如，默认 MVC 模板中包含的 `App_Data` 文件夹。此文件夹是一个特殊文件夹，旨在存储站点所需的任何基于文件的数据。还有用于存储代码、资源和主题的文件夹。可以通过右键单击项目，选择“添加”➤“添加新 ASP.NET Web 文件夹”，然后从弹出的对话框中选择来添加 ASP.NET 文件夹。即使启用了文件夹导航，ASP.NET 文件夹也无法从网站查看。表 29-4 列出了可用的 ASP.NET Web 文件夹。

**表 29-4.** ASP.NET Web 文件夹

| 文件夹 | 作用 |
| --- | --- |
| `App_Code` | 此文件夹中的代码文件会被动态编译。 |
| `App_GlobalResources` | 保存整个应用程序可用的资源文件。通常用于本地化。 |
| `App_LocalResources` | 包含特定页面可用的资源。通常用于本地化。 |
| `App_Data` | 包含应用程序使用的基于文件的数据。 |
| `App_Browsers` | 用于存放浏览器能力文件。 |
| `App_Themes` | 保存站点的主题。 |

#### App_Start 文件夹

早期版本的 MVC 将所有站点配置代码（如路由和安全）放在 `Global.asax.cs` 类中。随着配置量的增长，MVC 团队的开发人员明智地将代码拆分为单独的类，以更好地遵循单一职责原则。通过这次重构，诞生了 `App_Start` 文件夹及其包含的类（详情见表 29-5）。`App_Start` 文件夹中的任何代码都会自动编译到站点中。

**表 29-5.** `App_Start` 中的文件

| 文件 | 作用 |
| --- | --- |
| `BundleConfig.cs` | 创建 JavaScript 和 CSS 文件的文件包。应在此类中创建（并且应该创建）额外的包。 |
| `FilterConfig.cs` | 注册全局作用域的操作过滤器（例如身份验证或授权）。 |
| `IdentityConfig.cs` | 包含 `ASP.NET Identity` 的支持类。 |
| `RouteConfig.cs` | 配置路由表的类。 |
| `Startup.Auth.cs` | `ASP.NET Identity` 配置的入口点。 |

### BundleConfig

此类设置 CSS 和 JavaScript 文件的捆绑与压缩配置。默认情况下，使用 `ScriptBundle` 时，文件在生产环境中会被捆绑并压缩（参见下一节关于捆绑和压缩的说明），而在调试模式下则不会。此行为可通过 `Web.config` 或在类本身中控制。要关闭捆绑和压缩，请在顶层 `Web.config` 的 `system.web` 部分中输入以下内容（如果该部分尚不存在）：

或者在 `BundleConfig.cs` 的 `RegisterBundles` 方法中添加 `BundleTable.EnableOptimizations = false`，如下所示：

```

```java
public static void `RegisterBundles`(`BundleCollection` `bundles`)
{
    `bundles`.Add(new `ScriptBundle`("∼/bundles/jquery").Include("∼/Scripts/jquery-{version}.js"));

    // Code removed for clarity.

    `BundleTable`.EnableOptimizations = false;
}
```

# 捆绑

捆绑是将多个文件合并为一个文件的过程。这样做有几个原因，主要原因是加快网站速度。浏览器对从单个服务器并发下载的文件数量有限制。如果您的网站包含大量小文件，这可能会降低用户体验。一种解决方案是将文件分散到内容分发网络（CDN）中。另一种方法是将文件捆绑在一起。当然，您需要明智地权衡，因为一个巨大的文件可能并不比一百个小文件更好。

# 压缩

与捆绑类似，压缩旨在加快网页的加载速度。为了使 CSS 和 JavaScript 文件可读，它们通常使用有意义的变量名和函数名、注释以及其他格式（至少应该如此）编写。问题在于，每个通过网络传输的比特都很重要，尤其是在处理移动客户端时。

压缩是一个用短名称（有时仅一个字符）替换长名称、删除多余空格以及进行其他格式更改以减小文件大小的过程。大多数现代框架都附带其 CSS 和 JavaScript 文件的两个版本。Bootstrap 也不例外，它提供了`bootstrap.css`用于开发应用程序，以及`bootstrap.min.css`用于生产环境。

# FilterConfig

过滤器是提供拦截操作和请求机制的自定义类。它们可以应用于操作级别、控制器级别或全局级别。MVC 中有四种类型的过滤器，如表 29-6 所示。同样，由于篇幅限制，本章不涉及过滤器的详细内容。

## 表 29-6. ASP.NET MVC 中的过滤器

| 过滤器类型 | 含义 |
| --- | --- |
| `Authorization` | 实现`IAuthorizationFilter`，在任何其他过滤器之前运行。两个示例是`Authorize`和`AllowAnonymous`。例如，`AccountController`类使用`[Authorize]`属性进行注释，以要求通过 Identity 进行身份验证的用户，而`Login`操作则使用`[AllowAnonymous]`属性标记，以允许任何用户。 |
| `Action` | 实现`IActionFilter`，允许通过`OnActionExecuting`和`OnActionExecuted`拦截操作执行。 |
| `Result` | 实现`IResultFilter`，通过`OnResultExecuting`和`OnResultExecuted`拦截操作的结果。 |
| `Exception` | 实现`IExceptionFilter`，如果在 ASP.NET 管道执行期间抛出未处理的异常，则执行。默认情况下，`HandleError`过滤器在全局级别配置。此过滤器显示位于`Shared\Error`文件夹中的错误视图页面`Error.cshtml`。 |

# IdentityConfig

`Identity.config.cs`和`Startup.Auth.cs`都用于支持 ASP.NET Identity。Identity 是一个过于庞大的主题，无法在本章中完全涵盖。事实上，关于安全性和 Identity 的细节，我可以写一整本书。

# RouteConfig

早期版本的 ASP.NET Web Forms 根据项目的物理文件夹结构定义网站的 URL。这可以通过`HttpModules`和`HttpHandlers`来更改，但这远非理想。MVC 从一开始就包含了路由功能，它使您能够塑造 URL 以更好地满足用户需求。这将在本章后面更详细地介绍。

# Content 文件夹

`Content`文件夹旨在存放您网站的 CSS 文件、图像和其他将直接呈现的内容。默认模板创建了一个名为`Site.css`的自定义 CSS 文件，其中包含网站的初始 CSS。

# Bootstrap

ASP.NET MVC 附带 Bootstrap，这是一个目前流行的开源 HTML、CSS 和 JavaScript 框架，用于开发响应式、移动优先的网站。

Microsoft 从 MVC 4 开始将 Bootstrap 包含在内，并继续在 MVC 5 中提供它。MVC 5 的默认项目模板使用 Bootstrap 来设置脚手架页面的样式。

> **注意**
> 本书没有足够的篇幅来介绍 Bootstrap，但您可以在[`www.getbootstrap.org`](http://www.getbootstrap.org)了解更多信息并查看优秀的示例。

# Fonts 文件夹

Bootstrap 附带 GlyphIcons-Halflings 字体集，您将在本章后面使用它来增强应用程序 UI。MVC 项目模板附带的 Bootstrap 版本要求其字体位于`Fonts`文件夹中。

# Scripts 文件夹

`Scripts`文件夹用于存放 JavaScript 文件。表 29-7 列出了默认模板附带的文件及其用途。

## 表 29-7. ASP.NET MVC 项目模板中的 JavaScript 文件

| JavaScript 文件 | 用途 |
| --- | --- |
| `bootstrap.js`<br>`bootstrap.min.js` | 这些是 Bootstrap 的 JavaScript 文件。`.min`文件是压缩版本。 |
| `jquery-1.x.intellisense.js`<br>`jquery-1.x.js`<br>`jquery-1.x.min.js`<br>`jquery-1.x.min.map` | jQuery 是一个面向 Web 开发人员的 JavaScript 框架。除了 DOM 操作功能外，还有许多框架依赖于 jQuery，包括 MVC 项目模板中使用的验证插件。 |
| `jquery.validate-vsdoc.js`<br>`jquery.validate.js`<br>`jquery.validate.min.js` | jQuery Validate 插件使客户端验证变得更加简单。`.vsdoc`文件用于 Visual Studio IntelliSense，`.min`文件是预压缩版本。 |
| `jquery.validate.unobtrusive.js`<br>`jquery.validate.unobtrusive.min.js` | Unobtrusive jQuery Validation 插件与 jQuery Validation 配合使用，利用 HTML5 属性进行客户端验证。 |
| `modernizr-2.x.js` | Modernizr 包含一系列快速测试（Modernizr 术语中的“检测”）来确定浏览器功能。它直接针对浏览器工作，而不是依赖可能过时的浏览器功能文件。 |
| `respond.js`<br>`respond.min.js` | Respond.js 是一个实验性的 jQuery 插件，用于构建具有响应式内容的网站。 |

# 更新项目 NuGet 包

如您所见，构成核心 MVC 项目模板的文件和包很多，其中许多是开源框架。开源项目的更新速度比 Microsoft 能够（或应该）发布 Visual Studio 模板更新的速度快得多。几乎可以保证，一旦您创建新项目，这些包就已经过时了。

幸运的是，更新它们就像运行 NuGet GUI 一样简单，正如您在本书中一直做的那样。右键单击您的项目，然后从上下文菜单中选择“管理 NuGet 包”。加载 NuGet 包管理器后，单击“更新”菜单项，选中“全选”复选框，然后单击“更新”。

# 更新项目设置

默认情况下，MVC 应用程序配置为运行解决方案资源管理器中当前选定的页面。通常最好始终运行默认路由，这可以在项目属性中进行更新。

打开“项目属性”窗口，导航到左侧边栏中的“Web”选项，然后将“启动操作”设置更改为“特定页面”，如图 29-5 所示。

![A340876_8_En_29_Fig5_HTML.jpg](img/A340876_8_En_29_Fig5_HTML.jpg)

**图 29-5. 更新启动操作设置**

# 路由

路由是 MVC 将 URL 请求与应用程序中的控制器和操作相匹配的方式，而不是原始 Web Forms 将 URL 与文件结构相匹配的机制。运行 CarLotMVC 项目，并注意 URL。它由主机和端口号组成，例如`http://localhost:60466`（在您的机器上，端口号很可能不同）。

现在单击“Contact”链接，URL 将更改为`http://localhost:60466/Home/Contact`。检查您的解决方案，没有`Home/Contact`的文件夹路径。MVC 路由使用 URL 模式来确定要执行的控制器和操作方法。

## URL 模式

路由条目由 URL 模式组成，这些模式由变量占位符和字面量组成，并放入一个称为**路由表**的有序集合中。每个条目定义了一个不同的要匹配的 URL 模式。占位符可以是自定义变量，也可以来自预定义列表。

打开`RouteConfig.cs`（位于`App_Start`文件夹中）并检查其内容，如下所示：

```csharp
public class RouteConfig
{
    public static void RegisterRoutes(RouteCollection routes)
    {
```

```markdown
routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

routes.MapRoute(
    name: "Default",
    url: "{controller}/{action}/{id}",
    defaults: new { controller = "Home", action = "Index", id = UrlParameter.Optional }
);
```

第一行指示路由引擎忽略具有`.axd`扩展名的请求，这表示一个`HttpHandler`。`IgnoreRoute()`方法将请求传递回 Web 服务器，在本例中为 IIS。`{*pathinfo}`模式处理可变数量的参数，将匹配扩展到任何包含`HttpHandler`的 URL。

`MapRoute()`方法将条目添加到路由表中。该调用指定了一个名称、URL 模式以及 URL 模式中变量的任何默认值。在上面的代码示例中，预定义的`{controller}`和`{action}`占位符分别指代控制器和操作方法。占位符`{id}`是自定义的，并被转换为操作方法的参数（名为`id`）。

当请求一个 URL 时，会对照路由表进行检查。如果匹配，则执行相应的代码。一个由此路由服务的示例 URL 是`Inventory/Delete/5`。这将调用`InventoryController`上的`Delete()`操作方法，并将`5`传递给`id`参数。

默认值指定如何填充不包含所有定义组件的 URL 中的空白。在上面的代码中，如果 URL 中没有指定任何内容（例如`http://localhost:60466`），则路由引擎将调用`HomeController`类的`Index()`操作方法，不带`id`参数。默认值是渐进式的，意味着它们可以从右到左被排除。但是，路由部分不能被跳过。输入像`http://localhost:60466/Delete/5`这样的 URL 将无法匹配`{controller}/{action}/{id}`模式。

需要注意的是，这个过程是串行且有序的。它按照条目添加到集合中的顺序，将 URL 与集合中的条目进行匹配。当找到第一个匹配项时，过程停止；即使路由表中后面有更好的匹配项，也不会考虑。这是在添加路由表条目时需要牢记的一个重要考虑因素。

**注意：** 该路由不包含服务器（或域名）地址。IIS 会自动在定义的路由参数前添加正确的信息。例如，如果你的站点运行在 `http://skimedic.com` 上，该路由的一个正确 URL 可能是 `http://skimedic.com/Inventory/Delete/5`。

## 为联系页面和关于页面创建路由

路由的优势之一在于能够根据用户的需求塑造 URL。这意味着可以创建易于记忆且便于搜索引擎发现的 URL。例如，与其使用 `http://skimedic.com/Home/Contact` 和 `http://skimedic.com/Home/About`，不如也能通过 `http://skimedic.com/Contact` 和 `http://skimedic.com/About` 访问它们（当然，同时保留较长的映射）。通过路由，这很容易实现。

打开 `RouteConfig.cs`，在 `IgnoreRoutes` 调用之后、默认路由之前添加以下代码行：

```csharp
routes.MapRoute("Contact", "Contact", new { controller = "Home", action = "Contact" });
```

这行代码在路由表中添加了一个名为 `Contact` 的新条目，其中只包含一个字面值 `Contact`。它映射到 `Home/Contact`，不是作为默认值，而是作为硬编码值。要测试这一点，请运行应用程序，并点击“联系”链接。URL 会变为 `http://localhost:60466/Contact`（你的端口可能不同），这正是你想要的——一个便于客户记忆的 URL。

现在将 URL 更新为 `http://localhost:60466/Home/Contact/Foo`。它仍然有效！这是因为该 URL 未能匹配路由表中的第一个条目，而是落到了第二个路由条目并成功匹配。现在将浏览器中的 URL 更新为 `http://localhost:60466/Home/Contact/Foo/Bar`。这次失败了，因为它不匹配任何路由。通过在模式中添加 `{*pathinfo}` 来解决这个问题。这允许任意数量的额外 URL 参数。将 `Contact` 路由条目更新为以下内容：

```csharp
routes.MapRoute("Contact", "Contact/{*pathinfo}", new { controller = "Home", action = "Contact" });
```

现在，当你输入 URL `http://localhost:60466/Contact/Foo/Bar` 时，它仍然显示联系页面。任务完成。这对你的用户来说是一个易于记忆的 URL，即使他们在末尾添加一堆额外的垃圾信息，他们仍然可以找到你的页面。

为了完成练习，在 `Contact` 条目之后立即添加以下代码行，为“关于”页面创建一个路由：

```csharp
routes.MapRoute("About", "About/{*pathinfo}", new { controller = "Home", action = "About" });
```

> **注意**
> MVC 5 也支持属性路由，本章不涉及，但将在第 30 章中介绍。

## 使用路由进行重定向

路由的另一个优势是，你不再需要为站点中的其他页面硬编码 URL。路由条目是双向使用的，不仅用于匹配传入请求，还用于为你的站点构建 URL。例如，打开 `Views/Shared` 文件夹中的 `_Layout.cshtml` 文件。请注意这一行：

```csharp
@Html.ActionLink("Contact", "Contact", "Home")
```

`ActionLink()` HTML 辅助方法为 `Home` 控制器中的 `Contact` 操作创建了一个显示文本为“Contact”的超链接。就像传入请求一样，路由引擎从顶部开始向下查找，直到找到匹配项。这一行匹配了你本章前面添加的 `Contact` 路由，并用于创建以下链接：

```html
<a href="/Contact">Contact</a>
```

如果你没有添加 `Contact` 路由，路由引擎会创建以下内容：

```html
<a href="/Home/Contact">Contact</a>
```

> **注意**
> 本节介绍了一些我尚未涵盖的新项目，例如 `@` 语法、`Html` 对象和 `_Layout.cshtml` 文件。这些内容稍后都会详细介绍。主要收获是，路由表不仅用于解析传入请求并将其发送到适当的资源进行处理，还用于根据指定的资源创建 URL。

## 添加 AutoLotDAL

应用程序需要数据，CarLotMVC 也不例外。首先将第 22 章中的 AutoLotDAL 和 AutoLotDAL.Models 项目复制到 `CarLotMVC` 文件夹中（与 CarLotMVC 解决方案文件同级）。你将更新之前构建的数据访问库，因此不能仅仅引用 DLL。

通过右键单击 CarLotMVC 解决方案，选择“添加” ➤ “现有项目”，然后导航到正确的文件夹，将项目添加到你的解决方案中。从 CarLotMVC 添加对 AutoLotDAL 和 AutoLotDAL.Models 的引用。同时确认 AutoLotDAL 对 AutoLotDAL.Models 的引用仍然存在。如果你先添加 AutoLotDAL.Models 项目，它应该会保留该引用。

下一步是将 Entity Framework (6.1.3) NuGet 包添加到 CarLotMVC。完成后，将连接字符串添加到 `Web.config` 文件中（位于根目录，而不是 `Views` 文件夹中的那个）。打开 `Web.config` 文件并添加以下值（你的值可能与此处显示略有不同）：

最后，在应用程序启动时设置数据初始化器。打开 `Global.asax.cs` 并在顶部添加以下 `using` 语句：

```csharp
using System.Data.Entity;
using AutoLotDAL.EF;
```

接下来，在 `Application_Start()` 方法中，添加以下代码行：

```csharp
Database.SetInitializer(new CreateDatabaseIfNotExists<CarLotContext>());
```

# 数据库初始化与MVC控制器

```csharp
Database.SetInitializer(new MyDataInitializer());
```

这将在每次运行应用程序时删除并重新创建数据库。这对于测试来说是一个很棒的功能，但如果你要将其部署为生产应用程序，则需要再三确认已删除该行代码！这也会影响应用程序的启动时间，因此如果你注意到运行需要相当长的时间，请注释掉刚刚添加的那行代码。

> **注意**
> 你需要完成关于 Entity Framework 的第 22 章才能使用数据访问库。至少，你需要获取 `AutoLotDAL` 和 `AutoLotDAL.Models` 项目的代码并执行迁移。

## 控制器和操作

如前所述，当来自浏览器的请求到达时，它（通常）会被映射到特定控制器类的操作方法。虽然听起来很花哨，但实际上相当直接。控制器是一个继承自两个抽象类之一的类：`Controller` 或 `AsyncController`。请注意，你也可以通过实现 `IController` 从头开始创建控制器，但这超出了本书的范围。操作方法就是控制器类中的一个公共方法。

### 操作结果

操作通常返回一个 `ActionResult`（对于 `async` 操作则返回 `Task<ActionResult>`）。有几种类型派生自 `ActionResult`，表 29-8 列出了一些常见的类型。

**表 29-8.** 典型的 `ActionResult` 派生类

| 操作结果 | 含义 |
| --- | --- |
| `ViewResult` / `PartialViewResult` | 返回一个视图（或分部视图）作为网页 |
| `RedirectResult` / `RedirectToRouteResult` | 重定向到另一个操作 |
| `JsonResult` | 向客户端返回序列化的 JSON 结果 |
| `FileResult` | 向客户端返回二进制文件内容 |
| `ContentResult` | 向客户端返回用户定义的内容类型 |
| `HttpStatusCodeResult` | 返回特定的 HTTP 状态码 |

## 添加 Inventory 控制器

# 理解 Visual Studio 中的 MVC 控制器脚手架

理解这一概念的最佳方式，是使用 Visual Studio 内置的辅助工具添加一个包含操作的新控制器。右键单击项目中的 `Controllers` 文件夹，然后选择 **添加 ➤ 控制器**，如图 29-6 所示。

![A340876_8_En_29_Fig6_HTML.jpg](img/A340876_8_En_29_Fig6_HTML.jpg)

**图 29-6.** 启动“添加新控制器”脚手架对话框

这将打开 **添加脚手架** 对话框，如图 29-7 所示。其中有几个选项可供选择，你需要选择“包含视图的 MVC 5 控制器，使用 Entity Framework”。

![A340876_8_En_29_Fig7_HTML.jpg](img/A340876_8_En_29_Fig7_HTML.jpg)

**图 29-7.** 添加脚手架对话框

这将打开另一个对话框（如图 29-8 所示），允许你为控制器和操作方法指定类型。第一个问题是指定模型类，它决定了控制器和操作方法的类型。从下拉菜单中选择 `Inventory` 类。

![A340876_8_En_29_Fig8_HTML.jpg](img/A340876_8_En_29_Fig8_HTML.jpg)

**图 29-8.** 选择模型、上下文和其他选项

下一个问题要求你指定上下文类。如果你不选择，向导将为你创建一个。对于数据上下文，选择 `AutoLotEntities`。下一个选项是是否使用 `async` 控制器操作方法。选择最符合你项目需求的选项。对于此示例，不要选择它。

“生成视图”选项（默认选中）指示向导为每个操作方法创建一个相关的视图。“引用脚本库”选项指示向导将相关脚本包含到视图中。“使用布局页”选项将在本章后面讨论。保持这三个选项（生成视图、引用脚本库和使用布局页）处于选中状态，并将名称从 `InventoriesController` 更改为 `InventoryController`。

这会为你完成几件事。首先，它在 `Controllers` 文件夹中创建一个 `InventoryController` 类。它还在 `Views` 文件夹中创建一个 `Inventory` 文件夹，并在该文件夹下添加五个视图。我们现在将详细检查每一个。

> **注意：** Visual Studio 为 MVC 项目提供了相当多的工具辅助功能。你刚刚看到了新建控制器向导。如果你右键单击 `Views` 文件夹，会有一个添加新视图的菜单项。如果你右键单击一个操作，可以添加一个新视图（该视图将放置在 `Views/Controller` 文件夹中，名称与操作相同），或者你可以导航到相应的视图。所有这些功能都依赖于前面讨论的约定，所以如果你遵循规则，一切都会很顺利！

## 检查并更新 InventoryController

打开 `InventoryController.cs` 类。注意它遵循以单词 `Controller` 结尾的约定。它还派生自抽象类 `Controller`。有一系列方法（操作），例如 `Index()`、`Edit()` 等。你将依次检查每个方法以及修饰它们的属性。最后，有一个 `Dispose()` 重写，你可以用它来强制垃圾回收控制器使用的任何昂贵资源（例如 EF `Context` 类）。

### 使用 Inventory 仓库

`InventoryController` 类中的第一行创建了 `AutoLotEntities` 的一个新实例，这正是你告诉向导要使用的。你需要将其更改为使用 `InventoryRepo` 类。首先，在文件顶部添加以下 `using` 语句：

```csharp
using AutoLotDAL.EF;
using AutoLotDAL.Models;
using AutoLotDAL.Repos;
using System.Data.Entity.Infrastructure;
```

接下来，在类顶部添加一个 `InventoryRepo` 实例变量，如下所示，并删除 `AutoLotEntities` 变量：

```csharp
private readonly InventoryRepo _repo = new InventoryRepo();
```

然后，在 `Dispose` 重写中释放 `InventoryRepo`：

```csharp
protected override void Dispose(bool disposing)
{
    if (disposing)
    {
        _repo.Dispose();
    }
    base.Dispose(disposing);
}
```

### Index 操作

`Index` 操作获取所有 `Inventory` 记录并将数据返回给视图。更新调用以使用 `InventoryRepo` 类，如下所示：

```csharp
// GET: Inventory
public ActionResult Index()
{
    return View(_repo.GetAll());
}
```

前面代码片段中的 `View()` 调用是 `Controller` 基类中的一个重载方法，并返回一个新的 `ViewResult`。当未传入视图名称时（就像你刚才看到的版本），约定规定视图将以操作方法命名，并位于以控制器命名的文件夹中，在本例中为 `Views/Inventory/Index.cshtml`。你也可以更改视图的名称，并将新名称传递给 `View()` 方法。例如，如果你将视图命名为 `Foo.cshtml`，则可以按如下方式调用 `View()` 方法：

```csharp
return View("Foo", _repo.GetAll());
```

### Details 操作

`Details()` 操作方法返回一条 `Inventory` 记录的所有详细信息。格式为 [`http://mysite.com/Inventory/Details/5`](http://mysite.com/Inventory/Details/5) 的 URL 将被映射到 `InventoryController` 的 `Details()` 操作方法，并传入一个名为 `id`、值为 5 的参数。更新此方法以使用 `InventoryRepo` 类而不是直接使用 `AutoLotEntities`，如下所示：

```csharp
// GET: Inventory/Details/5
public ActionResult Details(int? id)
{
    if (id == null)
    {
        return new HttpStatusCodeResult(HttpStatusCode.BadRequest);
    }
```

# 使用 PRG 模式防止重复提交表单

网站的一个常见问题是用户双击表单上的提交按钮，这可能会重复执行页面支持的更改。MVC 采用了一种模式来严重缓解此问题，但在讨论之前，理解 MVC Web 应用程序中使用的两种 HTTP 动词很重要。

## HttpPost 与 HttpGet

虽然 ASP.NET Web Forms 在很大程度上忽略了 `HttpGet` 和 `HttpPost` 之间的区别，但 MVC 恰当地使用了 HTTP 动词。超文本传输协议 (HTTP) 将 `HttpGet` 调用定义为从服务器请求数据，将 `HttpPost` 调用定义为向特定资源提交要处理的数据。

在 MVC 中，任何没有 HTTP 属性（例如 `HttpPost`）的操作都将作为 `HttpGet` 操作执行。前面介绍的 `Index()` 和 `Details()` 操作方法都使用 HTTP Post 协议。要指定 `HttpPost`（一种将提交数据并可能更新的操作），你必须使用 `[HttpPost]` 属性修饰你的操作。

> **注意：** MVC 不使用 HTTP DELETE 或 PUT 动词，只使用 GET 和 POST，这与浏览器功能保持一致。ASP.NET Web API（在第 30 章中介绍）使用所有四个动词。

## 发布-重定向-获取 (PRG) 模式

为了防止重复提交表单，MVC 采用了 Post-Redirect-Get (PRG) 模式。这种模式在 MVC 出现之前就已存在，并被 Web 开发者广泛使用。其核心思想是将每个成功的 `Post` 操作重定向到一个 `Get` 操作，这样即使用户再次点击提交按钮，也只会刷新由 `Get` 操作呈现的页面，而不会重新提交 `Post` 请求。

你将在 `Create`、`Add` 和 `Delete` 流程中看到这种模式。

### `Create` 操作

`Create` 流程通过两个 `Create()` 方法实现 PRG 模式：一个方法没有参数，另一个方法接受一个 `Inventory` 对象作为参数。

#### Get 版本

无参数的 `Create()` 方法处理 `HttpGet` 请求，仅呈现一个允许用户添加创建记录所需信息的页面。

```csharp
// GET: Inventory/Create
public ActionResult Create()
{
    return View();
}
```

#### Post 版本

接受 `Inventory` 对象作为参数的 `Create()` 重载方法有两个方法级特性 `[HttpPost]` 和 `[ValidateAntiForgeryToken]`，以及一个参数级特性 `[Bind]`，如下所示：

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public ActionResult Create([Bind(Include = "Make,Color,PetName")] Inventory inventory)
```

当用户点击 `Create` 表单的提交按钮时（假设所有客户端验证均通过），将执行此版本。所有这些内容将在后续章节中介绍。

### 模型绑定

模型绑定从 HTML 表单（包括表单、查询字符串等）中获取所有名称-值对，并尝试通过反射将属性名称与名称-值对中的名称进行匹配，然后赋值，从而重构指定的类型。如果一个或多个值无法赋值（例如，由于数据类型转换问题或验证错误），模型绑定引擎将通过将 `ModelState.IsValid` 属性设置为 `false` 来指示错误。如果所有匹配的属性都成功赋值，则会将 `ModelState.IsValid` 设置为 `true`。

除了 `IsValid` 属性之外，`ModelState` 是一个 `ModelStateDictionary`，它包含每个失败属性的错误信息以及模型级别的错误信息。如果你想为某个属性添加特定错误，可以编写如下代码：

```csharp
ModelState.AddModelError("Name","Name is required");
```

如果你想为整个模型添加错误，请对属性名称使用 `string.Empty`，如下所示：

```csharp
ModelState.AddModelError(string.Empty, $"Unable to create record: {ex.Message}");
```

模型绑定分为显式绑定和隐式绑定。对于显式模型绑定，你调用 `TryUpdateModel()`，并传入一个类型实例。如果模型绑定失败，`TryUpdateModel()` 调用返回 `false`；它还会像隐式模型绑定一样，将任何绑定错误添加到 `ModelState` 错误集合中。例如，你可以这样编写 `Create()` 方法：

```csharp
public ActionResult Create()
{
    var inv = new Inventory();
    if (TryUpdateModel(inv))
    {
        //Save the data
    }
}
```

对于隐式模型绑定，你将所需的类型用作方法的参数。模型绑定引擎对该参数执行的操作与上例中对 `TryUpdateModel()` 执行的操作相同。

```csharp
public ActionResult Create(Inventory inventory)
{
    if (ModelState.IsValid)
    {
        //Save the data;
    }
}
```

在 `Create`、`Delete` 和 `Edit` 视图中，如果 `ModelState` 无效，用户将返回同一视图并重试，之前输入的任何数据都会恢复。如果 `ModelState` 有效，该方法应将记录保存到数据库，然后将用户发送到 `Index` 操作（一个 `Get` 方法）。

### 防伪造令牌

作为抵御黑客攻击的众多武器之一，`AntiForgeryToken` 特性会添加一个特殊的表单值。当 `HttpPost` 请求到达时，MVC 会在服务器端验证此表单值（只要操作方法上存在 `[ValidateAntiForgeryToken]` 特性）。虽然它并非安全问题的万能解决方案（Web 安全超出了本书的范围），但每个表单都应添加 `AntiForgeryToken`，并且每个 `HttpPost` 操作都应验证它。

### `Bind` 特性

`HTTPPost` 方法中的 `Bind` 特性允许你设置属性白名单或黑名单，以防止过度发布攻击。当字段被列入白名单时，它们将是唯一通过模型绑定赋值的字段。黑名单则将属性排除在模型绑定之外。在自动生成的 `Create()` 方法中，`Inventory` 记录的所有字段都被列入白名单。由于你只希望在 `Create` 操作中使用 `Make`、`Color` 和 `PetName` 属性，请从 `Include` 部分中移除 `Id` 和 `Timestamp` 字段，如下所示：

```csharp
public async Task Create([Bind(Include = "Make,Color,PetName")] Inventory inventory)
```

### 更新方法以使用 `InventoryRepo`

更新 `Create()` 方法以使用 `InventoryRepo`，并在保存记录时出现问题的情况下添加模型级别的 `ModelState` 错误，如下所示：

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public ActionResult Create([Bind(Include = "Make,Color,PetName")] Inventory inventory)
{
    if (!ModelState.IsValid) return View(inventory);

    try
    {
        Inventory inventory = _repo.GetOne(id);

        if (inventory == null)
        {
            return HttpNotFound();
        }

        return View(inventory);
    }
}
```

这个看似简单的方法中有几个有趣的地方。回想一下路由讨论，`id` 参数是可选的，因此 URL `/Inventory/Details` 将正确映射到此方法。但是，如果没有向方法传递 `id` 值，你就无法获取 `Inventory` 记录，因此该方法返回 `HttpStatusCode` 400（错误请求）。通过运行应用程序并输入 `Inventory/Details`（省略 URL 的 `id` 部分）来尝试一下，你应该会看到一个错误屏幕。同样，如果找不到库存记录，操作方法将返回 `HttpNotFound`（404）状态码。

最后，如果 URL 格式正确并且找到了 `Inventory` 记录，则将 `Views/Inventory/Details.cshtml` 页面返回给客户端。

_repo.Add(inventory);

}

catch (Exception ex)

{

ModelState.AddModelError(string.Empty,$@"Unable to create record: {ex.Message}");

return View(inventory);

}

return RedirectToAction("Index");

}

```

## `Edit` 操作

与 `Create()` 操作方法类似，编辑流程也使用 PRG 模式，通过两个 `Edit()` 方法实现。

### Get 版本

第一个 `Edit()` 方法接受一个 `id`，获取库存记录，并返回正确的视图。除了返回不同的视图（基于方法名称）之外，这与 `Details()` 方法相同。确保将方法更改为使用 `Inventory` 仓库而不是 `AutoLotEntities`。

```

// GET: Inventory/Edit/5

public ActionResult Edit(int? id)

{

if (id == null)

{

return new HttpStatusCodeResult(HttpStatusCode.BadRequest);

}

Inventory inventory = _repo.GetOne(id);

if (inventory == null)

{

return HttpNotFound();

}

return View(inventory);

}

```

### Post 版本

当用户点击 `Edit` 表单的提交按钮时（假设所有客户端验证均通过），将执行此版本。如果模型状态无效，该方法将再次返回 `Edit` 视图，并发送 `Inventory` 对象的当前值。如果模型状态有效，则 `Inventory` 对象将被发送到仓库以尝试保存。

除了常规的错误处理（如你在 `Create()` 方法中所做的那样），你还需要添加对 `DbUpdateConcurrencyException` 的检查，如果自用户最初将记录加载到网页后，另一个用户已更新了该记录，则会引发此异常。如果一切成功，操作方法将返回一个 `RedirectToAction` 结果，将用户发送到 `InventoryController` 的 `Index()` 操作方法。

```

[HttpPost]

[ValidateAntiForgeryToken]

public ActionResult Edit([Bind(Include = "Id,Make,Color,PetName,Timestamp")] Inventory inventory)

{

if (!ModelState.IsValid) return View(inventory);

try

{

_repo.Save(inventory);

}

catch (DbUpdateConcurrencyException ex)

{

ModelState.AddModelError(string.Empty,

$@"Unable to save the record. Another user has updated it. {ex.Message}");

return View(inventory);

}

catch (Exception ex)

{

ModelState.AddModelError(string.Empty,$@"Unable to save the record. {ex.Message}");

return View(inventory);

}

return RedirectToAction("Index");

}

```

`注意：` 有关 `DbUpdateConcurrencyException` 的更多信息，请参阅第 22 章。

## `Delete` 操作

`Delete()` 操作方法也使用 PRG 模式，包含两个方法。

### Get 版本

第一个 `Delete()` 方法接收一个 `id`，与 `Details()` 和 `Edit()` 的 `HttpGet` 方法相同。请确保将 `HttpGet` 版本修改为使用 `Inventory` 仓储，而不是 `AutoLotEntities`。

```

public ActionResult Delete(int? id)

{

if (id == null)

return new HttpStatusCodeResult(HttpStatusCode.BadRequest);

}

Inventory inventory = _repo.GetOne(id);

if (inventory == null)

{

return HttpNotFound();

}

return View(inventory);

}

```

### Post 版本

当用户在删除表单上点击提交按钮时，会执行此版本。此方法的自动生成版本仅将 `id` 作为参数，这意味着它与该方法的 `HttpGet` 版本具有相同的签名。由于不能有两个同名且签名相同的方法，向导将此方法命名为 `DeleteConfirmed()`，并添加了 `[ActionName("Delete")]` 特性。将签名更新为以下内容（只要将方法重命名为 `Delete()`，就可以删除 `ActionName` 特性）：

```

[HttpPost]

[ValidateAntiForgeryToken]

public ActionResult Delete( [Bind(Include="Id,Timestamp")]Inventory car)

```

`AutoLotDAL` 会检查并发冲突，并且删除记录时需要 `Timestamp` 属性和 `Id`。这就是为什么你将 `int id` 参数改为 `Inventory inventory`。带有 `Include` 值为 `"Id,Timestamp"` 的 `[Bind]` 特性仅将这些值提取到 `Inventory` 实例中，并忽略其余值。

最后，更新方法以使用 `Inventory` 仓储并添加错误处理（与 `Edit()` 方法的 `HttpPost` 版本相同）。代码的最终版本如下：

```

[HttpPost]

[ValidateAntiForgeryToken]

public ActionResult Delete([Bind(Include="Id,Timestamp")]Inventory inventory)

{

try

{

_repo.Delete(inventory);

}

catch (DbUpdateConcurrencyException ex)

{

ModelState.AddModelError(string.Empty, $@"无法删除记录。另一位用户已更新该记录。{ex.Message}");

}

catch (Exception ex)

{

ModelState.AddModelError(string.Empty, $@"无法创建记录：{ex.Message}");

}

return RedirectToAction("Index");

}

```

如果你现在运行项目并尝试删除一条 `Inventory` 记录，它将无法工作，因为视图没有发送 `Timestamp` 属性，只发送了 `Id`。你稍后将修复此问题。

# 控制器与操作总结

这里涵盖了大量信息，而我只是触及了 MVC 控制器和操作方法所能实现功能的皮毛。总而言之，控制器是 C# 类，它们应遵循 `<Name>Controller.cs` 的命名约定。操作是控制器类中返回 `ActionResult` 的公共方法。操作方法可以用特性修饰，以指示它是 `HttpPost` 还是 `HttpGet`（默认值），并且所有 `HttpPost` 方法都应使用防伪令牌。现在，让我们继续讨论视图。

# Razor 视图引擎

在详细讨论视图之前，理解 Razor 视图引擎以及如何使用 Razor 向视图添加服务器端代码非常重要。Razor 视图引擎被设计为 Web Forms 视图引擎的改进版，并使用 Razor 作为核心语言。Razor 视图不扩展 `System.Web.Page`（没有任何 `Page` 指令），这增加了可测试性。

Razor 是一种模板标记语法，在服务器端被解释为 C#（或 VB.NET 代码）。在视图中将 Razor 与 HTML 和 CSS 结合使用，可以生成更清晰、更易读的标记，你很快就会看到这一点。Razor 视图引擎支持 Web Forms 视图引擎支持的所有功能，因此使用 Razor 并不会损失任何东西。

Razor 还支持以 HTML 帮助器、Razor 函数和 Razor 委托的形式创建用于代码封装的方法。这些方法可以在视图中创建以用于局部使用，也可以通过将它们放在 `App_Code` 文件夹中或使用 `static` 关键字创建来用于通用使用。

> `注意：` 虽然 ASP.NET MVC 5 仍然支持 Web Forms 视图引擎，但 ASP.NET Core 不支持。如果你一直抵制转向 Razor，那么现在是做出改变的好时机。

## Razor 语法

Web Forms 视图引擎和 Razor 视图引擎之间的第一个区别是，你使用 `@` 符号添加代码。Razor 还内置了智能功能，无需添加闭合的 `@` 符号，这与 Web Forms 视图引擎不同，后者需要开闭“代码块”（`<% %>`）。

### 语句、代码块和标记

单行语句仅以 `@` 符号为前缀，没有任何闭合符号，如下所示：

```
@ShowInventory(item)
```

语句块以 `@` 开头，并包含在大括号中，如下所示：

```
@foreach (var item in Model)
{
}

//或
@{
    ShowInventory(item);
}
```

代码块可以混合使用标记和代码。以标记标签开头的行被解释为 HTML，而以代码开头的行被解释为代码，如下所示：

```
@foreach (var item in Model)
{
    int x = 0;
}
```

变量前的 `@` 符号等同于 `Response.Write()`，并且默认情况下会对所有值进行 HTML 编码。如果要输出未编码的数据（即潜在的不安全数据），必须使用 `@Html.Raw(username)` 语法。Razor 和标记可以一起使用，如下所示：

```
你好，@username
```

`@:` 和 `<text>` 标签表示应作为标记一部分呈现的文本，如下所示：

```
@:纯文本
值：@i
没有 HTML 标签的行
```

`@*` 和 `*@` 表示多行注释。

```
@* 这是一个可以跨越多行的注释 *@
```

Razor 在判断何时应该是 `@` 符号与何时是语句方面也非常智能。电子邮件地址就是一个很好的例子。如果 Razor 遇到电子邮件地址，它不会将其解释为代码。如果你的代码看起来像电子邮件地址，那么在 `@` 后面加上括号会告知 Razor 将该行视为代码。示例如下：

```
someone@foo.com @* 电子邮件地址 *@
someone@(foo).com @* foo 被解释为 Razor 代码，变量 foo 被其值替换 *@
```

如果需要转义 `@` 符号，请将其加倍，如下所示，它会向视图输出 `@foo`：

```
@@foo
```

## 内置 HTML 帮助器

有许多内置的 HTML 帮助器，表 29-9 列出了许多常见的帮助器。在本章的其余部分，你将看到许多实际应用。

**表 29-9.** 常见 HTML 帮助器

| HTML 帮助器 | 用途 |
| --- | --- |
| `ActionLink` | 创建一个锚点标签。 |
| `TextBox[For]`、`TextArea[For]`、`CheckBox[For]`、`RadioButton[For]`、`DropDownList[For]`、`ListBox[For]`、`Hidden[For]`、`Password[For]`、`Label[For]` | 每个都为模型上的属性创建同名的 HTML 表单控件。带 `For` 的版本是强类型的。 |
| `Display[For]` | 基于模板将属性呈现为只读。如果未找到自定义模板，则使用默认模板（基于数据类型）。带 `For` 的版本是强类型的。 |
| `Editor[For]` | 基于模板将属性呈现为表单控件。如果未找到自定义模板，则使用默认模板（基于数据类型）。带 `For` 的版本是强类型的。 |
| `DisplayForModel`、`EditorForModel` | 为整个模型呈现显示或编辑标记。如果存在自定义模板则使用；否则使用默认模板。 |
| `DisplayName[For]` | 如果分配了显示名称则获取；否则显示属性名称。带 `For` 的版本是强类型的。 |
| `ValidationSummary`、`ValidationMessageFor` | 在客户端或服务器端验证失败时创建验证摘要或消息。 |
| `@Html.BeginForm()` | 创建一个 HTML 表单标签，包含大括号内的所有内容。 |
| `@Html.AntiForgeryToken()` | 与 `ValidateAntiForgeryToken` 操作方法特性配合使用。 |

# 模板化 HTML 帮助器

模板化帮助器依赖于默认模板，除非创建了自定义模板并将其放置在正确的位置。稍后你将了解如何创建自定义模板。

## 编辑模板化 HTML 帮助器

显示帮助器仅用于显示数据，而编辑器帮助器所做的则不仅仅是创建相关控件。例如，`EditorFor()` HTML 帮助器会根据 Lambda 表达式中引用的属性的数据类型创建一个输入字段。例如，下面这行代码：

```
@Html.EditorFor(model => model.Make, new { htmlAttributes = new { @class = "form-control" } })
```

会生成以下内容：

在继续之前，我们先来研究一下。HTML 元素的 `name` 和 `id` 来自属性的 `name`，`type` 来自属性的数据类型，而 class 赋值则来自 HTML 帮助器与通过帮助器添加的额外 HTML 属性的组合。

控件的 `value` 被设置为该属性的值。在这个例子中，由于它是 `Inventory` 的一个新实例，因此该值被设置为空字符串。验证代码由数据注释生成，将在本章后面部分详细介绍。

## 调整由 HTML 帮助器渲染的 HTML

HTML 帮助器本身会渲染出原始的标记。如果你想添加样式或其他属性，则必须使用其中一个重载。这听起来很简单，但语法有点，嗯，用一个技术术语来说，就是有点古怪。

你必须创建一个新的匿名对象，其中包含应与基础输出一起渲染的 HTML 的名称-值对。如果 HTML 属性名称也是 C# 中的保留字，则必须使用 `@` 符号进行转义。这看起来有点反直觉，因为 `@` 符号通常用于将某个项标记为 Razor 代码！

例如，如果你想在 label 元素上设置 CSS 类，可以使用以下代码：

```
@Html.LabelFor(model => model.Color, htmlAttributes: new { @class = "control-label col-md-2" })
```

这将会更新 label 标记，使其包含 CSS 类属性。

## 自定义 HTML 帮助器

Razor HTML 帮助器用于渲染标记。有许多内置的帮助器你会广泛使用，例如用于创建锚点标签的 `@Html.ActionLink()` HTML 帮助器。除了内置的帮助器之外，你还可以创建自定义 HTML 帮助器来减少（或消除）重复代码。

例如，你可以编写一个帮助器来输出 `Inventory` 记录的详细信息。为此，请打开 `Views\Inventory` 文件夹中的 `Index.cshtml` 视图，并将以下 HTML 帮助器代码放在文件顶部（在 `@model` 行之后），如下所示：

```
@using AutoLotDAL.Models
```

@helper ShowInventory(Inventory item)
{
    @item.Make-@item.Color(@item.PetName)
}

在 `@foreach` 之后，添加对 `ShowInventory()` 的调用，如下所示：

```
@foreach (var item in Model)
{
    @ShowInventory(item)
}
```

运行应用程序并导航到 `Inventory/Index` 页面；你会看到每条记录的详细信息显示为一个单独的字符串。在一个真正的 HTML 帮助器中，你会添加格式和标记，以保持与网站外观和风格的一致性。由于这只是一个如何创建 HTML 帮助器的示例，并非你希望在网站中实际使用的内容，因此请像这样注释掉这行代码：

```
@*@ShowInventory(item)*@
```

## Razor 函数

Razor 函数不返回标记，而是用于封装可重用的代码。要查看其实际效果，请在 `Index.cshtml` 视图页面中的 HTML 帮助器之后添加以下 `SortCars()` 函数。该函数接收一个 `Inventory` 项列表，并按 `PetName` 对其进行排序：

```
@functions
{
    public IList SortCars(IList cars)
    {
        var list = from s in cars orderby s.PetName select s;
        return list.ToList();
    }
}
```

更新 `@foreach` 以调用该函数。`Model` 变量表示一个 `IEnumerable<Inventory>`，因此你必须在调用中添加 `ToList()` 方法，如下所示：

```
@foreach (var item in SortCars(Model.ToList()))
{
}
```

## Razor 委托

Razor 委托的工作方式与 C# 委托完全相同。例如，在 `Index.cshtml` 视图文件中的 `SortCars()` 函数之后立即添加以下委托代码。此委托将标记的字符加粗显示。

```
@{
    Func<string, object> b = @<strong>@item</strong>;
}
```

要查看其实际效果，请在定义委托的代码块之后立即添加以下代码行：

```
This will be bold: @b("Foo")
```

当然，这个例子很简单，但更复杂的重复代码可以通过封装在委托中而受益。本质上，C# 委托的所有优缺点都同样适用。运行应用程序并导航到 `Inventory` 索引页面后，你将看到单词 `Foo` 以粗体显示。请继续注释掉对该委托的调用，因为后续示例中不再需要它。

# MVC 视图

MVC 中的视图代表了 MVC 网站中的 UI。MVC 视图旨在非常轻量级，将服务器端处理传递给控制器，将客户端处理传递给 JavaScript。布局视图类似于 Web Forms 中的母版页，视图在布局内渲染，而分部视图仅渲染自身（即，没有布局）。

## 布局

导航到 `Views/Shared` 文件夹并打开 `_Layout.cshtml` 文件。它是一个完整的 HTML 文件，包含 `<head>` 和 `<body>` 标签，以及 HTML 标记和 Razor HTML 帮助器的混合。就像 Web Forms 母版页一样，当使用 `_Layout.cshtml` 页面的视图被渲染时，`_Layout.cshtml` 页面是呈现给用户的核心内容。

使用布局时，需要记住两个关键点：主体和节。主体是当视图和布局被渲染时视图将被插入的位置，并通过以下 Razor 代码行在布局中定位：

```
@RenderBody()
```

节是布局页面中布局可以在运行时填充的区域。它们可以是必需的或可选的，并通过 `RenderSection()` Razor 函数引入布局页面。第一个参数命名该节，第二个参数指示该节是否是必需的。在 `_Layout.cshtml` 中，以下代码行创建了一个名为 `scripts` 的节，该节对于视图是可选的：

```
@RenderSection("scripts", required: false)
```

如果你想创建一个名为 `Header` 的新节并且是必需的，你可以这样编码：

```
@RenderSection("Header",required: true)
```

要从视图中渲染一个节，你可以使用 `@section` Razor 块。例如，在 `Views/Inventory` 下的 `Edit.cshtml` 页面中，以下行将 jQuery 验证包添加到渲染的页面：

```
@section Scripts {
    @Scripts.Render("∼/bundles/jqueryval")
}
```

## 选择布局页面

MVC 视图可以基于一个主布局，以使网站具有统一的外观和风格。视图可以显式声明它们将在其中渲染的布局视图，或者它们可以使用默认的布局视图。

默认布局在 `_ViewStart.cshtml` 文件中声明。该文件只有一个 Razor 代码块，用于将布局设置为特定文件。现在打开此文件以检查其内容，如下所示：

```
@{
    Layout = "∼/Views/Shared/_Layout.cshtml";
}
```

任何位于此文件级别或之下的视图，如果未指定自己的布局视图（不包括分部视图，稍后介绍），都将被分配该布局视图。

### 使用特定的布局页面

除了依赖默认布局页面之外，你还可以通过向视图顶部添加 `Layout` 行来指定你的视图使用特定页面。假设你有一个名为 `_LayoutNew.cshtml` 的布局。你可以将视图更新为：

```
@{
    ViewBag.Title = "Index";
    Layout = "∼/Views/Shared/_LayoutNew.cshtml";
}
```

### 更新布局菜单选项

布局视图通常包含站点导航，本网站也不例外。在 `_Layout.cshtml` 中，找到包含 `@Html.ActionLink(" Home", "Index","Home")` 的行。你需要为新的 `Inventory` 页面添加一个菜单，因此请在该行之后添加以下内容：

```
@Html.ActionLink("Inventory", "Index", "Inventory")
```

## 分部视图

分部视图与常规视图相同，区别在于它们不以布局视图为基础，并且适用于封装用户界面。分部视图与完整视图的区别在于渲染方式。完整视图（通过控制器的 `View()` 方法返回）如果指定了布局页面，则会使用该布局，无论是通过 `_ViewStart.cshtml` 默认指定，还是通过 `Layout` Razor 语句指定。而通过 `PartialView()` 方法（或 `Partial()` HTML 辅助方法）渲染的视图不会使用默认布局，但如果通过 `Layout` Razor 语句指定了布局，则仍会使用。

为了演示这一点，打开 `InventoryController.cs` 类，将 `Index()` 操作方法改为返回分部视图而非普通视图，如下所示：

```
public ActionResult Index()
{
    return PartialView(_repo.GetAll());
}
```

运行应用并点击“库存”菜单链接。你将看到与之前相同的数据，但缺少了布局。

请务必将 `Index` 操作方法改回调用 `View()` 而非 `PartialView()`。

除了通过 `PartialView()` 方法从操作方法渲染分部视图外，你还可以使用 HTML 辅助方法将分部视图引入另一个视图。如果你有一个名为 `MyPartial.cshtml` 的视图，可以像这样将其引入另一个视图：

```
@Html.Partial("MyPartial")
```

# 向视图发送数据

正如你在讨论 `InventoryController.cs` 类时所了解的，操作方法可以向视图返回数据。这是通过将对象（或对象列表）传递给 `View()` 方法实现的。传递给 `View()` 方法的数据成为视图的模型。

# 强类型视图与视图模型

MVC 中的视图通常对其使用的数据进行强类型化。它们期望的数据类型通过视图中的 `@model` 语句定义。例如，`Index.cshtml` 视图使用 `IEnumerable<Inventory>` 作为其数据源：

```
@model IEnumerable
```

要在视图的其余部分访问这些数据，请使用 `Model` 关键字。请注意 `Model` 关键字中的大写 M 和 `@model` 行中的小写 m。当引用视图中包含的数据时，使用 `Model`（大写 M），如下行所示，该行遍历每条 `Inventory` 记录：

```
@foreach (var item in Model)
{
    //在此处执行一些有趣的操作
}
```

# ViewBag、ViewData 和 TempData

`ViewBag`、`ViewData` 和 `TempData` 对象是向视图发送少量数据的机制。例如，在每个 `Inventory` 视图的顶部，都有一行设置 `ViewBag.Title` 属性的代码，如下所示（位于 `Index.cshtml` 视图中）：

```csharp
@{
    ViewBag.Title = "Index";
}
```

`ViewBag.Title` 属性用于将视图的标题发送到布局，以便在 `_Layout.cshtml` 的以下行中使用：

```html
@ViewBag.Title - 我的 ASP.NET 应用程序
```

表 29-10 列出了这三种机制的详细信息。

**表 29-10.** 向视图发送数据的方式

| 数据传输对象 | 用途说明 |
| --- | --- |
| `TempData` | 这是一个短生命周期对象，仅在当前请求和下一个请求期间有效。 |
| `ViewData` | 一个字典，允许以名称-值对的形式存储值。示例：`ViewData["Title"] = "Foo"`。 |
| `ViewBag` | `ViewData` 字典的动态包装器。示例：`ViewBag.Title = "Foo"`。 |

现在你已经了解了数据如何发送到视图，接下来让我们添加一些数据注解来清理 MVC 的模型。

# Display 数据注解

Entity Framework 使用的许多数据注解同样被 MVC 视图引擎用于渲染标记和执行验证。还有一些 EF 忽略但 MVC 使用的额外数据注解，例如 `Display` 数据注解。

`Display` 数据注解告知 MVC，当在视图中使用 `DisplayName` 或 `DisplayNameFor` HTML 辅助方法时，应使用哪个名称来代替属性名称。语法很简单，如下例所示，它将显示名称从 `PetName`（属性名）更改为 `Pet Name`（更易读的显示名称）：

```csharp
[Display(Name="Pet Name")]
```

虽然我只介绍了 `Display` 数据注解，但还有许多其他注解可以以相同的方式使用。请查阅 .NET Framework 文档以了解更多信息。

# 自定义元数据文件

虽然你可以直接在模型类上添加额外的数据注解，但通常将它们添加到一个单独的类中更有益，以保持模型类的完整性。在 `AutoLotDAL.Models` 项目中添加一个名为 `MetaData` 的新文件夹。在此文件夹中，添加一个名为 `InventoryMetaData.cs` 的新类。将类设为公共，并在文件顶部添加以下 `using` 语句：

```csharp
using System.ComponentModel.DataAnnotations;
```

接下来，添加一个名为 `PetName` 的 `string` 类型属性。为此属性添加 `[Display(Name="Pet Name")]` 特性。你的类应如下所示：

```csharp
public class InventoryMetaData
{
    [Display(Name="Pet Name")]
    public string PetName;
}
```

打开 `InventoryPartial.cs` 类，并将 `using` 语句更新为以下内容：

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using AutoLotDAL.Models.MetaData;
```

接下来，向该类添加 `[MetadataType]` 特性，如下所示：

```csharp
[MetadataType(typeof(InventoryMetaData))]
public partial class Inventory
{
    public override string ToString() =>
        $"{this.PetName ?? "**无名称**"} 是一辆 {this.Color} 色的 {this.Make}，ID 为 {this.Id}。";
}
```

元数据文件不是完整的类定义文件；它们仅用于将特性加载到另一个文件中。因此，你不需要为此属性添加 `get/set` 语法，实际上也不应该添加。你可能会问，框架如何知道这个类正在为 `Inventory` 类提供特性？目前，它并不知道。你需要在 `Inventory.cs` 类中添加一个类级别的特性，以便框架知道这个类为其保存了额外的特性。你将在下一步进行更改。

现在运行应用，点击“库存”链接，你将看到 `PetName` 标签显示为 `Pet Name`，而无需更改视图中的任何代码。

# Razor 模板

表 29-9 提到了几个依赖于模板（自定义或默认）的 HTML 辅助方法。Razor 支持两种类型的自定义模板：显示模板和编辑器模板。模板作为 Razor 视图创建，并且必须按照约定放置。

对于显示模板，它们必须位于名为 `DisplayTemplates` 的文件夹中，该文件夹可以位于 `Views\Shared` 文件夹下，也可以位于特定于控制器的视图文件夹下，例如 `Views\Inventory`。适用于视图的规则同样适用于模板：`Views\Shared` 文件夹下的任何模板在整个应用程序中都可访问，而位于特定于控制器的文件夹中的模板只能从该控制器的视图中访问。对于编辑器模板，所有相同的规则都适用，只是文件夹必须命名为 `EditorTemplates`。

模板可以显式或隐式调用。要显式调用模板，请按名称引用它。例如，如果你有一个名为 `InventoryList.cshtml` 的显示模板，可以像这样调用它：

```csharp
@Html.DisplayFor(modelItem=>item,"InventoryList")
```

要隐式调用模板，请将模板命名为与它应渲染的数据类型相同的名称。然后，当属性的数据类型与模板名称匹配时，它将自动被调用。例如，如果你将一个模板命名为 `Inventory.cshtml`，它将在 `Inventory` 实例上像这样被调用：

```csharp
@Html.DisplayFor(modelItem=>item)
```

# 创建自定义显示模板

要创建自定义显示模板，首先在 `View\Inventory` 下新建一个名为 `DisplayTemplates` 的文件夹。在该文件夹中，右键单击新文件夹，选择“添加 ➤ 视图”，并填写向导屏幕，如图 29-9 所示。

![A340876_8_En_29_Fig9_HTML.jpg](img/A340876_8_En_29_Fig9_HTML.jpg)

图 29-9. 创建显示模板

此模板将替换用于在 `Inventory Index` 视图中显示每一行的代码。删除文件中的代码，并将其替换为以下内容（注意缺少 `timestamp` 属性）：

```csharp
@model AutoLotDAL.Models.Inventory

@Html.DisplayFor(model => model.Make)
@Html.DisplayFor(model => model.Color)
@Html.DisplayFor(model => model.PetName)

@Html.ActionLink("编辑", "Edit", new { id = Model.Id }) |
@Html.ActionLink("详情", "Details", new { id = Model.Id }) |
@Html.ActionLink("删除", "Delete", new { id = Model.Id })
```

现在将 `Index` 视图中的 `foreach` 语句更新为以下内容：

```csharp
@foreach (var item in SortCars(Model.ToList()))
{
    @Html.DisplayFor(modelItem=>item,"InventoryList")
}
```

最后一步是从列表页面中移除索引标题。打开 `Index.cshtml` 文件并删除以下代码：

```csharp
@Html.DisplayNameFor(model => model.Timestamp)
```

当你运行应用程序并导航到 `Inventory Index` 视图时，它的渲染效果与之前相同，只是少了 `timestamp` 属性（该属性只会让用户感到困惑）。如果你还有其他库存项目列表，只需使用此模板，就能让应用程序拥有一致的外观，同时大大减少输入量。

## 创建自定义编辑器模板

在 `Views\Inventory` 文件夹下创建一个名为 `EditorTemplates` 的文件夹。在此文件夹中添加一个名为 `Inventory.cshtml` 的视图（就像你为显示模板所做的那样），并删除生成的代码。添加以下模型：

```csharp
@model AutoLotDAL.Models.Inventory
```

接下来，打开 `Edit.cshtml` 视图，复制 "form-horizontal" `div` 之间的所有代码（包括 `div` 本身）。将其粘贴到新的编辑器模板中。移除用于 `timestamp` 属性的 `div`，并为 `timestamp` 添加一个新的隐藏字段。最终代码应如下所示：

```cshtml
@model AutoLotDAL.Models.Inventory

库存

@Html.ValidationSummary(true, "", new { @class = "text-danger" })

@Html.LabelFor(model => model.Make,
    htmlAttributes: new { @class = "control-label col-md-2" })

@Html.EditorFor(model => model.Make,
    new { htmlAttributes = new { @class = "form-control" } })

@Html.ValidationMessageFor(model => model.Make, "",
    new { @class = "text-danger" })

@Html.LabelFor(model => model.Color,
    htmlAttributes: new { @class = "control-label col-md-2" })

@Html.EditorFor(model => model.Color,
    new { htmlAttributes = new { @class = "form-control" } })

@Html.ValidationMessageFor(model => model.Color, "",
    new { @class = "text-danger" })

@Html.LabelFor(model => model.PetName,
    htmlAttributes: new { @class = "control-label col-md-2" })

@Html.EditorFor(model => model.PetName,
    new { htmlAttributes = new { @class = "form-control" } })

@Html.ValidationMessageFor(model => model.PetName, "",
    new { @class = "text-danger" })
```

最后一步是清理 `Edit.cshtml` 视图。将代码更新为以下内容：

```cshtml
@using (Html.BeginForm())
{
    @Html.AntiForgeryToken()
    @Html.HiddenFor(model => model.Id)
    @Html.HiddenFor(model => model.Timestamp)
    @Html.EditorForModel()
}
```

这极大地清理了 `Edit.cshtml` 视图，并将编辑 `Inventory` 记录的标记封装起来。将 `Create.cshtml` 视图编辑为以下内容：

```cshtml
@using (Html.BeginForm())
{
    @Html.AntiForgeryToken()
    @Html.EditorForModel()
}
```

同一个模板在两个地方都能工作，显著减少了两个页面上的标记。

## 使用表单

除非你正在构建一个纯营销网站，否则通过表单从用户那里获取数据是 Web 开发的重要组成部分。考虑到这一点，你应该更仔细地研究 `BeginForm` 和 `AntiForgeryToken` HTML 帮助器。

### `BeginForm()` HTML 帮助器

`BeginForm()` HTML 帮助器会在 HTML 输出中创建一个 `<form>` 标签。默认情况下，表单的 `action` 属性是当前 URL，表单的 `method` 属性是 `post`（每个属性都可以通过 `BeginForm()` 方法的不同重载进行自定义）。Razor 中的 `using` 块会将花括号之间的所有内容封装在生成的 HTML 开始和结束 `form` 标签内。例如，假设你在视图中输入了以下 Razor 块：

```cshtml
@using (Html.BeginForm())
{
}
```

如果 `HttpGet` 请求的 URL 是 `Inventory/Create`，那么 `Html.BeginForm()` 帮助器将创建以下标记：

### `AntiForgeryToken()` HTML 帮助器

如果你还记得，`[ValidateAntiForgeryToken]` 属性需要添加到所有 `HttpPost` 操作方法中（使用内置脚手架时默认如此）。`AntiForgeryToken()` HTML 帮助器会创建客户端值，该值由服务器端验证进行检查。如果它们不匹配，请求将被拒绝。

## 更新删除视图

你还需要更改脚手架生成的删除视图。首先，移除 `Timestamp` 字段的显示，这对用户来说毫无意义（并且可能造成混淆）。此视图也不会创建库存记录；它完全依赖 URL 参数来引用要删除的记录。

将表单代码更新为以下内容，以传递所需的值，从而启用库存记录的删除：

```cshtml
@using (Html.BeginForm()) {
    @Html.AntiForgeryToken()
    @Html.HiddenFor(x => x.Id)
    @Html.HiddenFor(x => x.Timestamp)
    @Html.ValidationSummary(true, "", new { @class = "text-danger" })
    |
    @Html.ActionLink("返回列表", "Index")
}
```

## 验证

MVC 应用程序有两层验证：服务器端和客户端。你在本章前面已经看到了服务器端验证，当时你将错误添加到 `ModelState` 中，此外还有来自模型绑定失败的错误。客户端检查通过 JavaScript 进行，你很快就会看到。

### 显示错误

`ModelState` 错误通过 HTML 帮助器 `ValidationMessageFor()` 和 `ValidationSummary()` 在 UI 中显示。`ValidationSummary()` 方法将显示未附加到属性的 `ModelState` 错误以及属性错误（只要 `ValidationSummary.ExcludePropertyErrors` 属性设置为 `false`）。通常，你会将属性错误与属性一起显示，并仅在 `ValidationSummary()` 中显示非属性特定的错误。例如，以下代码行（在 Create、Edit 和 Delete 视图中）将以红色字体显示所有模型错误，而不显示任何属性错误：

```cshtml
@Html.ValidationSummary(true, "", new { @class = "text-danger" })
```

要显示单个属性错误，请在视图页面中特定属性旁边使用 `ValidationMessageFor()` 帮助器，如下所示：

```cshtml
@Html.ValidationMessageFor(model => model.Make, "", new { @class = "text-danger" })
```

这将生成以下标记：

要查看实际效果中的消息，请运行项目，导航到 Inventory ➤ Create New 页面，并在 Make 字段中输入超过 50 个字符的内容。当你跳出该控件时，客户端验证会引发一个错误，然后由 `ValidationMessageFor` HTML 帮助器显示。

将 `ValidationSummary` 更新为以下内容，指定显示所有错误，包括属性错误：

```cshtml
@Html.ValidationSummary(false, "", new { @class = "text-danger" })
```

再次运行项目，创建相同的错误，并注意它不会显示在验证摘要中。这是因为，不幸的是，`ValidationSummary` 和客户端验证无法很好地协同工作。要查看服务器端验证的实际效果，你需要禁用客户端验证。

## 禁用客户端验证

幸运的是，禁用 MVC 视图的客户端验证很容易。在 `Create.cshtml` 视图中，将 `@section` 代码修改为以下内容：

```cshtml
@section Scripts {
    @*@Scripts.Render("∼/bundles/jqueryval")*@
}
```

再次运行应用程序，制造同样的错误，你会发现当从 `Make` 控件移开焦点时，错误不再显示。点击 `Create` 按钮，你将看到摘要信息和字段级消息出现。

在进入下一节之前，请确保重新启用 jQuery 捆绑包。

# 客户端验证

客户端验证通过 jQuery、jQuery 验证和 jQuery 验证非侵入式库来处理。MVC 框架与 jQuery 协同工作，通过检查模型上的属性，并在使用编辑器 HTML 辅助方法时，将相应的验证添加到渲染后的 HTML 中。例如，`EditorFor` HTML 辅助方法为 `Make` 属性生成以下标记：

```

数据属性也支持自定义错误消息。打开 `AutoLotDAL.Models` 项目中的 `InventoryMetaData.cs` 类，并添加以下内容：

```
[StringLength(50, ErrorMessage = "Please enter a value less than 50 characters long.")]
public string Make;
```

现在运行应用程序，重复测试，你将看到更友好的错误消息显示。

## 注意

虽然这个示例表明你可以为一个属性定义两次相同的属性，但通常这样做不是一个好主意。软件中的任何重复都是代码异味，更好的做法是直接将消息添加到 `Inventory` 类的属性上。