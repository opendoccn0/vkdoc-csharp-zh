# 第 4 章 ■ 布局与磁贴

该布局创建了一个简单的彩色网格。您可以在图 4-1 的填充视图和 snapped 视图中看到此布局。另一个应用程序是一个简单的占位符，用于报告其布局，您可以从 Apress.com 的源代码下载中找到它。

***图 4-1.*** 在填充视图和 snapped 视图中显示的示例应用程序

**注意** ■ 应用程序只能在横屏视图下进行 snapped 操作，并且 Windows 8 Consumer Preview 仅在显示器的水平分辨率达到 1366 像素或更高时才支持 snapped。如果您想体验 snapped 功能，必须确保在模拟器中选择了正确的方向和分辨率。

为给 snapped 应用程序腾出 320 像素的空间，并不会对大多数应用程序造成太大干扰。问题出现在您的应用程序从填充视图切换到 snapped 视图时（如图右侧所示）。显然，应用程序需要适应新布局，在接下来的章节中，我将向您展示可用于实现这一点的不同机制。

**提**  
■ **示** 您可以通过按 Win+.（Windows 键和句点键）来切换应用程序的不同布局。

每次按下这些键，应用程序都会循环进入一个新布局。

#### 在代码中响应布局变化

布局系统的核心是 `Windows.UI.ViewManagement.ApplicationView` 类触发的 `ViewStateChanged` 事件。通过处理该事件，您可以通过重新配置应用程序来响应布局变化。清单 4-2 展示了 `DetailView` 页面的代码，并添加了处理该事件的代码。

***清单 4-2.*** 在 DetailView 代码隐藏类中控制布局

```csharp
using Windows.UI.ViewManagement;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;

namespace MetroGrocer.Pages {
    public sealed partial class DetailPage : Page {
        public DetailPage() {
            this.InitializeComponent();
            ApplicationView.GetForCurrentView().ViewStateChanged
                += (sender, args) => {
                    HandleViewStateChange(args.ViewState);
                };
        }

        private void HandleViewStateChange(ApplicationViewState viewState) {
            if (viewState == ApplicationViewState.Snapped) {
                GridLayout.ColumnDefinitions[0].Width
                    = GridLengthHelper.FromPixels(0);
            } else {
                GridLayout.ColumnDefinitions[0].Width
                    = GridLengthHelper.FromValueAndType(1, GridUnitType.Star);
            }
        }
    }
}
```

该事件的处理程序接收一个 `ApplicationViewStateChangedEventArgs` 对象，其 `ViewState` 属性返回 `ApplicationViewState` 枚举中的一个值，用于描述当前布局。该枚举的值为 `Snapped`、`Filled`、`FullScreenPortrait` 和 `FullScreenLandscape`；后两个值允许您在应用程序全屏显示时区分横屏和竖屏模式。

`HandleViewStateChange` 方法查看布局类型并进行适配。如果应用程序以 snapped 视图显示，则将网格中第一列的宽度设置为零。当应用程序恢复到全屏布局时，应用程序状态不会自动重置，因此您还必须定义代码来处理其他事件状态；在本例中，对于除 snapped 之外的任何其他布局，我会重置列的宽度。（操作列的语法有些别扭，但您明白意思就行。）您可以在图 4-2 中看到 snapped 视图中的变化。

***图 4-2.*** 适应 snapped 视图的限制

我没有将所有内容都挤进一个小窗口，而是仅显示了应用程序的部分内容。显示简化功能是应对 snapped 应用程序可访问的相对较小屏幕空间的最合理方式。您会惊讶于这个空间能容纳多少内容，但它毕竟无法与全屏访问相提并论。

**提示** 作为调整当前布局的替代方案，您可以显示一个完全不同的页面。有关如何使用 `Frame` 控件实现此操作的详细信息，请参见第 2 章和第 3 章中的示例。

#### 在 XAML 中响应布局变化

您可以使用 XAML 来规划您想要对应用程序进行的更改。用于此目的的 XAML 语法冗长、难以阅读且更难使用——以至于我建议您坚持使用代码方法。

