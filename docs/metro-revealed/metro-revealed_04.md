# 这依赖于一些巧妙的编译器技巧和一种名为*分部类*的 C#特性。XAML 文件中的标记会被转换并与代码隐藏文件合并，从而生成一个单一的.NET 类。起初这看起来有点奇怪，但它确实提供了一种良好的混合模型：你可以在 XAML 中定义和配置控件，也可以在代码隐藏的 C#类中定义和配置，或者两者兼用。

演示这种关系最简单的方法就是向你展示我为 XAML 文件中`Button`元素指定的事件处理程序的实现。清单 1-8 展示了`BlankPage.xaml.cs`文件，它是`BlankPage.xaml`的代码隐藏文件。

#### 清单 1-8. BlankPage.xaml.cs 文件

```
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Navigation;

namespace MetroGrocer {
    public sealed partial class BlankPage : Page {
        public BlankPage() {
            this.InitializeComponent();
        }

        protected override void OnNavigatedTo(NavigationEventArgs e) {
        }

        private void ButtonClick(object sender, RoutedEventArgs e) {
            System.Diagnostics.Debug.WriteLine("Button Clicked: "
                + ((Button)e.OriginalSource).Content);
        }
    }
}
```

我可以在 XAML 文件中不加任何限定地引用`ButtonClick`方法，因为从 XAML 文件生成的代码会与代码隐藏文件中的 C#代码合并，从而生成一个单一的类。

其结果是，当应用布局中的某个`Button`元素被点击时，我的 C# `ButtonClick`方法就会被调用。

**提示：** Metro 应用没有可用的控制台，因此如果你想输出消息来帮助弄清楚应用中发生了什么，请使用静态方法`System.Diagnostics.Debug.WriteLine`。这些消息会显示在 Visual Studio 的“输出”窗口中，但前提是你必须从“调试”菜单中选择“开始调试”来启动应用。

这种关系是双向的。注意 XAML 文件中的某些元素有一个`x:Name`属性，如下所示：

```
<Button x:Name="FirstButton" HorizontalAlignment="Center"
        Click="ButtonClick">Click Me!</Button>
```

当你为该属性指定一个值时，编译器会创建一个变量，该变量的值就是从 XAML 元素创建的 UI 控件。这意味着你可以用 C#代码来补充对控件的 XAML 配置，或者以编程方式更改元素的配置。在清单 1-9 中，我在`ButtonClick`方法中更改了名为`FirstButton`的按钮的配置。

#### 清单 1-9. 在事件响应代码中配置控件

```
private void ButtonClick(object sender, RoutedEventArgs e) {
    FirstButton.Content = "Pressed";
    FirstButton.FontSize = 50;
    System.Diagnostics.Debug.WriteLine("Button Clicked: "
        + ((Button)e.OriginalSource).Content);
}
```

我无需以任何方式限定控件名称。在这个例子中，我更改了按钮的内容和字体大小。由于这些新语句位于`Click`事件处理函数中，点击任一按钮都会导致`FirstButton`的配置发生变化。目前关于 XAML 你需要了解的就这些。

总结一下：

- XAML 会被转换为代码，并与代码隐藏文件的内容合并，形成一个单一的.NET 类。
- 你可以在 XAML 中或在代码中配置 UI 控件。
- 使用 XAML 可以让你使用 Visual Studio 的设计工具，这些工具相当不错。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图片 7](img/index-16_1.png)

第 1 章 ■ 入门指南

起初 XAML 可能会让你觉得冗长且难以阅读，但你很快就会习惯它。我发现使用 XAML 比仅使用 C#代码要容易得多，尽管我承认自己花了不少时间使用 XAML 才得出这个结论。

### 运行和调试 Metro 应用

现在我们有了一个非常简单的 Metro 应用，是时候关注如何运行和调试 Metro 应用了。Visual Studio 提供了三种运行 Metro 应用的方式：在本地计算机上、在模拟器上，或者在远程计算机上。

本地机器的问题在于，开发用 PC 很少按照用户设备的方式配置。除非你的应用面向的是拥有类似规格平台的人群，否则在本地机器上测试无法让你获得应用实际行为的代表性视图。

在远程机器上测试是最佳方法，但前提是你拥有一系列不同能力的机器来进行测试，而目前这很困难，因为可用的 Windows 8 机器非常少（尽管我有一台小型戴尔笔记本电脑，它能够顺畅运行 Windows 8 消费者预览版，并让我调试触摸屏问题）。

**T**

■ **ip** 你需要在每个想要测试应用的远程机器上，从 http://preview.windows.com 下载并安装 *Visual Studio 11 Beta 远程工具*。

最佳的折衷方案是使用 Visual Studio *模拟器*，它能够真实呈现 Metro 体验，并允许你更改所模拟设备的能力，包括更改屏幕尺寸、模拟触摸事件以及生成合成地理位置数据。要选择模拟器，请找到 Visual Studio 工具栏上当前显示“本地计算机”的按钮，点击其右侧的小向下箭头。从弹出菜单中选择“模拟器”，如图 1-5 所示。

***Figure 1-5.*** 选择 Visual Studio 模拟器以测试 Metro 应用*

在模拟器中运行 Metro 应用

要启动示例应用，请点击工具栏按钮（此时按钮上会显示“模拟器”），或者从“调试”菜单中选择“开始调试”。Visual Studio 将启动模拟器，并生成和部署 Metro 应用，如图 1-6 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 8](img/index-17_1.jpg)

![Image 9](img/index-17_2.jpg)

## 第 1 章 入门

***Figure 1-6.*** 使用 Visual Studio 模拟器*

你可以使用模拟器右侧的按钮来更改屏幕尺寸和方向、在鼠标和触摸输入之间切换，以及合成地理位置数据。目前示例应用还非常简单，所以没有太多可看的。

点击应用布局上的任意一个按钮，触发事件处理函数，并改变按钮的配置。图 1-7 显示了结果。

***Figure 1-7.*** 点击示例应用中任意按钮的结果*

你还会在输出窗口中看到类似如下的消息：`Button Clicked: Pressed`

由于 Metro 应用正在调试器中运行，任何异常都会导致调试器中断，让你能够像在常规 C# 项目中一样单步执行代码。你可以通过在源代码中设置断点来强制调试器中断；除了使用模拟器之外，运行和调试 Metro 应用使用的是标准的 Visual Studio 功能。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**T**

■ **ip** 模拟器的工作原理是在你的开发机器上创建另一个会话。这意味着你可能会在两个地方都有桌面软件，并且可能导致模拟器从你的 Metro 应用切换到桌面。

如果发生这种情况，你可以重新启动调试器以重新加载你的 Metro 应用，或者使用模拟器导航回应用本身。

### 总结

在本章中，我提供了本书的概述，并介绍了使用 XAML 和 C# 编写的 Metro 应用的基础知识。我对 XAML 进行了非常基础的概述，并向你展示了如何应用它来创建一个简单的示例应用。在下一章中，我将开始构建应用，添加主要的结构组件，首先从视图模型开始。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 2 章

### 数据、绑定与页面

在本章中，我将展示如何定义和使用构成 Metro 应用核心的数据。为此，我将大致遵循 *视图模型* 模式，该模式能够将数据与应用中负责显示数据和响应用户交互的部分清晰地分离开来。

```markdown
你可能已经熟悉来自模型-视图-控制器（MVC）和模型-视图-视图控制器（MVVC）等设计模式中的视图模型。我在这本书中不打算深入探讨这些模式的细节。

关于 MVC 和 MVVC 有很多优质资料，从维基百科开始，它有一些均衡而深刻的描述。

我发现使用视图模型的好处是巨大的，即使是最简单的 Metro 项目也值得考虑，我建议你认真考虑走同样的路。我不是模式狂热者，我坚信要采用那些能解决实际问题的模式和技术部分，并使它们适应特定项目。为此，你会发现我对视图模型的使用方式持有相当开放的态度。

本章聚焦于 Metro 应用幕后的管道设施，创建一个基础，以便我在此基础上演示不同的 Metro 特性。我会慢慢开始，定义一个简单的视图模型，并演示使用数据绑定将数据从视图模型带入应用程序显示的不同技术。

然后我会展示如何将应用拆分成多个页面，并将这些页面放入主布局中，根据 Metro 应用的状态切换显示哪些页面。表 2-1 提供了本章的摘要。

**表 2-1. 章节目录摘要**

| **问题** | **解决方案** | **示例代码** |
| --- | --- | --- |
| 创建一个可观察的类。 | 实现 `INotifyPropertyChanged` 接口。 |  |
| 创建一个可观察的集合。 | 使用 `ObservableCollection` 类。 |  |
| 更改 Metro 应用启动时加载的页面。 | 更改 `App.xaml.cs` 中 `OnLaunched` 方法里指定的类型。 |  |
| 设置数据绑定的源值。 | 使用 `DataContext` 属性。 |  |
| 创建可复用的样式和模板。 | 创建资源字典。 | 5, 6 |
| 将 UI 控件绑定到视图模型。 | 使用 `Binding` 关键字。 |  |
| 在应用布局中添加另一个页面。 | 在主布局中添加一个 `Frame`，并使用 `Navigate` 方法指定要显示的页面。 | 8, 10 |
| 动态地将页面插入到应用布局中。 | 使用 `Frame.Navigate` 方法，可以选择向嵌入的页面传递一个上下文对象。 |  |

[www.it-ebooks.info](http://www.it-ebooks.info)

# 第 2 章 ■ 数据、绑定与页面

**注意** ■ 如果你正在使用 Apress.com 下载的源代码示例，并且跟随前一章的示例操作，则需要`卸载`前一章中的 Metro 示例应用。在模拟器中右键单击 `Metrogrocer` 开始菜单磁贴，然后选择 `Uninstall`。如果你运行的应用是从不同的项目路径安装的，Visual Studio 会报错。随着你从一章进入下一章，必须执行卸载操作。

### 添加视图模型

一个优秀的 Metro 应用的核心是*视图模型*，使用它可以让我将应用程序数据与呈现给用户的方式分离开来。视图模型是创建易于长期增强和维护的应用的重要基础。人们很容易将某个 UI 控件中包含的数据视为权威数据，但你很快就会发现，弄清楚数据在哪里以及如何更新会变得难以管理。

首先，我在 Visual Studio 项目中新建了一个名为 `Data` 的文件夹，并创建了两个新的类文件。第一个文件定义了 `GroceryItem` 类，它代表购物清单上的单个条目。你可以在示例代码 2-1 中看到 `GroceryItem.cs` 的内容。

***示例代码 2-1.*** `GroceryItem` 类

```csharp
using System.ComponentModel;

namespace MetroGrocer.Data {

    public class GroceryItem : INotifyPropertyChanged {

        private string name, store;
        private int quantity;

