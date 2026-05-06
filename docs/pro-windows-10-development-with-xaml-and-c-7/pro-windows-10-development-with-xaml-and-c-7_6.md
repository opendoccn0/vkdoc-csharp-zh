# XAML 控件详解

## 命名控件

另外，请注意在 XAML 中，两个`TextBox`控件通过`x:Name`属性被赋予了名称：

```
<TextBox x:Name="textBox1" />
<TextBox x:Name="textBox2" />
```

这样我们就可以在程序中对它们进行引用。也就是说，我们可以在代码中（例如事件处理程序中）引用它们，这将在下一节中看到。

#### 拼写检查

Windows 10 UWP XAML 支持系统驱动的拼写检查和自动完成功能，这些功能都是内置的，开箱即用。图 3-14 展示了拼写检查的工作效果。请注意拼写错误的单词下方的波浪线，以及用于更正、添加到词典或忽略的选项。

![A305665_2_En_3_Fig14_HTML.jpg](img/A305665_2_En_3_Fig14_HTML.jpg)

**图 3-14** 拼写检查

与 Windows 8.1 不同（在 Windows 8.1 中你必须显式指定要为文本框添加拼写检查），在 UWP 中，所有`TextBox`和`TextBlock`控件默认都启用了拼写检查。你只需在`TextBox`上设置以下属性即可获得自动完成功能：

```
IsTextPredictionEnabled="True"
```

`Job Title`文本框的完整 XAML 如下所示：

```
<TextBox Header="Job Title" IsTextPredictionEnabled="True" />
```

需要注意的是，在 Windows 10 UWP 中，文本预测在带有物理键盘的设备上不起作用。在使用移动设备时，文本预测将正常工作，并且会使用设备的内置词典。

如果希望在带有键盘的设备上使用文本预测，则应使用`AutoSuggestBox`。如果你想在桌面上使用相同的示例，则应使用以下 XAML：

```
<AutoSuggestBox Header="Job Title" QueryIcon="Find" />
```

请注意，这里有一些不同之处。首先，你可以使用查询图标。这不是必需的，但如果你查看图 3-14，会注意到`Job Title`文本框右侧的图标。这个图标有很多选项（如果你愿意，也可以留空），如果你让 Visual Studio 为你使用自动完成功能，就可以看到这些选项。

另一个区别是，该控件附加了三个不同的事件处理程序。以下代码填充了`Job Title`建议框：

```csharp
public sealed partial class MainPage : Page
{
    private List<string> jobs;
    public MainPage()
    {
        this.InitializeComponent();
        jobs = new List<string>() { "Engineer", "Software Engineer" };
    }
    private void JobTitle_TextChanged(AutoSuggestBox sender, AutoSuggestBoxTextChangedEventArgs args)
    {
        if (args.Reason == AutoSuggestionBoxTextChangeReason.UserInput)
        {
            sender.ItemsSource = jobs;
        }
    }
    private void JobTitle_QuerySubmitted(AutoSuggestBox sender, AutoSuggestBoxQuerySubmittedEventArgs args)
    {
        if(args.ChosenSuggestion != null)
        {
            // Do something with the text
            if(!jobs.Contains(args.ChosenSuggestion.ToString()))
            {
                jobs.Add(args.ChosenSuggestion.ToString());
            }
        }
    }
    private void JobTitle_SuggestionChosen(AutoSuggestBox sender, AutoSuggestBoxSuggestionChosenEventArgs args)
    {
        sender.Text = args.SelectedItem.ToString();
    }
}
```

`TextChanged`事件在用户在文本框中输入文本时触发。我们在此处设置自动建议的数据源。`QuerySubmitted`事件在用户实际提交文本框时调用。目前，除了将选中的文本添加到`jobs`列表（如果列表中尚不存在）之外，我们没有对选中的文本做任何其他操作。你还可以做许多其他事情，例如与词典进行比较或添加到自定义词典中。`SuggestionChosen`事件在用户选择下拉选项之一时触发。在此例中，我们将`AutoSuggestBox`上的文本设置为用户选择的内容。