**注意** ■ VisualStateManager 功能（此 XAML 所使用的）是标准的 WPF 和 Silverlight 功能。它有很多特性，我无法在本书中全面介绍。我的建议是使用基于代码的方法，但如果您是真正的 XAML 爱好者，可以查看 WPF 或 Silverlight 文档以了解可使用的元素的更多详细信息。

***清单 4-3.*** 在 XAML 中定义布局变化

```xml
<Page
    x:Class="MetroGrocer.Pages.DetailPage"
    mc:Ignorable="d">
    <Grid x:Name="GridLayout" Background="#71C524">
        <VisualStateManager.VisualStateGroups>
            <VisualStateGroup x:Name="OrientationStates">
                <VisualState x:Name="Snapped">
                    <Storyboard>
                        <ObjectAnimationUsingKeyFrames
                            Storyboard.TargetProperty="Grid.ColumnDefinitions[0].Width"
                            Storyboard.TargetName="GridLayout">
                            <DiscreteObjectKeyFrame KeyTime="0">
                                <DiscreteObjectKeyFrame.Value>
                                    <GridLength>0</GridLength>
                                </DiscreteObjectKeyFrame.Value>
                            </DiscreteObjectKeyFrame>
                        </ObjectAnimationUsingKeyFrames>
                    </Storyboard>
                </VisualState>
                <VisualState x:Name="Others">
                    <Storyboard>
                        <ObjectAnimationUsingKeyFrames
                            Storyboard.TargetProperty="Grid.ColumnDefinitions[0].Width"
                            Storyboard.TargetName="GridLayout">
                            <DiscreteObjectKeyFrame KeyTime="0">
                                <DiscreteObjectKeyFrame.Value>
                                    <GridLength>*</GridLength>
                                </DiscreteObjectKeyFrame.Value>
                            </DiscreteObjectKeyFrame>
                        </ObjectAnimationUsingKeyFrames>
                    </Storyboard>
                </VisualState>
            </VisualStateGroup>
        </VisualStateManager.VisualStateGroups>
        <Grid.RowDefinitions>
            <RowDefinition/>
            <RowDefinition/>
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition/>
            <ColumnDefinition/>
        </Grid.ColumnDefinitions>
        <!-- …为简洁起见，StackPanel 元素已省略… -->
    </Grid>
</Page>
```

在此清单中，我声明了两个 `VisualState` 元素。第一个名为 `Snapped`，将第一列的宽度设置为零像素；这是应用程序处于 snapped 状态时我将进入的状态。第二个名为 `Others`，它恢复列的宽度；这是应用程序未处于 snapped 状态时我将进入的状态。您能明白我所说的冗长是什么意思了吧：我用 31 行 XAML 替换了 8 行代码。

我仍然需要处理 `ViewStateChanged` 事件，以便能够进入我定义的 XAML 状态。清单 4-4 显示了对代码隐藏文件所需的更改。


```markdown
##### 代码清单 4-4. 响应 ViewStateChanged 事件调用 VisualStateManager

```csharp
using Windows.UI.ViewManagement;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;

namespace MetroGrocer.Pages {
    public sealed partial class DetailPage : Page {
        public DetailPage() {
            this.InitializeComponent();
            ApplicationView.GetForCurrentView().ViewStateChanged
                += (sender, args) => {
                    string stateName = args.ViewState ==
                        ApplicationViewState.Snapped ? "Snapped" : "Others";
                    VisualStateManager.GoToState(this, stateName, false);
                };
        }
    }
}
```

我调用静态的 `VisualStateManager.GoToState` 方法，在我在 XAML 中定义的状态之间切换。  
该方法的参数包括当前的 `Page` 对象、要进入的状态名称，以及是否应显示中间状态。最后一个参数应为 `true`，因为 Windows 提供了布局转换动画。

#### 退出贴靠视图

如果你在贴靠视图中向用户提供简化的功能，当用户以某种方式与应用程序交互时，你可能希望恢复到更宽的布局。为了演示这一点，我在 `DetailPage` 的布局中添加了一个 `Button`，如代码清单 4-5 所示。

##### 代码清单 4-5. 向布局中添加按钮

```xml
<StackPanel x:Name="TopRight" Background="#70a524" Grid.Column="1"
            Grid.Row="0">
    <TextBlock x:Name="TopRightText"
               Style="{StaticResource DetailViewLabelStyle}"
               Text="Top-Right"/>
    <Button Click="HandleButtonClick">Unsnap</Button>