        public string Name {
            get { return name; }
            set { name = value; NotifyPropertyChanged("Name"); }
        }

        public int Quantity {
            get { return quantity; }
            set { quantity = value; NotifyPropertyChanged("Quantity"); }
        }

        public string Store {
            get { return store; }
            set { store = value; NotifyPropertyChanged("Store"); }
        }

        public event PropertyChangedEventHandler PropertyChanged;
```


# 第 2 章 ■ 数据、绑定与页面

```csharp
private void NotifyPropertyChanged(string propName) {
    if (PropertyChanged != null) {
        PropertyChanged(this, new PropertyChangedEventArgs(propName));
    }
}
}
}
```

这个类定义了待购物品的名称、数量以及应从哪家商店购买的属性。该类唯一值得注意的一点是它是*可观察的*。Metro UI 控件的优点之一是它们支持数据绑定，这意味着当它们所显示的可观察数据发生变化时，控件会自动更新。

通过实现 `System.ComponentModel.INotifyPropertyChanged` 接口可以使类成为可观察的，并在任何可观察属性被修改时触发该接口指定的 `PropertyChangedEventHandler`。

我在 `Data` 命名空间中添加的另一个类是 `ViewModel`，它位于 `ViewModel.cs` 文件中。这个类包含用户数据和应用程序状态，清单 2-2 展示了该类的定义。

#### 清单 2-2. ViewModel 类

```csharp
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.ComponentModel;

namespace MetroGrocer.Data {
    public class ViewModel : INotifyPropertyChanged {
        private ObservableCollection<GroceryItem> groceryList;
        private List<string> storeList;
        private int selectedItemIndex;
        private string homeZipCode;

        public ViewModel() {
            groceryList = new ObservableCollection<GroceryItem>();
            storeList = new List<string>();
            selectedItemIndex = -1;
            homeZipCode = "NY 10118";
        }

        public string HomeZipCode {
            get { return homeZipCode; }
            set { homeZipCode = value; NotifyPropertyChanged("HomeZipCode"); }
        }

        public int SelectedItemIndex {
            get { return selectedItemIndex; }
            set {
                selectedItemIndex = value; NotifyPropertyChanged("SelectedItemIndex");
            }
        }

        public ObservableCollection<GroceryItem> GroceryList {
            get {
                return groceryList;
            }
        }

        public List<string> StoreList {
            get {
                return storeList;
            }
        }

        public event PropertyChangedEventHandler PropertyChanged;

        private void NotifyPropertyChanged(string propName) {
            if (PropertyChanged != null) {
                PropertyChanged(this, new PropertyChangedEventArgs(propName));
            }
        }
    }
}
```

这个简单视图模型中最关键的部分是表示购物清单的 `GroceryItem` 对象集合。我希望该清单是可观察的，这样对清单所做的更改就会自动更新到应用程序的用户界面中。

为此，我使用了 `System.Collections.ObjectModel` 命名空间中的 `ObservableCollection`。这个类实现了集合的基本功能，并能在列表项被添加、删除或替换时发出事件。

`ObservableCollection` 类在其所包含的某个对象的数据值被修改时不会发出事件，但通过创建可观察的 `GroceryList` 对象的可观察集合，我确保了*任何*对购物清单的更改都会导致用户界面的更新。

`ViewModel` 类也实现了 `INotifyPropertyChanged`，因为视图模型中有两个可观察属性。第一个是 `HomeZipCode`，属于用户数据，我将在第 3 章中使用它来演示如何创建 *flyouts*。第二个可观察属性是 `SelectedItemIndex`，它是应用程序状态的一部分，用于记录用户当前选中了购物清单中的哪一项（如果有的话）。

这是一个非常简单的视图模型，正如我所说，我在项目中对于视图模型的结构持比较宽松的看法。尽管如此，它包含了演示如何使用数据绑定来自动更新 Metro UI 控件所需的所有要素。

### 添加主页面

既然已经定义了视图模型，就可以开始构建用户界面了。第一步是添加应用程序的主页面。我理解 Visual Studio 为什么会生成一个名为 `BlankPage` 的页面，但一旦选择了模板，这个名称就不再有实际意义，所以我的第一步是添加一个名称更合理的页面。


**提示：** 我不会再使用 `BlankPage.xaml` 了，你可以把它从项目中删除。

我喜欢使用结构清晰的项目布局，所以在项目中添加了一个名为 `Pages` 的新文件夹。然后通过右键单击 `Pages` 文件夹，从弹出菜单中选择“添加 ➤ 新建项”，并选择“空白页”模板，添加了一个名为 `ListPage.xaml` 的新页面。Visual Studio 会创建 XAML 文件及其代码隐藏文件 `ListPage.xaml.cs`。

**提示：** 如果你是 XAML 应用开发的新手，需要理解一点：通常你不会按照我描述示例应用时的操作顺序来工作。相反，XAML 方式支持更迭代的风格——你可以先用 XAML 声明一些控件，再添加一些代码来支持它们，也许还会定义一些样式以减少标记中的重复。这比我在书中呈现的流程要自然得多，但很难在书里完整捕捉到基于 XAML 的开发那种来回迭代的特性。

我希望将 `ListPage.xaml` 设置为 Metro 应用启动时加载的页面，这需要更新 `App.xaml.cs`，如清单 2-3 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 2 章 ■ 数据、绑定与页面

**清单 2-3.** 更新 `App.xaml.cs` 以使用 `ListPage`

```csharp
using Windows.ApplicationModel;
using Windows.ApplicationModel.Activation;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;

namespace MetroGrocer {
    sealed partial class App : Application {
        public App() {
            this.InitializeComponent();
            this.Suspending += OnSuspending;
        }

        protected override void OnLaunched(LaunchActivatedEventArgs args) {
            if (args.PreviousExecutionState == ApplicationExecutionState.Terminated) {
                //TODO: 从之前挂起的应用程序加载状态
            }

            // 创建一个 Frame 作为导航上下文，并导航到第一个页面
            var rootFrame = new Frame();
            rootFrame.Navigate(typeof(Pages.ListPage));

            // 将框架放入当前窗口，并确保它处于活动状态
            Window.Current.Content = rootFrame;
            Window.Current.Activate();
        }

        void OnSuspending(object sender, SuspendingEventArgs e) {
            //TODO: 保存应用程序状态并停止任何后台活动
        }
    }
}
```

暂时不用担心这个类的其余部分。我将在第 5 章解释如何响应 Metro 应用的生命周期时再回过头来讨论它。

#### 编写代码

要解释我是如何创建示例应用的，最简单的方式是按照与通常项目创建顺序相反的顺序来呈现内容。为此，我将从 `ListPage.xaml.cs` 代码隐藏文件开始。该文件的内容，以及我对 Visual Studio 默认内容的添加部分，如清单 2-4 所示。

**清单 2-4.** `ListPage.xaml.cs` 文件

```csharp
using MetroGrocer.Data;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Navigation;

namespace MetroGrocer.Pages {
    public sealed partial class ListPage : Page {
        ViewModel viewModel;

        public ListPage() {
            viewModel = new ViewModel();
            viewModel.StoreList.Add("Whole Foods");
            viewModel.StoreList.Add("Kroger");
            viewModel.StoreList.Add("Costco");
            viewModel.StoreList.Add("Walmart");
            viewModel.GroceryList.Add(new GroceryItem { Name = "Apples",
                Quantity = 4, Store = "Whole Foods" });
            viewModel.GroceryList.Add(new GroceryItem { Name = "Hotdogs",
                Quantity = 12, Store = "Costco" });
            viewModel.GroceryList.Add(new GroceryItem { Name = "Soda",
                Quantity = 2, Store = "Costco" });
            viewModel.GroceryList.Add(new GroceryItem { Name = "Eggs",
                Quantity = 12, Store = "Kroger" });

            this.InitializeComponent();
            this.DataContext = viewModel;
        }

        protected override void OnNavigatedTo(NavigationEventArgs e) {
        }

        private void ListSelectionChanged(object sender, SelectionChangedEventArgs e) {
            viewModel.SelectedItemIndex = groceryList.SelectedIndex;
        }
    }
}
```

**注意：** 如果此时编译应用，你会收到一个错误，因为我引用了一个尚未添加的 `groceryList` 控件。你应该等到“运行应用程序”一节，届时所有内容才会就位。

`ListPage` 类的构造函数创建了一个新的 `ViewModel` 对象，并用一些示例数据填充它。该类中最有趣的语句是：

`this.DataContext = viewModel;`

Metro UI 控件的核心是对 *数据绑定* 的支持，通过它我可以将视图模型中的内容显示到 UI 控件中。为此，我必须指定数据的源。`DataContext` 属性指定了 UI 控件及其所有子控件绑定数据的源。我可以使用 `this` 关键字为整个布局设置 `DataContext`，因为 `ListPage` 类由代码隐藏内容与 XAML 内容合并而成，这意味着 `this` 引用的是包含所有 XAML 声明控件的 `Page` 对象。

我做的最后一项添加是定义一个方法，用于处理 `ListView` 控件的 `SelectionChanged` 事件。`ListView` 控件将用于显示购物清单中的条目。在定义 XAML 时，我会进行安排，使得当用户选择其中某个条目时调用此方法。该方法根据 `ListView` 控件的 `SelectedIndex` 属性设置视图模型中的 `SelectedItemIndex` 属性。由于 `SelectedItemIndex` 属性是可观察的，当用户进行选择时，我的应用程序的其他部分可以收到通知。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 2 章 ■ 数据、绑定与页面

### 添加资源字典

在第 1 章中，我解释了 Visual Studio 创建的 `StandardStyles.xaml` 文件定义了一些 Metro 应用中使用的 XAML 样式和模板。定义这样的样式是个好主意，因为它意味着你可以在一个地方应用更改，而不必逐一追踪所有直接应用到 UI 控件的颜色或字体设置。我的示例项目需要一些标准样式和模板。为此，我创建了一个名为 `Resources` 的新文件夹，并使用资源字典项模板创建了一个名为 `GrocerResourceDictionary.xaml` 的新文件。该文件的内容如清单 2-5 所示。

**提示：** 正如我在第 1 章中解释的，Microsoft 禁止向 `StandardStyles.xaml` 添加样式。你必须创建自己的资源字典。

**清单 2-5.** 定义资源字典

```xml
<ResourceDictionary
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">

    <ResourceDictionary.MergedDictionaries>
        <ResourceDictionary Source="/Common/StandardStyles.xaml" />
    </ResourceDictionary.MergedDictionaries>

    <SolidColorBrush x:Key="AppBackgroundColor" Color="#3E790A"/>

    <Style x:Key="GroceryListItem" TargetType="TextBlock"
           BasedOn="{StaticResource BasicTextStyle}" >
        <Setter Property="FontSize" Value="45"/>
        <Setter Property="FontWeight" Value="Light"/>
        <Setter Property="Margin" Value="10, 0"/>
        <Setter Property="VerticalAlignment" Value="Center"/>
    </Style>

    <DataTemplate x:Key="GroceryListItemTemplate">
        <StackPanel Orientation="Horizontal">
            <TextBlock Text="{Binding Quantity}"
                       Style="{StaticResource GroceryListItem}" Width="50"/>
            <TextBlock Text="{Binding Name}"
                       Style="{StaticResource GroceryListItem}" Width="200"/>
            <TextBlock Text="{Binding Store}"
                       Style="{StaticResource GroceryListItem}" Width="300"/>
        </StackPanel>
    </DataTemplate>
