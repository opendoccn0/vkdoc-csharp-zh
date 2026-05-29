# 1. 什么是 XAML？

本章是扩展应用程序标记语言（XAML）的“速成课程”。如果你有使用基于 XAML 的技术编写应用程序的经验，可以随意浏览本章，挑选你感兴趣的部分。如果你没有编写基于 XAML 的应用程序的经验，那么本章是阅读本书其余部分的前提。

## Windows 用户界面设计简史

在 XAML 被引入开发社区之前，Windows 桌面应用程序主要使用 WinForms 技术创建。WinForms 的设计范式类似于旧式的 Visual Basic 6 风格图形用户界面（GUI）。你在所见即所得（WYSIWYG）的界面中工作，可以将控件从工具箱拖放到窗口上。

Visual Studio 将设计器中的用户界面序列化为 C# 代码，其中包含所有用户界面控件的对象声明，以及属性值和表示用户界面所需的其他细节。这意味着，如果你在一个由设计师和开发人员组成的团队环境中工作，两个群体之间的协作会很困难。如果设计师想要为用户界面应用一个通用主题，他们通常会创建位图模型，并将模型分割成更小的位图，用于表单上的每个控件。然后，这些位图需要作为某个属性（例如背景）应用到每个控件上。这个过程繁琐且效率低下。基于位图的设计扩展性不佳，调整表单上控件的大小会导致相关位图也调整大小，这通常会导致图像质量下降。这时，XAML 应运而生。

## 扩展应用程序标记语言

XAML（发音为“zammle”）基于可扩展标记语言（XML），用于设计用户界面布局。XAML 被称为声明式语言。它几乎总是与另一种称为命令式语言的编程语言结合使用，例如 C#、VB.NET、C++ 等。

本书涵盖的基于 XAML 的技术包括：

*   Windows Presentation Foundation (WPF)：XAML + C# + WPF 程序集

*   Windows 8.1/Windows Store 开发：XAML + C# + Windows Store 程序集

*   Windows Phone 8.1：XAML + C# + Windows Phone 程序集

这些技术中的每一种都将 XAML 与另一种 .NET 编程语言（如 C# 或 VB.NET）结合使用，来创建桌面、平板和移动应用程序，这些应用程序具有令人惊叹且独特的用户界面，以及优雅直观的用户体验设计，这在 .NET 3.0 引入 XAML 和 WPF 之前几乎是不可能实现的。

由于 XAML 是一种基于 XML 的声明式标记语言，它为基于 Windows 的用户界面（UI）开发增加了一种全新的范式。XAML 是冗长的，因此易于人类阅读。当你需要手动编辑 XAML 时，这很有帮助。此外，XAML 的 XML 基础使其成为一种易于创建所见即所得（WYSIWYG）编辑器的语言。

我知道，我知道——现在你可能在想：“XML 可能易于阅读，但我的应用程序性能怎么办？XML 太冗长了！” 这是事实。XML 在解析时可能会导致性能问题；然而，XAML 解析器会将你的 XAML 编译成一种称为二进制应用程序标记语言（BAML）的二进制格式，该格式在应用程序执行期间使用。BAML 极大地减小了 XAML 代码的大小，这有助于消除与传统 XML 解析相关的性能问题。BAML 也被标记化，以便 BAML 代码中的重复引用可以被更小的标记替换。这反过来使 BAML 代码更小，从而在应用程序执行期间更快。

### 用户界面关注点分离

这种新的用户界面设计范式的一大优点是它为开发人员和设计师之间提供的协同作用。与过去的技术不同，XAML 包含代码隐藏关联，尽管这不是必需的。与 WinForms 相比，XAML 不要求设计者创建用户界面的 C# 表示。XAML 被设计为定义用户界面外观和感觉所需的一切。XAML 的这一方面，以及重要的新特性，如数据绑定、路由事件和附加属性（我们将在本书中讨论），使得基于 XAML 的应用程序能够利用用户界面设计模式，从而允许用户界面设计（XAML）和表示层逻辑（C#）完全分离。

本书将重点介绍模型-视图-视图模型（MVVM）设计模式，该模式将在后续章节中深入介绍。还有其他设计模式可以与基于 XAML 的用户界面一起使用，允许你将用户界面设计与表示层逻辑分离，你绝对应该研究其中一些。表 1-1 提供了另外两个你应该探索的优秀设计模式的参考。