</StackPanel>
```

代码清单 4-6 展示了 `Click` 事件的处理程序，其中使用 `TryUnsnap` 方法来取消贴靠应用程序。

##### 代码清单 4-6. 取消贴靠应用程序

```csharp
using Windows.UI.ViewManagement;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;

namespace MetroGrocer.Pages {
    public sealed partial class DetailPage : Page {
        public DetailPage() {
            this.InitializeComponent();
            ApplicationView.GetForCurrentView().ViewStateChanged
                += (sender, args) => {
                    string stateName = args.ViewState ==
                        ApplicationViewState.Snapped ? "Snapped" : "Others";
                    VisualStateManager.GoToState(this, stateName, false);
                };
        }

        private void HandleButtonClick(object sender, RoutedEventArgs e) {
            Windows.UI.ViewManagement.ApplicationView.TryUnsnap();
        }
    }
}
```

`TryUnsnap` 方法会改变布局，但仅当应用程序具备相应上下文时才能生效；也就是说，你只能响应用户交互来改变布局，而不能自动响应某些后台活动。

> **提示** 在 Windows 8 消费者预览版中，我这样取消贴靠应用程序时得到的结果不一致。有时应用程序会移至填充视图，有时则会移至全屏布局。

### 使用磁贴和徽章

磁贴是应用程序在“开始”菜单上的表现形式。最简单的磁贴是用于启动应用的静态图标。不过，稍加努力，你就可以利用磁贴向用户展示应用状态的有用摘要，并吸引他们关注可能想进行的活动。

在接下来的小节中，我将演示如何通过示例 Metro 应用的磁贴来呈现信息。创建动态磁贴时，有两个可能相互矛盾的目标：你要么鼓励用户运行你的应用，要么劝阻他们不要运行。如果你试图吸引用户，那么你的磁贴就成了你所提供的体验、见解或内容的广告。这适用于娱乐应用或呈现新闻等外部内容的应用。

劝阻用户运行应用看似奇怪，但却能显著提升用户体验。以效率类应用为例。我不愿去想自己浪费了多少小时等待日历或待办应用加载，只为了查看下一个预约在哪里或最紧急的任务是什么。通过在应用磁贴中显示用户所需的信息，你可以减少用户在使用应用时的摩擦和挫折感，创造更愉悦、更即时的体验。

这两个目标都需要深思熟虑。Metro 的整体体验是扁平、简洁且低调的。如果你将磁贴用作广告，Metro 的柔和特性使得创建醒目的磁贴变得容易。然而，如果做得太过分，你会创造出不协调、刺眼的东西，与其说吸引人，不如说碍眼。

如果你的目标是减少用户需要运行应用的次数，那么你需要在正确的时间呈现正确的信息。这需要深入理解是什么促使你的用户采用你的应用，并具备定制所呈现数据的能力。适应性至关重要；例如，在周六早上向我显示任务列表中最紧急的工作任务是没有意义的。每次你向用户呈现错误信息，都会迫使他们运行应用来获取真正需要的东西。

> **提示** 应用只有在运行时才能更新其磁贴。在第 5 章中，我将详细介绍 Metro 应用的生命周期，你将了解到当用户切换到另一个应用时，Metro 应用会进入挂起状态。这意味着你无法在后台提供更新。Windows 8 支持推送模式，你可以从云端发送 XML 更新，但这项服务不适用于消费者预览版。

#### 改进静态磁贴

改善应用程序在“开始”菜单中外观的最简单方法是更改用于应用磁贴的图像。即使你不使用任何其他磁贴功能，也应自定义应用的图像。

为此，你需要一组三个特定尺寸的图像：`30x30` 像素、`150x150` 像素和 `310x150` 像素。这些图像应包含你想要显示的徽标或文本，但除此以外应为透明。我为示例应用使用了条形码主题，创建了名为 `tile30.png`、`tile150.png` 和 `tile310.png` 的图像，并将它们放在 Visual Studio 项目的 `Assets` 文件夹中。

要应用新图像，请从解决方案资源管理器中打开 `package.appxmanifest` 文件。在“应用程序 UI”选项卡上有一个“磁贴”部分，其中包含设置徽标、宽徽标和小徽标的选项。有提示说明每个选项所需的尺寸。你还需要设置用于磁贴的背景颜色；我将其设置为我应用背景所用的相同颜色（十六进制 RGB 值 `#3E790A`）。