</ResourceDictionary>
```

本书中我不打算深入讨论样式和模板的细节，但我会解释我在这个文件中做了什么，因为它将为后面的清单提供一些背景。最简单的声明是这个：

```xml
<SolidColorBrush x:Key="AppBackgroundColor" Color="#3E790A"/>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 2 章 ■ 数据、绑定与页面

Metro 应用的默认配色方案是黑底白字，我不太喜欢。要改变这一点，第一步是定义一种不同的颜色——这正是此元素的作用，它将一种绿色色调与键 `AppBackgroundColor` 关联起来。稍后创建 XAML 布局时，你会看到我通过这个键来应用此颜色。

下一个声明是针对样式的，它由多个属性的值组成：

```xml
…
<Style x:Key="GroceryListItem" TargetType="TextBlock"
BasedOn="{StaticResource BasicTextStyle}" >
  <Setter Property="FontSize" Value="45"/>
  <Setter Property="FontWeight" Value="Light"/>
  <Setter Property="Margin" Value="10, 0"/>
  <Setter Property="VerticalAlignment" Value="Center"/>
</Style>
…
```

这个名为 `GroceryListItem` 的样式定义了多个属性的值：`FontSize`、`FontWeight` 等。但请注意，我在声明样式时使用了 `BasedOn` 属性。这让我能够继承另一个样式中定义的所有值。在这里，我继承了微软在 `StandardStyles.xaml` 文件中定义的 `BasicTextStyle` 样式。在像这样派生新样式之前，我必须先将其他资源字典文件引入作用域，具体做法是使用以下声明：

```xml
<ResourceDictionary.MergedDictionaries>
  <ResourceDictionary Source="/Common/StandardStyles.xaml" />
</ResourceDictionary.MergedDictionaries>
```

你可以按这种方式导入任意数量的文件，但导入必须在根据这些文件的内容派生样式之前完成。

最后一个声明是数据模板，通过它可以定义一个元素层级，用于表示数据源中的每一项。你可能已经猜到，我的数据源将是视图模型中的杂货项集合。集合中的每一项将由一个包含三个 `TextBlock` 控件的 `StackPanel` 来表示。请注意以粗体标记的两个属性：

```xml
…
<DataTemplate x:Key="GroceryListItemTemplate">
  <StackPanel Orientation="Horizontal">
    <TextBlock Text="{Binding Quantity}"
               Style="{StaticResource GroceryListItem}" Width="50"/>
    <TextBlock Text="{Binding Name}"
               Style="{StaticResource GroceryListItem}" Width="200"/>
    <TextBlock Text="{Binding Store}"
               Style="{StaticResource GroceryListItem}" Width="300"/>
  </StackPanel>
</DataTemplate>
…
```

`Text` 属性的值很重要。`Binding` 关键字告诉运行时，我希望 `Text` 属性的值从该控件的 `DataContext` 中获取。在前一节中，我已将视图模型指定为此数据源；而指定 `Quantity` 则是告诉运行时，我要使用模板所展示对象的 `Quantity` 属性。通过在代码隐藏文件中设置 `DataContext` 属性，我指明了宏观层面（“将我的视图模型用作绑定数据源”），而 `Binding` 关键字则让我能够指定细粒度的信息（“显示这个特定属性的值”）。等我处理主 XAML 文件时，就能将两者连接起来，从而使运行时知道应该使用视图模型的哪一部分来获取各个属性的值。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 2 章 ■ 数据、绑定与页面

我标记的另一个属性没那么有趣，但仍然有用。对于 `Style` 属性，我指定要使用一个名为 GroceryListItem 的 `StaticResource`。`StaticResource` 关键字告诉运行时，我正在寻找的资源已经被定义过了。我用的是刚才定义的 `GroceryListItem` 样式。这样做的好处是，我可以在一个地方更改三个 `TextBlock` 控件的外观，并且可以轻松地为想要具有相似外观的控件派生新样式。最后一步是将自定义资源字典添加到 `App.xaml` 中，使其在应用程序中可用，如清单 2-6 所示。

#### 清单 2-6. 将自定义资源字典添加到 `App.xaml` 文件

```xml
<Application
  x:Class="MetroGrocer.App"
>
  <Application.Resources>
    <ResourceDictionary>
      <ResourceDictionary.MergedDictionaries>
```


```xml
<ResourceDictionary Source="Common/StandardStyles.xaml" />
<ResourceDictionary Source="Resources/GrocerResourceDictionary.xaml" />
</ResourceDictionary.MergedDictionaries>
</ResourceDictionary>
</Application.Resources>
</Application>
```

**注意**

■

后续章节中，我不会展示资源字典里创建的所有样式，除非新增的样式与我所讲解的功能相关。你可以从本书附带的源代码（可在 Apress.com 获取）中获得完整的样式列表。

### 编写 XAML

现在我已经准备好了代码隐藏文件和资源字典，接下来可以着手编写 XAML 来声明构成应用布局的控件了。清单 2-7 展示了 `ListView.xaml` 文件的内容。

**清单 2-7.** `ListView.xaml` 文件

```xml
<Page
    x:Class="MetroGrocer.Pages.ListPage"
    mc:Ignorable="d">
    <Grid Background="{StaticResource AppBackgroundColor}">
        <Grid.RowDefinitions>
            <RowDefinition/>
            <RowDefinition/>
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition/>
            <ColumnDefinition/>
        </Grid.ColumnDefinitions>
        <StackPanel Grid.RowSpan="2">
            <TextBlock Style="{StaticResource HeaderTextStyle}" Margin="10"
                       Text="Grocery List"/>
            <ListView x:Name="groceryList" Grid.RowSpan="2"
                      ItemsSource="{Binding GroceryList}"
                      ItemTemplate="{StaticResource GroceryListItemTemplate}"
                      SelectionChanged="ListSelectionChanged" />
        </StackPanel>
        <StackPanel Orientation="Vertical" Grid.Column="1">
            <TextBlock Style="{StaticResource HeaderTextStyle}" Margin="10"
                       Text="Item Detail"/>
        </StackPanel>
        <StackPanel Orientation="Vertical" Grid.Column="1" Grid.Row="1">
            <TextBlock Style="{StaticResource HeaderTextStyle}" Margin="10"
                       Text="Store Detail"/>
        </StackPanel>
    </Grid>
</Page>
```

可以看到，我将 `Grid` 控件的 `Background` 属性设置为了资源字典中指定的颜色。此外，我配置了 Visual Studio 定义的 `Grid` 控件，利用 `Grid.RowDefinitions` 和 `Grid.ColumnDefinitions` 元素将其划分为两个等宽的列，每列又包含两个等高的行。

对于布局的左侧，我添加了一个 `StackPanel`，并设置它跨两行、占据左半部分布局：

```xml
<StackPanel Grid.RowSpan="2">
```

这个 `StackPanel` 包含一个用于显示标题的 `TextBlock` 和一个稍后会讲到的 `ListView`。对于屏幕右侧，我添加了两个 `StackPanel`，每个行中各一个。我使用 `Grid.Row` 和 `Grid.Column` 属性指定了每个面板所属的行和列。这些属性使用从零开始的索引，没有设置这些属性的控件会被放在第一行第一列。图 2-1 展示了布局在 Visual Studio 设计图面上的样子。

设计图面无法显示动态生成的内容，这就是图中看不到视图模型数据的原因。动态内容将显示在 `ListView` 控件中。顾名思义，`ListView` 以列表形式显示一组项。下面三个 XAML 属性规定了具体实现方式：

```xml
<ListView x:Name="groceryList" Grid.RowSpan="2"
          ItemsSource="{Binding GroceryList}"
          ItemTemplate="{StaticResource GroceryListItemTemplate}"
          SelectionChanged="ListSelectionChanged" />
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 2 章 ■ 数据、绑定和页面

![图 10](img/index-29_1.png)

**图 2-1.** Visual Studio 设计图面上显示的 XAML 布局的静态部分

我利用这些属性来弥合宏观层面的 `DataContext` 属性与模板中微观属性之间的差距。`ItemsSource` 属性告知 `ListView` 控件应该从何处获取它需要显示的项集合。值为 `GroceryList` 的 `Binding` 关键字告知 `ListView`：它应该显示我在代码隐藏文件中设置的 `DataContext` 对象的 `GroceryList` 属性的内容。



# 第 2 章 ■ 数据、绑定与页面

`ItemTemplate` 属性告诉 `ListView` 应该如何显示来自 `ItemSource` 的每个项。`StaticResource` 关键字和 `GroceryListItemTemplate` 值表示将使用我在资源字典中指定的数据模板，这意味着 `ViewModel.GroceryList` 集合中的每一项都会生成一个新的 `StackPanel`，其中包含三个 `TextBlock` 元素。

最后一个属性将我曾在代码隐藏文件中定义的事件处理程序方法与 `ListView` 控件触发的 `SelectionChanged` 事件关联起来。

**T**

■ **提示** 你可以使用 Visual Studio 的属性窗口或查阅 Microsoft API 文档来获取控件定义的事件列表。创建带有正确参数的处理程序方法最简单的方法是让 XAML 编辑器在自动完成过程中为你生成它们。

### 运行应用程序

Visual Studio 设计图面只能显示布局中静态的部分。查看动态内容的唯一方法是运行应用程序。因此，要查看 XAML 和 C# 如何协同工作，请从 Visual Studio 的 `Debug` 菜单中选择 `Start Debugging`。Visual Studio 将生成项目并将应用程序推送到模拟器。你可以在图 2-2 中看到结果。

你可以看到数据绑定如何将视图模型中的项添加到 `ListView` 控件，以及我如何在资源字典中定义的模板被用于格式化这些项。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图 11](img/index-30_1.jpg)

***图 2-2.** 在模拟器中运行示例应用程序*

Metro UI 控件具有许多内置行为。例如，当鼠标移动到项上时，它们会以较浅的色调显示（你可以在图 2-2 中看到），而当用户单击选择某个项时，则会以不同的色调显示。控件使用的所有样式都可以更改，但为了简单起见，我将坚持使用默认设置。

### 将其他页面插入布局

你不必将所有控件和代码都放在一个 XAML 文件及其代码隐藏文件中。为了使项目更易于管理，你可以创建多个页面，并在应用程序中将它们组合在一起。作为一个简单的演示，我在项目的 `Pages` 文件夹中创建了一个名为 `NoItemSelected.xaml` 的新页面。清单 2-8 显示了此文件的内容。

***清单 2-8.*** NoItemSelected.xaml 文件

```xml
<Page
  x:Class="MetroGrocer.Pages.NoItemSelected"
  mc:Ignorable="d">
  <Grid Background="{StaticResource AppBackgroundColor}" Margin="10">
    <TextBlock Style="{StaticResource HeaderTextStyle}"
               FontSize="30" Text="No Item Selected"/>
  </Grid>