## 标题和水印控件

在前面的示例中，我们使用了一个两列的`Grid`，并在文本框旁边创建了文本块，以创建一个数据输入表单。与 Windows 8.1 一样，Windows 10 UWP 应用允许我们为许多输入控件（包括`TextBox`、`PasswordBox`和`ComboBox`，所有这些都将在本章后面介绍）创建内联标题。

为了演示这一点，创建一个名为`Controls5a`的项目，并将以下行定义添加到`Grid`中。这个`Grid`与我们在`Controls5`中创建的`Grid`之间的主要区别在于，高度设置为`"Auto"`，并且不包含列定义。

要为控件创建标题，请将`Header`属性添加到标记中，如下面的示例代码所示：

```
<TextBox Header="First Name" />
```

要添加水印，请使用`PlaceHolderTextAttribute`，如下面的示例代码所示：

```
<TextBox PlaceholderText="Enter your name" />
```

页面的完整代码如下所示：

```
<Grid>
    <TextBox Header="First Name" PlaceholderText="Enter your first name" />
    <TextBox Header="Last Name" PlaceholderText="Enter your last name" />
</Grid>
```

当你运行该项目时，会得到如图 3-15 所示的结果。

![A305665_2_En_3_Fig15_HTML.jpg](img/A305665_2_En_3_Fig15_HTML.jpg)

**图 3-15**

## 密码框

#### PasswordBox 控件

`TextBox`控件的一个变体是`PasswordBox`，它允许你收集用户信息，这些信息会被“密码字符”（默认情况下是一个圆点 ●）屏蔽。为了演示这一点，创建一个名为`Controls5b`的新项目。将一个`PasswordBox`添加到`MainPage.xaml`中，并将问号替换为密码字符。同时，打开“显示”按钮，该按钮允许用户临时以明文形式查看密码。XAML 如下所示：

```
<PasswordBox PasswordChar="?" IsPasswordRevealButtonEnabled="True" />
```

输入条目前后的结果如图 3-16 所示。

![A305665_2_En_3_Fig16_HTML.jpg](img/A305665_2_En_3_Fig16_HTML.jpg)

**图 3-16** 等待输入的密码框（上）和已输入的密码框（下）

密码框右侧的“眼睛”是“显示”按钮。它允许用户看到正在输入的实际字符。这不是一个切换开关，因为只有在按下“显示”按钮时才会显示字符。

## 按钮和事件处理程序控件

创建一个名为`Controls6`的新项目。主页面是一个包含两个`TextBox`实例、一个`Button`和一个事件处理程序（用于响应按钮点击）的表单。在该事件处理程序中，我们可以获取两个`TextBox`实例中的值。结果将显示在一个文本块中。

有多种方法可以为点击事件添加事件处理程序。最简单的方法是输入`Click=`，然后按空格键，Visual Studio 会为你创建（并命名）一个事件处理程序，如图 3-17 所示。

![A305665_2_En_3_Fig17_HTML.jpg](img/A305665_2_En_3_Fig17_HTML.jpg)

**图 3-17** 事件处理程序

Visual Studio 为你创建的名称是`<objectName>_Click`，因此如果你的按钮被命名为`ShowName`，那么事件处理程序将是`ShowName_Click`，尽管你可以随意覆盖此名称。

Visual Studio 不仅为你设置了事件处理程序的名称，还在代码隐藏文件（例如`MainPage.xaml.cs`）中创建了事件处理程序的存根。

```csharp
private void ShowName_Click( object sender, RoutedEventArgs e )
{
}
```

你只需要填充逻辑即可。在此例中，我们将从`FirstName`和`LastName`文本框的`Text`属性中获取字符串值，将它们连接起来，然后放入`TextBlock Output`的`Text`属性中，如下所示：

```csharp
private void ShowName_Click( object sender, RoutedEventArgs e )
{
    string fn = FirstName.Text;
    string ln = LastName.Text;
    Output.Text = fn + " " + ln;
}
```