> **提示** 务必在清单中设置背景颜色，而不是在图像中包含背景。当你更新磁贴时（我将在下一节演示），图像会被动态信息替换，动态信息会显示在清单中指定颜色的背景上。

你可能需要从开始屏幕卸载你的 Metro 应用，磁贴图像才能生效。下次从 Visual Studio 启动应用时，你应该会看到新的静态磁贴；你可以通过选择磁贴并从应用栏中选择“放大”或“缩小”按钮，在标准视图和宽视图之间切换。图 4-3 展示了示例应用的方形和宽形磁贴格式。

**图 4-3.** 更新后的静态宽磁贴
```


```markdown
请注意，单词 `Grocer` 显示在磁贴底部。我在“应用程序 UI”选项卡中将该文本指定为“短名称”选项的值，并选择了“显示名称”中的“所有徽标”选项，以便它同时应用于常规磁贴和宽磁贴。

`T`

■ `ip` 您还可以替换应用程序加载时向用户显示的启动屏幕。“应用程序 UI”选项卡底部有一个“启动屏幕”部分，您可以在其中指定图像及其显示时应使用的背景颜色。用于启动屏幕的图像必须为 630 像素 × 300 像素。

#### 创建动态磁贴

动态磁贴向用户提供有关应用程序的信息。对于我的示例应用程序，我将显示杂货列表中的前几个项目。这不是最有用的功能，但它确实能让我演示动态磁贴功能。

磁贴更新基于预配置的模板，这些模板混合了图形和文本，并针对标准磁贴或宽磁贴设计。您必须做的第一件事是选择所需的模板。最简单的方法是查看 `Windows.UI.Notifications.TileTemplateType` 枚举的 API 文档，该文档位于 http://goo.gl/kBL7O（我在本章中使用短 URL，因为 Microsoft URL 又长又难读）。模板系统基于 XML 片段，您可以在文档中看到所选模板的 XML 结构。我选择了 `TileSquareText03` 模板。它用于方形磁贴，包含四行非换行文本，没有任何图像。您可以在清单 4-7 中看到表示该磁贴的 XML 片段。

***清单 4-7.*** `TileSquareText03` 磁贴模板的 XML 片段

```xml
<tile>
  <visual lang="en-US">
    <binding template="TileSquareText03">
      <text id="1">Text Field 1</text>
      <text id="2">Text Field 2</text>
      <text id="3">Text Field 3</text>
      <text id="4">Text Field 4</text>
    </binding>
  </visual>
</tile>
```

其思想是用应用程序中的信息填充文本元素，并将结果传递给 Metro 磁贴通知系统。我想在 `MainPage` 类中设置磁贴更新，但这意味着要重构我的应用程序，使得 `ViewModel` 对象在该类中创建，而不是在 `ListPage` 类中。清单 4-8 显示了为支持视图模型和更新磁贴而对 `MainPage` 类所需的更改。

***清单 4-8.*** 重构 `MainPage` 类