</Page>
```

f

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图 12](img/index-31_1.png)

这是一个非常简单的页面——简单到你通常不需要创建这样的页面，因为它只显示一些静态文本。但它有助于演示一个重要的 Metro 应用程序功能，允许我将应用程序分解为可管理的部分。将页面添加到主应用程序布局的关键是 `Frame` 控件，我已将其添加到 `ListView.xaml` 布局中，如清单 2-9 所示。

***清单 2-9.*** 将 Frame 控件添加到主应用程序布局

```xml
<StackPanel Orientation="Vertical" Grid.Column="1">
  <TextBlock Style="{StaticResource HeaderTextStyle}" Margin="10"
             Text="Item Detail"/>
  <Frame x:Name="ItemDetailFrame"/>
</StackPanel>
```

`Frame` 是 `Page` 的占位符，我在代码隐藏文件中使用 `Navigate` 方法告诉 `Frame` 要显示哪个页面，如清单 2-10 所示。

***清单 2-10.*** 指定 Frame 显示的页面

```csharp
using MetroGrocer.Data;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Navigation;

namespace MetroGrocer.Pages {
    public sealed partial class ListPage : Page {
        ViewModel viewModel;

        public ListPage() {
            viewModel = new ViewModel();
            // … 为简洁起见，测试数据已移除
            this.InitializeComponent();
            this.DataContext = viewModel;
            ItemDetailFrame.Navigate(typeof(NoItemSelected));
        }
    }
}
```



```csharp
protected override void OnNavigatedTo(NavigationEventArgs e) {

}

private void ListSelectionChanged(object sender, SelectionChangedEventArgs e) {

viewModel.SelectedItemIndex = groceryList.SelectedIndex;

***Figure 2-3.** Inserting another page into the layout*

[www.it-ebooks.info](http://www.it-ebooks.info/)

CHAPTER 2 ■ DATA, BinDing, AnD PAgEs

}

}
}
```

`Navigate` 方法的参数是一个 `System.Type`，表示要加载的 `Page` 类，而获取 `System.Type` 最简单的方式是使用 `typeof` 关键字。`Navigate` 方法会实例化 `Page` 对象（请记住，XAML 和代码隐藏文件组合在一起会创建 `Page` 的一个子类），然后将结果插入到布局中，如图 2-3 所示。

### 动态插入页面到布局中

你也可以使用 `Frame`，根据应用的状态动态地将不同的页面插入到布局中。

为了演示这一点，我在 `Pages` 文件夹中创建了一个名为 `ItemDetail.xaml` 的新 `Page`，其内容如清单 2-11 所示。（该文件依赖于我的自定义字典中的样式；你可以在本章的源代码下载中看到我是如何定义它们的。）

***清单 2-11.*** ItemDetail.xaml 页面

```xml
<Page
  x:Class="MetroGrocer.Pages.ItemDetail"
  mc:Ignorable="d">
  <Grid Background="{StaticResource AppBackgroundColor}">
    <Grid.RowDefinitions>
      <RowDefinition Height="Auto" />
      <RowDefinition Height="Auto"/>
      <RowDefinition Height="Auto"/>
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
      <ColumnDefinition Width="Auto"/>
      <ColumnDefinition Width="*"/>
    </Grid.ColumnDefinitions>
    <TextBlock Text="Name:" Style="{StaticResource ItemDetailText}" />
    <TextBlock Text="Quantity:" Style="{StaticResource ItemDetailText}"
               Grid.Row="1"/>
    <TextBlock Text="Store:" Style="{StaticResource ItemDetailText}"
               Grid.Row="2"/>
    <TextBox x:Name="ItemDetailName"
             Style="{StaticResource ItemDetailTextBox}"
             TextChanged="HandleItemChange"
             Grid.Column="1"/>
    <TextBox x:Name="ItemDetailQuantity"
             Style="{StaticResource ItemDetailTextBox}"
             TextChanged="HandleItemChange"
             Grid.Row="1" Grid.Column="1"/>
    <ComboBox x:Name="ItemDetailStore"
              Style="{StaticResource ItemDetailStore}"
              Grid.Column="1" Grid.Row="2"
              ItemsSource="{Binding StoreList}"
              SelectionChanged="HandleItemChange"
              DisplayMemberPath="" />
  </Grid>
</Page>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 2 章 ■ 数据、绑定和页面

这个 `Page` 的布局基于一个网格，包含文本标签和输入控件，允许用户编辑杂货清单中某个条目的详细信息，稍后我将在代码隐藏文件中设置这些详细信息。

**提示** 我使用一个 `ComboBox` 控件向用户呈现商店列表，该列表直接从视图模型中填充。我将 `ItemSource` 属性设置为控件绑定到视图模型中的 `StoreList` 属性，但 `ComboBox` 控件需要告知它从正在处理的对象集合中显示哪个属性。由于我的商店列表只是一个字符串数组，我必须通过将 `DisplayMemberPath` 属性设置为空字符串来解决这个问题。

### 在页面之间切换

现在我有了两个页面，我可以根据应用状态的变化在它们之间切换。当用户尚未从 `ListView` 中选择条目时，我将显示 `NoItemSelected` 页面；当用户做出选择时，则显示 `ItemDetail` 页面。清单 2-12 展示了 `ListPage.xaml.cs` 文件中为实现这一功能而添加的内容。

***清单 2-12.*** 根据应用状态显示页面

```csharp
…
public ListPage() {
    viewModel = new ViewModel();
    // …test data removed for brevity
    this.InitializeComponent();
    this.DataContext = viewModel;
    ItemDetailFrame.Navigate(typeof(NoItemSelected));
    viewModel.PropertyChanged += (sender, args) => {
        if (args.PropertyName == "SelectedItemIndex") {
            if (viewModel.SelectedItemIndex == -1) {
                ItemDetailFrame.Navigate(typeof(NoItemSelected));
            } else {
                ItemDetailFrame.Navigate(typeof(ItemDetail), viewModel);
            }
        }
    };
}
…
```


# 我仍然默认显示 `NoItemSelected` 页面，因为这反映了我应用的初始状态。当应用首次启动时，用户尚未进行任何选择。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 2 章 ■ 数据、绑定与页面

额外添加的代码为视图模型定义的 `PropertyChanged` 事件注册了一个处理程序。该事件同样被 XAML 控件的数据绑定功能使用，通过直接注册处理程序，我能够在代码隐藏文件中响应视图模型中的属性变化。处理该事件时接收到的事件参数会通过 `PropertyName` 属性告知我哪个属性发生了变化。如果 `SelectedItemIndex` 属性发生了变化，我就使用 `Frame.Navigate` 方法来显示 `NoItemSelected` 或 `ItemDetail` 页面。

注意，在显示 `ItemDetail` 页面时，我将视图模型对象作为参数传递给了 `Navigate` 方法：

`ItemDetailFrame.Navigate(typeof(ItemDetail), viewModel);`

该参数是将上下文传递给所显示页面的途径。下一节将展示如何使用这个对象。

### 实现嵌入式页面

当然，仅为 `ItemDetail` 页面定义 XAML 是不够的。我还需要编写代码来显示所选项目的详细信息，并允许用户进行修改。**清单 2-13** 展示了实现此功能的 `ItemDetail.xaml.cs` 代码隐藏文件。

***清单 2-13.*** `ItemDetail.xaml.cs` 代码隐藏文件