当然，你可以通过省略中间字符串变量来缩短代码：

```csharp
private void ShowName_Click( object sender, RoutedEventArgs e )
{
    Output.Text = FirstName.Text + " " + LastName.Text;
}
```

我们通常会展示较长的版本，因为它更容易看清正在发生的事情，并且在出现问题时更容易调试。

## HyperLinkButton 控件

`HyperLinkButton`控件看起来像一个`HyperLink`，但行为像一个按钮。也就是说，你可以为`HyperLinkButton`分配一个点击事件处理程序，该处理程序将在用户导航到`HyperLinkButton`所表示的 URL 之前被处理。`HyperLinkButton`通常与文本块内联使用。



### 创建一个名为 `Controls6a` 的新项目，并添加以下 XAML 来展示一个简单的 `HyperLinkButton` 的实际应用：

请注意，`HyperLinkButton` 包含一个事件处理程序。此方法像任何事件处理程序一样，在代码隐藏文件中实现。

```
private void HyperlinkButton_Click( object sender, RoutedEventArgs e )
{
Message.Text = "Hello Hyperlink!";
}
```

该代码将在超链接导航之前被调用，因此在这种情况下，消息 `"Hello Hyperlink!"` 会在我们导航到 URL 之前闪现。虽然你可以编写需要在导航到 URL 之前进行用户交互的代码，但更常见的做法是仅使用 `HyperLinkButton` 来导航到 URL。这让你在 XAML 应用程序中获得普通（HTML）超链接的外观。

## CheckBox、ToggleSwitch 和 RadioButton 控件

有许多控件可以帮助用户进行选择。其中两个最流行的允许用户从多个选项中进行选择的控件是 `CheckBox` 和 `RadioButton`。当用户在两个互斥的选项中进行选择时，`ToggleSwitch` 是 Windows 10 UWP 的首选控件。`Controls7` 展示了一个包含所有这三种控件的小型表单：

关于此表单，首先要注意的是，我们并没有在 `Grid` 中使用单元格来创建布局，而是将控件布局在了一个 `StackPanel` 中。两种方式都是有效的。

第一个 `StackPanel` 控件包含三个 `RadioButton` 控件。`RadioButton` 控件通过 `GroupName` 进行分组（组内的每个 `RadioButton` 都是互斥的）。我们将第三个按钮的 `IsChecked` 属性设置为 `true`——默认值为 `false`，并且在 `RadioButton` 组中，一次只有一个按钮的 `IsChecked` 值会被设置为 `true`。

第二个 `StackPanel` 包含三个 `CheckBox` 控件，它们不是互斥的；用户可以自由选择任意或所有音乐选项。

接下来，我们有一个 `ToggleSwitch`。你可以看到它有一个标题，并且在开启或关闭位置时显示相应的文本。

最后，我们有一个 `ToggleButton`，它看起来像一个按钮，但在选中和未选中状态之间切换，并且具有与选中或未选中状态相对应的事件。

运行程序，点击按钮和复选框来观察它们的行为，然后切换开关以查看文本和开关的变化，如图 3-18 所示。

![A305665_2_En_3_Fig18_HTML.jpg](img/A305665_2_En_3_Fig18_HTML.jpg)

图 3-18

单选按钮、复选框、切换开关和切换按钮

上述所有控件的唯一代码是用于点击切换按钮的事件处理程序，如下所示：

```
private void ToggleButton_Checked( object sender, RoutedEventArgs e )
{
Message.Text = "Button was toggled on!";
}
private void ToggleButton_Unchecked( object sender, RoutedEventArgs e )
{
Message.Text = "Button was toggled off!";
}
```

## ListBox、ListView 和 ComboBox 控件

Windows 10 UWP 继续支持 `ListBox` 控件，尽管它在很多方面已被 `ListView` 取代。它们的工作方式非常相似，都提供数据的滚动列表。`ListView` 更强大，更适合 Windows 8.1 应用商店应用程序。在最简单的形式中，它们的使用和外观是相同的，如 `Controls8` 所示：