表 1-1. 用户界面设计模式参考

| 设计模式名称 | 参考网址 |
| --- | --- |
| 模型-视图-控制器 (MVC) | [`https://msdn.microsoft.com/en-us/library/ff649643.aspx`](https://msdn.microsoft.com/en-us/library/ff649643.aspx) |
| 模型-视图-展示器 (MVP) | [`https://msdn.microsoft.com/en-us/magazine/cc188690.aspx`](https://msdn.microsoft.com/en-us/magazine/cc188690.aspx) |

### 声明式编程 vs. 命令式编程

在声明式编程中，源代码的编写方式旨在表达代码的期望结果，而很少或根本不强调实际实现。这使得框架能够处理声明式源代码的解析，并承担实例化对象以及设置这些对象属性所需的“繁重工作”，这些对象在 XAML 元素中定义。

命令式编程与声明式编程相反。如果可以将声明式编程视为声明期望的结果是什么，那么命令式编程则可以看作是编写代表如何实现期望结果的指令代码行。

声明式语言与命令式语言协同工作的一个绝佳示例是 XAML 和 C#。无论你是使用 WPF 开发智能客户端桌面应用程序、为 Microsoft Surface Pro 等平板电脑开发 Windows Store 应用，还是使用 Windows Phone 开发移动应用程序，这些应用程序都可以使用 XAML 和 C# 的混合方式进行开发。

**注意**

对于命令式 .NET 语言，你并不局限于 C#。根据目标平台，你可以使用 C#、VB.NET，甚至 F#。互联网搜索结果显示，在使用 WPF、Windows Store 应用和 Windows Phone 8 时，C# 通常是首选语言，因此本书中的代码示例将全部使用该语言。

让我们首先看看用于定义 WPF `Window` 的声明式 XAML 标记。清单 1-1 展示了一个基本的 WPF `Window`，其中包含一个网格和一个按钮控件，它们是用 XAML 以声明方式编写的。

**清单 1-1.** 用 XAML 编写的声明式源代码

```
<Window x:Class="WpfApplication1.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Height="350" Width="525">
    <Grid>
        <Button Name="btnOK">
            <TextBlock Name="ButtonText" FontSize="100">
                Click Me!
            </TextBlock>
        </Button>
    </Grid>
</Window>
```

如果你没有 XAML 经验，不必担心语法。相反，请注意声明式编程的各个方面。你看到的是一个看起来像 XML 的文件，其中包含一个名为 `Window` 的根元素。XAML 中的元素与一个类相关联，解析器将在运行时创建该指定类型的实例。这些元素的属性直接链接到元素所代表对象的属性。

该元素既有属性也有嵌套元素。嵌套元素也可以用作父元素实例的属性值。例如，注意有一个 `Grid` 元素，在 `Grid` 元素的开始和结束标签内，有一个 `Button` 元素。与其他元素类似，`Button` 元素有一个嵌套的 `TextBlock` 元素。在这种情况下，`TextBlock` 元素代表一个 `TextBlock` 类型的实例，该实例被分配给 `Button` 元素对象实例的 `Content` 属性。

也许一个示例有助于解释 XAML 中定义的元素及其属性和嵌套元素如何与对象实例和属性值相关联。正如清单 1-1 使用声明式编程展示了 WPF 窗口的 XAML 定义，清单 1-2 包含了用 C# 以命令式方式构建一个 WPF 窗口的代码，该窗口与清单 1-1 中声明式创建的窗口完全相同。

**清单 1-2.** 使用 C# 编写的命令式源代码创建 WPF 窗口

```
# 使用代码隐藏还是不用？

XAML 在用户界面设计与表示层逻辑之间实现了关注点分离，这使得你可以设计出松散耦合、易于单元测试的应用程序。自 XAML 问世以来，这类应用的创建变得容易得多。设计师可以使用 Visual Studio 或 Expression Blend 等设计工具开发用户界面并生成 XAML，而程序员则可以同时用 C# 构建表示层逻辑，以响应用户交互，并根据领域逻辑或外部系统的请求更新用户界面。

XAML 文件拥有代码隐藏文件，其工作方式与 WinForms 和 WebForms 的代码隐藏文件几乎完全相同。不同之处在于，无需在代码隐藏文件中添加任何代码即可创建用户界面。事实上，许多 MVVM 纯粹主义者会建议你永远不要在基于 XAML 的项目的代码隐藏文件中编写代码。其主要原因是为了在用户界面设计与表示层逻辑之间实现彻底的关注点分离。例如，在 WinForms 应用程序中，你可以在窗体的代码隐藏文件中指定 `Button` 的点击事件处理程序。这会将表示层逻辑与用户界面紧密耦合。这类依赖关系会导致表示层逻辑难以进行单元测试。同时，在不重新实现事件处理程序的情况下，在不同用户界面平台之间切换也会变得更加困难。虽然你可以在 XAML 中做同样的事情，但还有更好的选择来将用户界面关注点与表示层逻辑分离开来。

一种选择是完全绕过代码隐藏，使用数据绑定将 `Button` 的 `Command` 属性绑定到独立类中的 `ICommand` 实现。这些数据绑定技术可以 100% 在 XAML 中以声明方式表达，这意味着你不受特定代码隐藏文件的约束。这让你可以编写可重用的视图模型，处理所有表示层用户交互逻辑，并且它们也易于进行单元测试。现在，这引出了我们对 MVVM 设计模式的讨论。

# MVVM 设计模式

MVVM 设计模式基于 Presentation Model 设计模式。John Gossman 专门为 XAML 和 WPF 创建了它。MVVM 模式允许你通过添加一个抽象层，将领域模型的业务逻辑（模型）与用户界面（视图）分离开来。该抽象层封装了用户界面所需的所有逻辑，并处理用户对模型执行操作或检索数据的请求。使用 MVVM 时，视图由 XAML 表示。视图直接依赖于视图模型；然而，视图模型对视图是未知的。你不应在视图模型中包含任何用户界面元素或与视图相关的其他依赖项。视图模型的公共接口应定义良好。对视图模型公共接口的任何更改都可能导致视图的更改。视图模型将与应用程序服务层协作，以修改或从模型中检索数据。模型或领域模型应仅包含与当前业务领域相关的代码。重要的是，不允许视图或视图模型中的任何用户界面相关代码潜入领域模型。领域模型应与任何不涉及业务领域的代码隔离。请参见图 1-1，该图展示了 MVVM 设计模式不同部分之间的通信。

![A978-1-4302-6775-1_1_Fig1_HTML.gif](img/A978-1-4302-6775-1_1_Fig1_HTML.gif)

图 1-1. 使用 MVVM 设计模式时的通信流程

如你所见，视图将以声明方式创建视图模型的实例。视图模型的属性将通过数据绑定绑定到视图中声明的控件。数据绑定将允许自动更新视图控件的显示值，并将与用户交互相关的用户界面控件事件和命令绑定到视图模型的方法和属性。视图模型将响应用户交互事件，与模型进行交互。视图模型将与模型通信以进行更改并报告模型的更新。这实现了应用程序的用户界面、表示层逻辑和领域模型的完全分离。

## WPF 中的基本 MVVM 实现

在本节中，你将看到如何使用 WPF 和 C# 创建一个最基本的 MVVM 实现。此示例将说明 MVVM 设计模式的关键概念。视图将表示为一个 WPF `Window`。视图模型将包含属性，这些属性通过数据绑定提供要在视图中显示的数据。请注意，不需要代码隐藏；只需要 XAML、视图模型和一个表示名为 `PersonModel` 的类的模型。请记住，这是 MVVM 的一个基本示例，因此如果你不理解示例中的所有内容，也不必担心。本书后续将有更多示例和解释。清单 1-3 显示了 WPF 应用程序的标记。

清单 1-3. App.xaml 的 XAML

```xml
<Application x:Class="BasicMVVMWPF.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    StartupUri="MainWindow.xaml">
    <Application.Resources>
    </Application.Resources>
</Application>
```

如你所见，C# 代码是命令式的，这意味着应用程序以代码行的形式表达，每一行都说明了控件实例是如何创建的。它还展示了为了实现与清单 1-1 中相同的 WPF `Window` 布局，需要设置哪些属性以及设置属性值的顺序。

让我们将其与清单 1-1 中的 XAML 进行比较。XAML `Window` 定义的声明式风格不需要你实例化任何控件实例。相反，你将所需的控件表达为 XML 元素。此外，`Button` 元素包含一个类型为 `TextBlock` 的嵌套元素，而该嵌套元素又包含一个要显示为按钮文本的嵌套字符串值。这就是我们所说的声明式代码描述了窗口中应该出现什么，而无需任何实现细节（如对象创建）的含义。XAML 解析器负责创建所需的对象实例（`Window`、`Grid`、`Button` 和 `TextBlock`）。XAML 解析器还会评估嵌套元素，然后决定嵌套对象将填充哪个属性。

如你所见，声明式 XAML 与其他 .NET 编程语言非常不同。然而，看到解析器在程序执行构建 WPF `Window` 输出时，对创建/转换的对象和属性值做出基于条件的复杂决策，这相当令人印象深刻。“智能”的 XAML 解析结合强大的 C# 表示层逻辑（代码后置事件处理程序和视图模型），再加上领域逻辑和基础设施代码，解释了为什么 XAML 和 C# 是你将在本书中用于构建稳固、健壮、松散耦合且高度可测试的业务线应用程序时常用的设计组合。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Data;
using System.Windows.Documents;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Navigation;
using System.Windows.Shapes;

namespace WpfApplication1
{
    //等同于 MainWindow 元素
    public class CSMainWindow : Window
    {
        private Grid _ContentGrid;
        private Button _BtnClickOk;
        private TextBlock _ButtonText;

        public CSMainWindow()
        {
            //设置窗口属性
            SetValue(TitleProperty, "CSMainWindow");
            this.Height = 350;
            this.Width = 525;

            //实例化窗口中的每个对象（元素）
            _ButtonText = new TextBlock();
            _ButtonText.Text = "Click Me!";
            _ButtonText.FontSize = 100.0;

            _BtnClickOk = new Button();
            _BtnClickOk.Content = _ButtonText;

            _ContentGrid = new Grid();
            _ContentGrid.Children.Add(_BtnClickOk);

            this.Content = _ContentGrid;
        }
    }
}
```

如你所见，`Application` 类可以保存应用程序级别的资源，例如样式和模板。在此示例中，`Application` 类的主要目的是提供应用程序的主启动对象，该对象在 `StartupUri` 属性中指定。接下来是清单 1-4，你将看到 `MainWindow.xaml` 文件的定义，它代表了视图。

清单 1-4. `MainWindow.xaml` 的 XAML（视图）

```xml
<Window
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    x:Class="BasicMVVMWPF.MainWindow">
```

```xml
<Window
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:vm="clr-namespace:BasicMVVMWPF.ViewModel"
    mc:Ignorable="d"
    x:Class="BasicMVVMWPF.MainWindow"
    Title="MainWindow" Height="350" Width="525">
    <Window.Resources>
        <vm:MainWindowViewModel x:Key="viewModel" />
    </Window.Resources>
    <Grid>
        <Grid.RowDefinitions>
            <!--标题行-->
            <RowDefinition />
            <!--内容行-->
            <RowDefinition />
            <!--页脚行-->
            <RowDefinition />
        </Grid.RowDefinitions>
        <TextBox x:Name="txtInstructions"
                 Text="这是应用程序的视图。" FontSize="20" Grid.Row="0" />
        <Grid DataContext="{StaticResource ResourceKey=viewModel}" Height="236" VerticalAlignment="Top" Grid.RowSpan="3" Margin="0,54,0,0">
            <Grid.RowDefinitions>
                <RowDefinition Height="44*" />
                <RowDefinition Height="34*" />
                <RowDefinition Height="40*" />
                <RowDefinition Height="39*" />
                <RowDefinition Height="40*" />
                <RowDefinition Height="39*" />
            </Grid.RowDefinitions>
            <TextBlock x:Name="txtFullNameDescription" Text="下方字段表示人员的全名"
                FontSize="20" Grid.Row="0" />
            <TextBlock x:Name="txtPersonFullName" Text="{Binding FullName}"
                FontSize="20" Grid.Row="1" />
            <TextBlock x:Name="txtFirstNameDescription" Text="下方字段表示人员的名字"
                FontSize="20" Grid.Row="2" />
            <TextBox x:Name="txtFirstName"
                Text="{Binding FirstName}" FontSize="20" Grid.Row="3"  />
            <TextBlock x:Name="txtLastNameDescription" Text="下方字段表示人员的姓氏"
                FontSize="20" Grid.Row="4" />
            <TextBox x:Name="txtLastName"
                Text="{Binding LastName}" FontSize="20" Grid.Row="5" />
        </Grid>
    </Grid>
</Window>
```

这里有一个 WPF 窗口，其中包含两个 `Grid` 对象，用于控制 `TextBox` 和 `TextBlock` 元素的布局。你添加了一个新的 XML 命名空间（`xmlns:vm`），并且没有引用统一资源标识符（URI），而是引用了视图模型的命名空间。现在，你可以在 XAML 中访问该命名空间下定义的任何类。在 `Window.Resources` 元素中，你为视图模型添加了一个资源，并为该资源指定了键值 `viewModel`，以便在 XAML 中访问该资源。你将 `DataContext` 属性设置为 `viewModel` 资源。现在，当你在 `Grid` 中的其他控件上使用数据绑定时，绑定将引用视图模型上同名的属性。现在，请查看清单 1-5，这是模型类的源代码。

清单 1-5. `PersonModel.cs`（模型）的 C# 源代码

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace BasicMVVMWPF
{
    public class PersonModel : INotifyPropertyChanged
    {
        private string _FirstName;
        private string _LastName;
        public string FirstName
        {
            get { return _FirstName; }
            set
            {
                _FirstName = value;
                OnPropertyChanged("FirstName");
            }
        }
        public string LastName
        {
            get { return _LastName; }
            set
            {
                _LastName = value;
                OnPropertyChanged("LastName");
            }
        }
        public event PropertyChangedEventHandler PropertyChanged;
        public void OnPropertyChanged(string propertyName)
        {
            if (PropertyChanged != null)
                PropertyChanged(this, new PropertyChangedEventArgs(propertyName));
        }
    }
}
```

如你所见，模型很简单。它代表一个 `Person` 实体。公开了两个属性：`FirstName` 和 `LastName`。该类实现了 `INotifyPropertyChanged` 接口，该接口允许模型向视图模型发出任何属性更改的警报。最后，清单 1-6 显示了视图模型类的源代码。

清单 1-6. `MainWindowViewModel.cs`（视图模型）的 C# 代码

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace BasicMVVMWPF
{
    public class MainWindowViewModel : INotifyPropertyChanged
    {
        private PersonModel _Model;
        private string _FullName;
        public MainWindowViewModel()
        {
            _Model = new PersonModel
            {
                FirstName = "Buddy",
                LastName = "James"
            };
            this.FullName = string.Format("{0} {1}", _Model.FirstName, _Model.LastName);
        }
        public string FirstName
        {
            get { return _Model.FirstName; }
            set
            {
                _Model.FirstName = value;
                this.FullName = string.Format("{0} {1}", _Model.FirstName, _Model.LastName);
                OnPropertyChanged("FirstName");
            }
        }
        public string LastName
        {
            get { return _Model.LastName; }
            set
            {
                _Model.LastName = value;
                this.FullName = string.Format("{0} {1}", _Model.FirstName, _Model.LastName);
                OnPropertyChanged("LastName");
            }
        }
        public string FullName
        {
            get { return _FullName; }
            set
            {
                _FullName = value;
                OnPropertyChanged("FullName");
            }
        }
        public event PropertyChangedEventHandler PropertyChanged;
        public void OnPropertyChanged(string propertyName)
        {
            if (PropertyChanged != null)
                PropertyChanged(this, new PropertyChangedEventArgs(propertyName));
        }
    }
}
```

视图模型的源代码应用了与模型相同的技术。你实现了 `INotifyPropertyChanged` 接口，以便在属性发生更改时（通过数据绑定）向视图发出警报。你还包含了一个名为 `FullName` 的新属性，当名字或姓氏的值发生变化时，该属性将返回全名。名字和姓氏在视图中表示为 `TextBox` 控件，因此它们的值可以更改。`FullName` 属性由 `TextBlock` 表示，这意味着用户无法修改该值。然而，由于与视图模型的数据绑定，当你修改名字或姓氏的 `TextBox` 时，你可以立即看到 `FullName TextBlock` 的 `Text` 属性发生变化。

## 总结

在本章中，你了解了 XAML 语言。我们讨论了声明式编程和命令式编程之间的区别，以及如何使用 XAML 和 C# 使两者协同工作。我们涉及了数据绑定和 MVVM 设计模式，该模式允许你使用视图模型抽象来分离用户界面定义（视图）、用户交互逻辑（视图模型）和领域业务逻辑（模型）。

在下一章中，你将了解一些设计模式和其他设计技术，你将使用这些技术来创建一个可以在 WPF、Windows Store 和 Windows Phone 之间共享代码的业务线应用程序。