```
using System;
using MetroGrocer.Data;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Navigation;

namespace MetroGrocer.Pages {
    public sealed partial class ItemDetail : Page {
        private ViewModel viewModel;

        public ItemDetail() {
            this.InitializeComponent();
        }

        protected override void OnNavigatedTo(NavigationEventArgs e) {
            viewModel = e.Parameter as ViewModel;
            this.DataContext = viewModel;
            viewModel.PropertyChanged += (sender, eventArgs) => {
                if (eventArgs.PropertyName == "SelectedItemIndex") {
                    if (viewModel.SelectedItemIndex == -1) {
                        SetItemDetail(null);
                    } else {
                        SetItemDetail(viewModel.GroceryList[viewModel.SelectedItemIndex]);
                    }
                }
            };
            SetItemDetail(viewModel.GroceryList[viewModel.SelectedItemIndex]);
        }

        private void SetItemDetail(GroceryItem item) {
            ItemDetailName.Text = (item == null) ? "" : item.Name;
            ItemDetailQuantity.Text = (item == null) ? "" : item.Quantity.ToString();
            if (item != null) {
                ItemDetailStore.SelectedItem = item.Store;
            } else {
                ItemDetailStore.SelectedIndex = -1;
            }
        }

        private void HandleItemChange(object sender, RoutedEventArgs e) {
            if (viewModel.SelectedItemIndex > -1) {
                GroceryItem selectedItem = viewModel.GroceryList[viewModel.SelectedItemIndex];
                if (sender == ItemDetailName) {
                    selectedItem.Name = ItemDetailName.Text;
                } else if (sender == ItemDetailQuantity) {
                    int intVal;
                    bool parsed = Int32.TryParse(ItemDetailQuantity.Text, out intVal);
                    if (parsed) {
                        selectedItem.Quantity = intVal;
                    }
                } else if (sender == ItemDetailStore) {
                    string store = (String)((ComboBox)sender).SelectedItem;
                    if (store != null) {
                        viewModel.GroceryList[viewModel.SelectedItemIndex].Store = store;
                    }
                }
            }
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图片 13](img/index-35_1.png)

*图 2-4. 显示 `ItemDetail` 页面*

[www.it-ebooks.info](http://www.it-ebooks.info/)

`SetItemDetail` 方法设置 UI 控件的内容以显示所选购物清单项目的详细信息，而 `HandleItemChange` 方法在用户更改某个控件的内容时更新该项目。

此清单中值得注意的部分是 `OnNavigatedTo` 方法（以粗体标记）。当显示 `ItemDetail` 页面时会调用此方法，而我传递给 `Frame.Navigate` 方法的对象可通过事件参数的 `Parameter` 属性获得。图 2-4 展示了布局中的 `ItemDetail` 页面。


# 通过以这种方式传递视图模型对象，我能够确保所有页面都使用相同的数据，同时还能将应用拆分为可管理的部分。

### 小结

在本章中，我演示了如何在 Metro 应用中创建视图模型并使其可观察，从而利用数据绑定让应用的布局与视图模型数据保持同步。这是构建健壮且易于维护的 Metro 应用的关键技术。我还展示了如何通过创建页面将应用分解为可管理的块，以及如何使用 `Frame` 将这些页面作为主布局的一部分来显示。在下一章中，我将介绍如何创建 Metro 应用中最重要的一些控件：`AppBar`、`NavBar` 和浮出控件。

[www.it-ebooks.info](http://www.it-ebooks.info/)

# 第 3 章：应用栏、浮出控件与导航

在本章中，我将演示如何创建和使用 Metro 用户体验中必不可少的用户交互组件。应用栏（`AppBar`）和导航栏（`NavBar`）让用户能够与内容和功能进行交互，并在应用内进行导航。我还会介绍如何创建浮出控件，这些弹出窗口通常用于响应用户与 `AppBar` 的交互，以收集用户输入。表 3-1 提供了本章摘要。

> **注意：** 如果你正在使用从 Apress.com 下载的源代码跟随示例操作，则需要卸载上一章中的示例 Metro 应用。在模拟器中右键单击 MetroGrocer 开始菜单磁贴，然后选择“卸载”。如果运行的应用是从不同的项目路径安装的，Visual Studio 会报错。随着章节推进，你必须先卸载旧版本。

*表 3-1：本章摘要*

| 问题 | 解决方案 | 代码清单 |
|------|----------|----------|
| 添加 `AppBar`。 | 在 XAML 的 `Page.BottomAppBar` 属性中声明一个 `AppBar` 控件。 | |
| 向 `AppBar` 添加按钮。 | 使用 `Button` 控件，可应用预定义样式或自定义样式。 | 2 至 5 |
| 添加浮出控件。 | 声明一个 `Popup` 控件，并将 `IsLightDismissEnabled` 属性设置为 True。 | 6, 7 |
| 显示浮出控件。 | 将 `Popup` 定位到触发其显示的 `AppBar` 按钮附近。 | 8 至 10 |
| 轻松获取浮出控件的视图模型。 | 使用 `DataContext` 属性。 | 11 至 14 |
| 添加 `NavBar`。 | 创建一个包装器 `Page`，在其 XAML 的 `Page.TopAppBar` 属性中声明一个 `AppBar` 元素。 | 15, 17 |
| 在应用内导航。 | 在包装器 `Page` 中添加一个 `Frame` 控件，并在点击 `NavBar` 按钮时使用 `Navigate()` 方法显示其他 `Page` 控件。 | 16, 18 |

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 添加应用栏

当用户执行向上滑动手势或使用鼠标右键单击时，`AppBar` 会出现在屏幕底部。Metro UI 的设计理念似乎是主布局中尽量少放控件，而将与应用当前显示布局相关但非即时可用的功能交互交给 `AppBar` 来实现。在本节中，我将演示如何定义和填充 `AppBar`。

> **提示：** 屏幕顶部还有一个类似的控件，称为导航栏（`NavBar`），用于在 Metro 应用的不同部分之间导航。我将在本章稍后介绍如何创建和使用 `NavBar`。

#### 声明 AppBar

创建 `AppBar` 最简单的方法是在 XAML 文件中声明它。清单 3-1 显示了示例项目中 `ListPage.xaml` 文件新增的内容。

***清单 3-1.*** 定义 AppBar

```xml
<Page
    x:Class="MetroGrocer.Pages.ListPage"
    mc:Ignorable="d">
    <Grid Background="{StaticResource AppBackgroundColor}">
        <Grid.RowDefinitions>
            <RowDefinition/>
            <RowDefinition/>
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition/>
            <ColumnDefinition/>
        </Grid.ColumnDefinitions>
        <StackPanel Grid.RowSpan="2">
```



```xml
<TextBlock Style="{StaticResource HeaderTextStyle}" Margin="10"
           Text="购物清单"/>

<ListView x:Name="groceryList" Grid.RowSpan="2"
          ItemsSource="{Binding GroceryList}"
          ItemTemplate="{StaticResource GroceryListItemTemplate}"
          SelectionChanged="ListSelectionChanged" />

</StackPanel>