```
ListBox Item 1
ListBox Item 2
ListBox Item 3
ListBox Item 4

ListView Item 1
ListView Item 2
ListView Item 3
ListView Item 4
```

在这种情况下，输出几乎相同，如图 3-19 所示。

![A305665_2_En_3_Fig19_HTML.jpg](img/A305665_2_En_3_Fig19_HTML.jpg)

图 3-19

`ListBox` 和 `ListView` 控件

`ComboBox` 与 `ListBox` 非常相似。它提供一个下拉列表，但你还可以分别通过 `PlaceHolderText` 和 `Header` 属性提供水印文本和标题，如 `Controls8a` 所示：

```
ComboxBox Item 1
ComboxBox Item 2
ComboxBox Item 3
ComboxBox Item 4
```



三个控件共同作用的结果如图 3-20 所示。

![A305665_2_En_3_Fig20_HTML.jpg](img/A305665_2_En_3_Fig20_HTML.jpg)

**图 3-20** `ListBox` 和 `ListView` 控件与 `ComboBox` 控件

通常，当空间有限且用户每次只需选择一个选项时，你会使用 `ComboBox`。当你希望一次性显示所有选项，并允许用户进行多项选择时，则会使用 `ListBox`（如果你确实要用它的话）。

## Image 控件

`Image` 控件用于显示（没错！）图像，通常是 `jpg` 或 `png` 文件。它最重要的属性是 `Source`，即图像本身的 URI。`Controls9` 展示了如何向页面添加两个 `Image` 控件：

结果如图 3-21 所示。

![A305665_2_En_3_Fig21_HTML.jpg](img/A305665_2_En_3_Fig21_HTML.jpg)

**图 3-21** 使用图像控件呈现的图像

要将图像添加到页面，请将两张图片复制到你的 `Assets` 文件夹中，点击“添加现有项”将其添加到项目，然后更新 `Image` 控件的 `Source` 属性中的名称。你可以使用本地系统中的任何图像，也可以使用本书附带的示例代码中的图像。

如果你的图像不适合 `Image` 控件为其描述的矩形区域，可以设置 `Stretch` 属性，该属性是一个枚举常量，如图 3-22 所示。

![A305665_2_En_3_Fig22_HTML.jpg](img/A305665_2_En_3_Fig22_HTML.jpg)

**图 3-22** `Stretch` 属性

每个常量的效果如图 3-23 所示。

![A305665_2_En_3_Fig23_HTML.jpg](img/A305665_2_En_3_Fig23_HTML.jpg)

**图 3-23** `Stretch` 设置的实际效果

#### Slider 控件

`Slider` 控件允许用户通过沿轨道滑动滑块控件，从一系列值中进行选择。在移动滑块时，实际值会自动显示在滑块上方，如图 3-24 所示。

![A305665_2_En_3_Fig24_HTML.jpg](img/A305665_2_En_3_Fig24_HTML.jpg)

**图 3-24** `Slider` 控件

创建滑块的代码如 `Controls10` 所示：

#### ProgressBar 控件

`ProgressBar` 控件用于指示进度，通常是在等待异步操作完成时使用。如果你知道任意时刻已完成的进度百分比，可以使用标准进度条，在向完成推进时设置其值。否则，你将需要使用不确定进度条。

`ProgressRing` 的工作方式与不确定的 `ProgressBar` 类似，但通常用于指示等待系统响应，而非程序进度。

创建进度条的代码如 `Controls11` 所示：

结果如图 3-25 所示。

![A305665_2_En_3_Fig25_HTML.jpg](img/A305665_2_En_3_Fig25_HTML.jpg)

**图 3-25** 进度条

## ToolTip 控件

工具提示会弹出并显示与某个元素关联的信息。当用户用鼠标悬停在元素上，或用手指点按并按住元素时，工具提示就会出现。`Controls12` 展示了向按钮添加 `ToolTip` 控件的代码：