```csharp
using System;
using MetroGrocer.Data;
using Windows.Data.Xml.Dom;
using Windows.UI.Notifications;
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
            viewModel.GroceryList.CollectionChanged += (sender, args) => {
                UpdateTile();
            };
            UpdateTile();
        }

        private void UpdateTile() {
            XmlDocument tileXml = TileUpdateManager.
                GetTemplateContent(TileTemplateType.TileSquareText03);
            XmlNodeList textNodes =
                tileXml.GetElementsByTagName("text");
            for (int i = 0; i < textNodes.Length &&
                i < viewModel.GroceryList.Count; i++) {
                textNodes[i].InnerText = viewModel.GroceryList[i].Name;
            }
            for (int i = 0; i < 5; i++) {
                TileUpdateManager.CreateTileUpdaterForApplication()
                    .Update(new TileNotification(tileXml));
            }
        }

        protected override void OnNavigatedTo(NavigationEventArgs e) {
        }

        private void NavBarButtonPress(object sender, RoutedEventArgs e) {
            Boolean isListView = (ToggleButton)sender == ListViewButton;
            MainFrame.Navigate(isListView ? typeof(ListPage)
                : typeof(DetailPage), viewModel);
            ListViewButton.IsChecked = isListView;
            DetailViewButton.IsChecked = !isListView;
        }
    }
}
```
```

## 寥寥数行代码中包含诸多内容，因此我将在后续章节中逐一拆解。

##### 填充 XML 模板

为了获取模板的 XML 片段，我调用了 `TileUpdateManager.GetTemplateContent` 方法，并通过 `TileTemplateType` 枚举指定所需的模板。这将返回一个 `Windows.Data.Xml.Dom.XmlDocument` 对象，我可以对其应用标准 DOM 方法来设置模板中文本元素的值。嗯，也不完全是——该 `XmlDocument` 对象实现的 `GetElementById` 方法不起作用，所以我必须使用 `GetElementsByTagName` 方法来获取包含 XML 中所有文本元素的数组：

…

```
XmlNodeList textNodes = tileXml.GetElementsByTagName("text");
```

…

文本节点按照它们在 XML 片段中定义的顺序返回，这意味着我可以遍历它们，并将每个元素的 `innerText` 属性设置为我的购物清单中的一项：

…

```
for (int i = 0; i < textNodes.Length && i < viewModel.GroceryList.Count; i++)
{
    textNodes[i].InnerText = viewModel.GroceryList[i].Name;
}
```

…

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 4 章 ■ 布局与磁贴

**提**

■ **示** XML 模板定义的四个文本元素中，只有三个会显示在“开始”菜单上给用户看到。最后一个元素会被应用程序名称或图标遮挡。许多磁贴模板都是如此。

##### 应用磁贴更新

设置好 XML 文档的内容后，我便用它来创建应用程序磁贴的更新。我需要从 XML 创建一个 `TileNotification` 对象，然后将其传递给 `TileUpdater` 对象的 `Update` 方法，该对象由静态方法 `TileUpdateManager.CreateTileUpdaterForApplication` 返回：

…

```
for (int i = 0; i < 5; i++) {
    TileUpdateManager.CreateTileUpdaterForApplication()
        .Update(new TileNotification(tileXml));
}
```

…

在消费者预览版中，并非所有磁贴更新都能正确处理，因此我使用 `for` 循环重复执行通知。五次似乎是保证更新能显示在“开始”菜单上的最小重复次数。

##### 调用磁贴更新方法

我在两种情况下调用 `UpdateTile` 方法。第一种是直接在构造函数中调用，这可以确保应用程序启动时磁贴反映视图模型中的当前数据。第二种情况是集合内容发生变化时：

…

```
viewModel.GroceryList.CollectionChanged += (sender, args) => {
    UpdateTile();
};
```

…

当购物清单集合中添加、替换或移除项时，会触发 `CollectionChanged` 事件。但修改单个 `GroceryList` 对象的属性时，*不会*触发该事件；要实现这一点，需要为集合中的每个对象添加处理程序。这里没有特定于 Metro 的技巧可以展示，因此本章仅关注集合的变化。

##### 测试磁贴更新

在测试动态磁贴之前，需要完成几个准备步骤。首先，Visual Studio 模拟器不支持磁贴更新，这意味着我必须直接在开发机上测试。为此，我需要将 Visual Studio 的部署目标更改为“本地计算机”，如图 4-4 所示。

第二步是从“开始”菜单卸载我的示例应用程序（通过应用栏选择“卸载”）。在消费者预览版中，似乎存在某种“粘性”：之前依赖静态磁贴的应用程序无法正确处理更新。

完成这两个步骤后，我就可以从 Visual Studio 的“调试”菜单中选择“开始调试”来启动应用程序。应用程序启动后，我就可以修改购物清单，此时“开始”磁贴上将显示前三个项目的精要摘要，如图 4-5 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 21](img/index-67_1.png)

![Image 22](img/index-67_2.png)

第 4 章 ■ 布局与磁贴

***图 4-4.** 选择本地计算机进行调试*


##### 图 4-5. 更新应用磁贴

刚开始让更新后的磁贴显示出来可能比较困难。以下是一些我发现有助于解决此问题的方法：

- 关闭模拟器
- 重启 Visual Studio
- 从“开始”菜单卸载另一个（不相关的）Metro 应用
- 使用“开始”菜单搜索 MetroGrocer 应用
- 在“开始”菜单中移动一些其他磁贴的位置
- 重启系统

最初让磁贴显示出来可能会令人沮丧，但只要它出现了，之后一切都会按预期工作，并且应用的后续更新很少会让磁贴再次消失。

#### 更新宽磁贴

如果你希望能够更新应用的方形磁贴*或*宽磁贴，那么我在前一节中展示的技术非常有用。但是，除非你对数据的展示有非常特殊的需求，否则你应该同时为方形磁贴和宽磁贴提供更新，因为你不知道用户会选择哪一种。

要同时更新两种尺寸的磁贴，你需要合并两个 XML 模板，创建一个包含两种更新的单一片段。在本节中，我将合并 `TileSquareText03` 和 `TileWideBlockAndText01` 模板。宽模板有几个额外的字段，我将用它们来显示用户需要访问多少家商店才能买齐购物清单上的所有商品。清单 4-9 展示了我想要实现的结果——一个遵循单一模板格式但合并了两个 binding 元素的片段。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 4 章 ■ 布局与磁贴

##### 清单 4-9. 组合单个 XML 片段

```xml
<tile>
<visual lang="en-US">
<binding template="TileSquareText03">
<text id="1">Apples</text>
<text id="2">Hotdogs</text>
<text id="3">Soda</text>
<text id="4"></text>
</binding>
<binding template="TileWideBlockAndText01">
<text id="1">Apples (Whole Foods)</text>
<text id="2">Hotdogs (Costco)</text>
<text id="3">Soda (Costco)</text>
<text id="4"></text>
<text id="5">2</text>
<text id="6">Stores</text>
</binding>
</visual>
</tile>
```

目前没有便捷的 API 来组合模板。我采用的方法是：先利用 XML 处理功能分别填充各个模板，然后在流程的最后将它们合并，如清单 4-10 所示。

##### 清单 4-10. 为方形磁贴和宽磁贴生成单一更新

```csharp
…
private void UpdateTile() {
    int storeCount = 0;
    List<string> storeNames = new List<string>();
    for (int i = 0; i < viewModel.GroceryList.Count; i++) {
        if (!storeNames.Contains(viewModel.GroceryList[i].Store)) {
            storeCount++;
            storeNames.Add(viewModel.GroceryList[i].Store);
        }
    }
    XmlDocument narrowTileXml = TileUpdateManager
        .GetTemplateContent(TileTemplateType.TileSquareText03);
    XmlDocument wideTileXml = TileUpdateManager
        .GetTemplateContent(TileTemplateType.TileWideBlockAndText01);
    XmlNodeList narrowTextNodes = narrowTileXml.GetElementsByTagName("text");
    XmlNodeList wideTextNodes = wideTileXml.GetElementsByTagName("text");
    for (int i = 0; i < narrowTextNodes.Length
        && i < viewModel.GroceryList.Count; i++) {
        GroceryItem item = viewModel.GroceryList[i];
        narrowTextNodes[i].InnerText = item.Name;
        wideTextNodes[i].InnerText = String.Format("{0} ({1})", item.Name, item.Store);
    }
    [www.it-ebooks.info](http://www.it-ebooks.info/)
    ![Image 23](img/index-69_1.png)
    第 4 章 ■ 布局与磁贴
    wideTextNodes[4].InnerText = storeCount.ToString();
    wideTextNodes[5].InnerText = "Stores";
    var wideBindingElement = wideTileXml.GetElementsByTagName("binding")[0];
    var importedNode = narrowTileXml.ImportNode(wideBindingElement, true);
    narrowTileXml.GetElementsByTagName("visual")[0].AppendChild(importedNode);
    for (int i = 0; i < 5; i++) {
        TileUpdateManager.CreateTileUpdaterForApplication()
            .Update(new TileNotification(narrowTileXml));
    }
}
…
```

宽格式的磁贴让我有机会在每一行向用户展示更多信息。在本例中，除了需要访问的商店总数之外，我还加入了每件商品应该从哪家商店购买的信息。


#### 组合模板

组合模板并非难以掌握的过程，但在尝试合并两个 XML 片段时需要格外小心。我以方形磁贴的模板为基础进行组合更新。当从宽型模板添加绑定元素时，我首先需要将其导入到方形 XML 文档中，如下所示：`var importedNode = narrowTileXml.ImportNode(wideBindingElement, true);`

`ImportNode` 方法会在方形文档的上下文中创建宽型绑定元素的一个新副本。该方法的参数分别是：要导入的元素，以及一个 `bool` 值，表示是否同时导入子节点（显然我需要导入子节点）。创建这个新元素后，我使用 `AppendChild` 方法将其插入到方形 XML 中：`narrowTileXml.GetElementsByTagName("visual")[0].AppendChild(importedNode);` 最终得到的就是我在清单 4-9 中展示的组合文档。图 4-6 展示了两种尺寸磁贴的外观。（你可以通过选中磁贴并使用“开始”菜单应用栏，在方形和宽型版本之间切换。）

**图 4-6.** 更新一个宽型磁贴

### 应用徽章

Metro 在磁贴中集成了许多功能，包括对*徽章*的支持——徽章是磁贴上的小图标或数字覆盖层。这些覆盖层属于“磁贴作为广告”的类别，因为在绝大多数情况下，数字展示除了吸引用户启动应用之外并无其他作用。

**提示** 尽管我演示的是磁贴与徽章一起使用，但你也可以直接将徽章应用到静态磁贴上。

为了演示徽章，我将基于购物清单中的条目数量来展示一个简单的指示器。清单 4-11 展示了 `MainPage` 类中新增的内容。

**清单 4-11.** 添加对磁贴徽章的支持

```csharp
using System;
using MetroGrocer.Data;
using Windows.Data.Xml.Dom;
using Windows.UI.Notifications;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;
using Windows.UI.Xaml.Navigation;
using System.Collections.Generic;

namespace MetroGrocer.Pages {
    public sealed partial class MainPage : Page {
        private ViewModel viewModel;

        public MainPage() {
            this.InitializeComponent();
            viewModel = new ViewModel();
            // …为简洁起见，删除了测试数据…
            this.DataContext = viewModel;
            MainFrame.Navigate(typeof(ListPage), viewModel);
            viewModel.GroceryList.CollectionChanged += (sender, args) => {
                UpdateTile();
                UpdateBadge();
            };
            UpdateTile();
            UpdateBadge();
        }

        private void UpdateBadge() {
            int itemCount = viewModel.GroceryList.Count;
            BadgeTemplateType templateType = itemCount > 3
                ? BadgeTemplateType.BadgeGlyph : BadgeTemplateType.BadgeNumber;
            XmlDocument badgeXml = BadgeUpdateManager.GetTemplateContent(templateType);
            ((XmlElement)badgeXml.GetElementsByTagName("badge")[0]).SetAttribute("value", (itemCount > 3) ? "alert" : itemCount.ToString());
            for (int i = 0; i < 5; i++) {
                BadgeUpdateManager.CreateBadgeUpdaterForApplication()
                    .Update(new BadgeNotification(badgeXml));
            }
        }

        private void UpdateTile() {
            // …为简洁起见，删除了代码…
        }

        protected override void OnNavigatedTo(NavigationEventArgs e) {
        }

        private void NavBarButtonPress(object sender, RoutedEventArgs e) {
            Boolean isListView = (ToggleButton)sender == ListViewButton;
            MainFrame.Navigate(isListView ? typeof(ListPage)
                : typeof(DetailPage), viewModel);
            ListViewButton.IsChecked = isListView;
            DetailViewButton.IsChecked = !isListView;
        }
    }
}
```

徽章的工作方式与磁贴通知类似。获取一个 XML 模板，填充内容，然后通过“开始”菜单向用户展示一些信息。有两种类型的徽章模板可用。

第一种是数字模板，会显示 1 到 99 之间的数字；第二种是字形模板，会显示一个来自 Windows 预定义有限集合的小图像。