<StackPanel Orientation="Vertical" Grid.Column="1">
    <TextBlock Style="{StaticResource HeaderTextStyle}" Margin="10"
               Text="商品详情"/>

    [www.it-ebooks.info](http://www.it-ebooks.info/)

    第 3 章 ■ 应用栏、布局和导航

    <Frame x:Name="ItemDetailFrame"/>
</StackPanel>

<StackPanel Orientation="Vertical" Grid.Column="1" Grid.Row="1">
    <TextBlock Style="{StaticResource HeaderTextStyle}" Margin="10"
               Text="商店详情"/>
</StackPanel>

</Grid>

<Page.BottomAppBar>
    <AppBar>
        <Grid>
            <Grid.ColumnDefinitions>
                <ColumnDefinition />
                <ColumnDefinition />
            </Grid.ColumnDefinitions>
            <StackPanel Orientation="Horizontal" Grid.Column="0"
                        HorizontalAlignment="Left">
                <Button x:Name="AppBarDoneButton"
                        Style="{StaticResource DoneAppBarButtonStyle}"
                        IsEnabled="false"
                        Click="AppBarButtonClick"/>
            </StackPanel>
            <StackPanel Orientation="Horizontal" Grid.Column="1"
                        HorizontalAlignment="Right">
                <Button x:Name="AppBarAddButton"
                        Style="{StaticResource AddAppBarButtonStyle}"
                        AutomationProperties.Name="新建项"
                        Click="AppBarButtonClick"/>
                <Button x:Name="AppBarStoresButton"
                        Style="{StaticResource StoresAppBarButton}"
                        Click="AppBarButtonClick"/>
                <Button x:Name="AppBarZipButton"
                        Style="{StaticResource HomeAppBarButtonStyle}"
                        AutomationProperties.Name="邮政编码"
                        Click="AppBarButtonClick"/>
            </StackPanel>
        </Grid>
    </AppBar>
</Page.BottomAppBar>

</Page>
```

要创建 `AppBar`，我必须在 `Page.BottomAppBar` 属性内声明一个 `AppBar` 控件，如清单所示。这会产生创建 `AppBar` 及其内容并将其分配给包含页面的 `BottomAppBar` 属性的效果。

**提示** 你可以通过在 `Page.TopAppBar` 属性内声明 `AppBar` 控件来创建导航栏。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 3 章 ■ 应用栏、布局和导航

`AppBar` 包含按钮，其惯例是将与当前选定项相关的按钮显示在 `AppBar` 的左侧，将应用级按钮显示在右侧。（话虽如此，Windows 8 消费者预览版的用户体验指南尚不完整，因此在最终版本发布前可能会有所变化。）为遵循此惯例，我在 `AppBar` 控件中添加了一个 `Grid`。该 `Grid` 有一行两列，每列包含一个 `StackPanel`。向 `AppBar` 添加按钮有两种方式：你可以从 `StandardStyles.xaml` 中已定义的那些按钮中选择并进行适配，也可以创建自己的按钮。清单中同时使用了这两种方式，我将在以下章节中进行说明。

#### 适配预定义的应用栏按钮

`StandardStyles.xaml` 文件中的大部分内容都是用于 `AppBar` 中 `Button` 控件的样式，如清单 3-2 所示。

***清单 3-2.*** 添加应用栏按钮的样式

```xml
…
<Style x:Key="AddAppBarButtonStyle" TargetType="Button"
       BasedOn="{StaticResource AppBarButtonStyle}">
    <Setter Property="AutomationProperties.AutomationId" Value="AddAppBarButton"/>
    <Setter Property="AutomationProperties.Name" Value="Add"/>
    <Setter Property="Content" Value="&#xE109;"/>
</Style>
…
```

所有预定义的 `Button` 样式都派生自 `AppBarButtonStyle`，后者定义了 `AppBar` 按钮的基本特征。在下一节创建自己的按钮时，我将使用此样式。

**提示** `StandardStyles.xaml` 中定义了 29 种应用栏按钮样式，不过 XAML 团队的一位微软项目经理提供了一个非官方的替换文件，其中定义了 150 种不同的样式。扩展后的文件可从 [`timheuer.com/blog/archive/2012/03/05/visualizing-appbar-command-styles-windows-8.aspx`](http://timheuer.com/blog/archive/2012/03/05/visualizing-appbar-command-styles-windows-8.aspx) 获取。



#### 两个按钮属性

区分单个按钮的两个属性是 `AutomationProperties.Name` 和 `Content`。`AutomationProperties.Name` 属性指定按钮下方显示的文本，而 `Context` 属性指定将要使用的图标。该属性的值是 Segoe UI Symbol 字体中的一个字符代码。

你可以使用 Windows 8 中附带的字符映射表工具查看此字体定义的图标；值 `E109` 对应一个加号。

清单中显示的样式不太符合我的需求。我喜欢这个图标，但想更改文本。为了根据我的需求调整按钮，我直接使用预定义样式并覆盖我想要更改的部分，如清单 3-3 所示。

清单 3-3. 调整预定义的应用程序栏按钮

```xml
<Button x:Name="AppBarAddButton"
        Style="{StaticResource AddAppBarButtonStyle}"
        AutomationProperties.Name="New Item"
        Click="AppBarButtonClick"/>
```

[www.it-ebooks.info](http://www.it-ebooks.info)

![图 14](img/index-41_1.png)

## 第 3 章 ■ 应用栏、布局和导航

#### 创建自定义应用程序栏按钮样式

另一种方法是为你的应用程序栏按钮定义自己的样式。清单 3-4 显示了为此目的我添加到资源字典中的样式。

清单 3-4. 定义自定义应用程序栏按钮样式

```xml
<Style x:Key="StoresAppBarButton" TargetType="Button"
       BasedOn="{StaticResource AppBarButtonStyle}">
    <Setter Property="AutomationProperties.Name" Value="Stores"/>
    <Setter Property="Content" Value="&#xE14D;"/>
</Style>
```

我将此样式基于 `AppBarButtonStyle`，因此获得了 `AppBar` 按钮的基本外观和感觉，并为 `AutomationProperties.Name` 和 `Content` 属性设置了值。你可以进一步重新定义底层样式的一些核心特性，但可能会偏离用户期望的标准 Metro 外观和体验。你可以在图 3-1 中看到添加 `AppBar` 及其 `Button` 控件的结果。如果你想亲自查看 `AppBar`，请启动示例应用，并从屏幕顶部或底部滑动，或使用鼠标右键单击。

图 3-1. 向示例 Metro 应用添加应用程序栏

#### 实现应用程序栏按钮操作

目前 `AppBar` 上的 `Button` 控件没有任何作用。为了解决这个问题，我将实现 `Done` 按钮，你会在图 3-1 中注意到该按钮处于禁用状态。

当用户从杂货项列表中做出选择时，我将激活此 `Button`。当用户单击该按钮时，我将从列表中移除当前选中的项，从而让用户标记他们已购买某个项。清单 3-5 显示了对 `ListView.xaml.cs` 代码隐藏文件的更改。

清单 3-5. 实现 Done 应用程序栏按钮

```csharp
using MetroGrocer.Data;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Navigation;

namespace MetroGrocer.Pages {
    public sealed partial class ListPage : Page {
        ViewModel viewModel;

        public ListPage() {
            viewModel = new ViewModel();
            // …test data removed for brevity
            this.InitializeComponent();
            this.DataContext = viewModel;
            ItemDetailFrame.Navigate(typeof(NoItemSelected));
            viewModel.PropertyChanged += (sender, args) => {
                if (args.PropertyName == "SelectedItemIndex") {
                    if (viewModel.SelectedItemIndex == -1) {
                        ItemDetailFrame.Navigate(typeof(NoItemSelected));
                        AppBarDoneButton.IsEnabled = false;
                    } else {
                        ItemDetailFrame.Navigate(typeof(ItemDetail), viewModel);
                        AppBarDoneButton.IsEnabled = true;
                    }
                }
            };
        }

        protected override void OnNavigatedTo(NavigationEventArgs e) {
        }

        private void ListSelectionChanged(object sender, SelectionChangedEventArgs e) {
            viewModel.SelectedItemIndex = groceryList.SelectedIndex;
        }

        private void AppBarButtonClick(object sender, RoutedEventArgs e) {
            if (e.OriginalSource == AppBarDoneButton
                && viewModel.SelectedItemIndex > -1) {
                viewModel.GroceryList.RemoveAt(viewModel.SelectedItemIndex);
                viewModel.SelectedItemIndex = -1;
            }
        }
    }
}
```



本清单中有两点需要注意。第一点：对于简单任务，为`AppBar`上的`Button`实现操作只需响应`Click`事件即可。

第二点：你可以开始看到视图模型在代码中带来的好处。在`AppBarButtonClick`方法中，我的代码无需将`Frame`的内容切换到`NoItemSelected`页面，也无需在某个项目完成时禁用`Done`按钮。我只需更新视图模型，应用程序的其余部分就会自适应这些变化，向用户呈现正确的布局和整体体验。

### 创建浮出控件

`Done`应用栏按钮关联了一个简单操作，可以直接在与`Click`事件关联的事件处理程序代码中执行。然而，大多数应用栏按钮需要某种额外的用户交互，这通过`flyout`（浮出控件）来实现。

`flyout`是一个弹出窗口，显示在被点击的应用栏按钮附近，当用户点击或触摸屏幕其他位置时会自动关闭。对于 JavaScript Metro 应用，有一个`Flyout`控件，但要在 XAML 和 C#中实现同样的效果，则需要使用`Popup`控件并编写一些精心定位的代码。我希望微软能在 Windows 8 最终版本中恢复 C#和 JavaScript 之间的对等性，并加入 XAML 的`Flyout`控件，因为正确定位`Popup`所需的代码相当繁琐，你很快就会看到。

[www.it-ebooks.info](http://www.it-ebooks.info/)

# 第 3 章 ■ 应用栏、浮出控件与导航

#### 创建用户控件

XAML 文件可能会迅速变得冗长且难以管理。我喜欢将我的浮出控件定义为`user controls`（用户控件），它们类似于 XAML 元素的片段和代码隐藏文件。（这里我略过了一些 XAML 细节，但当你阅读本章本节内容时就会明白我的意思。）我在示例项目中创建了一个名为`Flyouts`的文件夹，并使用`UserControl`模板创建了一个名为`HomeZipCodeFlyout.xaml`的新项，其内容见代码清单 3-6。

代码清单 3-6. HomeZipCodeFlyout.xaml 文件

```xml
<UserControl
    x:Class="MetroGrocer.Flyouts.HomeZipCodeFlyout"
    mc:Ignorable="d"
    d:DesignHeight="130"
    d:DesignWidth="350">
    <Popup x:Name="HomeZipCodePopup"
           IsLightDismissEnabled="True" Width="350" Height="130" >
        <StackPanel Background="Black">
            <Border Background="#85C54C" BorderThickness="4">
                <StackPanel>
                    <StackPanel Orientation="Horizontal" Margin="10">
                        <TextBlock Style="{StaticResource PopupTextStyle}"
                                   Text="Home Zip Code:" VerticalAlignment="Center"
                                   Margin="0,0,10,0" />
                        <TextBox Height="40" Width="150" FontSize="20"
                                 Text="{Binding Path=HomeZipCode, Mode=TwoWay}" />
                    </StackPanel>
                    <Button Click="OKButtonClick" HorizontalAlignment="Center"
                            Margin="10">OK</Button>
                </StackPanel>
            </Border>
        </StackPanel>
    </Popup>
</UserControl>
```

正如文件名所示，该浮出控件允许用户更改视图模型中`HomeZipCode`属性的值。在示例中，该属性除了提供一些有用的示例机会外，不做任何实际功能。

用户控件的使用类似于模板。在`UserControl`元素内，你可以定义代表要创建的控件的 XAML 元素。创建浮出控件时必须使用`Popup`控件，但放入`Popup`中的内容由你决定。在代码清单中，我的布局包含一个用于收集用户新值的`TextBox`、一个让用户表示已输入新值的`Button`，以及一些提供上下文和结构的周边元素。

对于`Popup`元素，有三个必须设置的重要属性，我在代码清单中用粗体标出了每一个。`IsLightDismissEnabled`属性指定当用户在`Popup`外部点击或触摸任何位置时是否关闭弹出窗口；当使用`Popup`作为浮出控件时，必须将此属性设置为`True`，因为这是`flyout`用户体验的重要组成部分。



## [www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 3 章 ■ 应用栏、浮动窗和导航

必须设置 `Width` 和 `Height` 属性，确保 `Popup` 的大小刚好能容纳其内容。

在定位 `Popup` 时需要为这些属性提供明确的值，我稍后会演示。

**注意**

如果使用我提供的定位代码（稍后说明）来管理浮动窗，则*必须*提供明确且准确的 `Width` 和 `Height` 值。省略这些值或提供不准确的尺寸将导致浮动窗定位错误。

#### 编写用户控件代码

用户控件虽然只呈现 XAML 片段，但仍包含代码隐藏文件。代码清单 3-7 展示了 `HomeZipCodeFlyout.xaml.cs` 文件的内容。

***代码清单 3-7.*** HomeZipCodeFlyout.xaml.cs 文件

```csharp
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;

namespace MetroGrocer.Flyouts {
    public sealed partial class HomeZipCodeFlyout : UserControl {
        public HomeZipCodeFlyout() {
            this.InitializeComponent();
        }

        public void Show(Page page, AppBar appbar, Button button) {
            HomeZipCodePopup.IsOpen = true;
            FlyoutHelper.ShowRelativeToAppBar(HomeZipCodePopup, page, appbar, button);
        }

        private void OKButtonClick(object sender, RoutedEventArgs e) {
            HomeZipCodePopup.IsOpen = false;
        }
    }
}
```

对于浮动窗，我需要解决的主要问题是 `Popup` 的定位。响应 `AppBar` 按钮点击而显示的浮动窗，其惯例是将 `Popup` 显示在所点击 `Button` 元素的正上方。

#### 定位 Popup 控件

Metro 控件并未提供简单的方法来计算布局中元素的相对位置，因此需要一些间接技巧。代码清单 3-8 展示了 `FlyoutHelper` 类的内容，其中定义了静态方法 `ShowRelativeToAppBar`，我已将该类添加到 `Flyouts` 文件夹中。该方法负责将 `Popup` 相对于 `AppBar` 按钮进行正确定位，但为此需要传入 `Popup` 控件、包含 `AppBar` 的 `Page`、`AppBar` 控件本身以及被点击的 `Button`。这并非理想方案，但这是我目前找到的唯一可靠的浮动窗定位方法。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 3 章 ■ 应用栏、浮动窗和导航

***代码清单 3-8.*** 相对于应用栏按钮定位弹出窗口

```csharp
using System;
using Windows.Foundation;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;

namespace MetroGrocer.Flyouts {
    public class FlyoutHelper {
        public static void ShowRelativeToAppBar(Popup popup, Page page,
            AppBar appbar, Button button) {

            Func<UIElement, UIElement, Point> getOffset =
                delegate(UIElement control1, UIElement control2) {
                    return control1.TransformToVisual(control2)
                        .TransformPoint(new Point(0, 0));
                };

            Point popupOffset = getOffset(popup, page);
            Point buttonOffset = getOffset(button, page);

            popup.HorizontalOffset = buttonOffset.X - popupOffset.X
                - (popup.ActualWidth / 2) + (button.ActualWidth / 2);

            popup.VerticalOffset = getOffset(appbar, page).Y
                - popupOffset.Y - popup.ActualHeight;

            if (popupOffset.X + popup.HorizontalOffset
                + popup.ActualWidth > page.ActualWidth) {
                popup.HorizontalOffset = page.ActualWidth
                    - popupOffset.X - popup.ActualWidth;
            } else if (popup.HorizontalOffset + popupOffset.X < 0) {
                popup.HorizontalOffset = -popupOffset.X;
            }
        }
    }
}
```

这段代码将 `Popup` 定位在关联的 `AppBar` 按钮正上方，如果这样会导致 `Popup` 超出屏幕左边缘或右边缘，则会重新调整位置。我不打算深入讲解这段代码的具体逻辑，因为它很复杂，而且我希望在 Windows 8 最终版本发布时不再需要这些代码。

建议你直接原样使用这段代码，只有在遇到问题时才去深入研究。如果确实出现问题，最可能的原因是你没有为 `Popup` 设置 `Width` 和 `Height` 属性。

#### 显示和隐藏 Popup 控件


我的 `HomeZipCodeFlyout` 类负责的另一项功能是显示和隐藏 `Popup`。我的弹出窗口的工作方式中运用了一些巧妙的手法，以此来简化代码。回顾一下清单 3-6 中的 XAML，你会看到我为数据绑定指定了一个 `Mode`，如下所示：

```xml
…

<TextBox Height="40" Width="150" Text="{Binding Path=HomeZipCode, Mode=TwoWay}" />

…
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 3 章 ■ 应用栏、弹出窗口和导航

数据绑定默认是单向的，这意味着视图模型中的更改会更新控件。我指定了双向绑定，这表示用户输入到 `TextBox` 控件中的值也将用于更新相应的视图模型属性。

**T**

■ **ip** 注意，我不必设置 `DataContext` 就能让绑定生效。用户控件将被添加到主 XAML 布局中，这意味着它会从顶级 `Page` 对象继承 `DataContext` 的值。

这样一来，我只需隐藏 `Popup` 即可处理“确定”按钮的点击事件；无需担心从 `TextBox` 获取值并显式更新视图模型。这种方法的缺点是，在弹出窗口关闭之前，视图模型可能会被多次更新，如果你在应用的其他地方监听了受影响的属性变化，这可能会引发问题。但对于 `HomeZipCode` 属性来说这不成问题，而且我想向你展示这种技巧，它是一种处理用户输入的非常简洁的方式。

#### 将弹出窗口添加到应用程序

我费心创建用户控件的原因是希望主布局的 XAML 尽可能保持专注。不过，我仍然需要将用户控件添加到 XAML 中，你可以在清单 3-9 中看到我是如何做到的。

***清单 3-9.*** 向主布局 XAML 中添加弹出窗口控件

```xml
<Page
    x:Class="MetroGrocer.Pages.ListPage"
    mc:Ignorable="d">

    <Grid Background="{StaticResource AppBackgroundColor}">
        <Grid.RowDefinitions>
            <RowDefinition/>
            <RowDefinition/>
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition/>
            <ColumnDefinition/>
        </Grid.ColumnDefinitions>

        <StackPanel Grid.RowSpan="2">
            // …contents removed for brevity
        </StackPanel>

        <StackPanel Orientation="Vertical" Grid.Column="1">
            // …contents removed for brevity
        </StackPanel>

        [www.it-ebooks.info](http://www.it-ebooks.info/)

        CHAPTER 3 ■ APPbARS, flYoUTS, And nAVIGATIon

        <StackPanel Orientation="Vertical" Grid.Column="1" Grid.Row="1">
            // …contents removed for brevity
        </StackPanel>

        <flyouts:HomeZipCodeFlyout x:Name="HomeZipFlyout"/>
    </Grid>

    <Page.BottomAppBar>
        // …contents removed for brevity
    </Page.BottomAppBar>
</Page>
```

我需要定义一个新的 XAML 命名空间，以便在 Flyouts 文件夹中使用该用户控件，因此我在 XAML 中添加了下面这行代码：

重要的部分是我在 `xmlns` 之后指定的名称，本例中是 `flyouts`。声明用户控件时必须使用相同的名称，如下所示：

`<flyouts:HomeZipCodeFlyout x:Name="HomeZipFlyout"/>`

请注意，弹出窗口的声明位于 `Grid` *内部*；尽管它不会立即显示，但弹出窗口用户控件必须声明为主应用程序布局的一部分，而且 `Page` 控件只能包含常规的子元素（这就是为什么 `AppBar` 控件必须声明在 `Page.BottomAppBar` 属性内部）。

#### 显示弹出窗口

剩下的工作就是将我的弹出窗口连接起来，使其在用户单击 `AppBar` 按钮时显示。清单 3-10 展示了添加到 `ListPage.xaml.cs` 文件中的代码，以实现这一功能。

***清单 3-10.*** 响应应用栏按钮点击显示弹出窗口

```csharp
…

private void AppBarButtonClick(object sender, RoutedEventArgs e) {
    if (e.OriginalSource == AppBarDoneButton
        && viewModel.SelectedItemIndex > -1) {
        viewModel.GroceryList.RemoveAt(viewModel.SelectedItemIndex);
        viewModel.SelectedItemIndex = -1;
    } else if (e.OriginalSource == AppBarZipButton) {
```


```
HomeZipFlyout.Show(this, this.BottomAppBar, (Button)e.OriginalSource);
}
}
```

…

我调用了我在用户控件中定义的 `Show` 方法，传入了正确放置 `Popup` 所需的一组控件。结果如图 3-2 所示。

### 创建更复杂的弹出窗

现在我已经演示了基础知识，我可以构建一个允许用户向购物清单添加新项的弹出窗。这个弹出窗的不同之处在于，它不能依赖双向绑定技巧来处理视图模型。这并非特别复杂的技术；我只是想向你展示两种方法，以便你选择适合自己项目的那一种。我向你展示的弹出窗示例越多，你在创建自己的弹出窗时就会觉得越容易。

w

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图片 15](img/index-48_1.png)