工具提示如图 3-26 所示。

![A305665_2_En_3_Fig26_HTML.jpg](img/A305665_2_En_3_Fig26_HTML.jpg)

**图 3-26** 工具提示

## DatePicker 和 TimePicker 控件

Windows 10 UWP 允许你为基于 XAML 的应用程序添加日期和时间选择器。为此，请创建一个名为 `Controls13` 的新项目，并添加以下 XAML 来演示控件的核心功能：

这些控件如图 3-27 所示。

![A305665_2_En_3_Fig27_HTML.jpg](img/A305665_2_En_3_Fig27_HTML.jpg)

**图 3-27** `TimePicker` 和 `DatePicker` 控件

你可以在图 3-28 中看到 `TimePicker` 控件的实际运行效果。

![A305665_2_En_3_Fig28_HTML.jpg](img/A305665_2_En_3_Fig28_HTML.jpg)

**图 3-28**



### 使用 `TimePicker` 控件

## 浮出控件

自 Windows 8 起，HTML/JavaScript 开发者便可使用浮出控件。Windows 8.1 为 XAML 开发者新增了浮出控件。浮出控件是一种 UI 元素，它会覆盖在当前 UI 之上，用于向用户提供附加信息或提供确认操作的机制。

浮出控件附加在其他控件上，并在响应操作时显示。例如，附加到按钮上的浮出控件会在点击按钮时显示。浮出控件本身也是容器控件，可以通过面板容纳任意数量的其他控件。

为了展示不同类型的浮出控件，请创建一个名为 `Controls14` 的新项目。为准备不同的示例，添加以下列定义：

### 基本浮出控件

要了解如何添加浮出控件，请将以下 XAML 添加到 `Grid` 中，运行程序，您将看到如图 3-29 所示的结果（点击按钮后）。

![A305665_2_En_3_Fig29_HTML.jpg](img/A305665_2_En_3_Fig29_HTML.jpg)

**图 3-29** 附加到按钮上的浮出控件

```
这是一条浮出消息
这是一个浮出按钮
```

### 菜单浮出控件

菜单浮出控件允许构建在需要之前保持隐藏的菜单。将以下 XAML 添加到 `Controls14` 中并运行程序，即可得到如图 3-30 所示的结果。

![A305665_2_En_3_Fig30_HTML.jpg](img/A305665_2_En_3_Fig30_HTML.jpg)

**图 3-30** 包含常规菜单项和切换菜单项的菜单浮出控件

## 理解依赖属性

依赖属性就像大城市街道下铺设的电线和管道。你可以忽略它们，甚至对它们的存在浑然不觉，但它们却让一切魔法发生；当出现问题时，你会突然发现自己需要了解它们的工作原理。

在开始探索依赖属性之前，让我们先回顾一下属性本身。为此，我们回到 C++ 的早期黑暗时代，那时类中可用的只有方法和成员变量（字段）。

### 数据隐藏

在那个黑暗时代，我们希望在字段中存储值，但又不想让客户端（使用我们值的方法）直接访问这些字段（至少，我们可能以后会改变数据的存储方式）。因此，我们使用了 `accessor` 方法。

`accessor` 方法具有方法语义（使用括号），因此数据隐藏显得明确而丑陋。最终代码看起来像这样：

```
int theAge = myObject.GetAge();
```

而当你想要的是以下代码时，这看起来完全不对劲：

```
int theAge = myObject.age;
```

于是属性应运而生。属性有一个绝妙的特性：对使用者来说它看起来像字段，但对实现者来说它却像方法。现在，你可以更改属性的“后备”方式，而不会破坏使用该属性的代码。

```
private int _age;
public int Age { get { return _age; } set { _age = value; } }
```

`Age` 是属性；`_age` 是后备变量。使用者现在可以这样写：

```
int theAge = myObject.Age;
```

`Age` 是一个属性，因此你可以在 getter 中放入任何内容，包括访问数据库或计算年龄。

