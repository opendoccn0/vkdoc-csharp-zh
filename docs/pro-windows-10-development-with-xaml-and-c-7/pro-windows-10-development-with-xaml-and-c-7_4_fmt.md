# 2. 构建您的第一个 Windows 10 UWP 应用

第 1 章介绍了设计指南以及常用于构建 Windows 10 UWP 应用的工具。在本章中，我们将介绍 Windows 10 的一些核心原则，包括其架构、Visual Studio 中应用的所有组成部分、Model-View-ViewModel 模式以及导航。所有这些都将在构建您的第一个 Windows 10 UWP 应用的上下文中进行。

## 创建您的第一个应用

要创建您的第一个应用，请启动 Visual Studio 并选择“文件”➤“新建”➤“新建项目”。然后选择“模板”➤“Visual C#”➤“Windows 通用”。我们将在后续章节中讨论不同的模板，但现在只需选择“空白应用”并保留默认名称 `App1`，如图 2-1 所示。

![A305665_2_En_2_Fig1_HTML.jpg](img/A305665_2_En_2_Fig1_HTML.jpg)

图 2-1

创建新的 Windows 10 UWP 应用

让我们看看作为模板一部分创建的节点和文件。项目的大部分内容您应该都很熟悉。

### 应用项目概览

创建新项目时，首先会看到一个弹出窗口，询问此应用程序所需的最低 Windows 10 版本和推荐的 Windows 10 版本，如图 2-2 所示。这使您可以更好地控制应用程序可用的功能，因为您可以确保用户拥有应用程序可能需要的 API 或其他功能。现在，我们只需使用默认选择。

![A305665_2_En_2_Fig2_HTML.jpg](img/A305665_2_En_2_Fig2_HTML.jpg)

图 2-2

为您的应用程序选择目标版本和最低 Windows 10 版本

“新建项目”模板引入了大量的文件夹和文件，如图 2-3 所示。

![A305665_2_En_2_Fig3_HTML.jpg](img/A305665_2_En_2_Fig3_HTML.jpg)

图 2-3

空白应用模板中的文件夹和文件

#### 属性

在“新建项目”模板的“属性”节点下，是 `AssemblyInfo.cs` 文件，这是 C# 项目的标准元信息容器。请随意更新描述、版权等信息。对于现代应用来说，这些信息大部分不是必需的，但我出于习惯还是会更新这些信息。

#### 资产

还有一个 `Assets` 文件夹，其中包含应用程序的所有图像。磁贴图像和启动画面图形都放在此文件夹中，以及部署应用时需要与应用打包在一起的任何其他图像或资产。在解决方案资源管理器中单击其中一个图像（例如 `Logo.scale-100.png`），然后按 F4 查看属性。图像的生成操作设置为“内容”，并且设置为不复制到 `Output` 目录，如图 2-4 所示。或者，您可以将内容复制到 `Output` 目录或运行自定义工具，尽管您可能不想对图像这样做。

![A305665_2_En_2_Fig4_HTML.jpg](img/A305665_2_En_2_Fig4_HTML.jpg)

图 2-4

图像资产属性

#### App1_TemporaryKey.pfx

`App1_TemporaryKey.pfx`（以应用命名——此处为 `App1`）是应用的开发者许可证信息。当我们处理推送通知以及准备将应用提交到 Microsoft Store 时，我们将在本书后面更新此信息。

#### Package.appxmanifest

`Package.appxmanifest` 包含六个选项卡，用于描述您的应用程序，我们接下来将查看这些选项卡。实际的清单文件是一个 XML 文件，但 Visual Studio 提供了一个漂亮的 GUI 来处理文件中的元素，使我们不必记住格式或定义。双击 `Package.appxmanifest` 文件以在 Visual Studio 编辑器中打开它。

##### 应用程序选项卡

“应用程序”选项卡在很大程度上取代了 `AssemblyInfo.cs`，但也提供了更多选项，如图 2-5 所示。顶部部分包括显示名称、入口点、默认语言和描述。

![A305665_2_En_2_Fig5_HTML.jpg](img/A305665_2_En_2_Fig5_HTML.jpg)

图 2-5

应用程序选项卡