第 3 章 ■ 应用栏、弹出窗和导航

***图 3-2.** 在与它相关的应用栏按钮旁显示弹出窗* 首先，我使用 `UserControl` 模板在 `Flyouts` 项目文件夹中创建了 `AddItemFlyout.xaml` 文件。

然后，我遵循相同的基本方法，将内容布局在 `Popup` 中，如清单 3-11 所示。

***清单 3-11.*** AddItem 弹出窗的 XAML

```xaml
<UserControl
    x:Class="MetroGrocer.Flyouts.AddItemFlyout"
    mc:Ignorable="d"
    d:DesignHeight="265"
    d:DesignWidth="435">
    <Popup x:Name="AddItemPopup" IsLightDismissEnabled="True" Width="435" Height="265" >
        <StackPanel Background="Black">
            <Border Background="#85C54C" BorderThickness="4">
                <Grid Margin="10">
                    <Grid.RowDefinitions>
                        <RowDefinition/>
                        <RowDefinition/>
                        <RowDefinition/>
                        <RowDefinition/>
                    </Grid.RowDefinitions>
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="Auto"/>
                        <ColumnDefinition Width="300"/>
                    </Grid.ColumnDefinitions>
                    <TextBlock Text="Name:" Style="{StaticResource AddItemText}" />
                    <TextBlock Text="Quantity:" Grid.Row="1"
                               Style="{StaticResource AddItemText}" />
                    <TextBlock Text="Store:" Grid.Row="2"
                               Style="{StaticResource AddItemText}" />
                    <TextBox x:Name="ItemName" Grid.Column="1"
                             Style="{StaticResource AddItemTextBox}" />
                    <TextBox x:Name="ItemQuantity" Grid.Row="1" Grid.Column="1"
                             Style="{StaticResource AddItemTextBox}" />
                    <ComboBox x:Name="ItemStore" Grid.Column="1" Grid.Row="2"
                              Style="{StaticResource AddItemStore}"
                              ItemsSource="{Binding StoreList}"
                              DisplayMemberPath="" />
                    <StackPanel Orientation="Horizontal" Grid.Row="3"
                                HorizontalAlignment="Center"
                                Grid.ColumnSpan="2">
                        <Button Click="AddButtonClick">Add Item</Button>
                    </StackPanel>
                </Grid>
            </Border>
        </StackPanel>
    </Popup>
</UserControl>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 3 章 ■ 应用栏、弹出窗和导航

`Popup` 的布局与我在第 2 章中创建的 `ItemDetail` 页面的布局非常相似。可以将 `Frame` 控件（以及 `Page` 页面）嵌入到用于弹出窗的 `Popup` 中，但调整样式和更改代码隐藏行为所需的工作量往往使得直接复制元素更具吸引力。

对于简单的项目，我很乐意这样做，尽管我隐隐觉得日后某个时候我会重新审视这个项目，消除重复并正确地实现它。

#### 编写代码

我希望你关注的这个弹出窗的部分在于代码中，如清单 3-12 所示。

***清单 3-12.*** AddItemFlyout.xaml.cs 文件

```csharp
using System;
using MetroGrocer.Data;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;