如果你的属性 getter 和 setter 仅返回和设置值（即没有额外逻辑），你可以使用自动属性来节省输入。我们之前看到的私有字段和公共属性可以用这一行代码编写：

```
public int Age { get; set; }
```

编译器会将这一行语句转换为一个私有后备变量的声明和一个 `public` 属性，其 get 返回该后备变量，set 设置该变量。

#### 依赖属性

依赖属性是对 CLR 和 C# 的扩展，之所以创建它，是因为普通属性无法提供我们所需的功能：支持数据绑定以及情节提要和动画的声明性语法。

Windows 10 元素公开的大多数属性都是依赖属性，而您一直在使用这些属性却没有意识到。这是可能的，因为依赖属性被设计成看起来和用起来都像传统的 C# 属性。

简而言之，我们需要的是一个能够根据多个来源的输入在运行时确定属性值的系统。依赖属性的值基于以下输入计算：

- 用户偏好
- 数据绑定
- 动画和情节提要
- 模板和样式
- 继承

`dependency` 属性系统的一个关键价值在于能够构建这样的属性：每当属性值发生变化时，它会自动通知任何已注册的感兴趣方。这种对观察者模式¹的免费、无痛且自动的实现非常强大，极大地减轻了客户端程序员的负担（事实上，数据绑定系统就依赖于它！）。

通常，除非您要创建自定义控件（这超出了本书的范围），否则无需创建依赖属性。

首先要知道的是，为了支持依赖属性，定义该属性的对象（您的自定义控件）必须继承自 `DependencyObject`。实际上，您在 XAML 和 C# 的 Windows 应用商店应用中使用的几乎所有类型都是 `DependencyObject` 的子类。

然后，您可以像这样声明您的属性：

```
public bool Valuable
{
    get { return (bool) GetValue( ValuableProperty ); }
    set { SetValue( ValuableProperty, value ); }
}
```

这是一个相当标准的 `get` 和 `set`，不同之处在于您使用 `GetValue` 和 `SetValue` 来访问后备变量，以获取和设置名为 `ValuableProperty` 的依赖属性的值（这是一种惯用写法：CLR 属性名加上单词 Property 等于依赖属性的名称，因此 `Valuable` 加 `Property` 等于 `ValuableProperty`）。

依赖属性本身的声明则有点奇怪：

```
public static readonly DependencyProperty ValuableProperty =
    DependencyProperty.Register(
        "Valuable",
        typeof( bool ),
        typeof( MyCustomControl ),
        new PropertyMetadata( new PropertyChangedCallback(
            MyCustomControl.OnValuablePropertyChanged ) ) );
```

让我们分解一下。第一行将对象（实际上是对依赖属性的引用）声明为 `public`。它必须是静态且只读的，其类型为 `DependencyProperty`，名称（标识符）为 `ValuableProperty`。

我们将该引用设置为通过调用 `DependencyProperty` 类上的静态 `Register` 方法返回的值。`Register` 接受四个参数：

- 依赖属性包装器的名称
- 正在注册的依赖 `property` 的类型
- 注册该属性的对象的类型
- `Callback`

`Callback` 的类型为 `PropertyMetaData`。可以想象，`DependencyProperty` 有各种元数据。然而，在 Windows 10 UWP 中，目前只有一个：`Callback`。

`PropertyMetaData` 的构造函数接受一个 `PropertyChangedCallback` 类型的对象，每当依赖属性的有效属性值发生变化时，就会调用该对象。我们向它传递一个对要调用的方法的引用（这相当于一个 `Callback`）。

所有这些的最终结果是，我们向外界呈现一个 CLR 属性（`Valuable`），该属性实际上由一个 `DependencyProperty` 支持，每当属性的有效值发生变化时，该属性都会回调到 `OnValuablePropertyChanged` 方法。

`Callback` 方法将接受两个参数：

- 一个 `DependencyObject` 控件（控件）
- 一个 `DependencyPropertyChangedEventArgs` 类型的对象