选项卡下的下一部分用于支持的旋转方向或布局。您可以选择旋转方向以及最小宽度。对于布局首选项，如果选中了所有选项（或者像默认情况下那样未选中任何选项），则支持所有旋转方向。如果只选中了部分布局，例如“纵向”和“纵向翻转”，则当平板电脑从纵向更改为横向时，应用将不会旋转。如果硬件不支持旋转（例如传统笔记本电脑），则该设置基本上没有意义。下一部分“最小宽度”将在第 5 章中详细介绍。

锁屏通知（将在第 [9](https://doi.org/10.1007/978-1-4842-2934-7_9) 章中介绍）和下一类别“磁贴更新”提供了一种机制，用于使用轮询机制（而不是推送通知）输入通知源的 URI 详细信息。资源组是您可以给应用程序指定的一个名称，在该应用程序下运行的所有进程都将显示在该名称下。

##### 视觉资产选项卡

视觉资产选项卡（如图 2-6 所示）用于设置磁贴图像和徽标、启动屏幕、徽章徽标，以及可显示在不同磁贴上的文本。Visual Studio 2017 能够基于单张图像生成磁贴图像，并利用该图像生成各种尺寸的磁贴。启动屏幕是应用激活时显示的界面。默认图像是深色屏幕上的白色方框。选择左侧栏中的“启动屏幕”可为应用设置新的启动屏幕。默认情况下，此处指定的任何图像都应存储在前面讨论过的 `Assets` 文件夹中。

![A305665_2_En_2_Fig6_HTML.jpg](img/A305665_2_En_2_Fig6_HTML.jpg)

图 2-6

视觉资产选项卡

##### 功能选项卡

功能选项卡（如图 2-7 所示）用于指定你希望用户在安装应用时允许哪些功能。默认情况下，“Internet（客户端）”处于选中状态，且不需要用户接受该功能（假设 Windows 10 UWP 应用可以连接到 Internet）。

![A305665_2_En_2_Fig7_HTML.jpg](img/A305665_2_En_2_Fig7_HTML.jpg)

图 2-7

功能选项卡

当用户安装你的应用时，系统会提示他们允许或拒绝所有功能（例如网络摄像头、库等）。这些功能也会被放置在“设置”超级按钮的“权限”下，以便用户在安装后可以更改主意。

##### 声明选项卡

声明选项卡（如图 2-8 所示）为应用添加功能，例如后台任务、文件打开和保存选取器，以及搜索和共享目标。请注意，“共享目标”就在“搜索”下方，但由于滚动原因，未在图像中显示。其中许多功能也将在后续章节中介绍。

![A305665_2_En_2_Fig8_HTML.jpg](img/A305665_2_En_2_Fig8_HTML.jpg)

图 2-8

声明选项卡

##### 内容 URI 选项卡

内容 URI 选项卡用于指定允许触发 `ScriptNotify` 事件的外部网页。虽然我们在第 [9](https://doi.org/10.1007/978-1-4842-2934-7_9) 章中介绍了推送通知，但我们使用的是 Azure 移动服务，而非此处提供的机制，因此本书不涉及此选项卡。

##### 打包选项卡

最后一个选项卡是打包选项卡，用于设置打包信息。我们将在第 [11](https://doi.org/10.1007/978-1-4842-2934-7_11) 章中深入介绍此内容。

## App.xaml

`App.xaml` 文件（以及相关的 `App.xaml.cs` 代码隐藏文件）是应用程序的入口点。在本书中，我们将花费大量时间在代码隐藏文件上。对于此示例，我们只需在 `OnLaunched` 事件处理程序中注释掉以下代码行，以关闭帧速率计数器。

```
this.DebugSettings.EnableFrameRateCounter = true;
```

打开 `App.xaml.cs`，导航到 `OnLaunched` 事件处理程序，并在该行开头添加两个斜杠，如下所示：

```
//this.DebugSettings.EnableFrameRateCounter = true;
```

#### MainPage.xaml

`MainPage.xaml` 是空白页面，也是默认的 UI 页面。与第 1 章一样，我们希望删除此页面并添加一个新的基本页面，以访问 `SuspensionManager`、`NavigationHelper` 等附加功能。请记住，添加的新基本页面应命名为 `MainPage.xaml`，或者更新 `App.xaml.cs` 以在 `OnLaunched` 事件处理程序中加载你的新页面。例如，如果你将新页面命名为 `NewPage.xaml`，请将以下代码行

```
rootFrame.Navigate(typeof(MainPage), e.Arguments);
```

更改为：

```
rootFrame.Navigate(typeof(NewPage), e.Arguments);
```

## 模型-视图-视图模型 (MVVM)

模型-视图-视图模型 (MVVM) 模式在 XAML 开发者中非常流行。它源自 Martin Fowler 的表示模型模式，利用了许多 Windows 8.1 和 XAML 特有的功能，使开发更加简洁。它非常流行，以至于有大量开源框架可用，并且该模式甚至已从 XAML 扩展到 Web 开发者。

## 模式

MVVM 的目标是增加应用各层之间的关注点分离、提高可测试性并促进代码重用。在本章中，我们仅浅尝辄止地介绍该模式，首先简要说明其组成部分。

### 模型

模型是应用的数据。它不是持久化层（例如数据库或 Web 服务），而是数据的对象表示。此数据的结构通常采用实体或数据传输对象 (DTO) 的形式。它们通常被称为 POCO（普通旧 CLR 对象）。

### 视图

视图是窗口（例如`MainPage.xaml`）。视图向用户显示数据并接收用户的输入。除此之外，视图不应包含任何其他逻辑。通常，MVVM 的倡导者力求实现零代码隐藏。我的观点是（这并非要引发架构争论），从代码隐藏中移除代码是正确实现 MVVM 的一个令人愉快的副作用，而非目标。但无论如何，视图变得非常轻量级。

### 视图模型

在 XAML 世界中（在 Web 世界中略有不同），视图模型在 MVVM 模式中执行两个功能：

*   第一个功能是作为窗口所需模型的传输机制。在我的代码中，窗口和视图模型之间通常存在一对一的关联，但架构差异确实存在，你的情况可能有所不同。

*   第二个功能是充当视图和模型的控制器，从视图接收用户操作并相应地协调处理。

视图模型也应该非常轻量级，并利用其他类（例如命令和存储库）来处理繁重的工作。

## 创建模型

让我们从模型开始。在应用中添加一个名为`Models`的新文件夹，方法是右键单击项目并选择“添加”➤“新建文件夹”。接下来，通过右键单击新项目并选择“添加”➤“新建项”，添加一个名为`Customer`的新类文件，如图 2-9 所示。

![A305665_2_En_2_Fig9_HTML.jpg](img/A305665_2_En_2_Fig9_HTML.jpg)

图 2-9

添加 Customer 模型

### 添加 Customer 属性

对于这个简单的示例，我们只打算设置两个属性——名字和姓氏。我们需要有支持属性来处理`INotifyPropertyChanged`事件（我们将在下一节中看到）。要创建这些属性，请打开`Customer.cs`并添加以下代码：

```csharp
public class Customer
{
private string _firstName;
private string _lastName;
public string FirstName
{
get
{
return this._firstName;
}
set
{
if (value != _firstName)
{
this._firstName = value;
}
}
}
public string LastName
{
get
{
return this._lastName;
}
set
{
if (value != _lastName)
{
this._lastName = value;
}
}
}
}
```

在 setter 中，我们在设置值并更新支持属性之前，先检查该值是否不同。这是为了节省对`PropertyChanged`事件的调用，你将在下一小节中看到这一点。

#### INotifyPropertyChanged

`INotifyPropertyChanged`接口有一个事件，位于`System.ComponentModel`命名空间中。

```csharp
namespace System.ComponentModel
{
public interface INotifyPropertyChanged
{
event PropertyChangedEventHandler PropertyChanged;
}
}
```

要实现此接口，请为`Customer`类添加`System.ComponentModel`的`using`指令，然后添加接口和事件。为简洁起见，以下代码省略了属性设置器和获取器：

```csharp
using System.ComponentModel;
public class Customer : INotifyPropertyChanged
{
// omitted for brevity
public event PropertyChangedEventHandler PropertyChanged;
}
```

接下来，我们需要实现事件，并确保在触发事件之前有监听器。添加`System.Runtime.CompilerServices`的`using`指令，如下所示：

```csharp
using System.Runtime.CompilerServices;
```

然后，添加`OnPropertyChanged`方法的代码：

```csharp
private void OnPropertyChanged([CallerMemberName] string member = "")
{
PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(member));
}
```

`PropertyChanged`事件通知绑定引擎重新检查事件参数中指定的属性的数据源。你也可以包含空字符串，这将要求绑定引擎刷新`Custom`对象上的所有绑定。`CallerMemberName`属性将传入执行`OnPropertyChanged`方法的方法名称。就我们的目的而言，我们希望每个属性的设置器在模型上的值更新时调用`OnPropertyChanged`（但当值设置为相同值时则不调用；因此我们在上一步中添加了检查）。完整代码如下：

```csharp
public class Customer : INotifyPropertyChanged
{
private string _firstName;
private string _lastName;
public event PropertyChangedEventHandler PropertyChanged;
private void OnPropertyChanged([CallerMemberName] string member = "")
{
PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(member));
}
public string FirstName
{
get
{
return this._firstName;
}
set
{
if (value != _firstName)
{
this._firstName = value;
OnPropertyChanged();
}
}
}
public string LastName
{
get
{
return this._lastName;
}
set
{
if (value != _lastName)
{
this._lastName = value;
OnPropertyChanged();
}
}
}
}
```

## 创建 ViewModel

我们将创建一个非常简单的 ViewModel，它从包装一个`Customer`实例开始。在实际示例中，你会使用`ObservableCollections`（本书后面会讨论），并且窗口中可能包含不止一种模型类型。由于我们只是展示模式，因此将保持内容非常简单。

创建一个名为`ViewModels`的新文件夹（和之前一样），然后添加一个名为`MainPageViewModel`的新类。请注意，关于 ViewModel 的命名没有严格的规定，但一种流行的约定是在将使用它的视图名称后添加`ViewModel`。

首先，我们希望 ViewModel 实例化一个`Customer`类的实例（同样，在实际应用中，这将来自数据访问层中的存储库）。首先，为模型添加`using`指令。

```csharp
using App1.Models;
```

然后创建 ViewModel：

```csharp
public class MainPageViewModel
{
public Customer MyCustomer { get; set; }
public MainPageViewModel()
{
MyCustomer = new Customer()
{ FirstName = "Bob", LastName = "Smith" };
}
}
```

接下来，我们将创建`RelayCommand`。当我们添加基本页面时，`RelayCommand`类已被添加到项目中，它处理了许多如果我们手动创建`ICommand`实例时需要自己完成的管道工作。该命令（你很快就会看到）会绑定到一个可操作的 UI 元素，例如按钮或菜单选项。我们将在下一节中绑定该命令。

当你创建`RelayCommand`时，它接受两个参数：第一个是执行操作时执行的委托。第二个是可选的，用于确定是否允许执行命令。在此示例中，我们只使用第一个参数。为`RelayCommand`添加命名空间`App1.Common`：

```
using App1.Common;
```

然后将以下代码添加到`MainPageViewModel`类中：

```
private RelayCommand _updateNameCommand;
private void UpdateName()
{
MyCustomer.FirstName = "Sue";
}
public RelayCommand UpdateNameCommand
{
get
{
if (_updateNameCommand == null)
{
_updateNameCommand = new RelayCommand(UpdateName);
}
return this._updateNameCommand;
}
set
{
this._updateNameCommand = value;
}
}
```

我们希望确保`RelayCommand`不为`null`。我们可以在 ViewModel 的构造函数中轻松做到这一点，但我更喜欢在 getter 中这样做，以便相关代码组合在一起。该操作会将客户的`FirstName`从“Bob”更改为“Sue”。就是这样。ViewModel 部分已完成。

### 更新 Code-Behind

打开`MainPage.xaml.cs`并添加以下`using`语句：

```
using App1.Models;
using App1.ViewModels;
```

然后在构造函数中添加以下代码行：

```
this.DataContext = new MainPageViewModel();
```

这将创建 ViewModel 的一个新实例，并将整个视图的`DataContext`设置为该 ViewModel。数据绑定需要两样东西——作为数据源的对象以及被绑定属性的路径。如果绑定语句不包含`DataContext`，元素将向上查找元素树（依次查找其所有父级）以找到`DataContext`。一旦找到，它就会停止，然后尝试基于`Path`和找到的`DataContext`绑定元素。当我们将`DataContext`分配给整个视图时，所有内容都将使用该指定的源对象。

就是这样！Code-Behind 中不需要更多代码！

### 创建视图

对于视图，我们将创建一个非常简单的表单，显示名字和姓氏，并有一个按钮来执行名称更改。完成的视图如图 2-10 所示。你会注意到视图中间有一个按钮，这发生在第 1 章中关于内容优先于装饰的讨论之后。是的，我打破了规则，但我们将在本书后面讨论命令栏和应用栏，我不想一次性向你灌输太多新内容。

![A305665_2_En_2_Fig10_HTML.jpg](img/A305665_2_En_2_Fig10_HTML.jpg)

图 2-10

MVVM 示例的视图

打开`MainPage.xaml`，并在最终的结束`</Grid>`标签之前添加以下 XAML：

```

First Name
Last Name

```

我们将在本书后面深入介绍控件和布局，因此我只想关注`TextBox`元素的绑定以及`Button`元素的`Command`属性。`TextBox`控件具有绑定语句`Path=MyCustomer.FirstName`和`Path=MyCustomer.LastName`。每个控件都会在`MainPageViewModel`中查找`MyCustomer`属性，然后在该对象上查找正确的属性。这样就将这些控件绑定到了客户的名字和姓氏。

按钮也可以利用命令模式。我们不是双击按钮在 Code-Behind 中创建事件处理程序，而是将按钮的点击操作绑定到一个命令。在这种情况下，它绑定到我们在 ViewModel 中创建的`UpdateNameCommand`。这为视图提供了非常清晰的实现，并允许一直向下进行关注点分离。

### 测试应用

按 F5 运行应用（在模拟器或本地机器上），然后点击按钮。名字将更改为 Sue（如图 2-11 所示），并且视图会自动更新！这是因为`TextBox`绑定默认是双向的。如果源发生变化，视图会更新；如果视图发生变化，源也会更新。

![A305665_2_En_2_Fig11_HTML.jpg](img/A305665_2_En_2_Fig11_HTML.jpg)

图 2-11

名字已更改为 Sue

## 指导

MVVM 模式非常流行且极其强大，但它并不适用于所有应用（或所有开发者）。本书其余代码未使用该模式，以保持示例简洁清晰，但我建议你花些时间学习该模式，以便自行判断何时它有助于你的架构。

##### 导航

接下来要探讨的主题是导航。所有 Windows 10 UWP 应用都是单页应用。在 XAML 中，这是通过创建一个`Frame`来实现的，所有后续页面都会加载到该`Frame`中。当我们从“空白应用”模板创建新项目时，这段代码已经为我们编写好了。

打开`App.xaml.cs`并检查以下代码（为仅展示相关部分，我省略了大量内容）：

```
protected override void OnLaunched(LaunchActivatedEventArgs e)
{
    Frame rootFrame = Window.Current.Content as Frame;
    if (rootFrame == null)
    {
        rootFrame = new Frame();
        rootFrame.NavigationFailed += OnNavigationFailed;
        Window.Current.Content = rootFrame;
    }
    if (rootFrame.Content == null)
    {
        rootFrame.Navigate(typeof(MainPage), e.Arguments);
    }
    Window.Current.Activate();
}
```

在应用启动时创建一个`Frame`后，该方法会判断`Frame`中是否有内容。如果为`null`，则表示应用是全新启动（而非从终止状态恢复或继续），此时会创建一个新的`Frame`。当前窗口的内容随后被赋值为这个`Frame`。如果内容仍为`null`，应用会导航到`MainPage`（应用的默认起始页）。

这里的“导航”一词有些误导。这并非像从一个网页跳转到另一个网页，而是用新页面的内容替换`Frame`中的内容。

为了了解其工作原理，我们将在之前展示 MVVM 模式的示例应用中添加一个新的“基本页面”。

#### 创建新页面

右键点击项目，选择“添加” ➤ “新建项” ➤ “基本页面”。将其命名为`PageTwo.xaml`，如图 2-12 所示。

![A305665_2_En_2_Fig12_HTML.jpg](img/A305665_2_En_2_Fig12_HTML.jpg)

**图 2-12** 添加 PageTwo.xaml

##### 创建 UI

第二个页面的 UI 将是`MainPage`的副本，但去掉按钮，如图 2-13 所示。注意到返回按钮了吗？它是“基本页面”模板自带的。稍后会详细介绍。

![A305665_2_En_2_Fig13_HTML.jpg](img/A305665_2_En_2_Fig13_HTML.jpg)

**图 2-13** PageTwo UI

要创建此页面，请打开`PageTwo.xaml`，并在最后的`</Grid>`结束标签之前输入以下 XAML：

```
<StackPanel>
    <TextBlock Text="{Binding FirstName}" />
    <TextBlock Text="{Binding LastName}" />
</StackPanel>
```

请注意，绑定语句完全相同。这就是在窗口级别设置`DataContext`而非为每个控件单独设置的优势。我们可以传入任何具有这些属性的数据对象，它就能正常工作。

#### 向 MainPage 添加导航

导航命令通常位于顶部应用栏（或命令栏）中，但在此示例中，我们将在 MainPage 上创建一个按钮来触发导航。为此，请打开`MainPage.xaml`，并在我们为上一个示例添加的网格（XAML 中的最后一个网格）中添加以下行。

在`RowDefinition`块中，添加：

```
<RowDefinition Height="Auto" />
```

在 XAML 末尾（我们一直在处理的同一个网格的`</Grid>`结束标签之前），添加：

```
<Button Content="Navigate to PageTwo" Click="NavigateBtn_Click" Grid.Row="2" />
```

完整的 XAML 如下所示：

```
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="Auto" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <StackPanel Grid.Row="0">
        <TextBlock Text="{Binding MyCustomer.FirstName}" />
        <TextBlock Text="{Binding MyCustomer.LastName}" />
    </StackPanel>
    <Button Content="Navigate to PageTwo" Click="NavigateBtn_Click" Grid.Row="2" />
</Grid>
```

我们现在需要为按钮的点击事件添加事件处理程序。请注意，如果坚持使用 MVVM，我们会为此添加一个命令，但为了保持简单（并与本书其余示例保持一致），我们只在代码隐藏中添加一个事件处理程序。

为此，请打开`MainPage.xaml.cs`并添加以下代码：

```
private void NavigateBtn_Click(object sender, RoutedEventArgs e)
{
    this.Frame.Navigate(typeof(PageTwo),
        ((this.DataContext as MainPageViewModel) != null) ?
        (this.DataContext as MainPageViewModel).MyCustomer :
        new Customer() { FirstName = "Jane", LastName = "Doe" });
}
```

首先，代码调用了`Frame`上的`Navigate`方法。这与在`App.xaml.cs`中创建（并在前文解释过）的`Frame`是同一个。第一个参数是必需的，它需要传入要加载到`Frame`中的页面类型。在我们的例子中，它是`typeof(PageTwo)`。导航框架将获取此类型，使用反射创建页面的实例，并将其加载到`Frame`中。

第二个参数是可选的，它会被传递到导航目标页面，作为`NavigationEventArgs`的`Parameter`属性。在我们的例子中，我们希望从 ViewModel 中获取客户对象，最简单的方法是使用窗口的`DataContext`。如果一切顺利，`DataContext`是`MainPageViewModel`的一个实例，我们可以将其转换回`MainPageViewModel`类型后调用`MyCustomer`属性。我们添加了一些防御性编程，以便在过程中出现错误时传入一个新的`Customer`实例。

#### 处理 NavigatedTo 事件

打开`PageTwo.xaml.cs`，并在`OnNavigatedTo`事件处理程序中添加以下重写方法：

```
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    this.DataContext = e.Parameter as Customer;
}
```

这将窗口的数据上下文设置为从导航到`PageTwo`的页面（在此简单示例中为 MainPage）传入的客户对象。现在，XAML 中的绑定语句将使用传入的客户对象来显示模型上的值，如图 2-13 所示。如果类型转换失败，`DataContext`将被设置为`null`，绑定将静默失败，导致表单空白。

###### 返回按钮

现在来看返回按钮。打开`PageTwo.xaml`，检查创建返回按钮的 XAML，如下所示：

```
<Button x:Name="backButton" Click="backButton_Click" />
```

然后，我们在`PageTwo.xaml.cs`中使用以下代码添加事件处理程序：

```
private void backButton_Click(object sender, RoutedEventArgs e)
{
    Frame rootFrame = Window.Current.Content as Frame;
    if (rootFrame.CanGoBack)
    {
        rootFrame.GoBack();
    }
}
```

如你所见，微软提供的导航框架使得将新页面加载到主框架、在页面之间传递值以及确保用户能够在应用中向后导航变得非常简单。

## 总结

在本章中，我们探讨了 Windows 10 UWP 应用项目的结构以及可供你使用的众多选项。我们简要介绍了 MVVM 模式和数据绑定。最后，我们介绍了 Windows 10 UWP 应用的单页面特性，以及如何使用导航框架将不同页面加载到你的应用中。

在下一章中，我们将深入探讨 Windows 10 UWP 应用开发中可用的所有控件。

3. 主题、面板和控件