namespace MetroGrocer.Flyouts {
    public sealed partial class AddItemFlyout : UserControl {
        public AddItemFlyout() {
            this.InitializeComponent();
        }
        public void Show(Page page, AppBar appbar, Button button) {
            AddItemPopup.IsOpen = true;
            FlyoutHelper.ShowRelativeToAppBar(AddItemPopup, page, appbar, button);
        }
        private void AddButtonClick(object sender, RoutedEventArgs e) {
            ((ViewModel)DataContext).GroceryList.Add(new GroceryItem {
                Name = ItemName.Text,
                Quantity = Int32.Parse(ItemQuantity.Text),
                Store = ItemStore.SelectedItem.ToString()
            });
            AddItemPopup.IsOpen = false;
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 3 章 ■ 应用栏、弹出窗和导航



#### 将弹出窗口添加到应用程序

我需要获取视图模型对象，以便向其中添加新项。有多种方法可以实现，但最简单的方法是读取 `DataContext` 属性的值，如清单所示。这里需要小心，因为我假设该属性的值就是我的 `ViewModel` 对象——该对象是在 `ListPage` 类的构造函数中（位于 `ListPage.xaml.cs` 文件中）设置的。正如我之前提到的，`DataContext` 属性是可继承的，这意味着为 `Page` 对象设置的对象可以从我的 `UserControl` 中检索到，但前提是布局层次结构中的中间控件没有被赋予其他对象作为其 `DataContext` 属性值。

一旦获得了 `ViewModel` 对象，向 `GroceryList` 集合中添加一个新的 `GroceryItem` 就很简单了。由于该集合是可观察的，添加操作将自动反映在应用程序的其他部分。

#### 将弹出窗口添加到应用程序

剩下的工作就是将我的新弹出窗口添加到 `ListPage` 布局和代码中，我采用的模式与前一个弹出窗口相同。清单 3-13 显示了在 XAML 中声明该弹出窗口的内容。

***清单 3-13.*** 在 XAML 中声明添加项弹出窗口

```xml
…
<flyouts:HomeZipCodeFlyout x:Name="HomeZipFlyout"/>
<flyouts:AddItemFlyout x:Name="AddItemFlyout"/>
…
```

清单 3-14 显示了在 `ListPage` 类的 `AppBarButtonClick` 方法中新增的代码，用于在单击添加项应用栏按钮时显示弹出窗口。

***清单 3-14.*** 响应应用栏按钮显示弹出窗口

```csharp
…
private void AppBarButtonClick(object sender, RoutedEventArgs e) {
    if (e.OriginalSource == AppBarDoneButton
        && viewModel.SelectedItemIndex > -1) {
        viewModel.GroceryList.RemoveAt(viewModel.SelectedItemIndex);
        viewModel.SelectedItemIndex = -1;
    } else if (e.OriginalSource == AppBarZipButton) {
        HomeZipFlyout.Show(this, this.BottomAppBar, (Button)e.OriginalSource);
    } else if (e.OriginalSource == AppBarAddButton) {
        AddItemFlyout.Show(this, this.BottomAppBar, (Button)e.OriginalSource);
    }
}
…
```

图 3-3 展示了弹出窗口的外观。与应用栏关联的弹出窗口控件采用“*轻触关闭*”样式，这意味着一次只会显示一个弹出窗口。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图 16](img/index-51_1.jpg)

第 3 章 ■ 应用栏、弹出窗口和导航

***图 3-3.*** 添加项弹出窗口

### 在 Metro 应用程序内导航

如果您的应用程序包含不同的功能区块，则需要提供一个导航栏，以便用户可以在这些区块之间轻松切换。提供一致导航的最简单方法是重构 Metro 应用程序，将各个功能区放在一个包装页面的 `Frame` 控件中。

#### 创建包装页面

我在 `Pages` 文件夹中创建了 `MainPage.xaml` 文件作为包装页面。清单 3-15 显示了这个文件的内容（我是使用“空白页”模板创建的）。

***清单 3-15.*** MainPage.xaml 文件

```xml
<Page
    x:Class="MetroGrocer.Pages.MainPage"
    mc:Ignorable="d">
    <Page.TopAppBar>
        <AppBar>
            <StackPanel Orientation="Horizontal" HorizontalAlignment="Center">
                <ToggleButton x:Name="ListViewButton"
                              Style="{StaticResource ToggleAppBarButtonStyle}"
                              AutomationProperties.Name="List View" IsChecked="True"
                              Content="&#xE14C;" Click="NavBarButtonPress"/>
                <ToggleButton x:Name="DetailViewButton"
                              Style="{StaticResource ToggleAppBarButtonStyle}"
                              AutomationProperties.Name="Detail View"
                              Content="&#xE1A3;" Click="NavBarButtonPress"/>
            </StackPanel>
        </AppBar>
    </Page.TopAppBar>

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 3 章 ■ 应用栏、弹出窗口和导航

    <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
        <Frame x:Name="MainFrame" />
    </Grid>
</Page>
```

要添加导航栏，我在 `Page.TopAppBar` 属性中声明一个 `AppBar` 控件。导航栏的机制与（底部）应用栏相同，但我使用了 `ToggleButton` 控件，因为我想显示应用程序所支持的两种视图中当前激活的是哪一个。



除了`NavBar`之外，`MainPage`的布局还包含一个`Frame`，我将用它来显示不同的应用程序视图。

**提示** 在 Windows 8 消费者预览版中，放置在应用栏上的`ToggleButton`控件没有内置样式。

为了达到本节中展示的效果，我使用了 Tim Heuer 定义的 `ToggleAppBarButtonStyle`，并将其添加到了 `GrocerResourceDictionary.xaml` 文件中。样式代码过长不便列出，但你可以访问 <http://timheuer.com/blog/archive/2012/03/19/creating-a-metro-style-toggle-button-for-appbar> 查看 Tim 的描述，或者在本随书源码下载中自行查看。

支持此布局的代码非常简单，如清单 3-16 所示。当任一 `ToggleButton` 控件被点击时，我通过导航到相应的 `Page` 并更改按钮的 `IsChecked` 属性来响应。我还在此类中创建了 `ViewModel` 对象，以确保整个应用程序中只有一个实例。该对象通过 `Frame.Navigate` 方法传递给各个页面。

***清单 3-16.*** MainPage.xaml.cs

```
using System;
using MetroGrocer.Data;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;
using Windows.UI.Xaml.Navigation;

namespace MetroGrocer.Pages {
    public sealed partial class MainPage : Page {
        private ViewModel viewModel;

        public MainPage() {
            this.InitializeComponent();
            viewModel = new ViewModel();
            // …test data removed for brevity
            this.DataContext = viewModel;
            MainFrame.Navigate(typeof(ListPage), viewModel);
        }

        protected override void OnNavigatedTo(NavigationEventArgs e) {
        }

        private void NavBarButtonPress(object sender, RoutedEventArgs e) {
            Boolean isListView = (ToggleButton)sender == ListViewButton;
            MainFrame.Navigate(isListView ? typeof(ListPage) : typeof(DetailPage), viewModel);
            ListViewButton.IsChecked = isListView;
            DetailViewButton.IsChecked = !isListView;
        }
    }
}
```

在构造函数中，我导航到了应用程序的默认视图，即我之前示例中一直在使用的 `ListPage`。

**提示** `ListPage` 已进行了重构，现在视图模型是从 `OnNavigatedTo` 方法的参数中获取的。这里不列出这些更改，因为它们非常简单，但你可以在随书源码下载中查看修改后的类，该源码可从 Apress.com 获取。

如清单 3-17 所示，我需要更新 `App.xaml.cs` 文件，将我的包装视图放入其中。

***清单 3-17.*** 将 MainPage 设为示例应用程序的默认页面

```
protected override void OnLaunched(LaunchActivatedEventArgs args) {
    if (args.PreviousExecutionState == ApplicationExecutionState.Terminated) {
        //TODO: Load state from previously suspended application
    }

    // Create a Frame to act navigation context and navigate to the first page
    var rootFrame = new Frame();
    rootFrame.Navigate(typeof(Pages.MainPage));

    // Place the frame in the current Window and ensure that it is active
    Window.Current.Content = rootFrame;
    Window.Current.Activate();
}
```

创建另一个视图

为了完成此示例，我需要向示例应用程序中添加另一个 `Page`。我在 `Pages` 项目文件夹中创建了一个名为 `DetailPage.xaml` 的占位文件，其布局如清单 3-18 所示。

***清单 3-18.*** DetailPage 布局

```
<Page
    x:Class="MetroGrocer.Pages.DetailPage"
    mc:Ignorable="d">

    <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
        <StackPanel VerticalAlignment="Center" HorizontalAlignment="Center">
            <TextBlock Style="{StaticResource HeaderTextStyle}" Text="Detail View"/>
        </StackPanel>
    </Grid>
</Page>
```

此页面不包含任何功能，它仅用于向你展示如何在 Metro 应用程序中处理导航。

测试导航


# 剩下的工作就是测试导航了。如果你启动示例应用并调出 `AppBar`，你会看到 `NavBar` 也会自动出现，如图 3-4 所示。

*图 3-4. 随页面特定的 AppBar 一同显示的（全局）NavBar*

这是一个很棒的特性：页面特定的 `AppBar` 与应用级别的导航控件无缝集成。你可以通过在包装页面中声明 `AppBar` 来为整个应用实现单个 `AppBar`。如果这样做，你需要负责根据需要向 `AppBar` 添加或移除按钮。

### 小结

在本章中，我演示了如何创建 `AppBar`、`NavBar` 和弹出菜单，它们共同构成了 Metro 用户体验的关键部分。实现这些交互对于让应用与更广泛的用户体验保持一致非常重要，我建议你花点时间确保你展示的控件始终与用户看到的内容和视图相关。在下一章中，我将介绍一些让你的应用能够集成到 Windows 中的特性：*磁贴*和*徽章*。

[www.it-ebooks.info](http://www.it-ebooks.info/)

# 第 4 章

## 布局与磁贴

在本章中，我将介绍两个让 Metro 应用能够融入 Windows 8 所呈现的更广泛用户体验的特性。第一个特性是 Metro 应用可以被*贴靠*和*填充*，从而让两个应用并排显示。我将展示当你的应用被置于其中一种布局时如何进行适配，以及当你的交互操作不符合布局约束时如何改变布局。

第二个特性是 Metro *磁贴*模型。磁贴是 Windows 8 取代“开始”菜单的核心。最简单的情况下，它们是用于启动应用的静态按钮，但稍加处理，它们就能向用户提供应用状态的宝贵快照，让用户无需运行应用本身就能一览概貌。在本章中，我将展示如何通过应用更新以及使用相关特性*徽章*来创建动态磁贴。表 4-1 提供了本章的摘要。

**注意** ■

如果你按照示例操作并使用从 Apress.com 下载的源代码，则需要*卸载*前一章中的示例 Metro 应用。在模拟器中右键单击“开始”菜单上的 `MetroGrocer` 磁贴，然后选择“卸载”。如果你运行的应用是从不同的项目路径安装的，Visual Studio 将报告错误。当你从一章进入下一章时，必须卸载旧应用。

*表 4-1. 章节摘要*

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 当应用被置于贴靠或填充布局时，适配其布局。 | 通过修改控件的布局来处理 `ViewStateChanged` 事件。 | 1, 2 |
| 使用 XAML 声明布局更改所需的适配。 | 使用 `VisualStateManager`。 | 3, 4 |
| 退出贴靠视图。 | 使用 `TryUnsnap` 方法。 | 5, 6 |
| 为应用创建动态磁贴。 | 修改 XML 模板的内容，并使用 `Windows.UI.Notifications` 命名空间中的类。 | 7, 8 |
| 更新方形磁贴和宽磁贴。 | 为两个模板准备更新并将它们合并。 | |
| 为磁贴应用徽章。 | 填充并应用 XML 徽章模板。 | 10, 11 |

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 4 章 ■ 布局与磁贴

### 支持 Metro 布局

到目前为止，我的应用一直假设它可以完全独占显示屏。但是，Metro 应用可以按数量排列，从而被*贴靠*或*填充*。贴靠的应用占据屏幕左侧或右侧的一个 320 像素宽的窄条。填充的应用与贴靠的应用并排显示，占据除那 320 像素窄条之外的整个屏幕。为了演示不同的布局，我向 `DetailPage.xaml` 文件添加了一些内容，如清单 4-1 所示。

*清单 4-1. 向 DetailPage.xaml 文件添加内容*

```
<Page
    x:Class="MetroGrocer.Pages.DetailPage"
    mc:Ignorable="d">
```

```xml
<Grid x:Name="GridLayout" Background="#71C524">
    <Grid.RowDefinitions>
        <RowDefinition/>
        <RowDefinition/>
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition/>
        <ColumnDefinition/>
    </Grid.ColumnDefinitions>
    <StackPanel x:Name="TopLeft" Background="#3E790A">
        <TextBlock x:Name="TopLeftText"
                   Style="{StaticResource DetailViewLabelStyle}"
                   Text="Top-Left"/>
    </StackPanel>
    <StackPanel x:Name="TopRight" Background="#70a524" Grid.Column="1" Grid.Row="0">
        <TextBlock x:Name="TopRightText"
                   Style="{StaticResource DetailViewLabelStyle}"
                   Text="Top-Right"/>
    </StackPanel>
    <StackPanel x:Name="BottomLeft" Background="#1E3905" Grid.Row="1">
        <TextBlock x:Name="BottomLeftText"
                   Style="{StaticResource DetailViewLabelStyle}" Text="Bottom-Left"/>
    </StackPanel>
    <StackPanel x:Name="BottomRight" Background="#45860B" Grid.Column="1"
                Grid.Row="1">
        <TextBlock x:Name="BottomRightText"
                   Style="{StaticResource DetailViewLabelStyle}"
                   Text="Bottom-Right"/>
    </StackPanel>
</Grid>
</Page>

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图像 18](img/index-57_1.png)

