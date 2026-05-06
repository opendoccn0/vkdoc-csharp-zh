# 排版后的内容

一开始就设置部署包和运行时配置属性可能有些奇怪，但提前决定应用程序的部署属性，以匹配应用的功能特性以及配色方案主题，是一种良好的实践。这一点变得越来越重要，因为你要将应用部署到应用商店（在我们的案例中是 Windows 应用商店），并且希望从一开始就考虑好应用的部署设计。通过这种方式，你可以打造一个引人入胜的端到端品牌故事，让你的应用更显眼、更具吸引力。你还需要从一开始就考虑的另一件事是，为了将应用发布到特定应用商店，你的应用需要满足的最低要求和资质。这些要求可能因应用商店而异（例如，Windows 应用商店与苹果和谷歌的应用商店）。目前，对于 Windows 应用商店，最低要求是提供自定义的应用专属徽标和配色方案；否则你将看到默认的徽标和配色方案。让我们开始吧！

在 Windows 8 应用程序中，`Package.appxmanifest` 文件管理部署应用程序包和运行时配置属性。对于 FinanceHub 应用程序项目，我们将更改磁贴的背景颜色和不同的应用程序徽标。打开你在第 1 章中创建的空白项目即可开始。

## 磁贴的背景颜色

对于这个项目，我将选择浅色磁贴背景颜色，而不是默认的深色磁贴背景颜色。为了保持整体配色方案一致，我们需要更改启动屏幕的背景颜色。要自定义启动屏幕背景颜色，请打开 `Package.appxmanifest` 文件，你会看到四个选项卡。第一个默认选项卡是“应用程序 UI”选项卡；在该选项卡中，你应该会注意到“磁贴”部分下“背景颜色”的十六进制颜色值为 `#464646`。这个十六进制代码代表深灰色。将其更改为值 `#9ea7b1`，它代表浅灰色调。

## 应用程序徽标文件和启动屏幕

下一步是通过定义不同的应用程序徽标和启动屏幕，为 FinanceHub 应用程序提供其自身的品牌标识。为此，你将用自定义的徽标图像文件替换默认的徽标图像文件。

如果你查看“解决方案资源管理器”窗口中显示的“资产”文件夹，你会注意到默认项目中添加了四个徽标图像文件：

*   `Logo.png` – 是 150x150 像素的 PNG 类型图像文件，代表主磁贴徽标，并在 `Package.appxmanifest` 文件的“应用程序 UI”选项卡中被引用为“磁贴徽标”
*   `SmallLogo.png` – 是 30x30 像素的 PNG 类型图像文件，代表小磁贴徽标，并在 `Package.appxmanifest` 文件的“应用程序 UI”选项卡中被引用为“小磁贴徽标”
*   `SplashScreen.png` – 是 620x300 像素的 PNG 类型图像文件，代表应用程序的启动屏幕，并在 `Package.appxmanifest` 文件的“应用程序 UI”选项卡中被引用为“启动屏幕”
*   `StoreLogo.png` – 是 50x50 像素的 PNG 类型图像文件，代表已部署的应用程序徽标，显示在 Windows 应用商店中，并在 `Package.appxmanifest` 文件的“打包”选项卡中被引用为“徽标”

我选择了存钱罐的概念来打造 FinanceHub 项目的品牌，因此需要创建具有所需尺寸的适当 PNG 文件类型图像，以替换“资产”文件夹下上述的图像文件。你可以删除现有的徽标和启动屏幕文件，然后使用“解决方案资源管理器”窗口中的“添加”![image](img/arrow.jpg)“现有项”选项，添加你的自定义文件（使用相同的文件名、文件类型和文件大小）。现在，你已经准备好为应用程序提供自己的品牌了。

![image](img/sq.jpg) **注意**   你必须将自定义徽标和自定义启动屏幕图像保持为 PNG 文件类型，并使用上述名称和图像文件尺寸。此区域的任何更改都将被报告为错误。

查看 `Package.appxmanifest` 文件的“应用程序 UI”和“打包”选项卡。如果你添加了正确的徽标文件和启动屏幕，应该不会看到任何红色的 X 标记；否则，你会看到一个红色的 X 标记，并说明问题所在。出于演示目的，我将 `StoreLogo.png` 文件替换为 80x80 的文件大小，而不是所需的 50x50 文件大小。现在，如果你查看“打包”选项卡，你会注意到一个错误，如图 2-1 所示。

![9781430249085_Fig02-01.jpg](img/9781430249085_Fig02-01.jpg)

图 2-1.  演示当添加的 `StoreLogo.png` 文件不包含所需的 50x50 尺寸时出现的错误

此时，如果你运行应用程序，你应该会看到一个自定义的启动屏幕，带有我们新定义的浅色背景，以及没有任何磁贴（只是一个空白屏幕）且使用默认深色主题的应用程序。

## 启用应用程序样式和主题的自定义

在应用程序中保持一致的样式和主题，有助于为应用程序用户提供一致的用户体验。将应用程序样式和主题的定义外部化为资源，可以简化应用程序样式和主题的管理与维护。

你可能已经注意到，在“Common”文件夹下有一个辅助文件 `StandardStyle.xaml`，其中包含 Windows 8 应用程序布局通用的一组样式。如果你打开该文件，你会注意到微软建议不要更改这个特定文件，而是创建一个单独的类似资源字典文件，通过覆盖这些默认样式来包含它们的变体。你也可以根据应用程序的需求引入新的样式集。

### 添加新的资源字典文件

要添加一个新的资源字典文件，该文件将用于覆盖默认的应用程序样式并添加新的附加样式：

1.  在“解决方案资源管理器”窗口中选择“Common”文件夹，然后右键单击以添加新项。
2.  选择“资源字典”项，并将文件命名为 `Resources.xaml`，如图 2-2 所示。

![9781430249085_Fig02-02.jpg](img/9781430249085_Fig02-02.jpg)

图 2-2.  添加新的 `Resources.xaml` 资源字典文件

新添加的 `Resources.xaml` 资源字典文件是一个空白文件，带有如下所示的默认命名空间声明。

```
<ResourceDictionary
    xmlns=" http://schemas.microsoft.com/winfx/2006/xaml/presentation  "
    xmlns:x=" http://schemas.microsoft.com/winfx/2006/xaml  "
    xmlns:local="using:FinanceHub.Common">

</ResourceDictionary>
```

![image](img/sq.jpg) **XAML 中的增强功能** 你会注意到上述代码片段中在定义命名空间时使用了 `using` 关键字。在 Windows 8 中，XAML 平台得到了增强，并且可用于原生环境，使 XAML 平台成为一种与语言无关的平台（例如，也可用于 C++）。因此，XAML 命名空间声明方式已更改，以更加与语言无关，现在你将使用 `using` 关键字来修饰 XAML 中的命名空间，而不是使用 `clr-namespace`。

### 在应用程序级别启用额外的 `Resources.xaml` 资源字典

下一步是创建在应用程序级别可见的 `Resources.xaml` 资源字典。为此，你需要将 `ResourceDictionary`（其 Source 值设置为新添加的 `Resources.xaml` 文件）添加到 `App.xaml` 文件中 `MergedDictionaries` 引用的通用集合中，如下所示。


```xml
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <!--
                定义平台通用外观和感觉的样式
                由 Visual Studio 项目和项模板所需
             -->
            <ResourceDictionary
                 Source="Common/StandardStyles.xaml"/>
            <ResourceDictionary Source="Common/Resources.xaml"/>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</Application.Resources>
```

![image](img/sq.jpg) **注意**   请注意为 `Resources.xaml` 文件添加 `ResourceDictionary` 元素的顺序。它紧跟在 `StandardStyles.xaml` 文件之后，作为最后一个 `ResourceDictionary` 添加到 `MergedDictionaries` 集合中。在执行期间，最后添加到 `MergedDictionaries` 集合中的 `ResourceDictionary` 将首先被搜索，因此，如果你要使用相同的键名覆盖样式值，则该资源文件应最后添加到集合中（我们将在下一节中介绍键名）。

## 自定义应用程序主题

Windows 8 SDK 提供了三个预定义的 Windows 8 应用程序主题——浅色、深色和高对比度——这些主题定义在 `themeresources.xaml` 文件中，适用于使用 XAML 开发的 Windows 8 应用程序。

默认的 Windows 8 应用程序主题是深色主题，为此你无需进行任何设置。但是，你可以通过在 `App.xaml` 文件中将 `Application.RequestedTheme` 属性设置为 `Dark` 或 `Light` 值来选择深色和浅色主题，如下所示：

*以编程方式设置浅色主题*

```xml
<Application
    x:Class="FinanceHub.App"
    xmlns=
       " http://schemas.microsoft.com/winfx/2006/xaml/presentation  "
    xmlns:x=" http://schemas.microsoft.com/winfx/2006/xaml  "
    xmlns:local="using:FinanceHub"
    RequestedTheme="Light" >
```

*以编程方式设置深色主题*

```xml
<Application
    x:Class="FinanceHub.App"
    xmlns=
       " http://schemas.microsoft.com/winfx/2006/xaml/presentation  "
    xmlns:x=" http://schemas.microsoft.com/winfx/2006/xaml  "
    xmlns:local="using:FinanceHub"
    RequestedTheme="Dark" >
```

一旦在控制面板中选择了相应的选项，Windows 会自动激活高对比度主题。

![image](img/sq.jpg) **注意**   对于 64 位操作系统，你可以在 `C:\Program Files (x86)\Windows Kits\8.0\Include\winrt\xaml\design` 找到 `themeresources.xaml` 文件；对于 32 位操作系统，则在 `C:\Program Files\Windows Kits\8.0\Include\winrt\xaml\design`。我强烈建议你快速浏览这些样式，以了解 Windows 8 应用程序中不同类型的控件及相关样式定义。

我们将把默认的深色主题更改为自定义的浅色主题。对于 `FinanceHub` 应用程序，我们需要通过在新添加的 `Resources.xaml` 文件中使用与 `themeresources.xaml` 文件中定义的键名相同的值，添加浅色颜色值，来覆盖与 `AppBar`、`ApplicationPage Background`、`ProgressBar`、`ComboBox` 和 `ListView` 控件相关的主题资源。以下代码片段演示了此配置：

```xml
<!--颜色资源-->
<Color x:Key="AppPurpleColor">#FF585A8E</Color>
<Color x:Key="AppLightPurpleColor">#6a7bba</Color>

<!--主题覆盖-->
<SolidColorBrush
    x:Key="AppBarBackgroundThemeBrush"
    Color="#9ea7b1" />
<SolidColorBrush
    x:Key="AppBarBorderThemeBrush"
    Color="#93a8c8" />
<SolidColorBrush
    x:Key="ApplicationPageBackgroundThemeBrush"
    Color="#B3BDE1"/>
<SolidColorBrush
    x:Key="ProgressBarIndeterminateForegroundThemeBrush"
    Color="{StaticResource AppPurpleColor}" />
<SolidColorBrush
    x:Key="ComboBoxItemSelectedBackgroundThemeBrush"
    Color="{StaticResource AppPurpleColor}" />
<SolidColorBrush
    x:Key="ComboBoxItemSelectedForegroundThemeBrush"
    Color="White" />
<SolidColorBrush
    x:Key="ComboBoxItemSelectedPointerOverBackgroundThemeBrush"
    Color="{StaticResource AppPurpleColor}" />
<SolidColorBrush
    x:Key="ComboBoxSelectedBackgroundThemeBrush"
    Color="{StaticResource AppPurpleColor}" />
<SolidColorBrush    x:Key="ComboBoxSelectedPointerOverBackgroundThemeBrush"    
 Color="{StaticResource AppPurpleColor}" />
<SolidColorBrush
    x:Key="ListViewItemPlaceholderBackgroundThemeBrush"
    Color="{StaticResource AppPurpleColor}" />
<SolidColorBrush
    x:Key="ListViewItemSelectedBackgroundThemeBrush"

Color="{StaticResource AppPurpleColor}" />
<SolidColorBrush
    x:Key="ListViewItemSelectedPointerOverBackgroundThemeBrush"
    Color="{StaticResource AppPurpleColor}" />
<SolidColorBrush
    x:Key="ListViewItemSelectedPointerOverBorderThemeBrush"
    Color="{StaticResource AppPurpleColor}" />
```

接下来，你需要打开位于 `Common` 文件夹下的 `StandardStyles.xaml` 资源文件，并通过添加以下标记将 `Resources.xaml` 字典与默认主题字典合并。

```xml
<ResourceDictionary.ThemeDictionaries>
    <ResourceDictionary x:Key="Default">
        <x:String x:Key="BackButtonGlyph"></x:String>
        <x:String             x:Key="BackButtonSnappedGlyph"></x:String>
        <ResourceDictionary.MergedDictionaries>
            <ResourceDictionary Source="Resources.xaml"/>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
    ....
```

现在，如果你运行项目，你会注意到应用程序页面背景已更改为浅灰色，这是设置的自定义主题颜色，而不是深灰色。

此练习也是为将来自定义与应用程序相关的样式创建占位符的一个良好开端。在接下来的章节中，随着我们继续开发应用程序的视图，我们将更新 `Resources.xaml` 文件。

## 开发用户界面

让我们通过将所需的 XAML 页面作为视图添加到 `View` 文件夹下，来为 `FinanceHub` 应用程序构建用户界面。

### 主启动页面 – `MainPage.xaml`

我们将把 `MainPage.xaml` 视为主页面容器，你可以将其比作任何 ASP.NET 应用程序的母版页或 Prism 框架的外壳。为此，在 `View` 文件夹下，添加一个空白页项，并将其名称设置为 `MainPage.xaml`，如图 2-3 所示。

![9781430249085_Fig02-03.jpg](img/9781430249085_Fig02-03.jpg)

图 2-3.  在 `View` 文件夹下添加新的 XAML 空白页作为 `MainPage.xaml`

如下所示的此页面定义，与仍然存在于根文件夹中的原始 `MainPage.xaml` 文件非常相似。

```xml
<Page
    x:Class="FinanceHub.View.MainPage"
    IsTabStop="false"
    xmlns=" http://schemas.microsoft.com/winfx/2006/xaml/presentation  "
    xmlns:x=" http://schemas.microsoft.com/winfx/2006/xaml  "
    xmlns:local="using:FinanceHub.View"
    xmlns:d=" http://schemas.microsoft.com/expression/blend/2008  "
    xmlns:mc=
     " http://schemas.openxmlformats.org/markup-compatibility/2006  "
    mc:Ignorable="d" Margin="-1,0,1,0">

<Grid Background="{StaticResource
               ApplicationPageBackgroundThemeBrush}">

</Grid>
</Page>
```


你无需保留两个 `MainPage` 文件，因此请删除项目根目录下的那个。由于我们将起始 `MainPage` 移到了 `View` 文件夹下，为了成功运行项目，你需要打开 `app.xaml.cs` 文件，并将起始页面从 `MainPage` 改为 `FinanceHub.View.MainPage`，如下所示。

```
var rootFrame = new Frame();
if (!rootFrame.Navigate(typeof(FinanceHub.View.MainPage )))
{
    throw new Exception("Failed to create initial page");
}
```

现在，如果你运行项目，它应该会定位到空白的 `MainPage` 作为起始页面，并成功运行。

## 添加底部应用栏 – MainPage.xaml

微软为 Windows 8 应用引入了应用栏（简称 App Bar）UI 元素，它通常出现在屏幕的顶部和/或底部。通常，顶部应用栏代表导航，底部应用栏代表与应用相关的命令和工具。应用栏并非应用必需，你可以根据需要定义顶部、底部或两者都定义的应用栏。默认情况下，它不可见，你可以通过右键单击、按 Windows + Z 或从屏幕底部或顶部滑动来调用它（使其可见）。

`AppBar` 用户控件可以包含一个或多个应用 UI 控件，用于创建导航、命令和工具栏。在 XAML 中，你可以通过将 `AppBar` 控件分配给 `Page` 的 `TopAppBar` 属性来将其添加为顶部应用栏，并通过将 `AppBar` 控件分配给 `Page` 控件的 `BottomAppBar` 属性来添加底部应用栏。

对于 `FinanceHub` 应用，我们将设置一个底部应用栏，该应用栏将对应用的所有页面可用，包含添加和删除股票观察列表的命令。将以下内容添加到 `MainPage.xaml` 文件中。

```
<!--底部应用栏-->
<Page.BottomAppBar>
    <AppBar x:Name="BottomAppBar1" Padding="10,0,10,0">

</AppBar>
</Page.BottomAppBar> 
```

接下来，在底部应用栏中添加两个按钮——添加和删除，如下所示。

```
<Page.BottomAppBar>
    <AppBar x:Name="BottomAppBar1" Padding="10,0,10,0">
        <Grid>
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="50*"/>
                <ColumnDefinition Width="50*"/>
            </Grid.ColumnDefinitions>

<StackPanel                 x:Name="RightPanel" Orientation="Horizontal"
                Grid.Column="1" HorizontalAlignment="Right">
                <Button x:Name="Remove" BorderBrush="{x:Null}"                    
                     Click="RemoveStock">
                    <Button.ContentTemplate>
                        <DataTemplate>
                            <StackPanel>
                                <Image
                                     Source="../Assets/minus.png"                                    
                     Height="48" Width="48"/>
                                <TextBlock Text="删除"
                                    HorizontalAlignment="Center" >
                                </TextBlock>
                            </StackPanel>
                        </DataTemplate>
                    </Button.ContentTemplate>
                </Button>
                <Button x:Name="Add" Content="添加"                    
                     BorderBrush="{x:Null}"
                    Click="AddNewStock">
                    <Button.ContentTemplate>
                        <DataTemplate>
                            <StackPanel>
                                <Image Source="../Assets/add.png"                                    
                    Height="48" Width="48"/>
                                <TextBlock Text="添加"                                    
                     HorizontalAlignment="Center" >
                                </TextBlock>
                            </StackPanel>
                        </DataTemplate>
                    </Button.ContentTemplate>
                </Button>
            </StackPanel>
        </Grid>
    </AppBar>
</Page.BottomAppBar> 
```

需要注意两点。首先，你会看到在 `Assets` 文件夹下引用了两个图像文件——`minus.png` 和 `add.png`。请添加这两个文件（随本书源代码提供，购买本书即可获得），以便分别显示为删除和添加按钮。

其次，你会注意到每个按钮——添加和删除——都关联了一个 `Click` 事件。要为添加和删除按钮创建分别名为 `AddNewStock` 和 `RemoveStock` 的 `Click` 事件处理程序，请右键单击事件处理程序名称，然后选择“导航到事件处理程序”，这样 Visual Studio 就会为这些事件添加代码隐藏，你可以通过打开 `MainPage.xaml.cs` 文件来确认。

如果你此时运行项目，并在屏幕底部或顶部边缘滑动，应该会看到一个底部应用栏，其中显示右对齐的添加和删除按钮，如图 2-4 所示。但是，如果你单击或点击这些按钮，什么也不会发生，因为我们还没有实现业务逻辑。

![9781430249085_Fig02-04.jpg](img/9781430249085_Fig02-04.jpg)

图 2-4.  带有底部应用栏的 FinanceHub 应用

![image](img/sq.jpg) **注意**   Visual Studio 2012 提供了一个 Windows 8 应用模拟器，你可以在其中试验常见的触摸和旋转事件。要在模拟器模式下运行和调试应用，应从 Visual Studio 2012 调试器标准工具栏上“开始调试”按钮旁边的下拉列表中选择“模拟器”。你可以访问 MSDN 网站获取更多详细信息 – [`msdn.microsoft.com/en-us/library/hh441475.aspx`](http://msdn.microsoft.com/en-us/library/hh441475.aspx)。

如前所述，`MainPage.xaml` 是一个包含底部应用栏的主导航页面，并且该页面需要在应用的整个运行过程中始终可见。你可以通过在 `MainPage.xaml` 文件中定义一个名为 `mainPageFrame` 的 `Frame` 来实现这一点，如下所示。我们将把这个框架设置为导航的主框架，始终保持 `Mainpage` 可见，并使用此框架导航到不同的应用页面。

```
<Grid
    Background="{StaticResource     ApplicationPageBackgroundThemeBrush}"
    Style="{StaticResource LayoutRootStyle}">
    <Frame x:Name="mainPageFrame"/>
</Grid>
```

此外，我们稍后将开发一个 `NavigationService`，以遵循 MVVM 设计模式分离表示层和业务逻辑。为了将来实现这一点，让我们通过在 `MainPage.xaml.cs` 代码隐藏中添加以下代码，将此 `mainPageFrame` 框架作为属性公开。

```
/// 用于导航服务的应用程序级框架控件
public Frame AppFrame
{
    get
    {
        return this.mainPageFrame;
    }
}
```

## 在 Resources.xaml 中设置其余自定义资源和样式

在我们进一步添加其他与股票相关的 XAML 页面之前，先添加支持开发所需的其他样式。为此，请打开 `Resources.xaml` 文件，并添加以下自定义资源，用于显示股票相关的详细信息。

```
<!--自定义资源-->
<SolidColorBrush x:Key="ApplicationTitleColorBrush"
    Color="{StaticResource AppLightPurpleColor}" />
<SolidColorBrush x:Key="StockTilesBackgroundBrush"     Color="#f8f5f5"/>
<SolidColorBrush x:Key="StockDetailForegroundBrush"     Color="DarkBlue" />
<SolidColorBrush x:Key="StockDetailLightBlueForegroundBrush"     Color="#759CC8" />
<SolidColorBrush x:Key="StockChangePositiveForegroundBrush"     Color="DarkGreen" />
<SolidColorBrush x:Key="StockChangeNegativeForegroundBrush"     Color="DarkRed" />
<SolidColorBrush x:Key="StockCaptionBrush" Color="DarkGray" />
```

接下来，添加以下样式：`DetailTextStyle`、`CaptionTextStyle` 和 `HeaderTextStyle`，它们将驱动股票相关页面中的文本样式。请注意，我们将使用上面定义的两个资源来确定 `DetailTextStyle` 和 `HeaderTextStyle` 样式的前景色。



```xml
<!--自定义样式 -->
<Style x:Key="DetailTextStyle" TargetType="TextBlock" >
    <Setter Property="FontWeight" Value="SemiBold"/>
    <Setter Property="Foreground"         Value="{StaticResource StockDetailForegroundBrush}"/>
    <Setter Property="FontSize" Value="22"/>
    <Setter Property="Margin" Value="5" />
</Style>

<Style x:Key="CaptionTextStyle" TargetType="TextBlock" >
    <Setter Property="FontWeight" Value="SemiBold"/>
    <Setter Property="Foreground" Value="White"/>
    <Setter Property="FontSize" Value="22"/>
    <Setter Property="Margin" Value="5" />
</Style>

<Style x:Key="HeaderTextStyle" TargetType="TextBlock"
    BasedOn="{StaticResource CaptionTextStyle}" >
    <Setter Property="Foreground"         Value="{StaticResource ApplicationTitleColorBrush}"/>
    <Setter Property="FontSize" Value="26"/>
</Style>
```

## 添加股票页面 – `StocksPage.xaml`

我们将采用分层导航模式来构建 FinanceHub 应用程序。分层导航模式遵循“中心 – 分支 – 详情”模型，如图 2-5 所示。分层模式呈现项目（中心）、子项目或一级详情（分支）以及更详细的内容（详情）。

![9781430249085_Fig02-05.jpg](img/9781430249085_Fig02-05.jpg)

图 2-5. Windows 8 应用程序的分层导航模式

为简化操作并专注于 MVVM 的实现而非开发完整的商业应用程序，本书将仅实现中心（股票列表）和分支（股票详情）。本节介绍中心（即股票页面）的用户界面实现，该页面将列出添加到观察列表中的一组股票，每只股票将以独立磁贴的形式呈现。

Windows 8 提供了一套 XAML 页面模板，可轻松构建 Windows 8 应用程序，并确保应用程序的用户界面设计原则在应用程序中保持一致。其中可用的模板之一是“项目页面”模板，用于显示项目集合。该模板适合在我们的应用程序中显示股票。在 `View` 文件夹下添加一个名为 `StocksPage.xaml` 的股票页面，类型为“项目页面”。

当您首次在项目中添加项目类型页面时，应会收到一个弹出消息，如图 2-6 所示，询问是否允许在 `Common` 文件夹下自动添加所需的依赖文件。请务必单击“是”按钮以自动添加这些必需文件；否则您需要手动添加或编写这些文件。

![9781430249085_Fig02-06.jpg](img/9781430249085_Fig02-06.jpg)

图 2-6. 添加项目页面时获取添加所需依赖文件的权限

您会注意到，在 `Common` 文件夹下添加了 6 个工具类和一个 `ReadMe.txt` 文件（如图 2-7 所示）作为依赖类。

![9781430249085_Fig02-07.jpg](img/9781430249085_Fig02-07.jpg)

图 2-7. 自动在 `Common` 文件夹下添加的 6 个工具类

### 设置应用程序名称

我们需要在应用程序中显示应用程序名称，因此需要将名为 `AppName` 的字符串资源从其默认位置 `StocksPage.xaml` 文件移动到 `App.xaml` 文件中，使其成为应用程序级资源，而非仅页面级资源。

首先，打开 `StocksPage.xaml` 文件，删除 `Page.Resources` 下声明键 `AppName` 的以下代码行，因为我们将在 `App.xaml` 文件中声明它。

```xml
<!-- TODO: 如果键 AppName 已在 App.xaml 中声明，请删除此行 -->
<x:String x:Key="AppName">我的应用程序</x:String> 
```

现在打开 `App.xaml` 文件，在 `ResourceDictionary` 下声明键 `AppName`，用于在应用程序中显示应用程序名称 – Finance Hub。

```xml
<ResourceDictionary>
    . . .

<x:String x:Key="AppName">Finance Hub</x:String>
</ResourceDictionary> 
```

您会注意到，在 `StocksPage.xaml` 的设计视图中，页面标题部分的应用程序名称已从“我的应用程序”更改为“Finance Hub”。

### 显示应用程序徽标与应用程序名称

为了在显示应用程序名称的同时显示应用程序徽标，您需要对现有代码稍作修改。在修改代码之前，请先访问 `Assets` 文件夹并添加 `AppLogo.png` 图像文件，该文件将用于显示应用程序徽标。

现在打开 `StocksPage.xaml` 文件，添加水平方向的 `StackPanel`，其中将包含应用程序徽标，如下所示。

```xml
<StackPanel Orientation="Horizontal" Grid.Column="1" Margin="90,0,0,0">
    <Image
        Source="../Assets/AppLogo.png" Stretch="None"
        Height="80" Width="80" Margin="10" ></Image>
    <TextBlock x:Name="pageTitle"  Text="{StaticResource AppName}"
        Style="{StaticResource PageHeaderTextStyle}"
        Foreground="{StaticResource ApplicationTitleColorBrush}"/>
</StackPanel> 
```

此时，如果您查看设计视图，应该会看到应用程序徽标和应用程序名称。在运行时，如果没有多个页面，返回按钮将不会显示，但默认情况下它会保留返回按钮所需的空间。要调整此问题，您需要将返回按钮的 `Visibility` 属性设置为 `Collapsed`。重新打开 `StocksPage.xaml` 并进行如下所示的适当修改。

```xml
<Button x:Name="backButton" Visibility="Collapsed" Click="GoBack"
    IsEnabled="{Binding Frame.CanGoBack, ElementName=pageRoot}"
    Style="{StaticResource BackButtonStyle}"/>
```

现在您会注意到返回按钮不再显示，并且空间已正确调整。

最后，将 `StocksPage.xaml` 页面添加为要在 `mainPageFrame` 中显示的导航页面，以便在启动时显示股票列表。为此，重新打开 `MainPage.xaml.cs` 文件，并在现有的 `OnNavigateTo` 事件中添加以下内容。

```csharp
/// 当此页面即将在 Frame 中显示时调用。
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    this.mainPageFrame.Navigate(typeof(StocksPage));
}
```

### 显示一只股票用于演示目的

打开 `StocksPage.xaml.cs` 文件，首先需要添加如下所示的 `Stock` 类，该类将维护硬编码的股票信息 – 股票代码、开盘价、价格变动和当前价格。

```csharp
#region Stock 类
public class Stock
{
    public string Symbol { get; set; }
    public decimal OpenPrice { get; set; }
    public decimal Change { get; set; }
    public decimal CurrentPrice { get; set; }
}
#endregion 
```

您可能知道，在 XAML 中，`DataTemplate` 类通过将数据对象的渲染定义为模板，能够构建自定义且丰富的可视化数据表示。在开始添加其余代码以显示股票之前，首先需要在 `Resources.xaml` 文件中创建一个名为 `StockTilesTemplate` 的 `DataTemplate`，该模板将控制股票磁贴上显示的股票信息的可视化表示。您将绑定上面创建的 `Stock` 类属性，并在股票磁贴中适当显示它们。


```xml
<DataTemplate x:Key="StockTilesTemplate">
    <Border BorderBrush="{StaticResource AppBarBorderThemeBrush}"        
         BorderThickness="2">
        <Grid Background="{StaticResource            
             StockTilesBackgroundBrush}"
            Height="155" Width="220">
            <TextBlock                Foreground=                    
        "{StaticResource StockDetailForegroundBrush}"
                HorizontalAlignment="Left"                
         TextWrapping="Wrap" Text="{Binding Symbol}"
                VerticalAlignment="Top"                
         Margin="10,10,0,0" Height="32" Width="200"
                    FontSize="24" />
            <TextBlock HorizontalAlignment="Left"                 
         TextWrapping="Wrap"
                Text="{Binding CurrentPrice}"
                VerticalAlignment="Top" Margin="60,96,0,0"                 
        Height="51" Width="151" FontSize="42"
                Foreground="{StaticResource                     
        StockDetailLightBlueForegroundBrush}" />
            <Path Data="M211,23" Fill="#FFBF2B00"                 
        HorizontalAlignment="Left" Height="0"
                Margin="211,23,0,0" Stretch="Fill"                 
        UseLayoutRounding="False"
                VerticalAlignment="Top"
                Width="0"/>
            <Path Data="M141,31 L179,31 L160,56" Fill="#FFBF2B00"                 
        HorizontalAlignment="Left"
                Height="18.092" Margin="10,113.908,0,0"                 
        Stretch="Fill" UseLayoutRounding="False"
                VerticalAlignment="Top" Width="27.5"                 
        Visibility="Collapsed"/>
            <Path Data="M141,31 L179,31 L160,56" Fill="#FF108104"                 
        HorizontalAlignment="Left"
                Height="18.092" Margin="10,120.908,0,0"                 
        Stretch="Fill" UseLayoutRounding="False"
                VerticalAlignment="Top" Width="27.5"                 
        RenderTransformOrigin="0.5,0.5">
                <Path.RenderTransform>
                    <CompositeTransform Rotation="180"/>
                </Path.RenderTransform>
            </Path>
            <TextBlock HorizontalAlignment="Left"                 
        TextWrapping="Wrap" Text="开盘价"
                VerticalAlignment="Top" Margin="10.5,47,0,0"                 
        FontSize="18.667"
                 Foreground="DarkGray"/>
            <TextBlock HorizontalAlignment="Left"                 
        TextWrapping="Wrap"
                Text="{Binding OpenPrice}"
                VerticalAlignment="Top" Margin="98.5,47,0,0"                 
        FontSize="18.667"
                Foreground="#6a7bba" Width="111.5"/>
            <TextBlock HorizontalAlignment="Left"                 
        TextWrapping="Wrap" Text="涨跌幅"
                VerticalAlignment="Top" Margin="10.5,74,0,0"
                Foreground="{StaticResource StockCaptionBrush}"                 
        FontSize="18.667"
                RenderTransformOrigin=                     
        "0.666999995708466,0.455000013113022"/>
            <TextBlock HorizontalAlignment="Left"                 
        TextWrapping="Wrap" Text="{Binding Change}"
                VerticalAlignment="Top" Margin="98.5,74,0,0"                 
        FontSize="18.667"
                Foreground="{StaticResource                     
        StockChangePositiveForegroundBrush}"                 
        Width="111.5"/>
        </Grid>
    </Border>
</DataTemplate> 
```

现在，回到 `StocksPage.xaml` 文件中的 `itemGridView` `GridView` 控件，将 `SelectionMode` 属性设置为 `None` 以禁用选择功能，并将 `ItemTemplate` 设置为我们刚刚创建的 `StockTilesTemplate` 数据模板，用于显示每个项目。相关代码片段如下所示。

```xml
<GridView
    x:Name="itemGridView"
    AutomationProperties.AutomationId="ItemsGridView"
    AutomationProperties.Name="Items"
    SelectionMode="None"
    TabIndex="1"
    Grid.Row="1"
    Margin="0,-4,0,0"
    Padding="116,0,116,46"
    ItemsSource=        "{Binding Source={StaticResource itemsViewSource}}"
    ItemTemplate="{StaticResource StockTilesTemplate}" /> 
```

对 `itemListView` `ListView` 控件进行类似的修改。

```xml
<ListView
    . . ..
    SelectionMode="None"
    . . ..
    ItemTemplate="{StaticResource StockTilesTemplate}" /> 
```

接下来，为了演示目的，我们将在 `StocksPage.xaml` 的后台代码中硬编码一只股票——MSFT。不过，我们将在后续章节中移除它，并创建清晰的独立视图层。我们将使用 `ObservableCollection` 来保存股票价格。为此，首先需要在 `StocksPage.xaml.cs` 文件中添加对 `System.Collections.ObjectModel` 的引用，如下所示。

```csharp
using System.Collections.ObjectModel;
```

然后，访问该页面的 `LoadState` 方法，将 MSFT 股票相关信息添加到 `ObservableCollection` 中，并将该集合分配给 `DefaultViewModel` 的 `Items` 键，如下所示。

```csharp
protected override void LoadState(Object navigationParameter,     Dictionary<String, Object> pageState)
{
    var collection = new ObservableCollection<Stock>();
    collection.Add(new Stock
    { Symbol = "MSFT",      
      OpenPrice = 30.05M,
       Change = 0.25M,       
      CurrentPrice = 30.30M     
      });
    this.DefaultViewModel["Items"] = collection;
} 
```

在模拟模式下运行应用程序，您将看到应用程序标题区域显示应用程序徽标和应用程序名称，并且 MSFT 股票磁贴显示相应的股票信息，如图 2-8 所示。

![9781430249085_Fig02-08.jpg](img/9781430249085_Fig02-08.jpg)

图 2-8.  FinanceHub 应用程序运行，主页面显示股票磁贴

## 添加股票详情页面 – `StockInfoView.xaml` 和 `StockDetails.xaml`

如果点击 MSFT 股票磁贴，不会发生任何操作。接下来，通过点击股票磁贴导航到股票详情页面，该页面将显示与所点击股票相关的更多信息。在本章中，我们将重点构建股票详情用户界面，并启用导航到此页面的功能。关于如何从数据源绑定数据，我们将在后续章节中处理。

股票详情页面包含股票列表，并将在拆分视图中显示所选股票的信息。因此，首先创建一个视图来显示所选股票信息，然后创建股票详情页面并将股票信息视图嵌入其中，从而构建完整的用户界面。

### 添加 `StockInfoView.xaml` 用户控件

在解决方案资源管理器中选择 `View` 文件夹，添加一个新的空白 `UserControl` 类型模板，名称为 `StockInfoView.xaml`。以下是添加的用户控件的默认 XAML 代码。

```xml
<UserControl
    x:Class="FinanceHub.View.StockInfoView"
    xmlns=
       " http://schemas.microsoft.com/winfx/2006/xaml/presentation  "
    xmlns:x=" http://schemas.microsoft.com/winfx/2006/xaml  "
    xmlns:local="using:FinanceHub.View"
    xmlns:d=" http://schemas.microsoft.com/expression/blend/2008  "
    xmlns:mc=
     " http://schemas.openxmlformats.org/markup-compatibility/2006  "
    mc:Ignorable="d"
    d:DesignHeight="300"
    d:DesignWidth="400">

<Grid>

</Grid>
</UserControl> 
```

现在移除现有的 `Grid` 控件，并在 `StackPanel` 中添加所需的 UI 元素，如下面的代码片段所示，该代码将显示以下信息，包括股票详情标题文本和相关的硬编码值（仅限本章）：

*   当前价格
*   开盘价
*   今日最高价和最低价范围
*   52 周最高价和最低价范围


```xml
<StackPanel>
    <TextBlock Text="股票详情"         
        Style="{StaticResource HeaderTextStyle}" Margin="5" />
    <TextBlock         
        Text="当前价格"         
        Style="{StaticResource CaptionTextStyle}" Margin="5"/>
    <TextBlock         
        Style="{StaticResource DetailTextStyle}"         
        Text="30.30"/>
    <TextBlock         
        Text="开盘价"         
        Style="{StaticResource CaptionTextStyle}" Margin="5"/>
    <TextBlock         
        Style="{StaticResource DetailTextStyle}"         
        Text="30.05"/>
    <TextBlock         
        Text="今日最高与最低范围"
        Style="{StaticResource CaptionTextStyle}" Margin="5"/>
    <TextBlock         
        Style="{StaticResource DetailTextStyle}"         
        Text="30.33 - 30.05"/>
    <TextBlock         
        Text="52 周最高与最低范围"
        Style="{StaticResource CaptionTextStyle}" Margin="5"/>
    <TextBlock         
        Style="{StaticResource DetailTextStyle}"         
        Text="32.95 - 24.26"/>
</StackPanel> 
```

如果查看设计视图，您应该会看到用户控件的用户界面，如图 2-9 所示。

![9781430249085_Fig02-09.jpg](img/9781430249085_Fig02-09.jpg)

图 2-9. `StockInfoView.xaml` 用户控件的设计视图

请注意，在实际应用程序中，您可能希望在股票详情页面中放入更多信息。

## 添加 `StockDetails.xaml` 拆分页面

再次在解决方案资源管理器中选择 `View` 文件夹，并添加一个名为 `StockDetails.xaml` 的新拆分页面模板，该模板将显示项目列表（在本例中为股票列表）以及所选项目的详细信息（在本例中为所选股票的 `StockInfoView`）。

打开 `StocksDetails.xaml` 页面，找到名为 `pageTitle` 的 `TextBlock` 控件，并将 `Text` 属性设置为 `AppName` 值，如下所示。

```xml
<TextBlock x:Name="pageTitle" Grid.Column="1"
    Text="{Binding Group.Title}" Text="{StaticResource AppName}"
    Style="{StaticResource PageHeaderTextStyle}"
    Foreground="{StaticResource ApplicationTitleColorBrush}"/>
```

接下来，找到 `primaryColumn` `ColumnDefinition`，并将 `Width` 从 `610` 更改为 `400`，如下所示。

```xml
<Grid.ColumnDefinitions>
    <ColumnDefinition x:Name="primaryColumn" Width="400"/>
    <ColumnDefinition Width="*"/>
</Grid.ColumnDefinitions>
```

现在，我们需要在 XAML 代码中进行两项关键更改：首先，将列表视图与股票信息绑定；其次，插入股票信息详情视图以显示所选股票的详细信息。

为了查看股票列表，首先需要在 `Resources.xaml` 文件中添加一个名为 `StockListTemplate` 的 `DataTemplate`，类似于之前为 `StocksPage.xaml` 添加的那个。

```xml
<DataTemplate x:Key="StockListTemplate">
    <Border BorderBrush="{StaticResource AppBarBorderThemeBrush}"         
       BorderThickness="2">
        <Grid Background="#f8f5f5"  Height="110" Width="220">
            <TextBlock Foreground="{StaticResource                                      
        StockDetailForegroundBrush}"
                HorizontalAlignment="Left" TextWrapping="Wrap"                 
        Text="{Binding Symbol}"
                VerticalAlignment="Top" Margin="10,10,0,0"                 
        Height="32" Width="200"
                 FontSize="24" />
            <Path Data="M211,23" Fill="#FFBF2B00"                 
        HorizontalAlignment="Left" Height="0"
                Margin="211,23,0,0" Stretch="Fill"                 
        UseLayoutRounding="False"
                VerticalAlignment="Top"
                Width="0"/>
            <Path Data="M141,31 L179,31 L160,56"                 
        Fill="#FFBF2B00" HorizontalAlignment="Left"
                Height="18.092" Margin="10,113.908,0,0"                 
        Stretch="Fill" UseLayoutRounding="False"
                VerticalAlignment="Top" Width="27.5"                 
        Visibility="Collapsed"/>
            <TextBlock HorizontalAlignment="Left"                 
        TextWrapping="Wrap" Text="开盘"
                VerticalAlignment="Top" Margin="10.5,47,0,0"                 
        FontSize="18.667"
                Foreground="{StaticResource StockCaptionBrush}"/>
            <TextBlock HorizontalAlignment="Left"                 
        TextWrapping="Wrap"
                Text="{Binding OpenPrice}"
                VerticalAlignment="Top" Margin="98.5,47,0,0"                 
        FontSize="18.667"
                Foreground="{StaticResource                              
        StockDetailLightBlueForegroundBrush}"
                Width="111.5"/>
            <TextBlock HorizontalAlignment="Left"                 
        TextWrapping="Wrap" Text="变动"
                VerticalAlignment="Top" Margin="10.5,74,0,0"
                Foreground="{StaticResource StockCaptionBrush}"                 
        FontSize="18.667"
                 RenderTransformOrigin=                     
        "0.666999995708466,0.455000013113022"/>
            <TextBlock HorizontalAlignment="Left"                 
        TextWrapping="Wrap" Text="0.25%"
                VerticalAlignment="Top" Margin="98.5,74,0,0"                 
        FontSize="18.667"
                Foreground="{StaticResource                              
        StockChangePositiveForegroundBrush}"                 
        Width="111.5"/>
        </Grid>
    </Border>
</DataTemplate> 
```

现在，重新访问 `StockDetails.xaml` 文件中的 `itemListView` `ListView` 控件，将 `SelectionMode` 属性设置为 `None` 以禁用选择，并将 `ItemTemplate` 设置为我们刚刚创建的 `StockListTemplate` 数据模板，以显示每个项目。相关代码片段如下所示。

```xml
<ListView
    x:Name="itemListView"
    AutomationProperties.AutomationId="ItemsListView"
    AutomationProperties.Name="Items"
    TabIndex="1"
    Grid.Row="1"
    SelectionMode="None"
    Margin="-10,-10,0,0"
    Padding="120,0,0,60"
    ItemsSource=        "{Binding Source={StaticResource itemsViewSource}}"
    IsSwipeEnabled="False"
    SelectionChanged="ItemListView_SelectionChanged"
    ItemTemplate="{StaticResource StockListTemplate}" /> 
```

接下来，要将用户控件 `StockInfoView` 添加到此页面，首先需要按如下方式声明它：

```xml
<common:LayoutAwarePage
    x:Name="pageRoot"
    . . ...
    xmlns:control="using:FinanceHub.View"
    mc:Ignorable="d"> 
```

现在，找到 `itemDetail` `ScrollViewer` 控件并删除以下代码。



```xml
<Image Grid.Row="1" Margin="0,0,20,0" Width="180" Height="180"     
        Source="{Binding Image}"
    Stretch="UniformToFill"/>
<StackPanel x:Name="itemDetailTitlePanel" Grid.Row="1"           
        Grid.Column="1">
    <TextBlock x:Name="itemTitle" Margin="0,-10,0,0"           
        Text="{Binding Title}"
        Style="{StaticResource SubheaderTextStyle}"/>
    <TextBlock x:Name="itemSubtitle" Margin="0,0,0,20"         
        Text="{Binding Subtitle}"
        Style="{StaticResource TitleTextStyle}"/>
</StackPanel>
<TextBlock Grid.Row="2" Grid.ColumnSpan="2" Margin="0,20,0,0"     
        Text="{Binding Content}"
    Style="{StaticResource BodyTextStyle}"/> 
```

最后，将 `StockInfoView` 添加到 `itemDetail` 的 `ScrollViewer` 中，以显示所选股票的详细信息，如下所示。

```
<control:StockInfoView Grid.Row="1"></control:StockInfoView>
```

至此，`StockDetails.xaml` 页面已全部设置完毕。现在打开代码隐藏文件 `StockDetails.xaml.cs`，找到该页面现有的 `LoadState` 方法，将 MSFT 股票相关信息添加到 `ObservableCollection` 中，并将此集合分配给 `DefaultViewModel` 的 `Items` 键，如下所示，这与我们在 `StocksPage.xaml.cs` 代码隐藏文件中所做的操作一致。

```
protected override void LoadState(Object navigationParameter, Dictionary<String, Object> pageState)
{
    var collection = new ObservableCollection<Stock>();
    collection.Add(new Stock
    { Symbol = "MSFT",       
        OpenPrice = 30.05M,       
        Change = 0.25M,       
        CurrentPrice = 30.30M     
        });
    this.DefaultViewModel["Items"] = collection;
    ...
}
```

剩下的任务是为 `StocksPage` 实现一个点击事件，以便在 `StocksPage` 上点击股票时，能够导航到 `StockDetails` 页面。在后续章节中，我们将按照 MVVM 设计模式实现正确的绑定。

重新查看 `StocksPage.xaml` 页面中的 `itemGridView` `GridView` 控件，将 `IsItemClickEnabled` 属性设置为 `True`，并将 `ItemClick` 事件设置为 `ClickedStock` 方法，如下所示。

```
<GridView
    x:Name="itemGridView"
    AutomationProperties.AutomationId="ItemsGridView"
    AutomationProperties.Name="Items"
    TabIndex="1"
    Grid.Row="1"
    SelectionMode ="None"
    IsItemClickEnabled="True"
    ItemClick="ClickedStock"
    Margin="0,-4,0,0"
    Padding="116,0,116,46"
    ItemsSource=        "{Binding Source={StaticResource itemsViewSource}}"
    ItemTemplate="{StaticResource StockTilesTemplate}"/>
```

对 `itemListView` `ListView` 控件进行类似的更改。

```
<ListView
    . . ..
    IsItemClickEnabled="True"
    ItemClick="ClickedStock"
    . . ..
    /> 
```

现在打开代码隐藏文件 `StocksPage.xaml.cs`，实现 `ClickStock` 事件，该事件主要用于导航到 `StockDetails` 页面。

```
void ClickedStock(object sender, ItemClickEventArgs e)
{
    this.Frame.Navigate(typeof(StockDetails));
} 
```

现在可以生成并运行项目了。你应该能够点击 MSFT 磁贴，并获取如图 2-10 所示的详细信息页面。如果点击“返回”按钮，你将返回到显示 MSFT 股票磁贴的股票主页面。

![9781430249085_Fig02-10.jpg](img/9781430249085_Fig02-10.jpg)

图 2-10.  股票详情页面

## 添加“添加股票”浮出控件

构建最终视图只剩下两项工作：实现“添加”和“删除”股票浮出控件，这些控件将由底部应用栏的“添加”和“删除”按钮驱动。

![image](img/sq.jpg) **注意**   浮出控件为 Windows 8 应用程序提供了传统的弹出窗口功能。通常，你会在浮出控件中显示那些不希望一直保留在屏幕上的内容。即使在你想要实现类似弹出窗口的用户界面时可能会用到它们，你也必须遵循设计浮出控件的指南，以使你的应用程序有资格部署到 Windows 应用商店。你可以通过访问 MSDN 网站获取更多详细信息 – [`msdn.microsoft.com/en-us/library/windows/apps/hh465341.aspx`](http://msdn.microsoft.com/en-us/library/windows/apps/hh465341.aspx)。

在解决方案资源管理器中选择 `View` 文件夹，添加一个名为 `AddStockView.xaml` 的新的空白 `UserControl` 类型模板。移除现有的 `Grid` 控件，改为添加一个 `StackPanel`，并添加一个标题、一个文本框和一个按钮，以允许用户添加股票代码，将其添加到用户的关注列表中。以下是完整的代码片段。

```
<StackPanel     
       Background="{StaticResource AppBarBackgroundThemeBrush}">
    <TextBlock Text="股票代码"         
       Style="{StaticResource CaptionTextStyle}" Margin="5"/>
    <TextBox x:Name="txtSymbol" HorizontalAlignment="Left"         
       TextWrapping="Wrap"
        VerticalAlignment="Top" Margin="5" Width="380"/>
    <Button Content="添加" HorizontalAlignment="Left"         
       VerticalAlignment="Top" Margin="5"/>
</StackPanel>
```

## 添加“删除股票”浮出控件

在解决方案资源管理器中选择 `View` 文件夹，添加一个名为 `RemoveStockView.xaml` 的新的空白 `UserControl` 类型模板。在这里，我们将放置 UI 元素：一个 `ListView` 控件，用于显示股票，可以使用 `CheckBox` 控件进行选择；以及一个按钮，用于删除选中的一个或多个股票：

```
<Grid Background="{StaticResource AppBarBackgroundThemeBrush}" >
    <Grid.RowDefinitions>
        <RowDefinition/>
        <RowDefinition Height="42"/>
    </Grid.RowDefinitions>
    <ListView         Background="{StaticResource AppBarBackgroundThemeBrush}">
        <ListView.ItemTemplate>
            <DataTemplate>
                <CheckBox/>
            </DataTemplate>
        </ListView.ItemTemplate>
    </ListView>
    <Button Content="删除所选"         
       HorizontalAlignment="Stretch"
        Grid.Row="1">    
</Button>
</Grid>
```

## 将浮出控件与底部应用栏集成

在本章的最后，我们将编写一些 C# 代码，将“添加”和“删除”浮出控件与底部应用栏的“添加”和“删除”按钮的点击事件集成起来。

### 创建 UIHelper 依赖类

要完成此任务，首先需要创建一个通用方法，该方法可以处理将请求的浮出控件作为弹出窗口显示，并管理何时将其关闭。Windows 8 应用程序应同时支持触控设备的虚拟键盘和物理键盘。让我们开始吧。

首先，在 `Common` 文件夹下添加一个 `UIHelper` 类：选择该文件夹，然后添加一个名为 `UIHelper.cs` 的新空类。

接下来，添加以下附加引用以支持我们的实现。

```
using Windows.Foundation;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Media.Animation;
```

现在，我们将创建一个名为 `ShowPopup` 的新方法，该方法包含一个 `FrameworkElement` 参数，用于确定要显示的浮出控件的位置；以及一个 `UserControl` 参数，用于确定要显示哪个控件。如前所述，此方法执行三个主要功能：

1.  创建 `Popup` 类的新实例
2.  定义弹出窗口实例的位置，通过将 `Popup.IsLightDismissEnabled` 属性设置为 `true` 来启用轻触关闭（一旦用户点击或单击弹出窗口之外的任何其他区域，弹出窗口将关闭），并显示弹出窗口
3.  使用 WinRT 中引入的新事件 `Windows.UI.ViewManagement.InputPane.GetForCurrentView().Showing` 来处理虚拟键盘
```


以下代码片段展示了添加到 `UIHelper` 类中的 `ShowPopup` 方法。

```
public static Popup ShowPopup    
    (FrameworkElement source, UserControl control)
{
    Popup flyout = new Popup();

var windowBounds = Window.Current.Bounds;
    var rootVisual = Window.Current.Content;

//定义浮出控件位置，     
    //启用轻触关闭并显示弹出窗口
    GeneralTransform gt = source.TransformToVisual(rootVisual);

var absolutePosition = gt.TransformPoint(new Point(0, 0));

control.Measure(new         
    Size(Double.PositiveInfinity, double.PositiveInfinity));

flyout.VerticalOffset =         
    windowBounds.Height - control.Height - 120;
    flyout.HorizontalOffset = (absolutePosition.X +         
    source.ActualWidth / 2) - control.Width / 2;
    flyout.IsLightDismissEnabled = true;

flyout.Child = control;
    var transitions = new TransitionCollection();
    transitions.Add(new PopupThemeTransition()
        { FromHorizontalOffset = 0, FromVerticalOffset = 100 });
    flyout.ChildTransitions = transitions;
    flyout.IsOpen = true;

//处理虚拟键盘
    int flyoutOffset = 0;
    Windows.UI.ViewManagement.InputPane.GetForCurrentView().        
    Showing += (s, args) =>
    {
        flyoutOffset = (int)args.OccludedRect.Height;
        flyout.VerticalOffset -= flyoutOffset;
    };

Windows.UI.ViewManagement.InputPane.GetForCurrentView().        
    Hiding += (s, args) =>
    {
        flyout.VerticalOffset += flyoutOffset;
    };

return flyout;
}
```

![image](img/sq.jpg) **注意** 上述 `ShowPopup` 方法的代码归功于作者 David Catuhe，他在 MSDN 博客上撰文介绍了如何将浮出控件显示为弹出窗口并处理虚拟键盘。更多详情，请访问 [`blogs.msdn.com/b/eternalcoding/archive/2012/07/09/tips-and-tricks-for-c-metro-developers-handling-the-virtual-keyboard.aspx`](http://blogs.msdn.com/b/eternalcoding/archive/2012/07/09/tips-and-tricks-for-c-metro-developers-handling-the-virtual-keyboard.aspx) 和 [`blogs.msdn.com/b/eternalcoding/archive/2012/07/03/tips-and-tricks-for-c-metro-developers-the-flyout-control.aspx`](http://blogs.msdn.com/b/eternalcoding/archive/2012/07/03/tips-and-tricks-for-c-metro-developers-the-flyout-control.aspx) 链接。

## 实现按钮点击事件以显示弹出窗口

最后，是时候为本章前面创建的、尚未包含业务逻辑的“添加”按钮的 `AddNewStock` 和“删除”按钮的 `RemoveStock` 实现 Click 事件了。重新打开 `MainPage.xaml.cs` 页面，找到 `AddNewStock` 方法。

首先，在代码隐藏文件中添加以下三个额外的引用，以支持我们的实现。

```
using Windows.UI.Core;
using FinanceHub.Common;
using FinanceHub.View;
```

你可以在 XAML UI 元素上调用 `CoreDispatcher.RunAsync` 来运行事件调度器，并使用 `AsTask` 方法将其作为任务运行，该方法将异步返回调度事件的结果。对于 `FinanceHub` 项目，我们将在“添加”和“删除”按钮的点击事件中，将 `UIHelper` 类的 `ShowPopup` 方法作为异步操作调用，如下所示，以显示相关的浮出控件。以下代码片段展示了 Click 事件的实现。

```
private void AddNewStock(object sender, RoutedEventArgs e)
{
    Dispatcher.RunAsync       
    (CoreDispatcherPriority.Normal, new DispatchedHandler(() =>
    {
        UIHelper.ShowPopup(this, new AddStockView());
    })).AsTask();
}

private void RemoveStock(object sender, RoutedEventArgs e)
{
    Dispatcher.RunAsync       
    (CoreDispatcherPriority.Normal, new DispatchedHandler(() =>
    {
        UIHelper.ShowPopup(this, new RemoveStockView());
    })).AsTask();
}
```

我们已经成功完成了 `FinanceHub` 应用程序视图层的实现。现在，如果你构建项目并在模拟模式下运行，你将看到项目按本章前面所述的方式工作，包括带有功能按钮的底部应用栏——添加按钮（参见图 2-11）和删除按钮（参见图 2-12）。你还应该注意到，底部应用栏在两个页面（股票列表页和股票详情页）中都是可用的。

![9781430249085_Fig02-11.jpg](img/9781430249085_Fig02-11.jpg)

图 2-11. 带有功能添加股票按钮的底部应用栏

![9781430249085_Fig02-12.jpg](img/9781430249085_Fig02-12.jpg)

图 2-12. 带有功能删除股票按钮的底部应用栏

图 2-13 展示了在添加股票浮出控件中启用虚拟键盘以输入股票代码。

![9781430249085_Fig02-13.jpg](img/9781430249085_Fig02-13.jpg)

图 2-13. 为数据输入启用的虚拟键盘

## 总结

我们按照层次化导航模式为 `FinanceHub` 应用程序构建了 Windows 8 用户界面。在构建用户界面的同时，我们探索了 XAML 中的一些关键增强功能，例如使用 `using` 关键字在 XAML 中修饰命名空间、将异步操作作为任务处理，以及 WinRT 中引入的一些新属性。Visual Studio 2012 提供了一个用于调试的模拟器，有助于测试不同类型的用户交互以及应用程序的不同布局方向模型。

请注意，为了在本章中完整演示端到端应用程序，我们在视图定义中硬编码了一些值。在接下来的两章中，我们将通过 ViewModel 和 Model 的实现移除这些硬编码值，将视图定义与业务逻辑和数据源分离开来。

下一章将定义应用程序的 ViewModel。

别忘了下载源代码。请访问第 2 章文件夹，查看我们在本章中开发的源代码。

## 第 3 章

![image](img/frontdot.jpg)

## 实现模型

当我开始写这本书时，我花了一些时间才确定当前第 2、3 和 4 章的编排顺序。关于 MVVM 实现中首先设计和实现什么（Model、View 还是 ViewModel），一直存在很大的争论。从理论上讲，如果你审视 Model-View-ViewModel 设计模式的核心，ViewModel 是设计实现的核心。它通过公开 Model 对象的属性并将其绑定到 Views，将一个或多个 Views（用户界面）与 Model（你的数据源）联系起来。这使得数据能够作为信息显示在应用程序用户界面中。经过深思熟虑，我确定了当前的章节顺序：我们在前一章中首先定义了 Views，为你提供了视觉上下文；现在我们将定义一个轻量级的模型，用于确定数据源和所需的属性；最后，在下一章中，我们将实现 ViewModels，将模型对象绑定到 Views。

根据定义，模型类封装了应用程序数据和相关的业务逻辑，提供了最大的数据完整性和数据一致性。基本上，它将实现应用程序数据模型，与数据源集成，并实现数据检索和验证所需的业务逻辑，以提供数据完整性和数据一致性。

在本章中，我们将创建轻量级的 Model 类，这些类将主要实现以下内容：



- 定义可序列化和反序列化的股票数据模型
- 定义枚举以支持添加和删除股票操作
- 定义一个用于事件参数的类，该参数将作为添加和删除股票操作的一部分传递
- 创建一个辅助类，用于在本地数据存储中存储和检索股票观察列表
- 添加股票详情数据文件，该文件将用于模拟“实时”数据更新，因为您正在与实时股票信息服务提供商（如 Microsoft Bing、Google 或 Yahoo）集成

## 定义可序列化和反序列化的股票数据模型

在第 2 章中，我们构建了一个股票详情视图，其中显示了所有股票相关信息，如图 3-1 所示。

![9781430249085_Fig03-01.jpg](img/9781430249085_Fig03-01.jpg)

图 3-1. StockDetails 页面视图，详细说明了所需的股票数据属性

股票数据模型需要一个数据模型，该模型至少要实现一个支持上述股票详情（如图 3-1 所示）所需属性的类。为此，我们将创建一个`Stock`类，并将所需的数据属性作为类成员。

打开您在第 2 章中完成的项目，选择我们在第 1 章中创建基于 MVVM 的应用程序骨架时创建的`Model`文件夹。右键单击选中的`Model`文件夹，然后选择“添加项”选项以添加一个新类。在打开的“添加新项”窗口中，选择“类”选项，并将类命名为`Stock.cs`，如图 3-2 所示。单击“添加”按钮，在`Model`文件夹下添加一个空白的`Stock.cs`类。

![9781430249085_Fig03-02.jpg](img/9781430249085_Fig03-02.jpg)

图 3-2. 添加`Stock.cs`文件

重新查看图 3-1，您会注意到至少需要关于股票的以下六项信息：

- 股票代码（例如 MSFT）
- 股票当前价格（例如 30.30）
- 股票开盘价（例如 30.05）
- 今日股价变动——正值或负值（例如 +0.25）
- 范围——今日最高价和最低价（例如 30.33 - 30.05）
- 范围——52 周最高价和最低价（例如 32.95 - 24.26）

如果您还记得，在第 2 章中，我们在`StocksPage.xaml.cs`文件中创建了一个`Stock`类，它帮助我们显示了上述股票相关信息。我们需要在 Model 中创建一个类似的类，以便在下一章中与 ViewModel 集成。创建一个新的`Stock`类对象，包含以下属性：`Symbol`、`CurrentPrice`、`OpenPrice`、`Change`、`DaysRange`和`Range52Week`，并整合上述信息，如下所示：

```csharp
namespace FinanceHub.Model
{
    public class Stock 
    {
        public string Symbol { get; set; }
        public decimal CurrentPrice { get; set; }
        public decimal OpenPrice { get; set; }
        public double Change { get; set; }
        public string DaysRange { get; set; }
        public string Range52Week { get; set; }
    }
}
```

请注意，我们仍将保留`StocksPage.xaml.cs`文件中现有的`Stock`类定义，以保持当前版本的应用程序功能正常。当我们开发下一章的 ViewModel 时，我们将移除它并开始使用上面实现的类。

我们将通过序列化和反序列化`Stock`类对象，将应用程序的股票信息保存到本地存储作为离线状态。让我们更新上述类，使其能够被序列化/反序列化。

首先，添加对`System.Runtime.Serialization`命名空间的引用（如下所示），该命名空间包含可用于对象序列化和反序列化的类。

```csharp
using System.Runtime.Serialization ;
```

接下来，我们将使用`KnownTypeAttribute`类来指定`Stock`类对象类型，以便`DataContractSerializer`类在序列化和反序列化时能够识别它。

```csharp
[KnownType(typeof(FinanceHub.Model.Stock))]
```

最后，使用`DataContractAttribute`类修饰`Stock`类，使该类既可序列化也可反序列化，并使用`DataMember`类修饰每个`Stock`类成员，使每个属性在序列化和反序列化期间成为数据契约的一部分。

`Stock`类的完整修订代码片段如下所示：

```csharp
using System.Runtime.Serialization;

namespace FinanceHub.Model
{
    [KnownType(typeof(FinanceHub.Model.Stock))]
    [DataContractAttribute]
    public class Stock
    {
        [DataMember()]
        public string Symbol { get; set; }
        [DataMember()]
        public decimal CurrentPrice { get; set; }
        [DataMember()]
        public decimal OpenPrice { get; set; }
        [DataMember()]
        public double Change { get; set; }
        [DataMember()]
        public string DaysRange { get; set; }
        [DataMember()]
        public string Range52Week { get; set; }
    }
}
```

## 定义枚举以支持添加和删除股票操作

此应用程序包含两个操作——添加股票和删除股票——这些操作将在下一章第 4 章中通过实现`EventAggregator`类，使用发布-订阅模型来实现。为了支持这一点，我们将在本节中声明`StockAction`枚举作为 Model 实现的一部分。

再次选择并右键单击`Model`文件夹，然后选择“添加项”选项以添加一个新类。在打开的“添加新项”窗口中，选择“类”选项，将类命名为`Enum.cs`，然后单击“添加”按钮，在`Model`文件夹下添加一个空白的`Enum.cs`类。

现在添加包含枚举值`None`、`Add`和`Remove`的`StockAction`枚举，如下所示：

```csharp
namespace FinanceHub.Model
{
    public enum StockAction
    {
        None,
        Add,
        Remove
    }
}
```

## 为添加和删除股票操作定义事件参数的类

在后面的第 4 章中，我们将把上面定义的`StockAction`枚举作为参数传递，以实现股票添加和删除操作。添加一个名为`ActionEventArgs`的额外类用于事件参数，该类将作为添加和删除股票操作的一部分传递。

再次选择并右键单击`Model`文件夹，然后选择“添加项”选项以添加一个新类。在打开的“添加新项”窗口中，选择“类”选项，并将类命名为`ActionEventArgs.cs`。单击“添加”按钮，在`Model`文件夹下添加一个空白的`ActionEventArgs.cs`类。

向`ActionEventArgs`类添加以下成员，这样当我们使用`EventAggregator.Publish`方法（将在下一章第 4 章中定义）发布消息时，我们将传递一个`ActionEventArgs`类的实例，该实例包含`Data`（在添加股票操作的情况下为新股票，或在删除股票操作的情况下为要删除的股票）的正确值，并将`StockAction`设置为适当的值。

```csharp
namespace FinanceHub.Model
{
    public class ActionEventArgs
    {
        public StockAction Action { get; set; }
        public object Data { get; set; }
    }
}
```

## 创建一个辅助类，用于在本地数据存储中存储和检索股票观察列表

现在让我们为应用程序准备离线功能，我们将在应用程序挂起时使用它来保存应用程序状态。为此，我们将使用异步序列化和反序列化过程将股票信息存储到本地存储。

在实际实现这个辅助类之前，让我们先快速了解一下与处理异步操作相关的一些新特性，这些特性是在 .NET Framework 4.5 中引入的，以及 WinRT 为支持本地存储功能而引入的新类和 API。



## Windows 8 应用程序的异步操作与本地存储功能

Microsoft .NET Framework 4.5 版本建立了一种极其简化、全新的异步操作实现方式，相较于传统使用回调的旧方法。

### `async` 修饰符与 `await` 运算符

现在，要定义一个执行异步操作的异步方法，你需要定义一个以 "Async" 关键字结尾的方法，并用 `async` 修饰符修饰该方法。此方法必须至少包含一个以 `await` 运算符开头的语句/表达式。该方法会同步运行，直到遇到以 `await` 运算符开头的语句/表达式。此时，代码会异步执行，直到 `await` 语句/表达式执行完毕。就是这么简单！

![image](img/sq.jpg) **注意** 如果你用 `async` 修饰符定义的方法没有包含至少一个带有 `await` 运算符的语句/表达式，那么整个方法将同步运行。请注意，Visual Studio 2012 会就此给出一个警告，以确保你没有忘记添加 `await`！

以下代码片段展示了使用 `async` 和 `await` 定义包含异步操作的异步方法的结构。

```
public async Task<int> AsynchronousMethodAsync()
{
    //... 此处为将同步运行的代码
    //...

    // 使用 await 运算符启动异步执行
    int variablename = await CallAsynchronousOperation();

    //... 异步操作结束后执行的代码
    //... 你也可以使用返回的 variablename 值

    // 编写返回整数值的 return 语句
}
```

### Windows 8 本地文件夹与文件管理

Windows 8 引入了 `Windows.Storage` 类，用于管理文件夹、文件和应用程序设置。

- `Windows.Storage.StorageFile` 类代表一个文件，提供文件信息、访问其内容，甚至更新它们。
- `Windows.Storage.ApplicationData` 类提供对应用程序数据存储的访问，该存储可以是本地、漫游或临时数据存储。
- `Windows.Storage.Streams` 类提供从顺序流或随机流进行读写的能力。

在下一节中，我们将使用上述类中引入的一些方法和接口，从本地存储执行异步读写操作。

![image](img/sq.jpg) **注意** 请访问 Microsoft MSDN 网站以获取有关 `Windows.Storage` 类的更多详细信息 - [`msdn.microsoft.com/en-us/library/windows/apps/br227346.aspx`](http://msdn.microsoft.com/en-us/library/windows/apps/br227346.aspx)。

## 实现本地存储辅助类

首先，选择 Common 文件夹并右键单击，选择“添加项”选项以添加一个新类。在打开的“添加新项”窗口中，选择“类”选项，将类命名为 `LocalStorageHelper.cs`，然后单击“添加”按钮，在 Common 文件夹下添加一个空白的 `LocalStorageHelper.cs` 类。

在开始添加所需方法之前，添加对以下附加命名空间的引用，以支持对本地文件存储的访问并异步执行读写操作。

```
using Windows.Storage;
using System.IO;
using System.Runtime.Serialization;
using Windows.Storage.Streams;
```

接下来，在 `LocalStorageHelper` 类中定义以下泛型列表对象，这些对象将在数据保存到 `WatchList.xml` 文件之前临时存储在内存中，或者存储从 `WatchList.xml` 文件检索到的数据。

```
private static List<object> _data = new List<object>();

public static List<object> Data
{
    get { return _data; }
    set { _data = value; }
}

private const string filename = "WatchList.xml";
```

接下来，我们将实现两个名为 `Save` 和 `Restore` 的静态泛型异步方法，它们具有 `async` 公共签名。这两个方法都使用 `Windows.System.Threading.ThreadPool.RunAsync` 方法，以相对于其他工作项的 `Normal` WorkItemPriority（默认值）创建工作项。这里我们将调用私有的 `SaveAsync` 和 `RestoreAsync` 实现来执行实际的本地文件保存和检索。以下代码片段演示了这两个异步方法。特别注意 `await` 运算符的使用！

```
//Save 异步方法实现
static async public Task Save<T>()
{
    await Windows.System.Threading.ThreadPool.RunAsync((sender) => 
        SaveAsync<T>().Wait(), Windows.System.Threading.WorkItemPriority.Normal);
}

//Restore 异步方法实现
static async public Task Restore<T>()
{
    await Windows.System.Threading.ThreadPool.RunAsync((sender) => 
         RestoreAsync<T>().Wait(), Windows.System.Threading.WorkItemPriority.Normal);
}
```

现在让我们实现两个私有的异步方法 `SaveAsync` 和 `RestoreAsync`，它们将实际使用 `Windows.Storage` 类的方法和接口，并通过序列化和反序列化实现文件的保存和检索逻辑。

- 在这两个方法中，首先我们将定义一个 `Windows.Storage.StorageFile` 文件对象，使用 `ApplicationData.Current.LocalFolder.CreateFileAsync` 方法在本地文件夹中创建一个名为 `WatchList.xml` 的文件。
- 在 `SaveAsync` 方法中，以读写模式创建文件作为随机访问输出流，并使用序列化写入与股票数据相关的流（请参考本章前面部分，我们将股票类装饰为数据协定）。
- 对于 `RestoreAsync` 方法，现在以读取模式打开现有文件（如果存在）作为随机访问输入流，并使用序列化将股票数据存储在内存中。

以下代码片段演示了 `SaveAsync` 异步静态私有方法。特别注意 `await` 运算符的多次使用！

```
static async private Task SaveAsync<T>()
{
    StorageFile sessionFile = await ApplicationData.Current.LocalFolder.CreateFileAsync
        (filename, CreationCollisionOption.ReplaceExisting);
    IRandomAccessStream sessionRandomAccess = 
        await sessionFile.OpenAsync(FileAccessMode.ReadWrite);
    IOutputStream sessionOutputStream = sessionRandomAccess.GetOutputStreamAt(0);

    var sessionSerializer = new DataContractSerializer
        (typeof(List<object>), new Type[] { typeof(T) });
    sessionSerializer.WriteObject(sessionOutputStream.AsStreamForWrite(), _data);

    await sessionOutputStream.FlushAsync();
}
```

以下代码片段演示了 `RestoreAsync` 异步静态私有方法。特别注意 `await` 运算符的多次使用！

```
static async private Task RestoreAsync<T>()
{
    StorageFile sessionFile = await ApplicationData.Current.LocalFolder.CreateFileAsync
        (filename, CreationCollisionOption.OpenIfExists);

    if (sessionFile == null)
    {
        return;
    }

    IInputStream sessionInputStream = await sessionFile.OpenReadAsync();
    var sessionSerializer = new DataContractSerializer
        (typeof(List<object>), new Type[] { typeof(T) });
    _data = (List<object>)sessionSerializer.ReadObject(sessionInputStream.AsStreamForRead());
}
```

## 添加 `SimulatedRandomStocksDetail.csv` 文件



若要将此应用转换为商业版 Windows 商店应用，您需要实现股票（已添加到观察列表）的实时更新。为此，您可以使用服务提供商（如 Microsoft Bing、Yahoo 或 Google）提供的股票更新服务（API）。为简化操作并聚焦核心主题——为 Windows 8 应用实现 MVVM 模式——我们不会针对“实时更新”集成此类服务；不过，我们将通过以下方式模拟“实时更新”场景：在项目存储的逗号分隔文件中添加若干股票详情值，并为观察列表中的每只新增股票随机选取这些值。

在 `Model` 文件夹下创建一个名为 `SimulatedRandomStocksDetail.csv` 的空文本文件。现在，您需要添加多行逗号分隔的数据，每行包含以下字段的逗号分隔值，顺序如下（先提及的字段在前，后提及的在后）：

- 股票当前价格（例如 30.30）
- 股票开盘价（例如 30.05）
- 今日股价变动——正值或负值（例如 +0.25）
- 范围——今日最高价和最低价（例如 30.33 - 30.05）
- 范围——52 周最高价和最低价（例如 32.95 - 24.26）

作为示例，我在文件中添加了以下值。

```
15.02,14.99,0.04,14.85 - 15.07,12.45 - 16.79
675,672.87,4.27,671.70 - 677.25,480.60 - 677.25
21.07,21.05,-0.05,20.94 - 21.10,14.02 - 21.19
30.30,30.05,0.25,30.33 - 30.05,32.95 - 24.26
640,636.34,11.77,638.81 - 648.19,354.24 - 648.19 
```

在下一章中，我们将实现代码来检索并显示这些值。

通过这一操作，我们完成了 FinanceHub 应用的轻量级模型类实现。正如您所注意到的，我们在本章中完成了所有后端编码，因此本章没有可视化的输出结果。不过，最佳实践是重新生成解决方案（按 `F6` 键），确保没有出现任何错误！

## 总结

在 MVVM 模型类中，封装了应用数据和相关的业务逻辑，从而最大限度地保证了数据的完整性和一致性。本章实现了一个轻量级模型类，定义了可序列化和反序列化的股票数据模型，并实现了添加和删除股票操作功能的先决条件。我们还学习了 .NET Framework 4.5 中引入的一些新特性，例如如何实现异步函数和 WinRT 类，以及与 `Windows.Storage` 类相关的方法和接口，该类支持本地数据存储和数据访问功能。

下一章是本书的核心部分，将实现 ViewModel，它将视图（在第 2 章中实现）和模型类（在本章中实现）连接起来，从而完成遵循 MVVM 模式的基于 XAML 的 FinanceHub Windows 8 应用的开发。

别忘了下载源代码。请访问第 3 章文件夹，查看我们在本章中开发的源代码。

# 第 4 章

![image](img/frontdot.jpg)

## 实现 ViewModel

您已进入开发第一个遵循 MVVM 设计模式的 Windows 8 XAML 应用的最后一步——实现 FinanceHub 应用的 ViewModel！

作为实现 ViewModel 的一部分，本章将：

- 首先构建 MVVM 框架，这需要为表示层（视图）和数据源（模型）之间的分离奠定基础。
- 然后实现 FinanceHub 应用的 ViewModel，这将创建一组属性，并将其与已构建的视图进行绑定。

这一实现最终将使我们连接到已实现的数据源（模型），并能够按照 MVVM 设计模式在我们的应用中填充股票和股票详情信息（视图）。为此，我们还将对当前的视图定义进行一些小的修改，在第 2 章中，我们为了演示目的硬编码了一些值。

## 为 FinanceHub 应用构建 MVVM 框架

随着 XAML 的引入以及 Windows 8、WPF 和 Silverlight 应用中 XAML 内数据绑定能力的增强，一种新的设计模式——模型-视图-视图模型（MVVM）应运而生。随之而来的是许多自定义 MVVM 框架的开发，例如 MVVM Light（*[`mvvmlight.codeplex.com/`](http://mvvmlight.codeplex.com/)* ）、Caliburn.Micro（*[`caliburnmicro.codeplex.com/`](http://caliburnmicro.codeplex.com/)* ）和 Cinch（*[`cinch.codeplex.com/`](http://cinch.codeplex.com/)* ），这些框架提供了预构建的辅助类，允许快速构建可扩展的基于 MVVM 模式的应用。如果您访问这些网站，您会注意到这些框架正在更新以支持 Windows 8 WinRT。您应该关注这些框架在支持 Windows 8 WinRT 开发方面的进展。我建议在这些框架成熟后，探索在基于 WinRT 的 LoB Windows 8 应用开发中使用其中一个框架。然而，为了在本书中学习 Windows 8 应用的 MVVM 实现，我们将实现构建任何基于 MVVM 的 Windows 8 XAML 应用所需的核心服务的最小功能集。

在本节中，我们将实现（或作为依赖项添加）以下五个核心服务，以构建我们应用的 MVVM 框架：

- **作为依赖项的 IoC 容器** – 控制反转（IoC）容器用于实现依赖注入。
- **EventAggregator 类** – 是一个已注册事件/消息的中央容器，支持发布/订阅模型，提供发布者和订阅者对象之间的解耦。
- **导航服务** – 通过将导航与视图分离并在 ViewModel 中启用它，提供抽象的导航。
- **ViewModel 定位器类** – 基于服务定位器模式，它提供了一种干净的方式来分配和初始化 ViewModel，并设置上下文中控件的 `DataContext`，遵循 IoC 和依赖注入的实现方法。
- **DelegateCommand 类** – 允许在 ViewModel 中创建类型安全且可绑定的可重用命令（使用 `ICommand` 接口）。

如果您重新回顾第 1 章中的“在 FinanceHub 项目中设置 MVVM 架构”部分，您会注意到我们创建了 `Dependencies` 和 `Infrastructure` 文件夹，我们将在本节中填充这些文件夹，以构建所需的 MVVM 框架。让我们在以下各节中逐一实现每个服务。

打开最新的 FinanceHub 项目（您上次在第 3 章中更新过的项目），在本章中实现 ViewModel。

### IoC 容器依赖项

构建面向服务和松散耦合服务的关键概念之一是将应用组件与其依赖项解耦。控制反转（IoC）是一种面向对象的设计实践，它允许在运行时进行对象耦合。在实现依赖注入时，您将使用 IoC，以便视图在运行时找到所需的 ViewModel。

对于 Microsoft .NET，许多 IoC 容器可用于 WPF 和 Silverlight 应用，最终也将可用于 WinRT。在本书中，我们将使用一个名为 `metroioc`（*[`metroioc.codeplex.com/`](http://metroioc.codeplex.com/)* ）的 codeplex 站点上提供的原生 WinRT IoC 容器，该容器可用于基于 Windows 8 WinRT 的应用。



![image](img/sq.jpg) **注意** 要了解 .NET 可用的 IoC 资源和依赖注入容器的详细信息，可以访问 Scot Hanselman 的博客 *[`www.hanselman.com/blog/ListOfNETDependencyInjectionContainersIOC.aspx`](http://www.hanselman.com/blog/ListOfNETDependencyInjectionContainersIOC.aspx)*。

将 `MetroIoc.dll` 文件添加到 `Dependencies` 文件夹

为了将 `metroioc` 容器作为依赖项添加到该项目，首先访问 *[`metroioc.codeplex.com/`](http://metroioc.codeplex.com/)* 并将 `MetroIoc.dll` 文件下载到本地计算机（任意位置）。浏览该文件夹，选中 `MetroIoc.dll` 文件，将其拖放到 Visual Studio 解决方案资源管理器中 `FinanceHub` 项目的 `Dependencies` 文件夹中。您会注意到 `MetroIoc.dll` 文件现已添加到您的 `Dependencies` 文件夹中。

将 `MetroIoc.dll` 文件作为引用添加到 `Reference` 文件夹

现在访问 `Reference` 文件夹，选择“添加引用”选项，将 `MetroIoc.dll` 添加为引用。此时会打开一个“引用管理器”窗口——选择“浏览”选项，单击“浏览”按钮，然后浏览到您在 `Dependencies` 文件夹下添加了 `MetroIoc.dll` 文件的项目路径。在“引用管理器”窗口中选择显示的 `MetroIoc.dll` 文件，然后单击“确定”将其作为引用添加到 `Reference` 文件夹下。

![image](img/sq.jpg) **注意** 在添加引用时，务必从项目的 `Dependency` 文件夹中选择 `MetroIoc.dll` 文件，而不是其他任何位置。这将使用相对路径（而非绝对路径）将此文件添加为引用。因此，它应适用于任何项目结构。

现在，您已准备就绪，可以使用 `MetroIoC` 容器来实现依赖注入，这将在后续创建 `ViewModelLocator` 类时实现。

## EventAggregator 类

如图 4-1 所示，事件聚合器服务是一个已注册事件/消息的中央容器，它支持发布/订阅模型，以在发布者（事件/消息的方法）和订阅者（用于消费的事件/消息）对象之间提供解耦。

![9781430249085_Fig04-01.jpg](img/9781430249085_Fig04-01.jpg)

图 4-1. 支持事件/消息发布/订阅模型的事件聚合器服务

### 向 `Infrastructure` 文件夹添加一个空白的 `EventAggregator.cs` 类

在进一步详细说明如何实现事件聚合器类之前，首先选中 `Infrastructure` 文件夹，并添加一个名为 `EventAggregator.cs` 的新空白类。

现在，删除该类不需要的以下两个引用。

```
using System.Text;
using System.Threading.Task;
```

接下来，添加实现 `EventAggregator` 类所需的以下引用。

```
using System.Reflection;
```

最后，删除定义空白 `EventAggregator` 类的以下代码行，因为我们将在下一节中利用 Caliburn.Micro 框架中的代码。

```
class EventAggregator
{
}
```

### 利用 Caliburn.Micro 框架

Microsoft 提供了一个 `EventAggregator` 类，该类实现了一个 `IEventAggregator` 接口，用于获取事件类型的实例。您可以选择使用 Prism 的 `EventAggregator` 实现；然而，它的依赖关系跨越了 Prism 框架的多个类，因此实现起来较为复杂。相反，我们将利用 codeplex 上现有的 Caliburn.Micro 框架（*[`caliburnmicro.codeplex.com/`](http://caliburnmicro.codeplex.com/)* ）中的 `EventAggregator` 实现，该框架遵循观察者模式来实现发布-订阅模型。您需要向聚合器注册一个消息处理程序，它将发送您已订阅的消息。它使用 `WeakReference` 来实现发布和订阅模型，从而克服了使用事件时可能出现的内存泄漏等问题。

访问 *[`caliburnmicro.codeplex.com/`](http://caliburnmicro.codeplex.com/)* 网站，并单击 `SOURCE CODE` 选项卡。您应该会在左侧看到一个源代码树，以及右上角菜单中的一个 `Download` 链接。只需单击页面右侧的 `Download` 链接，即可将完整源代码下载到本地计算机。

下一步是解压源代码，从 Caliburn.Micro 框架中找出与 `EventAggregator` 相关的类，然后对其应用单例模式，使其易于在我们的应用程序中使用。您可以通过以下步骤实现：

1.  将下载的 `caliburnmicro-40cc11e10a6c.zip` 文件解压到计算机上的任意位置。您会注意到源代码将被解压到 `caliburnmicro-40cc11e10a6c` 文件夹下。请注意，文件名（以及文件夹名）在您下载时可能有所不同，这取决于 codeplex 网站上的最新更新。
2.  打开位于 `src` 文件夹中的 `Caliburn.Micro.Silverlight` 文件夹。请注意，在编写本书时，WinRT 版本的更新是在此文件夹下进行的；这在 Caliburn.Micro 框架的未来版本中可能会发生变化。您应继续访问 codeplex 网站以获取最新的更改。
3.  在 `Caliburn.Micro.Silverlight` 文件夹中找到与事件聚合器相关的两个类，名称分别为 `EventAggregator.cs` 和 `ExtensionMethods.cs`。
4.  打开 `ExtensionMethods.cs`（在记事本或 Visual Studio 中），找到并复制一个适用于 `IEnumerable<T>` 的静态扩展方法 `Apply<T>`，然后将其粘贴到 `FinanceHub.Infrastructure` 命名空间下的空白 `EventAggregator.cs` 中，作为一个名为 `ExtensionMethods` 的静态类。

```
    /// <summary>
    /// 框架使用的通用扩展方法。
    /// 从 Caliburn.Micro 框架复制
    /// </summary>
    public static class ExtensionMethods
    {
        /// <summary>
        /// 将操作应用于列表中的每个元素。
        /// </summary>
        /// <typeparam name="T">可枚举项的类型。</typeparam>
        /// <param name="enumerable">要枚举的元素。</param>
        /// <param name="action">要应用于列表中每个项的操作。</param>
        public static void Apply<T>        (this IEnumerable<T> enumerable, Action<T> action)
        {
            foreach (var item in enumerable)
            {
                action(item);
            }
        }
    }
```



5.  接下来，从框架中打开 `EventAggregator.cs`（使用记事本或 Visual Studio 均可），并将该类复制并粘贴到 FinanceHub 的 `EventAggregator.cs` 中。请注意，我们使用的是整个类，因此不会对完整代码进行解释，而是仅关注我们将要进行的修改，以简化实现。你可以访问 codeplex 站点上的文档，以更深入地了解 Caliburn.Micro 框架的实现。

6.  我们要做的第一个修改是移除支持 WinRT 之外的额外代码，这并非我们的目标所需。找到预处理指令 `#If WinRT`，我们将保留该指令下的代码，但移除 `#If WinRT` 指令语句本身，因为我们只需要支持 WinRt 选项。接下来，找到用于 Silverlight 特定实现的预处理指令 `#else`。选中 `#else` 指令及其下方的代码并将其移除。最后，还要移除不需要的 `#if` 和 `#end if` 指令。现在，是时候应用我们的自定义代码了，该代码将为 `EventAggregator` 类实现单例模式，并公开一个类型为 `IEventAggregator` 的静态属性 `Instance`。我们将使用这个 `Instance` 来发布和订阅事件，这些事件来自我们将在本章后面开发的视图模型。在 `EventAggregator` 类实现的起始位置添加以下代码：

```
    /// <summary >
    private static IEventAggregator instance;

/// <summary>
    /// 获取单例实例。
    /// </summ ary>
    public static IEventAggregator Instance
    {
        get
        {
            if (instance == null)
                {
                    instance = new EventAggregator();
                }
            re
    turn instance;
        }
    } 
```

我们完成了 `EventAggregator` 类的实现；现在保存项目并编译，确保没有编译错误。

**导航服务**

在遵循 MVVM 模式时，我们需要实现一个抽象的导航服务，该服务能够从 ViewModel 导航到指定页面，而不是在 View 中实现。由于导航方法在带有 Frame 控件的 View 中可用，因此需要将这些方法抽象化，并以一种也能从 ViewModel 实现导航的方式公开。好消息是，如果你有使用 MVVM 模式开发 Silverlight 导航应用程序或 Windows Phone 7 应用程序的经验，那么你一定使用过 `NavigationService` 来从 ViewModel 类提供 View 的导航。Windows 8 应用程序在实现 `INavigationService` 接口时采用了类似的实现方法，但略有改动。让我们开始吧！

**添加 `INavigationService` 接口**

导航服务与 View 相关，因为它使用了 `Page` 基类的 `Frame` 对象。有些实现会将 `Frame` 对象传递给 ViewModel，从而使 ViewModel 了解 View！然而，这违反了关注点分离的原则。这也限制了 View 和 ViewModel 类必须位于同一项目中，无法将它们开发为不同的库。为了克服这些问题，有多种 `NavigationService` 的实现，它们遵循抽象的 `INavigationService` 接口，定义了基本的导航方法。然后将此服务注入 ViewModel，从而允许从 ViewModel 在视图之间进行导航。

在 `Infrastructure` 文件夹下添加一个名为 `INavigationService.cs` 的新空白接口。首先，你需要添加以下额外的引用，这些引用将支持由 `Page` 和 `Frame` 类发起的导航事件：

```
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Navigation;
```

在最简单的场景中，你将实现能够支持以下导航功能的导航服务接口：

*   导航到指定页面
*   使用导航历史记录访问上一页
*   在导航发生时收到通知，并在需要时允许取消导航

通常，你可能已经为 WPF/Silverlight 或 Windows Phone 应用程序实现了以下 `INavigationService` 接口，该接口可以支持上述导航功能：

```
public interface INavigationService
{
    void InitializeFrame(Frame frame);
    event NavigatingCancelEventHandler Navigating;
    bool Navigate(Uri pageUri);
    bool Navigate(Uri pageUri, object parameter);
    void GoBack();
}
```

然而，当你为 Windows 8 应用程序编写导航服务时，在向 `Navigate` 方法传递参数方面略有不同。WinRT 不使用 `uri` 进行导航，而是使用实际的 `Type` 对象，从而实现强类型导航。因此，举例来说，你可以像下面这样定义 `Navigate` 方法（至少如此）：

```
bool Navigate(Type type);
bool Navigate(Type type, object parameter);
```

遵循最佳实践来组织项目结构，使其能够将 XAML 页面（视图）和视图模型放在不同的程序集中，并通过将类型作为 `string` 传递来扩展上述 `Navigate` 方法的定义。

添加以下代码来为我们的项目定义 `Navigate` 方法：

```
bool Navigate(string type);
bool Navigate(string type, object parameter);
```

**添加 `NavigationService` 类**

为了实现 `INavigationService` 接口中定义的实际方法，选择 `Infrastructure` 文件夹，添加一个名为 `NavigationService.cs` 的新空白类，并添加以下额外的引用，这些引用将支持由 `Page` 和 `Frame` 类发起的导航事件：

```
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Navigation;
```

以下代码片段展示了此类的实现，其含义非常清晰。如果你快速浏览一下，就会发现它实现了以下功能：

*   为 `Navigating` 事件注册一个处理程序，并将该事件转发给正在监听的视图模型（如果有的话）。
*   实现 `Navigate` 方法，该方法使用 `Frame.Navigate` 方法来加载由数据类型指定的内容。
*   实现 `GoBack` 方法，该方法使用 `Frame.GoBack` 方法导航到后退导航历史记录中的最近一项。

```
namespace FinanceHub.Infrastructure
{
    public class NavigationService : INavigationService
    {
        private Frame _mainFrame;
        public event NavigatingCancelEventHandler Navigating;

public void InitializeFrame(Frame frame)
        {
            _mainFrame = frame;
        }

public bool Navigate(string type, object parameter)
        {
            return _mainFrame.Navigate                (Type.GetType(type), parameter);
        }

public bool Navigate(string type)
        {
            return _mainFrame.Navigate(Type.GetType(type));
        }

public void GoBack()
        {
            if (_mainFrame.CanGoBack)
            {
                _mainFrame.GoBack();
            }
        }
     }
} 
```

我们完成了导航服务的实现；现在保存项目并编译，确保没有编译错误。请注意，这次你可能会收到一个关于 `Navigating` 事件未使用的警告，这很正常，因为我们还没有使用它。所以不用担心！

![image](img/sq.jpg) **注意** 当你使用 `Navigate` 方法的 `string` 版本时，必须小心谨慎；你必须指定完全限定的名称，如下所示：

`navigationService.Navigate("FinanceHub.StockDetails");`

**实现 ViewModelLocator 类**



## 实现 ViewModel 和 DelegateCommand 类

实现 `ViewModelLocator` 类的一个关键优势在于，你不仅可以通过利用 IoC 和依赖注入实现方法来分配和初始化 ViewModel，并为上下文中的控件设置 `DataContext`，还可以为 Visual Studio 甚至 Expression Blend 提供设计时数据或设计时 ViewModel 实例！

要创建 `ViewModelLocator` 类，首先选择 `Infrastructure` 文件夹，添加一个名为 `ViewModelLocator.cs` 的新空白类，并添加以下附加引用，这些引用将支持使用 `MetroIoc` 作为类型容器，为不同视图的数据绑定实现 ViewModel。

```
using FinanceHub.Model;
using FinanceHub.Infrastructure;
using FinanceHub.ViewModel;
using MetroIoc;
```

首先，我们需要创建一个容器并将其注册到 IoC，以便稍后用于注册和解析其他 ViewModel 类型和实例。为此，定义一个类型为 `IContainer` 的私有 `Lazy` 类实例。请注意，`Lazy` 初始化发生在首次访问 `Lazy<IContainer>.Value` 属性时。`CreateContainer` 方法使用 `MetroIoC` 提供的原生 `MetroContainer` 类来初始化该实例。最后，我们在类的构造函数中初始化这个私有的容器实例。

```
private Lazy<IContainer> container;
public IContainer Container
{
    get { return container.Value; }
}

public ViewModelLocator()
{
    container = new Lazy<IContainer>(CreateContainer);
}

private IContainer CreateContainer()
{
    var container = new MetroContainer();

    container.RegisterInstance(container);
    container.RegisterInstance<IContainer>(container);
    container.Register<INavigationService, NavigationService>
        (lifecycle: new SingletonLifecycle());
    return container;
}
```

请注意，这里我们使用 `MetroIoc` 的 `RegisterInstance` 方法注册了 `MetroContainer` 的实例。同时，我们还使用 `MetroIoc` 的 `Register` 方法并将生命周期指定为 `SingletonLifecycle`，将 `NavigationService` 注册为单例。

我们已经完成了 `ViewModelLocator` 类的实现；现在可以保存项目并进行编译，以确保没有编译错误。在实现 ViewModel 类的过程中，我们将重新访问此类，以定义与 ViewModel 类相关的属性，这些属性将用于与相应视图的绑定。

### 实现 `DelegateCommand` 类

作为 XAML 开发人员，您可能已经了解并可能实现过委托命令类，该类允许您使用 `ICommand` 接口在不同的 ViewModel 中创建类型安全且可绑定的可重用命令。

要创建委托命令类，首先选择 `Infrastructure` 文件夹，添加一个名为 `DelegateCommand.cs` 的新空白类，并添加以下附加引用以支持所需的实现。

```
using System.Diagnostics;
using System.Diagnostics.CodeAnalysis;
using System.Windows.Input;
using Windows.UI.Xaml.Input;
```

现在，使用 `ICommand` 接口实现一个可重用的命令，该命令主要接受两个委托：

- 当调用 `ICommand.Execute(Object param)` 时，调用第一个委托。
- 当调用 `ICommand.CanExecute(Object param)` 时，第二个委托评估命令的状态。

您还必须实现一个方法（在我们的例子中命名为 `RaiseCanExecuteChanged()`），该方法会触发 `CanExecuteChanged` 事件。这会导致 UI 元素重新评估命令的 `CanExecute()`。

以下代码片段演示了上述 `DelegateCommand` 类的实现：

```
public class DelegateCommand : ICommand
{
    private readonly Action<object> _execute;
    private readonly Func<bool> _canExecute;

    /// <summary>
    /// 初始化 DelegateCommand 类的新实例，该实例始终可以执行。
    /// </summary>
    /// <param name="execute">执行逻辑。</param>
    /// <exception cref="ArgumentNullException">
    /// 如果 execute 参数为 null。</exception>
    public DelegateCommand(Action<object> execute)
        : this(execute, null)
    {
    }

    /// <summary>
    /// 初始化 DelegateCommand 类的新实例。
    /// </summary>
    /// <param name="execute">执行逻辑。</param>
    /// <param name="canExecute">执行状态逻辑。</param>
    /// <exception cref="ArgumentNullException">
    /// 如果 execute 参数为 null。</exception>
    public DelegateCommand(Action<object> execute, Func<bool> canExecute)
    {
        if (execute == null)
        {
            throw new ArgumentNullException("execute");
        }

        _execute = execute;
        _canExecute = canExecute;
    }

    /// <summary>
    /// 定义确定命令是否可以在其当前状态下执行的方法。
    /// </summary>
    /// <param name="parameter">
    /// 此参数将作为命令参数传递</param>
    /// <returns>如果此命令可以执行，则为 true；否则为 false。</returns>
    [DebuggerStepThrough]
    public bool CanExecute(object parameter)
    {
        return _canExecute == null ? true : _canExecute();
    }

    /// <summary>
    /// 定义调用命令时要调用的方法。
    /// </summary>
    /// <param name="parameter">
    /// 此参数将作为命令参数传递</param>
    public void Execute(object parameter)
    {
        if (CanExecute(parameter))
        {
            _execute(parameter);
        }
    }

    /// <summary>
    /// 当发生影响命令是否应执行的变化时发生。
    /// </summary>
    public event EventHandler CanExecuteChanged;

    /// <summary>
    /// 引发 <see cref="CanExecuteChanged" /> 事件。
    /// </summary>
    public void RaiseCanExecuteChanged()
    {
        var handler = CanExecuteChanged;
        if (handler != null)
        {
            handler(this, EventArgs.Empty);
        }
    }
}
```

我们已经完成了 `DelegateCommand` 类的实现；现在可以保存项目并进行编译，以确保没有编译错误。

### 实现 ViewModel 类

到目前为止，我们已经完成了 MVVM 框架的实现，该框架是构建表示层（视图）和数据源（模型）之间分离的基础。下一步也是最后一步，是在 FinanceHub 应用程序的 `ViewModel` 文件夹下实现以下 ViewModel，这些 ViewModel 将创建属性集合并将其与构建的视图绑定。

- **StocksPageViewModel**——是一个主要的 ViewModel 类，主要绑定所有关键股票相关视图——`StocksPage` 视图、`StockInfoView` 视图和 `StockDetails` 视图——以显示股票及相关信息。
- **StockViewModel**——是一个简单的 ViewModel 类，用于绑定股票，以确定股票是否被选中用于 `RemoveStock` 视图。
- **AddRemoveStockModel**——ViewModel 类将绑定 `AddStock` 和 `RemoveStock` 视图，以实现股票的添加和删除。

让我们实现上述 ViewModel 类，并更改相应的视图，以将视图与 ViewModel 绑定。

#### `StocksPageViewModel` ViewModel

股票页面视图模型类是一个关键的 ViewModel 类，主要绑定所有股票相关视图——`StocksPage` 视图、`StockInfoView` 视图和 `StockDetails` 视图——以显示股票及相关信息。

#### 添加 `StocksPageViewModel` 类

要创建股票页面视图模型类，首先选择 `ViewModel` 文件夹，添加一个名为 `StocksPageViewModel.cs` 的新空白类，并添加以下附加引用以支持所需的实现：



```csharp
using System.Windows.Input;
using System.Collections.ObjectModel;
using Windows.UI.Xaml.Controls.Primitives;
using System.Runtime.Serialization;
using FinanceHub.Common;
using FinanceHub.Model;
using FinanceHub.Infrastructure;
```

派生`StocksPageViewModel`类自`BindableBase`基类，该基类通过实现`INotifyPropertyChanged`接口提供变更通知的实现。`BindableBase`类由 Visual Studio 自动添加到`Common`文件夹中。

```csharp
public class StocksPageViewModel: BindableBase
```

接下来定义一个`ObservableCollection<Stock>`类型的属性及其支持字段，如下所示：

```csharp
private ObservableCollection<Stock> stocks;

public ObservableCollection<Stock> Stocks
{
    get
    {
        return this.stocks;
    }
    internal set
    {
        this.stocks = value;
        this.OnPropertyChanged("Stocks");
    }
}
```

最后，定义`StocksPageViewModel`构造函数，如下所示，它将初始化`stocks`集合和`navigationService`。

```csharp
private INavigationService navigationService;

public StocksPageViewModel(INavigationService navigationService)
{
    this.Stocks = new ObservableCollection<Stock>();
    this.navigationService = navigationService;
}
```

## 更新`ViewModelLocator`类

重新访问`Infrastructure`文件夹，打开现有的`ViewModelLocator`类。在进行其他更改之前，首先添加对 ViewModel 的引用。

```csharp
using FinanceHub.ViewModel;
```

由于我们在 XAML 中将`ViewModelLocator`定义为资源，因此定义的属性将为相应视图/页面的`DataContext`属性提供绑定。所以我们需要更新`ViewModelSelector`类，添加`StocksPageViewModel`作为属性。请注意，IoC 将负责传递此类所需的依赖项，即`StocksPageViewModel`类构造函数的`NavigationService`参数。我们只需向 IoC 注册依赖项，以便 IoC 了解此依赖关系，并能在`StocksPageViewModel`中通过构造函数注入它们。我们在创建`ViewModelLocator`类时已经向 IoC 注册了`INavigationService`类型。稍后我们将在`App.xaml.cs`中将`Frame`属性分配给此`NavigationService`类。请注意，这里我们使用`MetroIoc`的`RegisterInstance`方法将`Stocks`集合的实例注册为`IList<Stock>`，以便稍后我们可以使用相同的注册类型从 IoC 中检索它，用于`RemoveStock`视图。我们使用`MetroIoc`的`Resolve`方法来解析导航服务接口类型。

```csharp
public StocksPageViewModel StocksPageViewModel
{
    get
    {
        var VM = Container.Resolve<StocksPageViewModel>();
        Container.RegisterInstance<IList<Stock>>(VM.Stocks);
        return VM;
    }
}

public INavigationService NavigationService
{
    get { return Container.Resolve<INavigationService>(); }
}
```

请注意，此处`Container.Resolve` for `INavigationService`将返回`NavigationService`类的单例实例，该实例是在我们实现基本`ViewModelLocator`类时在`ViewModelLocator`类中定义的。

## 更新`App.xaml`文件以添加`ViewModelLocator`作为键控资源

最后，打开项目的`App.xaml`文件，将`ViewModelLocator`添加为键控资源，使其在应用程序级别可用，以便设置数据上下文并绑定到所需的 ViewModel 类。

为此，我们首先必须定义 xml 命名空间`infra`，如下所示，指向项目`Infrastructure`文件夹中可用的`ViewModelLocator`类：

```xml
<Application
    x:Class="FinanceHub.App"
    xmlns=" http://schemas.microsoft.com/winfx/2006/xaml/presentation  "
    xmlns:x=" http://schemas.microsoft.com/winfx/2006/xaml  "
    xmlns:infra="using:FinanceHub.Infrastructure"
    xmlns:local="using:FinanceHub">
```

接下来，在现有的`AppName`键控资源之后立即添加一个键控资源`ViewModelLocator`，如下所示：

```xml
<infra:ViewModelLocator x:Key="ViewModelLocator"/>
```

## 在应用程序级别设置`DataContext`

如果您还记得，我们有`MainPage.xaml`，它充当应用程序的 MasterPage。我们将使用`ViewModelLocator`设置其`DataContext`属性。因此，所有在`AppFrame`（`AppFrame`在`MainPage.xaml`中定义为`Frame1`，在第 2 章实现 View 时讨论过）中加载的页面都将继承此值，从而可以绑定到`StocksPageViewModel`类的单个实例。

访问项目的`View`文件夹，打开现有的`MainPage.xaml`页面，并添加以下高亮显示的`DataContext`。

```xml
<Page
    x:Class="FinanceHub.View.MainPage"
    IsTabStop="false"
    DataContext="{Binding StocksPageViewModel,
        Source={StaticResource ViewModelLocator}}"
    xmlns=" http://schemas.microsoft.com/winfx/2006/xaml/presentation  "
    xmlns:x=" http://schemas.microsoft.com/winfx/2006/xaml  "
    xmlns:local="using:FinanceHub.View"
    xmlns:d=" http://schemas.microsoft.com/expression/blend/2008  "
    xmlns:mc=" http://schemas.openxmlformats.org/markup-compatibility/2006  "
    mc:Ignorable="d" Margin="-1,0,1,0">
```

## 从`StocksPage.xaml`和`StockDetails.xaml`视图中移除默认绑定和资源

当我们为 Windows 8 应用程序创建 ItemsPage 或 SplitPage 类型的页面时，这些页面的模板已经为我们提供了绑定，以便开始使用示例数据。现在是时候移除这些默认绑定，以便它可以绑定到创建的 stocks 绑定。

访问项目的`View`文件夹，打开现有的`StocksPage.xaml`页面，并移除高亮显示的默认绑定`DataContext`。

```xml
<common:LayoutAwarePage
    x:Name="pageRoot"
    x:Class="FinanceHub.View.StocksPage"
    DataContext="{Binding DefaultViewModel,
        RelativeSource={RelativeSource Self}}"
    IsTabStop="false"
    ---
    --->
```

现在打开`StockDetails.xaml`页面，并移除类似的默认绑定`DataContext`。

接下来重新访问`StocksPage.xaml`页面，找到`Page.Resources`，并将名为`itemsViewSource`的资源的绑定更改为指向`Items`中的`Stocks`集合，如下所示：

```xml
<Page.Resources>
    <!-- 此页面显示的项集合 -->
    <CollectionViewSource
        x:Name="itemsViewSource"
        Source="{Binding Stocks}" />
</Page.Resources>
```

同时对`StockDetails.xaml`页面进行相同的更改。

## 清理`StocksPage`视图的代码隐藏

让我们在代码隐藏中进行一些清理，以移除视图中之前硬编码的内容。

访问项目的`View`文件夹，打开现有的`StocksPage.xaml.cs`代码隐藏文件，并执行以下操作：

*   首先找到并移除本地的`Stock`类，因为我们不再需要它。
*   接下来找到`LoadState`方法，并移除该方法中的所有现有代码。

现在打开`StockDetails.xaml.cs`代码隐藏页面，找到`LoadState`方法，并移除以下代码行：

```csharp
var collection = new ObservableCollection<Stock>();
collection.Add(new Stock
    { Symbol = "MSFT",
    OpenPrice = 30.05M,        
    Change = 0.25M,        
    CurrentPrice = 30.30M });
this.DefaultViewModel["Items"] = collection;
```

我们完成了清理工作；现在是时候保存项目并编译它，以确保没有编译错误。此时，如果您运行应用程序，您应该会看到一个空白应用程序，如图 4-2 所示，没有股票磁贴。

![9781430249085_Fig04-02.jpg](img/9781430249085_Fig04-02.jpg)

图 4-2.  绑定了 FinanceHub 应用程序，没有股票磁贴

## 通过 ViewModel 使用 Stocks 集合显示股票

此时，我们已经将视图与`Stocks`集合绑定，因此如果您在`Stocks`集合中添加一个或多个示例股票，您将能够在视图中看到它们作为磁贴显示！

解析`SimulatedRandomStocksDetail.csv`文件



## 解析股票数据文件

首先，让我们编写用于解析示例股票数据文件的代码——我们在上一章添加到`Model`文件夹下的`SimulatedRandomStocksDetail.csv`文件。该文件为用户输入的股票代码提供随机股票值。与任何 CSV 文件解析器一样，我们将在`Common`文件夹中的现有`LocalStorageHelper`类中创建一个新的异步函数`GetRandomStockData`，它将异步地将 CSV 文件解析为`Stock`类型的集合。

访问`Common`文件夹并打开`LocalStorageHelper`类，首先添加以下引用，以便我们可以访问`Stock`类：

```csharp
using FinanceHub.Model;
```

接下来添加以下代码来演示`GetRandomStockData`和`GetRandomStockDataAsync`函数：

```csharp
public async static Task<IEnumerable<Stock>> GetRandomStockData()
{
    return await GetRandomStockDataAsync();
}

static async private Task<IEnumerable<Stock>> GetRandomStockDataAsync()
{
    var stocks = new List<Stock>();
    var data = new List<string[]>();
    var result = await Windows.Storage.PathIO.
        ReadTextAsync("ms-appx:///Model/SimulatedRandomStocksDetail.csv ");
    var stringdata = result.Replace("\r", string.Empty);
    foreach (var line in stringdata.Split('\n'))
    {
        data.Add(line.Split(','));
    }

    foreach (var item in data)
    {
        stocks.Add(new Stock
        {
            CurrentPrice = Decimal.Parse(item[0]),
            OpenPrice = Decimal.Parse(item[1]),
            Change = Double.Parse(item[2]),
            DaysRange = item[3],
            Range52Week = item[4]
        });
    }
    return stocks.AsEnumerable();
}
```

新引入的`Windows.Storage.PathIO`类提供了使用文件的绝对路径或 URI 读取和写入文件的辅助方法。如上所示，我们使用了`Windows.Storage.PathIO.ReadTextAsync`方法来读取`SimulatedRandomStocksDetail.csv`文件，然后将每条记录作为新的`Stock`实例存储在`stocks`集合中。

在 Visual Studio 构建项目时，添加的`SimulatedRandomStocksDetail.csv`文件的行为取决于该文件的`BuildAction`属性值。当你添加`SimulatedRandomStocksDetail.csv`文件时，其`BuildAction`属性将设置为`None`，因此该文件不会在构建过程中被编译，也不会包含在项目输出中。我们需要将此文件包含在构建项目的输出中，但它不需要被编译。选择此文件并在 Visual Studio 中打开“属性”窗口。你应该看到`BuildAction`属性设置为`None`；选择下拉菜单并将属性值更改为`Content`，这将把文件包含到项目输出中，但不会作为构建过程的一部分进行编译。

## 显示默认股票

现在我们需要设置代码，以便能够调用`GetRandomStockData`函数，随机映射可用的股票，并通过更新现有的`StocksPageViewModel`类将它们绑定到视图。让我们开始吧！

访问`ViewModel`文件夹并打开`StocksPageViewModel`类，添加一个新的异步`LoadData`方法，该方法将调用`GetRandomStockData`并将检索到的股票数据存储到集合中，同时添加 MSFT 股票及相关随机信息作为默认示例股票。以下是相关代码：

```csharp
private IEnumerable<Stock> randomStockData;

private async void LoadData()
{
    this.randomStockData = new ObservableCollection<Stock>
        (await LocalStorageHelper.GetRandomStockData());
    this.Stocks.Add(this.GetNewStock("MSFT"));
}
```

如果你注意到，`LoadData`方法调用了`GetNewStock`方法，该方法基本上会初始化并返回传入的股票代码及其随机股票数据（从 CSV 文件中检索）。以下代码展示了`GetNewStock`方法：

```csharp
private Stock GetNewStock(string symbol)
{
    System.Random RndNumber = new System.Random();
    int index = RndNumber.Next(0, 4);
    var newStock = this.randomStockData.ElementAt(index);
    newStock.Symbol = symbol;
    return newStock;
}
```

请注意，我们使用`System.Random`方法从`randomStockData`集合中随机选择股票值。

最后一步是在初始化时调用`LoadData`方法来显示股票。为此，你需要在`StocksPageViewModel`类的构造函数中（如下所示）在`Stocks`集合初始化之后调用`LoadData`方法。

```csharp
public StocksPageViewModel(INavigationService navigationService)
{
    this.Stocks = new ObservableCollection<Stock>();
    this.navigationService = navigationService;
    this.LoadData();
}
```

稍作停顿。我们已经完成了 ViewModel 基础实现的构建，用于显示股票信息。保存并构建项目，然后按`F5`运行项目。你现在应该在 StocksPage 视图中看到 MSFT 股票磁贴，如图 4-3 所示，该磁贴由 CSV 文件中的随机值填充。请注意，运行项目时可能会得到不同的值，因为它会从 CSV 文件中随机选择一条股票记录。

![9781430249085_Fig04-03.jpg](img/9781430249085_Fig04-03.jpg)

图 4-3. 在 StocksPage 视图中显示的绑定股票

现在，如果你点击 MSFT 股票磁贴，你应该会看到 StockDetails 视图，显示从 CSV 文件检索到的 MSFT 股票详细信息。请注意，运行项目时可能会得到不同的值，因为它会从 CSV 文件中随机选择一条股票记录。另外，请记住，目前我们只绑定了磁贴，而没有绑定股票信息，股票信息仍然是硬编码的（如第 2 章所述），稍后将在本章中进行更改。

## 持久化股票状态

然而，如果你访问“添加和删除股票”应用程序栏，你会注意到：

- 由于我们尚未实现与删除股票相关的 ViewModel，MSFT 股票不会显示在“删除股票”浮出控件中
- 你无法使用“添加股票”浮出控件添加和持久化股票

在本节中，我们将实现必要的代码，将应用程序的状态持久化到本地存储，以便下次启动应用程序时，它会显示之前添加的股票代码，并从 CSV 文件中分配随机值。为此，我们将异步调用我们在第 3 章中开发的`LocalStorageHelper`类的`Save`和`Restore`函数。

首先打开`App.xaml.cs`文件，让我们添加代码以在应用程序挂起或终止时保存`Stock`集合。为此，我们需要在`App.xaml.cs`文件中现有的`OnSuspending`事件中添加/更新以下高亮显示的保存集合的代码。该代码将`Stock`集合序列化到本地存储。

```csharp
using FinanceHub.Model;
using FinanceHub.Infrastructure;
using FinanceHub.Common;

public static ViewModelLocator ViewModelLocator
{
    get { return (ViewModelLocator)Current.Resources["ViewModelLocator"]; }
}

private async void OnSuspending(object sender, SuspendingEventArgs e)
{
    var deferral = e.SuspendingOperation.GetDeferral();
    //TODO: 保存应用程序状态并停止任何后台活动

    var stocks = ViewModelLocator.Container.Resolve<IList<Stock>>();
    LocalStorageHelper.Data.Clear();
    foreach (var item in stocks)
    {
        LocalStorageHelper.Data.Add(item);
    }
    await LocalStorageHelper.Save<Stock>();

    deferral.Complete();
}
```



重新审视位于`ViewModel`文件夹下的`StocksPageViewModel`类的`LoadData`方法，并更新它（高亮部分），使其能够恢复应用程序的先前状态并填充股票数据（如果存在一只或多只股票）；否则，显示`MSFT`股票作为默认股票。

```csharp
private async void LoadData()
{
    this.randomStockData = new ObservableCollection<Stock>
        (await LocalStorageHelper.GetRandomStockData());

    await LocalStorageHelper.Restore<Stock>();

    if (LocalStorageHelper.Data.Count > 0)
    {
        foreach (Stock item in LocalStorageHelper.Data)
        {
            this.Stocks.Add(item);
        }
    }
    else
    {
        this.Stocks.Add(this.GetNewStock("MSFT"));
    }
}
```

目前，由于我们尚未实现添加和删除股票的视图模型，我们将在开发添加/删除股票的视图模型时再次回顾状态持久化。

编译并运行项目，确保没有出现任何错误。您应该仍然会得到与图 4-3 和图 4-4 相同的输出。

![9781430249085_Fig04-04.jpg](img/9781430249085_Fig04-04.jpg)

图 4-4. 在`StockDetails`视图中显示的绑定股票详情

![image](img/sq.jpg) **注意** 此时，当您首次编译并运行项目时，可能会在`StocksPageViewModel`类的`LoadData`方法中使用的`Restore`方法上遇到错误。这可能是当前 WinRT RC 版本的一个缺陷。我找到的解决方案是首先注释掉`await LocalStorageHelper.Restore<Stock>( );`这一行，然后运行项目。此时，您应该不会遇到任何错误。现在，从调试控制菜单（仅在运行项目时出现）中选择“挂起并关闭”选项，这将挂起然后关闭应用程序。重新访问该类并取消注释`Restore`方法，从此以后您应该不会再遇到错误。

## 在股票详情页面中连接股票信息

到目前为止，我们绑定了基本内容以在启动页面显示股票磁贴，并将数据持久化到本地存储。现在，我们将连接导航到`StockDetails`页面，以显示所选股票的详细信息。为此，我们需要为名为`itemGridView`的`GridView`控件的`ItemClick`事件设置绑定。由于 Windows 8 发布预览版和 Blend 5 发布预览版尚不支持`EventToCommand`行为，并且 Blend 行为和触发器尚不可用于绑定到除`Command`之外的事件，我们将创建一个附加属性帮助类来克服此限制，并允许将`ItemClick`事件绑定到我们的 ViewModel `StocksPageViewModel`的`ICommand`实现。

首先，在`Common`文件夹中创建一个名为`ItemClickHelper`的新`public`类，并添加以下额外的引用以支持我们的需求：

```csharp
using System.Windows.Input;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
```

您可能知道，Visual Studio 附带了一组代码片段，其中之一用于创建依赖/附加属性。因此，我们不必从头开始编写（这有点复杂），而是使用此功能。您需要按照以下步骤更新`ItemClickHelper`类，以创建一个名为`Command`的附加属性：

*   在`ItemClickHelper`类内部，输入`propa`（用于定义附加属性的代码片段），然后按两次 TAB 键。它将创建用于定义附加属性的完整代码！现在您还会注意到，自动添加的代码的某些部分以黄色背景高亮显示。我们需要在那里提供适当的详细信息，以根据我们的需求完成附加属性的定义。
*   首先，您会注意到`GetMyProperty`方法中的`int`部分被选中；输入`ICommand`并按 TAB 键。您会注意到整个代码中都进行了相应的更改。
*   接下来，它将选中`GetMyProperty`方法中的`MyProperty`部分，输入`Command`以创建属性名称`GetCommand`。整个代码中都进行了相应的更改。
*   接下来，选择将移至`ownerclass`；输入`ItemClickHelper`并按 TAB 键。
*   接下来，选择将移至`PropertyMetaData`标签内的`0`。输入`null, CommandPropertyChanged`。

您会注意到`CommandPropertyChanged`方法尚未定义，所以我们现在就来定义它。此方法是一个回调，每当`Command`属性的值发生变化时，依赖属性系统都会触发该回调。我们将连接`ListViewBase`控件的`ItemClick`事件处理程序，该控件将支持正常视图的`GridView`控件和贴靠视图的`ListViewControl`，如下所示。

```csharp
private static void CommandPropertyChanged
    (DependencyObject d, DependencyPropertyChangedEventArgs e)
{
    // 附加点击处理程序
    (d as ListViewBase).ItemClick += ItemClickHelper_ItemClick;
}
```

要实现如下所示的`ItemClickHelper_ItemClick`事件处理程序，我们将使用`Command`附加属性执行绑定的命令。当`ItemClick`事件发生时，这将向`StocksPageViewModel`类中的`ICommand`实现发送一个触发器。

```csharp
private static void ItemClickHelper_ItemClick
    (object sender, ItemClickEventArgs e)
{
    // 获取 ItemView
    var itemView = (sender as ListViewBase);

    // 获取命令
    ICommand command = GetCommand(itemView);

    // 执行命令
    command.Execute(e.ClickedItem);
}
```

接下来，访问并打开`StocksPageViewModel`类，并创建一个类型为`ICommand`的属性`StockSelectedCommand`，如下所示：

```csharp
private ICommand stockSelectedCommand;

public ICommand StockSelectedCommand
{
    get { return stockSelectedCommand; }
}
```

接下来，我们需要定义一个名为`CurrentStock`的附加属性，类型为`Stock`，如下所示，我们将使用它来绑定到`StockDetails`页面中显示股票的`itemListView`控件的`SelectedItem`属性：

```csharp
private Stock currentStock;

public Stock CurrentStock
{
    get { return currentStock; }

    set
    {
        this.currentStock = value;
        this.OnPropertyChanged("CurrentStock");
    }
}
```

如果您还记得，我们的`Navigation`服务实现将需要`string`来导航到页面，并提供完全限定的路径。因此，请访问并打开`Infrastructure`文件夹下的`ViewModelLocator.cs`类，并将`StockDetails`页面类型定义为完全限定的字符串，如下所示：

```csharp
public const string StockDetailsViewType = "FinanceHub.View.StockDetails";
```

现在重新访问`StocksPageViewModel`类，并在构造函数中初始化`StockSelectedCommand`，如下所示：

```csharp
public StocksPageViewModel(INavigationService navigationService)
{
    this.Stocks = new ObservableCollection<Stock>();
    this.navigationService = navigationService;
    this.stockSelectedCommand = new DelegateCommand(ExecuteStockSelected);
    this.LoadData();
}
```

新的`ExecuteStockSelected`方法的实现如下所示，您将在其中将`CurrentStock`设置为参数（即`GridView`控件的`ClickedItem`），然后导航到`StockDetails`视图。



```csharp
private void ExecuteStockSelected(object param)
{
    if (param != null)
    {
        this.CurrentStock = param as Stock;
    }
    navigationService.Navigate(ViewModelLocator.StockDetailsViewType);
}
```

最后，打开 `App.xaml.cs` 文件，在现有的 `OnLaunched` 方法中，将 `MainPage` 的 `AppFrame` 传递给 `NavigationService` 的 `InitializeFrame` 方法，如下所示：

```csharp
protected override void OnLaunched(LaunchActivatedEventArgs args)
{
    ---

    ViewModelLocator.NavigationService.InitializeFrame
        ((rootFrame.Content as MainPage).AppFrame);

    // 将框架置于当前窗口中，并确保其处于活动状态
    Window.Current.Content = rootFrame;
    Window.Current.Activate();
}
```

此时，重新生成项目，并确保没有出现任何错误。

剩下的工作就是绑定视图的其余部分。

为此，首先，要将 `GridView` 和 `ListView` 的 `Command` 附加属性绑定到我们的 `ItemClickHelper` 类，请打开 `StocksPage.xaml` 页面，并针对 `itemGridView` GridView 和 `itemListView` ListView 控件进行更新，如下所示：

```xml
<GridView
    x:Name="itemGridView"
    common:ItemClickHelper.Command="{Binding StockSelectedCommand}"
    ---
    ItemTemplate="{StaticResource StockTilesTemplate}"/>

<ListView
    x:Name="itemListView"
    common:ItemClickHelper.Command="{Binding StockSelectedCommand}"
    ---
    ItemTemplate="{StaticResource StockTilesTemplate}"/>
```

现在，你需要移除 `itemGridView` 和 `itemListView` 的 `ItemClicked` 事件实现。为此，请在 `itemGridView` GridView 控件和 `itemListView` ListView 控件中找到 `ItemClick="ClickedStock"`，并将其删除。然后，转到页面的代码隐藏文件，找到 `ClickedStock` 事件的实现（参见以下代码），并将该代码也一并删除。

```csharp
void ClickedStock(object sender, ItemClickEventArgs e)
{
    this.Frame.Navigate(typeof(StockDetails));
}
```

接下来，打开 `StockDetails.xaml` 页面，并将 `itemListView` ListView 控件的 `SelectedItem` 属性绑定到 `CurrentStock`，如下所示：

```xml
<ListView
    x:Name="itemListView"
    ...
    SelectionChanged="ItemListView_SelectionChanged"
    SelectedItem="{Binding CurrentStock, Mode=TwoWay}"
    ItemTemplate="{StaticResource StockListTemplate}"/>
```

并添加在 `itemDetailGrid` 内部创建的 `StockInfoView` 的 `DataContext` 属性，如下所示：

```xml
<control:StockInfoView Grid.Row="1"
    DataContext="{Binding ElementName=itemListView, Path=SelectedItem}">
</control:StockInfoView>
```

最后一步是打开 `StockInfoView.xaml` 页面，将每个 `TextBlock` 控件的 `Text` 属性绑定到相关的 `Stock` 属性，并移除硬编码的值，如下所示：

```xml
<StackPanel>
    <TextBlock Text="股票详情"         Style="{StaticResource HeaderTextStyle}"
        Margin="5" />
    <TextBlock Text="当前价格"         Style="{StaticResource CaptionTextStyle}"
        Margin="5"/>
    <TextBlock Style="{StaticResource DetailTextStyle}"
        Text="{Binding CurrentPrice}" />
    <TextBlock Text="开盘价"         Style="{StaticResource CaptionTextStyle}"        Margin="5"/>
    <TextBlock Style="{StaticResource DetailTextStyle}"         Text="{Binding OpenPrice}" />
    <TextBlock Text="今日最高和最低范围"
        Style="{StaticResource CaptionTextStyle}" Margin="5"/>
    <TextBlock Style="{StaticResource DetailTextStyle}"
        Text="{Binding DaysRange}" />
    <TextBlock Text="52 周最高和最低范围"
        Style="{StaticResource CaptionTextStyle}" Margin="5"/>
    <TextBlock Style="{StaticResource DetailTextStyle}"
        Text="{Binding Range52Week}" />
</StackPanel>
```

我们完成了实现，并使用 ViewModel 将所有视图与数据源绑定。保存、编译并运行项目。你应该会看到类似于图 4-3 的界面，其中显示默认的 MSFT 股票（不过，这次根据生成的随机数，股票信息的值可能会有所不同）。现在点击 MSFT 股票磁贴；你应该会进入 StockDetails 页面，其中显示 MSFT 磁贴，并且这次会显示更新的股票详细信息，如图 4-5 所示。请注意显示的股票值；与上次从数据源接收到的值相比，这次有所不同（由于随机选择）。

![9781430249085_Fig04-05.jpg](img/9781430249085_Fig04-05.jpg)

图 4-5.  StockDetails 视图中显示的绑定股票信息

你可能知道，这是同一个操作系统，即 Microsoft Windows 8，它将用于你的常规台式机/笔记本电脑以及平板电脑（例如 Microsoft Surface）和 Windows 手机。模拟器为你提供了模拟功能，以演示你的应用程序与平板电脑设备的兼容性，你可以水平握持（如图 4-5 所示）或垂直握持（当你将设备旋转 90 度时）。当你水平握持设备时，应用程序将以“普通视图”显示（在这种情况下，视图将使用 `GridView`），而当你通过旋转 90 度垂直握持设备时，应用程序将切换到“贴靠视图”（在这种情况下，视图将使用 `ListView`）。你可能已经注意到，我们之前已经通过实现适当的 `ItemClickHelper` 类以及从 `GridView`（用于普通视图）和 `ListView`（用于贴靠视图）调用 `ItemClick` 命令来处理了这一点。那么现在让我们尝试一下。编译并重新运行项目，在模拟器上你会注意到，第六和第七个命令用于模拟将设备顺时针或逆时针旋转 90 度。如图 4-6 所示，你将看到 StocksPage 页面，然后当你点击股票磁贴时，你将进入 StockDetails 视图。首先，你只会看到 StockInfoView 的显示，当你点击“返回”按钮时，它将显示 StockDetails 视图的股票磁贴。如果你再点击一次返回，你应该会回到主 StocksPage 视图。

![9781430249085_Fig04-06a.jpg](img/9781430249085_Fig04-06a.jpg)

![9781430249085_Fig04-06b.jpg](img/9781430249085_Fig04-06b.jpg)

![9781430249085_Fig04-06c.jpg](img/9781430249085_Fig04-06c.jpg)

图 4-6.  在贴靠视图中运行的 FinanceHub 应用程序

## AddRemoveStockViewModel ViewModel

到目前为止，我们已经连接了应用程序导航，这将允许你导航应用程序视图（StocksPage 和 StockDetails 视图），这些视图在这些视图中显示绑定的股票信息。在本节中，我们将创建 ViewModel，它将允许用户使用 AddStockView 和 RemoveStockView 视图添加和删除股票。让我们开始吧！

### 添加 AddRemoveStockViewModel 类

要创建添加/删除股票视图模型类，首先选择 `ViewModel` 文件夹，并添加一个新的空白 `public` 类，命名为 `AddRemoveStockViewModel.cs`。然后添加以下附加引用以支持所需的实现：

```csharp
using System.Windows.Input;
using FinanceHub.Common;
using FinanceHub.Model;
using FinanceHub.Infrastructure;
```

与 `StocksPageViewModel` 类一样，让 `AddRemoveStockViewModel` 类继承自 `BindableBase` 基类，该类通过实现 `INotifyPropertyChanged` 接口来提供更改通知的实现。`BindableBase` 类由 Visual Studio 自动添加到 `Common` 文件夹中。

```csharp
public class AddRemoveStockViewModel: BindableBase
```

### 添加新股票



首先，我们将在 `StocksPageViewModel` 中创建的 `Stocks` 集合里添加新增股票文件的逻辑。我们将利用事件聚合器（Event Aggregator）来通知 `StocksPageViewModel` 有关新添加的股票代码。

为了捕获用户输入的股票代码，我们在添加股票浮出控件中设置了一个文本框和一个按钮控件。添加一个名为 `Symbol` 的 `string` 类型属性，用于存储用户输入的股票代码，以及一个名为 `addCommand` 的 `ICommand`，用于绑定到按钮的 `Command` 属性，如下所示：

```
private string symbol;

public string Symbol
{
    get { return symbol; }

set
    {
        symbol = value;
        this.OnPropertyChanged("Symbol");
     }
}

private ICommand addCommand;

public ICommand AddCommand
{
    get { return addCommand; }
}
```

现在，添加 `AddRemoveStockViewModel` 构造函数并按如下方式初始化 `addCommand`：

```
public AddRemoveStockViewModel()
{
    this.addCommand = new DelegateCommand(ExecuteAdd);
}
```

新的 `ExecuteAdd` 方法的实现如下所示，你将在此处传递一条消息（触发事件），其中 `ActionEventArgs` 设置为适当的操作（`StockAction.add`）以及要传递给接收方组件的数据（`Symbol` 值）。

```
private void ExecuteAdd(object param)
{
    // 通知订阅者
    if (this.Symbol != null)
    {
        EventAggregator.Instance.Publish
            (new ActionEventArgs                 
      { Action = StockAction.Add, Data = this.Symbol });
        this.Symbol = null;
    }
}
```

在我们的案例中，接收方组件是 `StocksPageViewMode` 视图模型，因此请访问并打开 `StocksPageViewModel` 类，并为 `ActionEventArgs` 类型实现 `IHandle` 接口，如下所示：

```
public class StocksPageViewModel : BindableBase, IHandle<ActionEventArgs>
```

接下来是 `IHandle` 接口的实现，我们将在添加股票代码之前检查是否有重复。

```
public void Handle(ActionEventArgs e)
{
    if (e.Action == StockAction.Add)
    {
        if (this.Stocks.Count > 0 && !(this.Stocks.Where
            (c => c.Symbol.ToUpper() ==                 
     e.Data.ToString().ToUpper()).Count() > 0))
        {
            this.Stocks.Add(this.GetNewStock(e.Data.ToString().ToUpper()));
        }
    }
}
```

最后，在修改 XAML 页面之前，我们需要通过向 `StocksPageViewModel` 的现有构造函数中添加以下代码来订阅 `EventAggregator`，如下所示。

```
public StocksPageViewModel(INavigationService navigationService)
{
    this.Stocks = new ObservableCollection<Stock>();
    this.navigationService = navigationService;
    this.stockSelectedCommand = new DelegateCommand(ExecuteStockSelected);
    EventAggregator.Instance.Subscribe(this);
    this.LoadData();
}
```

现在，让我们绑定 `AddNewStock.xaml` 视图。打开 XAML 页面，并将绑定应用到现有属性：

*   将相关文本框控件的 `Text` 属性绑定到 `Symbol` 属性
*   将按钮控件的 `Command` 属性绑定到 `AddCommand` 属性

以下高亮代码演示了上述实现：

```
<TextBox x:Name="txtSymbol"Text="{Binding Symbol, Mode=TwoWay}"
    HorizontalAlignment="Left" TextWrapping="Wrap"
    VerticalAlignment="Top" Margin="5" Width="380"/>

<Button Content="添加"
Command="{Binding AddCommand}"
    HorizontalAlignment="Left"  VerticalAlignment="Top" Margin="5"/>
```

并在 UserControl 级别将 `AddNewStockView` 视图的 `DataContext` 属性设置为 `AddRemoveStockViewModel`，如下所示：

```
<UserControl
    x:Class="FinanceHub.View.AddStockView"
    DataContext="{Binding AddRemoveStockViewModel,
        Source={StaticResource ViewModelLocator}}"
    xmlns=" http://schemas.microsoft.com/winfx/2006/xaml/presentation  "
    xmlns:x=" http://schemas.microsoft.com/winfx/2006/xaml  "
    xmlns:local="using:FinanceHub.View"
    xmlns:d=" http://schemas.microsoft.com/expression/blend/2008  "
    xmlns:mc=" http://schemas.openxmlformats.org/markup-compatibility/2006  "
    mc:Ignorable="d" Width="400" Height="130"
    d:DesignHeight="300"
    d:DesignWidth="400">
```

最后一步是更新 `ViewModelSelector` 类，添加 `AddRemoveStockViewModel` 作为属性。我们将再次使用 `MetroIoc` 的 `Resolve` 方法来解析 `AddRemoveStockViewModel` 视图模型类型。打开 `ViewModelLocator` 类并添加以下代码：

```
public AddRemoveStockViewModel AddRemoveStockViewModel
{
    get { return Container.Resolve<AddRemoveStockViewModel>(); }
}
```

现在该检查添加股票的实现代码是否正常工作了。编译并以调试模式运行项目。调出应用程序栏菜单（通过右键单击，或从屏幕底部向上滑动，或从屏幕顶部向下滑动），然后单击“添加”按钮。你应该会看到“添加股票”浮出控件，输入股票代码（可以是任何文本，因为我们没有针对实时服务进行验证），然后点击“添加”按钮，股票就会出现在 StocksPage 视图中，并带有从 CSV 文件分配的随机值。再添加几只股票，你可能会在 StocksPage 视图中看到类似图 4-7 所示的股票磁贴。

![9781430249085_Fig04-07.jpg](img/9781430249085_Fig04-07.jpg)

图 4-7.  使用“添加股票”命令添加了多只股票的 StocksPage 视图

如果你点击其中一只股票（在图 4-8 中为 Stock1），那么你应该会看到 StockDetails 视图，该视图将显示与所选股票相关的股票信息，如图 4-8 所示。

![9781430249085_Fig04-08.jpg](img/9781430249085_Fig04-08.jpg)

图 4-8.  显示所选股票信息的 StockDetails 视图（含多只股票）

请注意，在 StockDetails 视图中，你可以切换到其他股票以获取详细信息，甚至可以通过“添加股票”命令添加新股票。添加的股票将显示在 StockDetails 视图左侧股票列表的末尾。

现在该测试本地存储是否正常工作了。从 Visual Studio 中挂起并关闭正在运行的项目，然后重新运行 FinanceHub 应用程序。你应该会看到所有添加的股票都已恢复，并按照它们在 `StocksPage` 视图中添加的顺序显示。输出结果应与你在图 4-7 和图 4-8 中看到的结果类似。

## 删除股票

如果你碰巧点击了应用程序栏中的“删除”按钮，你会注意到“删除股票”浮出控件中仍然没有任何股票。

要删除一只或多只股票，我们将显示当前股票代码列表及其关联的复选框，允许用户勾选一个或多个股票代码，并从应用程序中删除所选股票。为此，我们需要扩展现有的 `Stock` 类，添加一个额外的布尔类型 `IsSelected` 属性，该属性将指示是否删除股票。要添加此属性，请选择 `ViewModel` 文件夹，创建一个新的 `public StockViewModel` 类，添加所需的额外引用，然后像之前一样从 `BindableBase` 派生此类。相关代码如下：

```
using FinanceHub.Common;
using FinanceHub.Infrastructure;
using FinanceHub.Model;
```



```csharp
namespace FinanceHub.ViewModel
{
    public class StockViewModel : BindableBase
    {
    }
}
```

接下来更新该类，添加 `IsSelected` 布尔属性，如下所示：

```csharp
public class StockViewModel : BindableBase
{
    public Stock Stock { get; set; }
    private bool isSelected;

    public bool IsSelected
    {
        get { return isSelected; }
        set
        {
            isSelected = value;
            this.OnPropertyChanged("IsSelected");
        }
    }
}
```

现在重新打开 `AddRemoveStockViewModel` 类，首先添加以下附加引用：

```csharp
using System.Collections.ObjectModel;
```

接下来创建类型为 `StockViewModel` 的集合和 `ICommand RemoveCommand`，如下所示：

```csharp
private ObservableCollection<StockViewModel> stocks;
public ObservableCollection<StockViewModel> Stocks
{
    get
    {
        return this.stocks;
    }
    internal set
    {
        this.stocks = value;
        this.OnPropertyChanged("Stocks");
    }
}

private ICommand removeStockCommand;
public ICommand RemoveStockCommand
{
    get { return removeStockCommand; }
}
```

现在添加一个新的 `AddRemoveStockViewModel` 构造函数，并按如下方式初始化 `removeStockCommand`：

```csharp
public AddRemoveStockViewModel(IList<Stock> stocks) : this()
{
    this.Stocks = new ObservableCollection<StockViewModel>
        (stocks.Select(c => new StockViewModel { Stock = c }).ToList());
    this.removeStockCommand = new DelegateCommand(ExecuteRemove);
}
```

新 `ExecuteRemove` 方法的实现如下所示，其中你将传递一条消息（引发事件），该消息的 `ActionEventArgs` 设置为适当的操作（`StockAction.Remove`），并且数据（`Stock`）是我们想要传递给接收器组件的、每个被选中要移除的股票。

```csharp
private void ExecuteRemove(object param)
{
    var stockToRemove = this.Stocks.
        Where(c => c.IsSelected).Select(c => c.Stock);
    if (stockToRemove.Count() > 0)
    {
        foreach (var item in stockToRemove)
        {
            EventAggregator.Instance.Publish
                (new ActionEventArgs
                { Action = StockAction.Remove, Data = item });
        }
    }
}
```

现在回到 `StocksPageViewModel` 类的 `Handle` 方法，并修改它以支持移除股票，如下所示（高亮部分）：

```csharp
public void Handle(ActionEventArgs e)
{
    if (e.Action == StockAction.Add)
    {
        if (this.Stocks.Count > 0 && !(this.Stocks.Where
            (c => c.Symbol.ToUpper() ==
            e.Data.ToString().ToUpper()).Count() > 0))
        {
            this.Stocks.Add(this.GetNewStock(e.Data.ToString().ToUpper()));
        }
    }
    else
    {
        this.Stocks.Remove(e.Data as Stock);
    }
}
```

最后一步是设置所需的 `DataContext` 并为 `RemoveStockView` 视图设置绑定。为此，请选择 View 文件夹并打开 `RemoveStockView.xaml` 文件。现在找到 `ListView` 并将其绑定到 `Stocks` 集合，并将 `SelectedItem` 属性绑定到 `Symbol`。将 `CheckBox` 控件绑定到 `Stock.Symbol`，并将 `Button` 控件的 `Command` 属性绑定到 `RemoveStockCommand`。以下高亮代码演示了这一点。

```xml
<ListView
    ItemsSource="{Binding Stocks}"
    SelectedItem="{Binding Symbol, Mode=TwoWay}"
    Background="{StaticResource AppBarBackgroundThemeBrush}">
    <ListView.ItemTemplate>
        <DataTemplate>
            <CheckBox
                Content="{Binding Stock.Symbol}"
                IsChecked="{Binding IsSelected,Mode=TwoWay}" />
        </DataTemplate>
    </ListView.ItemTemplate>
</ListView>

<Button Content="Remove Selected" HorizontalAlignment="Stretch"
    Command="{Binding RemoveStockCommand}" Grid.Row="1"></Button>
```

最后，在 UserControl 级别将 `RemoveStockView` 视图的 `DataContext` 属性设置为 `AddRemoveStockViewModel`，如下所示：

```xml
<UserControl
    x:Class="FinanceHub.View.RemoveStockView"
    DataContext="{Binding AddRemoveStockViewModel,
        Source={StaticResource ViewModelLocator}}"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:FinanceHub.View"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    Height="300" Width="250"
    Background="{StaticResource AppBarBackgroundThemeBrush}"
    d:DesignHeight="300"
    d:DesignWidth="400">
```

通过上述更新，我们完成了 ViewModel 的实现，从而完成了遵循 MVVM 模式、使用 XAML 实现的 Windows 8 FinanceHub 应用程序。在调试模式下编译并运行项目。你应该仍然拥有类似的功能，但现在，如果你调出应用程序栏并单击“移除”按钮，你应该会看到“移除股票”浮出控件，其中所有当前股票代码都带有相关的复选框。你可以多选要移除的股票。图 4-9 演示了“移除股票”浮出控件显示了四只股票，并且我选择了要移除的两只股票。

![9781430249085_Fig04-09.jpg](img/9781430249085_Fig04-09.jpg)

图 4-9. “移除股票”浮出控件支持多选以移除所选股票

现在，如果你单击“移除所选”按钮，你将看到所选股票已从 `StocksPage` 视图中移除，如图 4-10 所示。

![9781430249085_Fig04-10.jpg](img/9781430249085_Fig04-10.jpg)

图 4-10. 更新后的 `StocksPage` 视图，不包含已移除的股票

你应该会看到 `StockDetails` 视图也反映了你通过添加和移除股票所做的更改；你也可以通过 `StockDetails` 视图执行添加和移除股票的操作。

再次，让我们测试本地存储是否正常工作。从 Visual Studio 中挂起并关闭正在运行的项目，然后重新运行 FinanceHub 应用程序。你应该会看到已移除的股票已从本地存储中移除，只有剩余的股票被恢复并显示在 `StocksPage` 视图中。

## 总结

MVVM 模式中的 ViewModel 封装了视图的表示逻辑和数据。它通过实现 ViewModel 中所需的属性和命令，来管理视图与所需模型类的交互，以支持数据绑定和更改通知事件。

这是使用 XAML 和 C# 为 Windows 8 应用程序实现 MVVM 模式的最后一章。本章主要实现了 ViewModel，其中包括 MVVM 核心框架，然后实现了所需的 ViewModel 类，以支持股票信息绑定到 `StocksPage`、`StockDetails` 和 `RemoveStock` 视图以及应用程序导航。它还实现了操作命令以支持股票选择以及添加和移除股票操作。我们还重新审视了项目的早期实现，以移除硬编码信息并将其绑定到 ViewModel 属性和命令。

在下一章中，我们将稍微改变方向，但仍将专注于实现相同的目标。接下来的两章将重复开发相同的 Windows 8 FinanceHub 应用程序，遵循 MVVM 设计模式，但这次使用 HTML5 和 JavaScript。

不要忘记下载源代码。请访问第 4 章文件夹，查看我们在本章中开发的源代码。

## 第 5 章

![image](img/frontdot.jpg)

HTML5、JavaScript 和 Windows 8 应用程序



# 排版后的内容

如果你是一名常规的.NET 开发者，那么本书的前四章已经为你使用 XAML 和（很可能）你最喜爱的.NET 语言——C#——开发 Windows 8 应用程序打下了坚实基础，并遵循了最流行的设计模式之一——MVVM 设计模式。然而，如果你是一名 Web 开发者，更熟悉 HTML 和 JavaScript，那么你如何也能遵循 MVVM 设计模式来开发 Windows 8 应用程序呢？正如本书引言中所述，Windows 8 的 Windows 运行时（`WinRT`）提供了多种平台来支持开发者开发 Windows 8 应用程序。其中一种可支持的平台是 HTML5 和 JavaScript，当然，也支持 MVVM！

接下来的两章将引导你使用 HTML5 和 JavaScript 开启一段有益的`FinanceHub`应用程序开发之旅，我们将使用 Windows 8 JavaScript 模板，并遵循 MVVM 设计模式。

*   本章将概述使用 HTML5 和 JavaScript 开发 Windows 8 应用程序的能力。
*   本书的下一章（也是最后一章）将使用 HTML5 和 JavaScript 实现`FinanceHub`应用程序的 View、ViewModel 和 Model。

在我们深入探讨 Microsoft Windows 运行时（`WinRT`）、开发工具和第三方 JavaScript 框架如何支持使用 HTML5 和 JavaScript 开发 Windows 8 应用程序（包括对 MVVM 设计模式的支持）之前，让我们先快速了解一下 HTML5 和 JavaScript。

## HTML5 和 JavaScript

正如 Tim O'Reilly 对 Web 2.0 的定义——*Web 2.0 是计算机行业因向互联网作为平台迁移而引发的商业革命，并试图理解在该新平台上取得成功的规则（2006 年 - [`radar.oreilly.com/2006/12/web-20-compact-definition-tryi.html`](http://radar.oreilly.com/2006/12/web-20-compact-definition-tryi.html)）*——如今的 Web 应用程序和服务都构建在互联网之上，将互联网视为一个平台。为了支持这一革命性概念，现有的 Web 开发平台，包括最流行和基础性的平台之一——HTML——需要进行一些革命性的变革，以支持下一代 Web 应用程序的开发，并支持 Web 2.0 及更远的概念。

最新版本的 HTML——HTML5——已获得广泛普及，并正在被迅速采用，以在互联网这个平台上开发和部署真正的跨平台、跨浏览器和跨设备的下一代 Web 应用程序。随着 HTML5 普及率的提高及其与 JavaScript 开发平台的集成能力，JavaScript 正成为 Web 开发平台的关键部分。因此，你将开始看到更多 JavaScript 框架的出现，以及关键开发平台和工具的集成能力，例如与 Microsoft Windows 8 开发平台和 Microsoft Visual Studio 2012 开发工具的集成。

以下是使 HTML5 成为如此有前途的 Web 开发平台的一些新关键特性：

*   一组新的语义和文档大纲标签，使你的网页定义更有意义和结构化。
*   新的表单和输入元素，支持带有内置验证的托管输入条目。
*   引入`canvas`元素和 JavaScript API 以支持矢量图形和动画。
*   引入`audio`和`video`元素以支持原生音频和视频集成。
*   拖放 API，用于为 Web 应用程序开发类似桌面应用程序的功能。
*   地理定位 API，用于开发位置感知应用程序。
*   基于 SQL 的数据库 API，用于在客户端机器上启用本地存储，支持离线 Web 应用程序状态。
*   内置的 Web Worker 角色以支持后台处理，以及 WebSocket 接口以实现 HTML5 应用程序与服务器之间的持续连接。
*   最后但同样重要的是：支持 CSS3 以开发丰富且交互式的 Web 应用程序。

![image](img/sq.jpg) **注意** 请参阅由 Anselm Bradford 和 Paul Haines 编写的《*HTML5 Mastery: Semantics, Standards and Styling*》，访问 Apress 网站：[`www.apress.com/9781430238614`](http://www.apress.com/9781430238614)。同样值得查阅 David Powers 编写的《*Beginning CSS3*》，可在 Apress 网站获取：[`www.apress.com/9781430244738`](http://www.apress.com/9781430244738)。

## 使用 HTML5 和 JavaScript 开发 Windows 8 应用程序

如果你是一名 Web 开发者，更熟悉 HTML 和 JavaScript，那么你的首选将是使用 HTML 和 JavaScript 开发 Windows 8 应用程序。Windows 8 的 Windows 运行时（`WinRT`）提供了多种平台，包括使用 HTML5 和 JavaScript 来支持 Windows 8 应用程序的开发。

### Windows 8 应用商店应用程序的 Windows API

Microsoft Windows 8 提供了两套 Windows API 来开发原生 Windows 8 应用商店应用程序：

*   **Windows 运行时（`WinRT`）** – 是一个核心的、与语言无关的平台，提供一组类、方法和属性（位于`Windows`命名空间下），用于使用 C#、VB .NET、JavaScript、C 和 C++开发应用程序。对于基于 JavaScript 的 Windows 8 应用程序，Windows 运行时作为`Windows`全局对象提供。
*   **Windows JavaScript 库（`WinJS`）** – 是一组 JavaScript API，提供高级 JavaScript 控件、DOM 实用程序、CSS 样式、对异步编程的支持以及辅助函数（位于`WinJS`命名空间下），可选地用于 Windows 8 应用程序，以支持使用 HTML5/JavaScript 进行更类似 XAML 的抽象开发。`WinJS`库仅适用于基于 JavaScript 的 Windows 8 应用程序，并作为`WinJS`全局对象提供给应用程序。

### Windows JavaScript 库

`WinJS`是一个对象库，结构在`WinJS`命名空间下，支持面向对象和高级编程，包括支持异步通信、访问本地存储以及为 Windows 8 应用程序定义自己的类和命名空间的能力。我们将在下一章中利用`WinJS`的一些关键特性，使用 HTML5/JavaScript 并遵循 MVVM 设计模式来实现`FinanceHub` Windows 8 应用程序。

以下提供了 Windows JavaScript 库中可用命名空间的高级概述：



- **`WinJS` 命名空间** – 是 Windows JavaScript 库的根命名空间，同时提供 `Promise` 对象和抽象层来管理异步通信，以及 `xhr` 函数，该函数将对 `XMLHttpRequest` 的调用封装在 promise 对象中。
- **`WinJS.Application`** – 支持应用程序级别的功能，例如存储、应用程序、事件管理等。
- **`WinJS.Binding`** – 提供数据和模板绑定，包括使用 `data-win-bind` 属性进行声明式绑定的能力，这对于开发支持 MVVM 设计模式的应用程序非常有用。
- **`WinJS.Class`** – 提供用于定义类的辅助函数。
- **`WinJS.Namespace`** – 提供用于定义命名空间的辅助函数。
- **`WinJS.Navigation`** – 帮助构建基本的导航功能。
- **`WinJS.Resources`** – 启用资源管理以实现全球化和本地化功能。
- **`WinJS.UI`** – 提供一组高级用户控件，例如 `AppBar`、`Menu`、`SemanticZoom`、`ListView`、`Flyout` 等。请注意，当您从 `WinJS.UI` 命名空间添加 UI 控件时，您将使用 HTML5 中的 `div` 标签，而不是直接的元素名称，并使用 `data-win-control` 属性来定义所需的控件。语句 - `<div data-win-control="WinJS.UI.ListView"></div>` 将添加 WinJS ListView 控件。
- **`WinJS.UI.Animation`** – 支持使用自定义控件实现 Windows 动画。
- **`WinJS.UI.Fragments`** – 帮助以编程方式加载 HTML 内容。
- **`WinJS.UI.Pages`** – 支持定义和显示 `PageControl` 对象，以在应用程序内实现导航。
- **`WinJS.Utilities`** – 提供辅助函数，例如添加和移除 CSS 类。
- **`Win JS Library Control Attributes`** – 提供一组属性，例如用于指定控件类型的 `data-win-control` 属性和用于将元素的属性绑定到数据源属性的 `data-win-bind` 属性，以在 HTML 标记中配置 Win JS UI 控件。
- **`Win JS Library Style Sheets`** – 提供两个默认样式表，为基于 HTML5/JavaScript 的应用程序提供 Windows 8 主题。使用 `ui-dark.css` 样式表定义深色背景和浅色前景，使用 `ui-light.css` 样式表定义浅色背景和深色前景。

您需要将以下其中一个样式表引用添加到您的 HTML 标记中，以提供您选择的 Windows 8 主题。

```html
<link href="//Microsoft.WinJS.1.0/css/ui-dark.css" rel="stylesheet">
```

或者

```html
<link href="//Microsoft.WinJS.1.0/css/ui-light.css" rel="stylesheet">
```

![image](img/sq.jpg) **注意**   请访问 Microsoft MSDN 网站 [`msdn.microsoft.com/en-us/library/br211377.aspx`](http://msdn.microsoft.com/en-us/library/br211377.aspx) 以获取有关 Windows 8 应用商店应用程序的 Windows API（包括 Windows JavaScript 库）参考的更多信息。

## JavaScript 开发最佳实践

信不信由你，JavaScript 确实遵循面向对象编程语言。它是一种基于原型的解释型编程语言。在 JavaScript 中，您通过创建构造函数来定义对象，而不是定义类。

![image](img/sq.jpg) **注意**   通过访问 [`developer.mozilla.org/en-US/docs/JavaScript/Introduction_to_Object-Oriented_JavaScript`](https://developer.mozilla.org/en-US/docs/JavaScript/Introduction_to_Object-Oriented_JavaScript) 链接，获取有关 JavaScript 面向对象编程的更多详细信息。

本章的以下部分将描述 JavaScript 开发中的一些最佳实践，我们将在下一章中遵循这些实践，以开发基于 HTML5/JavaScript 的、遵循 MVVM 设计模式的 Windows 8 FinanceHub 应用程序。

## 全局命名空间污染与预防

如果您有 JavaScript 开发经验，那么您可能听说过 JavaScript 中的全局命名空间污染。在 JavaScript 中，在函数外部定义的变量是全局可用的。这些变量是全局命名空间的一部分，定义它们被称为全局命名空间污染。因此，如果您定义了这样的变量，并且您正在使用任何包含同名变量的第三方 JavaScript 库，它将与该库产生冲突。解决此类问题的方法是在定义对象和函数时使用命名空间。WinJS 通过提供 `Namespace` 对象的 `define` 方法在这方面提供了很大帮助，如下所示：

```javascript
WinJS.Namespace.define
    ("ViewModel",
    {
        // ViewModel 对象的其他成员 . . .
    });
```

在下一章中，您会注意到在开发应用程序的模型和视图模型 JavaScript 函数时，我们将遵循命名空间约定。

## 使用 self

使用 `self` 是一种常见的 JavaScript 构造，并且在局部函数需要引用主对象时是必需的。它不是一个关键字，而是一个闭包，它将通过名为 `self` 的变量引用当前对象。这对于引用局部函数外部的成员非常有用，因为在局部函数内部，变量 `this` 引用的是内部函数本身，而不是外部对象。因此，即使上下文发生变化，`self` 也被用来保持对原始 `this` 的引用，如下例所示：

```javascript
WinJS.Namespace.define
    ("ViewModel",
    {
        MyViewModel: WinJS.Class.define(
            function () {
                var self = this;
                self.Title = "";
  .... 
  .... 
 // 某个局部函数
                this.changeTitle = function () {
                self.Title = "Hi";
  .... 
```

## 使用严格模式

严格模式是 ECMAScript 5（JavaScript 的最新标准）的一个新特性，它使您能够通过强制执行使 JavaScript 更加严格。例如，当启用严格模式时，您不能在不使用 `var` 关键字的情况下声明变量。

您可以通过在 JavaScript 文件、程序或函数的开头添加 `"use strict";` 来声明严格模式。严格模式的作用域取决于其声明所在的上下文（文件级别、程序级别或函数级别）。这种声明被称为*指令序言*。一旦您应用了严格模式，如果您的程序没有遵循良好的编程实践，例如未使用 `var` 关键字定义变量或在函数外部声明变量，它将产生错误。

在下一章中，我们将在为应用程序开发视图模型和模型时使用严格模式。

![image](img/sq.jpg) **注意**   要获取有关严格模式及相关限制的更多详细信息，请访问 MSDN 网站 [`msdn.microsoft.com/en-us/library/br230269.aspx`](http://msdn.microsoft.com/en-us/library/br230269.aspx)。

## 模块模式与自执行函数

使用 JavaScript 编写的 Windows 8 应用程序采用了一种称为模块模式的 JavaScript 设计模式。模块模式是 JavaScript 应用程序中用于创建私有变量、对象和方法的常见模式。您在模块内创建的任何内容都封装在模块内部。将所有代码封装在一个模块中可以防止它与其他库发生冲突。您可以通过将文件的全部内容括在大括号内来创建一个自执行模块，如下所示（以粗体字体显示）。

```javascript
(
    function () {
    . . .

}
)() ;
```

在 Windows 8 JavaScript 应用程序模板中，自动创建的 `default.js` 文件遵循此模式。自执行函数的优点是，当引用该 JavaScript 的页面加载时，它会自动执行。

## 使用构造函数初始化



您应该使用构造函数初始化，换句话说，尽量确保对象在构造完成后无需任何额外初始化即可使用。

```
function () {
    "use strict";

WinJS.Namespace.define("ViewModel", {
        MyViewModel: WinJS.Class.define(
            function () {
                var self = this;
                self.Title = "";
  . . .
```

在上面的示例中，您可以像下面这样初始化`Title`的值：

```
var vm = new MyViewModel();
vm.Title = "Hi";
```

相反，遵循最佳实践，您应该像下面这样定义`MyViewModel`（参见粗体部分）：

```
function () {
    "use strict";

WinJS.Namespace.define("ViewModel", {
        MyViewModel: WinJS.Class.define(
            function (
title ) {
                var self = this;
                self.Title = title;
  . . .
```

然后像下面这样使用它：

```
var vm = new MyViewModel("Hi");
```

我们将在下一章开发股票模型时采用这种良好实践。

## Knockout JavaScript 框架

有一些第三方 JavaScript 框架，例如`Knockout`、`Kendo MVVM`和`Knockback`，它们提供了 JavaScript 库，使得遵循 MVVM 模式开发基于 HTML5 和 JavaScript 的应用程序更加容易。

在本书中，我们将专门利用`Knockout` JavaScript 框架，它提供了一个 JavaScript 库，通过应用 MVVM 模式简化了动态 JavaScript 用户界面的实现。

*   支持声明式绑定的实现
*   当应用程序数据模型的状态发生变化时，能够自动刷新用户界面
*   通过隐式建立模型数据之间的链式关系来实现依赖跟踪，以转换和组合数据
*   使您能够根据模型数据生成基于模板的用户界面

我们将在下一章实现添加和删除股票视图时利用`Knockout` JavaScript 框架。

![image](img/sq.jpg) **注意** 要获取更多详细信息并下载`Knockout` JavaScript 框架，请访问 *[`knockoutjs.com/`](http://knockoutjs.com/)*。

## 总结

本章是介绍性章节，为您快速概述了 HTML5、JavaScript 以及开发 JavaScript 程序的最佳实践。我们还了解了 Microsoft Windows 8 开发平台和开发工具对使用 HTML5 和 JavaScript 开发 Windows 8 应用商店应用程序的支持。Microsoft Windows 8 运行时不仅支持在语言无关的环境中使用 Microsoft Visual Studio 2012 通过 HTML5 和 JavaScript 开发 Windows 8 应用程序，还提供了一个专用的 JavaScript 库（`WinJS`），用于开发基于 JavaScript 的高级 Windows 8 应用商店应用程序。

本书的下一章也是最后一章，将使用 Visual Studio 2012 中可用的 Windows 8 JavaScript 模板之一创建一个基于 HTML5 和 JavaScript 的 Windows 8 FinanceHub 应用程序，然后按照 MVVM 设计模式实现 FinanceHub 应用程序的视图、视图模型和模型。在此实现过程中，我们还将利用`Knockout` JavaScript 第三方框架。

# 第 6 章

![image](img/frontdot.jpg)

## HTML5 和 JavaScript 中的视图、模型和视图模型结构

我正好在 Windows 8 发布之际完成本书的最后一章！我非常兴奋地看到微软的新操作系统即将交付，它承诺将带来下一代触控优化的 Windows 应用商店应用程序。

我们不再浪费时间，直接使用 HTML5 和 JavaScript 按照 MVVM 设计模式实现 FinanceHub Windows 8 应用程序。在本章中，我们将通过以下主要步骤开发此应用程序：

*   使用导航式 Windows 8 JavaScript 应用程序项目模板进行初始项目设置
*   实现视图
*   实现模型
*   实现视图模型
*   使用状态持久化实现离线存储

## 设置 FinanceHub JavaScript Windows 8 应用程序项目

与 Windows 8 XAML 应用程序项目模板（适用于 Visual C#、Visual Basic .NET 和 Visual C++）类似，Visual Studio 2012 为 JavaScript 提供了一些默认的 Windows 8 应用程序项目模板，例如空白应用程序、网格应用程序、拆分应用程序、固定布局应用程序和导航应用程序模板。

让我们使用 JavaScript 导航式 Windows 8 应用程序项目模板创建一个 FinanceHub Windows 8 应用程序。在 Visual Studio 2012 中单击“新建项目”选项；如果您默认的语言选择是 Visual C#，那么您将在 Visual Studio 2012 的“新建项目”窗口的“其他语言”部分下找到适用于 JavaScript 的 Windows 8 应用程序项目模板。选择“导航应用程序”Windows 8 应用程序项目模板，浏览到您想要的文件夹，并将项目命名为`FinanceHub`。现在单击“确定”创建新项目。您会注意到创建了一个名为`FinanceHub`的新文件夹，并且在该文件夹下创建了 Windows 8 JavaScript 导航应用程序项目。

## 探索和设置 FinanceHub 项目

如果您打开`FinanceHub`项目并查看“解决方案资源管理器”窗口，您会发现导航式 JavaScript Windows 8 应用程序项目结构与您在使用 XAML Windows 8 应用程序项目创建`FinanceHub`应用程序时看到的结构有些相似。

### 默认项目结构

基于 JavaScript 导航模板的项目结构的基础与我们在第 1 章中介绍的基于空白 XAML 的 Windows 8 应用程序结构的基础有些相似。让我们快速浏览一下项目的关键文件/文件夹：

*   根项目文件夹下的`default.html`文件是主 HTML 页面，它定义了页面布局的结构，是默认的启动页面，在您运行应用程序时将首先加载。请注意，您可以通过`package.appxmanifest`文件更改默认的启动页面。
*   在`js`文件夹下，有`default.js`文件，这是一个与启动页面相关的代码隐藏 JavaScript 文件，它本质上会在项目启动时运行，是管理数据和用户交互的关键文件。它还包含`navigator.js`文件，该文件默认作为导航项目模板的一部分添加，用于支持导航并提供从一个页面导航到另一个页面所需的容器。
*   在`css`文件夹下，有`default.css`文件，它提供了一组将应用于 HTML 页面的默认样式。
*   `References`文件夹包含一组用于开发和运行 Windows 8 应用程序的 JavaScript 和 CSS 文件，并提供应用程序的默认主题。
*   在`images`文件夹下（对于基于 XAML 的 Windows 8 应用程序项目是`Assets`文件夹），存在一组 4 个 PNG 图标图像，这些图像被应用程序清单使用，用于定义默认的应用程序徽标（在开始屏幕上显示的大、小应用程序徽标以及在 Windows 应用商店中显示的应用程序徽标）和启动屏幕（在应用程序启动时显示）。
*   与基于 XAML 的 Windows 8 应用程序项目类似，`package.appxmanifest`文件是一个重要文件，它定义了运行时配置属性，例如名称、启动页面、描述、磁贴相关信息、通知和启动屏幕，并启用了 Windows 8 应用程序部署包的功能。打开“应用程序 UI”选项卡，将启动屏幕的“背景”颜色设置为`#9ea7b1`。
*   还添加了一个额外的`pages`文件夹，其中包含导航项目的默认主页。我们不需要这个，因为我们将创建自己的视图。继续操作，删除整个文件夹。

## 在 FinanceHub 项目中设置 MVVM 架构



# 排版后的内容

到目前为止，我们已经了解了默认的 JavaScript Windows 8 应用程序结构。接下来，我们将添加一些额外的文件夹，以支持使用 MVVM 设计模式进行 `FinanceHub` 项目的设计和开发。

请添加以下四个文件夹作为占位符，以支持 MVVM 设计模式：

*   `Common` – 此文件夹将包含所需的通用 JavaScript 文件。
*   `Model` – 此文件夹将包含实现应用程序模型的 JavaScript 文件。
*   `View` – 此文件夹将包含由不同 HTML 页面、相关 JavaScript 文件和相关样式表组成的用户界面定义。
*   `ViewModel` – 此文件夹将包含实现页面/用户控件的 ViewModel 的 JavaScript 文件。

## 添加应用程序徽标文件和启动画面

为了为 `FinanceHub` 应用程序提供自定义品牌标识，接下来定义自定义应用程序徽标和启动画面。为此，首先将默认的启动画面和商店徽标文件替换为 第 6 章 源代码中提供的 `splashscreen.png` 和 `storelogo.png` 文件。然后，通过拖放操作将其他图像（位于 第 6 章 源代码中）`AppLogo.png`、`up.png` 和 `down.png` 添加到项目的 `images` 文件夹中。

## 实现视图

作为实现 `FinanceHub` 应用程序视图（用户界面）的一部分，我们需要添加自定义 HTML 页面来定义 `StockPage` 和 `StockDetails` 页面，并将更新启动默认 HTML 页面以合并这些新添加的页面，以及定义添加和删除股票浮出控件。让我们开始吧。

### 添加 `StocksPage.html` 页面控件

选择 `View` 文件夹，然后单击“添加新项”以添加一个名为 `StocksPage.html` 的新页面控件。您会注意到，在 `View` 文件夹下添加了三个文件：`StocksPage.html`、`StocksPage.css` 和 `StocksPage.js`。当您添加任何 JavaScript 类型的页面控件时，都会向项目添加一个新的 HTML 文件以及相应的 CSS 和 JavaScript 文件。

打开 `StocksPage.html` 文件，找到 `aria-label` 设置为 `Header Content` 的 `header` 标签，并更新以下突出显示的项目，以添加新的应用程序徽标并将页面标题更改为 `Finance Hub`。

```
<header aria-label="Header content" role="banner">
    <button class="win-backbutton" aria-label="Back" disabled></button>
    <img src="..\\images\AppLogo.png"
        style="height:80px;width:80px;margin-left:110px;margin-top:40px" />
    <h1 class="titlearea win-type-ellipsis"
style="margin-left:90px" >
        <span class="pagetitle">
Finance Hub </span>
    </h1>
</header>
```

接下来，让我们定义显示股票项目和项目文本所需的关键样式。打开 `StocksPage.css` 文件，首先删除下面提到的现有样式：

```
.StocksPage p {
    margin-left: 120px;
}
```

现在添加以下新样式：

```
.StocksPage .itemslist .win-horizontal.win-viewport .win-surface {
    margin-bottom: 60px;
    margin-left: 115px;
    margin-top: 7px;
}

.StocksPage .itemslist {
    height: 100%;
    position: relative;
    width: 100%;
    z-index: 0;
}

.StocksPage .itemslist .win-item {
    background-color:#fff;
    padding:15px;
    height: 130px;
    width: 180px;
}

.StocksPage .itemtext {
 font-size:15pt;
 float: left;
 color:#808080;
}
```

我们已经准备好开始添加新的 WinJS 用户控件，以开始定义 `FinanceHub` 应用程序的用户界面（视图）。

重新查看 `StocksPage.html` 文件，找到位于 `header` 标签下方的 `section` 标签。首先删除以下现有内容：

```
<p>Content goes here.</p>
```

现在，在 `section` 标签下添加一个新的 `WinJS.UI.ListView` 控件，如下所示：

```
<section aria-label="Main content" role="main">
    <div class="itemslist"
            data-win-control="WinJS.UI.ListView"
            data-win-options="{ selectionMode: 'none'}"></div>
</section>
```

接下来，在 `body` 标签内为上面添加的 `WinJS.UI.ListView` 控件定义一个项目模板，如下所示，该模板将用于显示 `ListView` 控件中的每个项目：

```
<body>
<!-- 此模板用于显示下方声明的 ListView 中的每个项目。 -->
    <div class="itemtemplate" data-win-control="WinJS.Binding.Template">
       <div >
           <h2 style="color:#4E6485"></h2>
           <div class="itemtext">开盘价</div>
           <div style="margin-left:85px;font-size:15pt;color:#6a7bba"></div>
           <div class="itemtext" >变动</div>
           <div style="margin-left:85px;font-size:15pt;" >
           <div></div></div>
           <div style="float: left;margin-left:15px;margin-top:15px">
               <img style="height:25px" />
           </div>
           <div style="margin-left:85px;margin-top:10px;font-size:20pt;color:#759CC8">
           </div>
       </div>
    </div>
    ....
</body>
```

请注意，此模板尚未完全定义。缺失的重要部分是绑定模板，我们将在本章稍后实现应用程序的 ViewModel 时进行此操作。

接下来跳转到 `StocksPage.js` 文件，我们将在 `ready` 事件处理程序中将上面定义的项目模板应用于 `ListView`，如下所示：

```
ready: function (element, options) {
    // TODO: 在此处初始化页面。
    var listView = element.querySelector(".itemslist").winControl;
    listView.itemTemplate = element.querySelector(".itemtemplate");
    listView.element.focus();
},
```

最后，通过打开 `Default.html` 文件，将 `StocksPage.html` 设置为主页。在 `body` 标签下，更新现有的 `Application.PageControlNavigator` 的 `ContentHost data-win-control`，通过设置 `data-win-options` 将主页指向 `StocksPage.html`，如下所示。

```
<body>
    <div id="contenthost"
            data-win-control="Application.PageControlNavigator"
            data-win-options="{home:'/View/StocksPage.html' }"></div>
</body>
```

此时，如果您编译项目并在模拟器模式下运行，您应该会看到一个自定义的 `FinanceHub` 启动画面和一个主应用程序启动页面，其中包含 `FinanceHub` 应用程序徽标和应用程序标题，但没有内容。相信我，这是一个好的开始！

我们将在本章稍后重新访问此页面以完成数据绑定实现。

### 添加 `StockDetails.html` 页面控件

选择 `View` 文件夹，然后单击“添加新项”以添加一个名为 `StockDetails.html` 的新页面控件，该控件位于 JavaScript 选项卡下。您会注意到，在 `View` 文件夹下添加了三个文件：`StockDetails.html`、`StocksDetails.css` 和 `StocksDetails.js`（当您添加任何 JavaScript 类型的页面控件时）。

打开 `StockDetails.html` 文件，找到 `aria-label` 设置为 `Header Content` 的 `header` 标签。现在将页面标题更改为 `Finance Hub`。

```
<header aria-label="Header content" role="banner">
    <button class="win-backbutton" aria-label="Back" disabled></button>
    <h1 class="titlearea win-type-ellipsis">
        <span class="pagetitle">Finance Hub </span>
    </h1>
</header>
```

为了定义显示股票详细信息和标题信息所需的关键样式，打开 `StockDetails.css` 文件，首先删除下面提到的现有样式：

```
.StockDetails p {
    margin-left: 120px;
}
```

接下来添加以下新样式：

```
.StockDetails {
    -ms-grid-columns: 350px 1fr;
    display: -ms-grid;
    height: 100%;
    width: 100%;
}

.StockDetails .itemlistsection {
        -ms-grid-row: 2;
        margin-left: 106px;
    }

.StockDetails .itemlistsection .itemlist {
            height: 100%;
            position: relative;
            width: 100%;
            z-index: 0;
        }
```



```css
.StockDetails .itemlistsection .itemlist .win-item {
    background-color: #fff;
    -ms-grid-columns: 110px 1fr;
    -ms-grid-rows: 1fr;
    display: -ms-grid;
    height: 90px;
    width: 180px;
    padding: 10px;
}

.StockDetails .detailsection {
    -ms-grid-column: 2;
    -ms-grid-row-span: 2;
    -ms-grid-row: 1;
    margin-left: 70px;
    margin-top: 120px;
    overflow-y: auto;
    padding-right: 120px;
    position: relative;
    z-index: 0;
}

.captionStyle {
    color: #fff;
    font-weight: 500;
    font-size: 16pt;
}

.detailStyle {
    color: #0026ff;
    font-weight: 500;
    font-size: 16pt;
    margin-bottom: 10px;
}

.headerStyle {
    color: #6a7bba;
    font-weight: 600;
}
```

我们已经准备好开始添加新的 WinJS 用户控件，以定义 FinanceHub 应用程序中股票详情部分的用户界面（视图）。

重新打开 `StockDetails.html` 文件，找到位于 `header` 标签下方的 `section` 标签。首先删除现有的以下内容：

```html
<section aria-label="Main content" role="main">
    <p>Content goes here.</p>
</section>
```

现在添加一个新的 `WinJS.UI.ListView` 控件，如下所示：

```html
<div class="itemlistsection">
    <div class="itemlist" id="itemlistView"
         data-win-control="WinJS.UI.ListView"
         data-win-options="{ selectionMode: 'single', tapBehavior: 'toggleSelect'}">
    </div>
</div>
<div class="detailsection" id="stockInfoView" aria-atomic="true"
     aria-live="assertive">
    <h2 class="headerStyle">股票详情</h2>
    <div class="captionStyle">当前价格</div>
    <div class="detailStyle"></div>
    <div class="captionStyle">开盘价</div>
    <div class="detailStyle"></div>
    <div class="captionStyle">今日最高价与最低价范围</div>
    <div class="detailStyle"></div>
    <div class="captionStyle">52 周最高价与最低价范围</div>
    <div class="detailStyle"></div>
</div>
```

接下来，在 `body` 标签内为上述添加的 `WinJS.UI.ListView` 控件定义一个项目模板，如下所示，该模板将用于显示 `ListView` 控件中的每个项目：

```html
<body>
    <div class="itemtemplate" data-win-control="WinJS.Binding.Template">
         <div>
           <h2 style="color:#4E6485"></h2>
           <div style="font-size:15pt;float: left; color:#808080">开盘</div>
           <div style="margin-left:85px;font-size:15pt;color:#6a7bba"></div>
           <div style="font-size:15pt;float: left; color:#808080">变动</div>
            <div style="margin-left:85px;font-size:15pt;"><div></div></div>
         </div>
    </div>
    ....
</body>
```

接下来跳转到 `StockDetails.js` 文件，我们将在 `ready` 事件处理程序中将上述定义的项目模板应用到 `ListView`，如下所示：

```javascript
(function () {
    "use strict";
    var ui = WinJS.UI;

WinJS.UI.Pages.define("/View/StockDetails.html", {
        // 每当用户导航到此页面时，都会调用此函数。它
        // 用应用程序的数据填充页面元素。
        ready: function (element, options) {
            // TODO: 在此处初始化页面。
            var listView = element.querySelector(".itemlist").winControl;
            listView.itemTemplate = element.querySelector(".itemtemplate");
            listView.layout = new ui.ListLayout();
        },
    ....
```

此时，如果你编译项目并在模拟器模式下运行，你应该会看到相同的输出：一个自定义的 FinanceHub 启动画面和主应用程序启动页面，其中包含 FinanceHub 应用程序徽标和应用程序标题，但没有内容，如下面的图 6-1 所示。

![9781430249085_Fig06-01.jpg](img/9781430249085_Fig06-01.jpg)

图 6-1. 实现了部分视图的 Finance Hub 应用程序

我们将在本章后面再次访问此页面，以完成数据绑定实现。



## 增强 `default.html` 页面

`default.html` 页面将作为主页面，并包含额外的 `<div>` 标记，用于承载 FinanceHub 应用程序的 Windows 8 应用栏，其中包含“添加股票”和“删除股票”按钮。此页面还将包含用于添加和删除股票浮出控件的标记。

## 添加应用栏

打开 `default.html` 页面，通过在 `body` 标签内的 `contenthost` 下方添加包含两个按钮（用于添加和删除股票操作）的 `WinJS.UI.AppBar` 控件来添加应用栏。

```
<div id="appbar" data-win-control="WinJS.UI.AppBar" style="background-color:#9EA7B1">
    <button data-win-control="WinJS.UI.AppBarCommand"
        data-win-options=
            "{id:'cmdAdd',label:'Add',icon:'add',section:'global',tooltip:'Add',
                type:'flyout', flyout:'addStockFlyout'}">
    </button>
    <button data-win-control="WinJS.UI.AppBarCommand"
        data-win-options=
            "{id:'cmdDelete',label:'Remove',icon:'remove',section:'global',tooltip:'Delete',
                type:'flyout', flyout:'removeStockFlyout'}" >
    </button>
</div>
```

如上所述，我们在添加和删除股票按钮中使用了 `addStockFlyout` 和 `removeStockFlyout` 作为 `type` 值。接下来，我们就在添加的应用栏代码下方定义这些浮出控件。

## 添加“添加股票”浮出控件

对于 `addStockFlyout`，我们将使用 `WinJS.UI.Flyout` 控件，并允许用户输入新的股票信息并添加它，如下所示，紧跟在应用栏代码之后：

```
<div id="addStockFlyout" data-win-control="WinJS.UI.Flyout" >
    <div id="addStockFlyoutMessage"></div>
    <input id="addStockText" placeholder="Enter a symbol (e.g., MSFT)" />
    <br /><br />
    <button id="addStockButton" style="color:#fff">Add</button>
    <br /><br />
</div>
```

## 添加“删除股票”浮出控件

对于 `removeStockFlyout`，我们也将使用 `WinJS.UI.Flyout` 控件，并允许用户通过复选框从现有股票列表中选择一个或多个股票，然后删除所选股票。为此，我们在浮出控件内定义了一个包含 `input` 控件（类型为复选框）和 `span` 标签的表格，这是我们用于显示待删除股票列表（带复选框）的项模板。在添加股票浮出控件代码之后立即添加以下代码以实现此功能。

```
<div id="removeStockFlyout" data-win-control="WinJS.UI.Flyout"
    data-win-options="{width:'wide'}" >
        <table>
            <tbody>
                <tr>
                    <td >
                        <input type="checkbox"/>
                         <span></span>
                    </td>
                </tr>
            </tbody>
        </table>
        <button id="Button1" style="color:#fff">Remove Selected</button>
        <br /><br />
</div>
```

在本章稍后部分，当我们实现 ViewModel 时，我们将使用 KnockoutJS 框架将这些浮出控件与数据进行绑定。

此时，如果你编译项目并在模拟器模式下运行，你应该会看到相同的输出：一个自定义的 FinanceHub 启动画面，然后是带有应用程序徽标且无内容的主应用程序页面。但是，这次如果你右键单击或在触摸屏模式下从底部向上滑动，你应该会看到带有添加和删除股票按钮的应用栏，如图 6-2 所示。

![9781430249085_Fig06-02.jpg](img/9781430249085_Fig06-02.jpg)

图 6-2.  实现了部分视图的 Finance Hub 应用程序

点击“添加”和“删除”按钮，你应该会看到相关的浮出控件显示出来（尽管目前还没有内容）！

## 实现转换器

我们需要开发两个 `WinJS.Binding.converter` 函数：一个用于显示向上和向下的箭头（使用 `images` 文件夹下添加的 `up.png` 和 `down.png` 图片），另一个用于根据变化值的正负（正数结果为向上箭头和绿色字体，负数结果为向下箭头和红色字体）将当前股票值显示为红色或绿色字体。

为此，在 `Common` 文件夹下添加一个名为 `Converters.js` 的新 JavaScript 文件，并添加以下代码行，这些代码使用 `WinJS.Binding.converter` 定义这两个转换器，并将它们暴露在 `FinanceHub.Converters` 命名空间中：

```
 (function () {
    "use strict";

WinJS.Namespace.define("FinanceHub.Converters", {
        ChangeArrowConverter: WinJS.Binding.converter(function (value) {
            return value >= 0 ? "..\\images\\up.png" : "..\\images\\down.png";
        }),

ChangeColorConverter: WinJS.Binding.converter(function (value) {
            return value >= 0 ? "#108104" : "#C02C01";
        })
    });
})();
```

## 创建 FinanceHub 应用程序品牌标识

你可以决定应用独特且自定义的应用程序样式，以区别于默认的 Windows 库样式，这可以通过覆盖 Windows 库样式来实现。在我们的案例中，我们需要应用我们选择的背景颜色和页面标题颜色。为此，在 `css` 文件夹下添加一个名为 `styles.css` 的新样式表，并添加以下代码：

```
body
{
  background-color:#B3BDE1;
}

.pagetitle
{
 color:#585A8E;
}
```

现在打开 `default.html`，并在现有的 `default.css` 引用下方添加对新添加的样式表 `styles.css` 的引用，如下所示：

```
<link href="/css/styles.css" rel="stylesheet" />
```

现在运行应用程序，你会看到背景颜色和标题文本的前景色已按照自定义样式表中的定义应用，你可以在图 6-3 中看到效果。

![9781430249085_Fig06-03.jpg](img/9781430249085_Fig06-03.jpg)

图 6-3.  应用了自定义样式的 Finance Hub 应用程序

## 实现模型

在上一节中，我们成功构建了视图的基础，即应用程序的关键用户界面。现在是时候实现应用程序的模型了。虽然我们在第 3 章中为基于 XAML 的项目实现了模型，但你会注意到实现过程相当直接。它包括定义股票信息（作为一个类），以及定义一个本地数据源，该数据源有助于以随机方式为你的应用程序提供已添加股票的模拟价格。

### 定义股票类

股票数据模型需要一个数据模型，该模型至少实现一个支持以下六项股票信息属性的类：

*   股票代码（例如 MSFT）
*   股票当前价格（例如 30.30）
*   股票开盘价（例如 30.05）
*   今日股票价格变动 - 正值或负值（例如 +0.25）
*   范围 - 今日最高价和最低价（例如 30.33 - 30.05）
*   范围 - 52 周最高价和最低价（例如 32.95 - 24.26）

为了整合上述信息，创建包含属性 `Symbol`、`PercentChange`、`OpenPrice`、`ClosePrice`、`Change` 和 `DaysRange` 的 `Stock` 类对象。

在 JavaScript 世界中，我们将遵循 JavaScript 模块模式定义单个模型类 `Stock`。因此，类定义的格式通常如下所示：

```
(function () {
    "use strict";

WinJS.Namespace.define("NameSpaceGoesHere ", {
        ClassName : WinJS.Class.define(
            function () {
            var self = this;
            //members initialization
            }
            //private members, methods and properties
    )}
    )
})();
```

按照此模式，首先选择 Model 文件夹，并添加一个名为 `Stock.js` 的新 JavaScript 文件。打开空白的 `Stock.js` 文件，并添加以下代码，以定义一个包含上述属性的股票类：

```
(function () {
    "use strict";

WinJS.Namespace.define("FinanceHub.Model", {
        Stock: WinJS.Class.define(
            function (symbol, currentPrice, openPrice, change, daysRange, range52Week) {


```javascript
this.Symbol = symbol;
this.OpenPrice = openPrice;
this.CurrentPrice = currentPrice;
this.Change = change;
this.DaysRange = daysRange;
this.Range52Week = range52Week;
}
, {

Symbol: undefined,
OpenPrice: undefined,
CurrentPrice: undefined,
Change: undefined,
DaysRange: undefined,
Range52Week: undefined
}),
});
})();
```

请注意，我们已在 `FinanceHub.Model` 命名空间中定义了 `Stock` 模型类。

## 添加 `SimulatedRandomStocksDetail.csv` 文件

若要将此应用程序转换为商业 Windows 应用商店应用程序，您可能希望股票（添加到观察列表中的）能够实时更新。为此，您可以使用服务提供商（如 Microsoft Bing、Yahoo 或 Google）提供的股票更新服务（API）。为简化操作并专注于核心主题——为 Windows 8 应用程序实现 MVVM 模式——我们不会集成此类服务来实现“实时更新”。不过，我们将通过在项目中添加一个逗号分隔的文件来存储一些股票详情值，并针对观察列表中的每只股票从该文件中随机选取值，从而模拟“实时更新”场景。

按照第 3 章中的做法，在 `Model` 文件夹下创建一个名为 `SimulatedRandomStocksDetail.csv` 的空文本文件。现在，您需要添加多个逗号分隔的行，每行包含以下字段的逗号分隔值，顺序如下（先提到的在前，后提到的在后）：

*   股票当前价格（例如 30.30）
*   股票开盘价（例如 30.05）
*   今日股价变动——正值或负值（例如 +0.25）
*   范围——今日最高价和最低价（例如 30.33 - 30.05）
*   范围——52 周最高价和最低价（例如 32.95 - 24.26）

作为示例，我在文件中添加了以下值：

```
15.02,14.99,0.04,14.85 - 15.07,12.45 - 16.79
675,672.87,4.27,671.70 - 677.25,480.60 - 677.25
21.07,21.05,-0.05,20.94 - 21.10,14.02 - 21.19
30.30,30.05,0.25,30.33 - 30.05,32.95 - 24.26
640,636.34,11.77,638.81 - 648.19,354.24 - 648.19
```

至此，我们完成了 FinanceHub 应用程序的轻量级模型类实现。正如您所注意到的，我们在本节中完成了所有后端编码，因此与我们在视图实现部分所做的工作相比，没有可视化的输出结果。不过，最佳实践是重新生成解决方案（按 `F6` 键），确保没有出现任何错误！

## 实现 ViewModel

到目前为止，我们已经通过构建应用程序的关键用户界面成功实现了视图的基础，并通过在前几节中实现数据模型和模拟数据源定义实现了模型的基础。现在是时候实现应用程序的 ViewModel 了。

作为 ViewModel 实现的一部分，我们将实现关键的 ViewModel 类，这些类将支持将股票相关信息绑定到已定义的视图，并支持添加和删除股票操作（使用 KnockoutJS 框架）。在此实现过程中，我们将重新审视现有的视图并更新它们以应用数据绑定。

此外，我们还将开发辅助类，以实现对以 CSV 格式存储的股票进行 CRUD 操作的本地存储。

### 定义 `StocksPageViewModel` 类并绑定到视图

`StocksPageViewModel` 类是一个关键类，它将主要绑定所有与股票相关的视图——`StocksPage` 视图和 `StockDetails` 视图——以显示股票及其相关信息。

#### 添加 `StocksPageViewModel` 类

选择 `ViewModel` 文件夹，并添加一个名为 `StocksPageViewModel.js` 的新 JavaScript 文件。首先，打开空白的 `StocksPageViewModel.js` 文件，并添加以下代码，该代码将定义一个名为 `Stocks` 的可绑定列表。稍后，我们将用之前在 Model 文件夹中定义的 `Stock` 模型对象填充它：

```
(function () {
    "use strict";

WinJS.Namespace.define("FinanceHub.ViewModel", {
        StocksPageViewModel: WinJS.Class.define(
            function () {
                var self = this;
                self.stocks = new WinJS.Binding.List();
                self.stocks.push(new FinanceHub.Model.Stock
                    ("MSFT", 25, 24, 2, "24.59 - 25.92", "23.22 - 25.76"));

//暴露数据源
                WinJS.Namespace.define("FinanceHub.Data", {
                    Stocks: self.stocks
                });
            }
            , {
                stocks: undefined,
            }),
    });
})();
```

如您所见，定义了 `WinJS.Binding.List` 类型的股票列表，并将其暴露在命名空间 `FinanceHub.Data` 中，以便您可以将其绑定到 `StocksPage.html` 的 `ListView` 控件。请注意，我还添加了一个示例股票 MSFT，这样一旦我们完成与视图的绑定，就可以看到一个单独的磁贴。

现在，我们需要绑定之前定义的 `StocksPage` 和 `StockDetails` 视图，以便能够看到示例 MSFT 股票。

为此，首先您需要打开它们的所有 HTML 文件：`default.html`、`StocksPage.html` 和 `StockDetails.html`，并在 `head` 标签下添加以下 JavaScript 文件引用。

```
<!--引用模型和视图模型 js 文件 -->
<script src="/Common/Converters.js"></script>
<script src="/Model/Stock.js"></script>
<script src="/ViewModel/StocksPageViewModel.js"></script>
```

请注意，此处添加 JavaScript 文件作为引用的顺序很重要，因为 `StocksPageViewModel.js` 引用了 `Stock.js` 中定义的 `Stock` 类，因此应在引用 ViewModel 之前引用它。

#### 绑定 `StocksPage` 视图

从 `View` 文件夹中打开 `StocksPage.html`，并对现有的 `itemtemplate` 应用绑定，如下面粗体所示：

```
<div class="itemtemplate" data-win-control="WinJS.Binding.Template">
   <div >
       <h2
data-win-bind="textContent:Symbol" style="color:#4E6485"></h2>
       <div class="itemtext">开盘价</div>
       <div style="margin-left:85px;font-size:15pt;color:#6a7bba"
            data-win-bind="innerText:OpenPrice" ></div>
       <div class="itemtext" >变动</div>
       <div style="margin-left:85px;font-size:15pt;"
             data-win-bind=
                 "style.color:Change FinanceHub.Converters.ChangeColorConverter" >
       <div
data-win-bind="innerText:Change" ></div></div>
       <div style="float: left;margin-left:15px;margin-top:15px">
       <img
data-win-bind="src:Change FinanceHub.Converters.ChangeArrowConverter"
           style="height:25px" /></div>
       <div style="margin-left:85px;margin-top:10px;font-size:20pt;color:#759CC8"
           data-win-bind="innerText:CurrentPrice" ></div>
   </div>
</div>
```

您会注意到，我们使用 WinJS 控件的 `data-win-bind` 属性将元素与 ViewModel 中定义的数据源进行绑定。请注意，我们还在绑定元素中使用了两个先前开发的转换器函数。

接下来找到 `section` 标签，并对 `WinJS.UI.ListView` 控件的 `itemDataSource` 属性应用绑定，如下所示（粗体部分）：

```
<div class="itemslist"
        data-win-control="WinJS.UI.ListView"
        data-win-options=
            "{ selectionMode: 'none'
, itemDataSource: FinanceHub.Data.Stocks.dataSource }">
</div>
```

#### 更新 `default.js` 文件

接下来，打开 `js` 文件夹下的 `default.js` 文件，在 `activated` 事件处理程序中，找到以下注释文本：

```
// TODO: 此应用程序已新启动。请在此处初始化
// 您的应用程序。
```

添加以下代码行：

```javascript
var vm = new FinanceHub.ViewModel.StocksPageViewModel();
var pageVM = WinJS.Binding.as(vm);
WinJS.Binding.processAll(document.body, pageVM);
```

在上述代码中，第一行初始化了 `StocksPageViewModel` 类的新实例。第二行从现有的 JavaScript 对象 `vm` 创建了一个名为 `pageVM` 的可观察对象。这个新对象也拥有原始对象 `vm` 的所有属性。除此之外，可观察对象 `pageVM` 的属性在发生变化时会触发通知。第三行调用了 `WinJS.Binding.processAll()` 方法来执行实际的绑定。传递给 `processAll()` 方法的第一个参数表示绑定的根元素。因此，绑定将在此元素及其子元素上生效。如果提供了 `null` 值，则绑定将在 `document` 的整个 body 上生效，即 `document.body`。第二个参数表示数据上下文。这是一个包含属性的对象，这些属性通过 `data-win-bind` 属性进行显示。

现在运行应用程序，你应该会在主页上看到一个默认的 MSFT 股票及其相关股票信息，如图 6-4 所示，但点击该股票时不会导航到 StockDetails 视图。

![9781430249085_Fig06-04.jpg](img/9781430249085_Fig06-04.jpg)

图 6-4. 将股票信息绑定到 StocksPage 视图

## 连接导航 – StocksPage 视图到 StockDetails 视图

现在，当你在主页上点击/选择某只股票时，连接从 `StocksPage.html` 到 `StockDetails.html` 页面的导航。为此，从 ViewModel 中打开 `StocksPageViewModel.js`，并添加以下高亮显示的代码：

```javascript
 (function () {
    "use strict";

WinJS.Namespace.define("FinanceHub.ViewModel", {
        StocksPageViewModel: WinJS.Class.define(
            function () {
                var self = this;
                self.stocks = new WinJS.Binding.List();
                self.stocks.push(new FinanceHub.Model.Stock
                    ("MSFT", 25, 24, 2, "24.59 - 25.92", "23.22 - 25.76"));
                WinJS.Utilities.markSupportedForProcessing(this.stockClicked);
WinJS.Utilities.markSupportedForProcessing(this.stockSelectionChanged);

//暴露数据源
                WinJS.Namespace.define("FinanceHub.Data", {
                    Stocks: self.stocks

});

//暴露事件和方法
                WinJS.Namespace.define("FinanceHub.Command", {
                    StockClicked: self.stockClicked,
                    StockSelectionChanged: self.stockSelectionChanged,
                });
            }
            , {
                stocks: undefined,
                stockClicked: function (e) {
WinJS.Navigation.navigate("/View/StockDetails.html").then(function () {

FinanceHub.Command.StockSelectionChanged(e);

});
                },

stockSelectionChanged: function (e) {
                    var ele = document.getElementById('stockInfoView');
                    WinJS.Binding.processAll(ele,
                        FinanceHub.Data.Stocks.getAt(e.detail.itemIndex));
                },
            }),
    });
})();
```

这里，我们使用了 `WinJS.Navigation.navigate` 方法导航到 `StockDetails.html` 页面。我们使用了 promise 对象，并调用了位于 `FinanceHub.Command` 命名空间中的 `StockSelectionChanged` 函数。`StockSelectionChanged` 函数将当前点击的股票（`e.detail.itemIndex`）设置为 `StockDetails` 页面中 `stockInfoView` 元素的数据上下文。因此，每当用户在 StocksPage 上点击任何股票时，`stockClicked` 事件将触发，导航到股票详情页面，并且 `stockSelectionChanged` 事件将设置点击的股票信息。这段代码的关键部分是 `WinJS.Utilities.markSupportedForProcessing`，它实际上将一个函数标记为与声明式处理兼容。声明式处理由 `WinJS.Binding.processAll` 执行。

接下来，你需要将 `StockClicked` 事件绑定到 `StocksPage.html` 文件。为此，打开 `StocksPage.html` 页面，找到 `section` 标签，并修改 `WinJS.UI.ListView` 的 `data-win-options` 属性，如下所示（高亮文本），以添加 `oniteminvoked` 事件的绑定。

```html
<section aria-label="Main content" role="main">
    <div class="itemslist"
            data-win-control="WinJS.UI.ListView"
            data-win-options="{ selectionMode: 'none',
                                              itemDataSource: 
FinanceHub.Data.Stocks.dataSource,

oniteminvoked:FinanceHub.Command.StockClicked }">
    </div>
</section>
```

## 绑定 StockDetails 视图

此时，从 StocksPage 点击 MSFT 股票应该可以工作，但 StockDetails 页面上仍然不会显示任何详细信息。要绑定 StockDetails 视图，我们需要在 `StockDetails.html` 页面中应用绑定。打开 `StockDetails.html` 页面，并按照以下步骤操作：

修改 `itemtemplate`，如下所示（高亮部分），以添加绑定：

```html
<div class="itemtemplate" data-win-control="WinJS.Binding.Template">
     <div>
           <h2
data-win-bind="textContent:Symbol" style="color:#4E6485"></h2>
           <div style="font-size:15pt;float: left; color:#808080">开盘价</div>
           <div style="margin-left:85px;font-size:15pt;color:#6a7bba"
               data-win-bind="innerText:OpenPrice" ></div>
           <div style="font-size:15pt;float: left; color:#808080">变动</div>
           <div style="margin-left:85px;font-size:15pt;"
              data-win-bind=
                  "style.color:Change FinanceHub.Converters.ChangeColorConverter" >
              <div
data-win-bind="innerText:Change" ></div>
           </div>
    </div>
</div>
```

修改 `WinJS.UI.ListView` 控件 `itemlistview` 的绑定，如下所示：

```html
<div class="itemlistsection">
    <div class="itemlist" id="itemlistView"
             data-win-control="WinJS.UI.ListView"
             data-win-options="{ selectionMode: 'single', tapBehavior: 'toggleSelect',
                 itemDataSource: FinanceHub.Data.Stocks.dataSource,
                 oniteminvoked:FinanceHub.Command.StockSelectionChanged }">
    </div>
</div>
```

修改 `detailsection div` 标签，如下所示（高亮部分），以添加股票信息绑定：

```html
<div class="detailsection" id="stockInfoView" aria-atomic="true" aria-live="assertive">
    <h2 class="headerStyle" >股票详情</h2>
    <div class="captionStyle">当前价格</div>
    <div class="detailStyle"data-win-bind="innerText:CurrentPrice" ></div>
    <div class="captionStyle">开盘价</div>
    <div class="detailStyle"data-win-bind="innerText:OpenPrice" ></div>
    <div class="captionStyle">今日最高和最低范围</div>
    <div class="detailStyle"data-win-bind="innerText:DaysRange" ></div>
    <div class="captionStyle">52 周最高和最低范围</div>
    <div class="detailStyle"
data-win-bind="innerText:Range52Week" ></div>
</div>
```


现在运行应用程序，您应该会在主页上看到默认的 MSFT 股票及其相关信息。此时，如果您点击/选择该股票，将跳转到 `StockDetails` 页面并显示 MSFT（已选）股票信息，如图 6-5 所示。

![9781430249085_Fig06-05.jpg](img/9781430249085_Fig06-05.jpg)

图 6-5. 将股票信息与 `StocksDetails` 视图绑定

## 实现本地存储辅助类

到目前为止，我们已经取得了不错的进展。应用程序按预期运行，但仅包含默认的 MSFT 股票。现在，让我们实现该功能的基础，以便您可以添加更多股票，并从包含随机股票信息的模拟示例 CSV 文件中检索股票值。

本节将在 `Common` 文件夹中实现一个本地存储辅助类，该类允许我们读取并解析位于 `Model` 文件夹下的 `SimulatedRandomStocksDetail.csv` 文件。

要创建此类，请选择 `Common` 文件夹，添加一个名为 `LocalStorageHelper.js` 的新 JavaScript 文件，并添加以下代码，在 `FinanceHub.LocalStorageHelper` 命名空间下创建该类。

```javascript
(function () {
    "use strict";

WinJS.Namespace.define("FinanceHub.LocalStorageHelper", {

ParseCSV: function (data) {
            var allTextLines = data.split(/\r\n|\n/);
            var rows = [];

for (var i = 0; i < allTextLines.length; i++) {
                var data = allTextLines[i].split(',');
                var temp = [];
                for (var j = 0; j < data.length; j++) {
                    temp.push(data[j]);
                }
                rows.push(temp);
            }
            return rows;
        },
    });
})();
```

这里我们创建了一个 `ParseCSV` 函数，该函数接受一个字符串作为参数，然后分割数据并返回一个结果字符串数组。

接下来，在 `ParseCSV` 函数下方添加一个额外的 `GetRandomStockData` 函数，该函数将读取位于 `Model` 文件夹下的 `SimulatedRandomStocksDetail.csv` 文件，并调用 `ParseCSV` 函数来解析文件的每条记录。相关代码如下：

```javascript
GetRandomStockData: function () {
    var url = "/Model/SimulatedRandomStocksDetail.csv";
        return WinJS.xhr({ url: url }).then(function (response) {
    return FinanceHub.LocalStorageHelper.ParseCSV(response.responseText);
    });
},
```

这里我们使用 `WinJS.xhr` 函数来获取文件。该函数将对 `XMLHttpRequest` 的调用封装在一个 promise 对象中。此函数可用于调用 Web 服务、上传和下载文件。

![image](img/sq.jpg) **注意** 您可以通过访问 Microsoft MSDN 网站 [`msdn.microsoft.com/en-us/library/windows/apps/br229787.aspx`](http://msdn.microsoft.com/en-us/library/windows/apps/br229787.aspx) 获取有关 `WinJS.xhr` 函数的更多信息。

最后一步是将此 JavaScript 文件引用添加到您的项目中。为此，请打开 `default.html` 文件，并在“模型和视图模型 js 文件引用”部分下，使用 `script` 标签添加对位于 `Common` 文件夹下的 `LocalStorageHelper.js` 文件的引用。

```html
<script src="/Common/LocalStorageHelper.js"></script>
```

## 定义 `AddandRemoveStockViewModel` 类并绑定到视图

添加本地存储辅助类后，现在为“添加”和“删除”浮出控件构建一个 ViewModel，这将使我们能够添加和删除股票。如第 5 章所述，我们将使用 KnockoutJS 框架来实现此 ViewModel。让我们开始吧。

### 设置项目以使用 KnockoutJS 库

访问 KnockoutJS 网站的文档部分 [`knockoutjs.com/documentation/installation.html`](http://knockoutjs.com/documentation/installation.html) 获取最新的 KnockoutJS 库，并将最新的 JavaScript 库文件下载到您的本地文件夹。在撰写本章时，最新的库版本是 2.0.0，文件名是 `knockout-2.0.0.js`。

现在，访问 `FinanceHub` 项目的 `js` 文件夹，使用“添加现有项”选项并浏览到您下载文件的本地文件夹，添加下载的 KnockoutJS JavaScript 库文件。

最后一步是将此 JavaScript 文件引用添加到您的项目中。为此，请打开 `default.html` 文件，并在“模型和视图模型 js 文件引用”部分下，使用 `script` 标签添加对位于 `js` 文件夹下的 `knockout-2.0.0.js` 文件的引用。

```html
<script src="/js/knockout-2.0.0.js"></script>
```

### 添加 `AddRemoveStockViewModel` 类

选择 `ViewModel` 文件夹，并添加一个名为 `AddRemoveStockViewModel.js` 的新 JavaScript 文件。接下来，我们将向此类添加两个函数，这些函数将帮助我们添加和删除股票；这就是我们将使用 KnockoutJS JavaScript 库的地方。

现在，打开 `default.html` 文件，并在“模型和视图模型 js 文件引用”部分下，使用 `script` 标签添加对位于 `ViewModel` 文件夹下的 `AddRemoveStockViewModel.js` 文件的引用。

```html
<script src="/ViewModel/AddRemoveStockViewModel.js"></script>
```

### 向 ViewModel 添加“添加股票”函数

打开空白的 `AddRemoveStockViewModel.js` 文件，并添加以下定义添加股票功能的代码：

```javascript
(function () {
    "use strict";

WinJS.Namespace.define("FinanceHub.ViewModel", {
        AddRemoveStockViewModel: WinJS.Class.define(
            function () {

var self = this;
                self.symbol = ko.observable();
                self.randomStockData = [];

//Function for Adding new stock
                self.addStock = function () {
                    if (self.symbol() != undefined) {

//check for duplicate
                        for (var i = 0; i < FinanceHub.Data.Stocks.length; i++) {
                            if (FinanceHub.Data.Stocks.getAt(i).Symbol.toUpperCase() ==
                                self.symbol().toUpperCase())
                                return;
                        }

FinanceHub.Data.Stocks.push
                           (self.getNewStock(self.symbol().toUpperCase()));
                        self.stocksVM.push(new StockViewModel(self.symbol().toUpperCase()));
                        self.symbol("");
                    }
                }

self.getNewStock = function (symbol) {
                    var num = Math.floor((Math.random() * 3) + 1);
                    var newStock = self.randomStockData[num];
                    newStock.Symbol = symbol;
                    return newStock;
                }

//Parse SimulatedRandomStocksDetail.csv for sample data
                FinanceHub.LocalStorageHelper.
                    GetRandomStockData().then(function (csvData) {
                    csvData.forEach(showIteration);

function showIteration(value, index, array) {
                        self.randomStockData.push(new FinanceHub.Model.Stock
                            ("", value[0], value[1], value[2], value[3], value[4]));
                    }
                });
            })
    })
})();
```

上述代码主要定义了 `addStock` 函数。该函数首先检查重复项，然后随机分配股票属性值，这些值是从 `SimulatedRandomStocksDetail.csv` 文件中检索并解析的，我们在此使用了在 `LocalStorageHelper` 类中定义的 `GetRandomStockData` 函数。



上述代码中最关键的部分是使用了 `self.symbol = ko.observable();` 语句。它定义了 `knockoutJS` 的可观察对象。可观察对象是一种特殊的 JavaScript 对象，能够通知订阅者有关变化的信息，并自动更新 UI；在本例中，一旦你添加股票，它就会自动在视图中更新。

接下来，选择并打开 `default.html` 文件，找到 `addStockFlyout div`，并按照以下高亮显示的内容应用绑定：

```
<div id="addStockFlyout" data-win-control="WinJS.UI.Flyout" >
        <div id="addStockFlyoutMessage"></div>
        <input id="addStockText"data-bind="value: symbol"
                   placeholder="输入股票代码（例如：MSFT）" />
        <br /><br />
        <button id="addStockButton"
                     data-bind="click:addStock" style="color:#fff">添加</button>
        <br /><br />
</div>
```

请注意，与 WinJS 的 `data-win-bind` 类似，KnockoutJS 库也使用 `data-bind` 属性来定义绑定。这里我们将相应控件的 `value` 和按钮的 `click` 属性，绑定到之前在 ViewModel 中创建的 `symbol` 和 `addStock` 属性。

最后一步是在 `default.js` 中实例化 ViewModel。为此，打开 `js` 文件夹下的 `default.js` 文件，找到 `activated` 事件处理程序，并按照以下高亮显示的内容修改代码：

```
WinJS.Binding.processAll(document.body, pageVM)
.then(function () {
    // 激活 knockout.js
    ko.applyBindings(new FinanceHub.ViewModel.AddRemoveStockViewModel());
});
```

这里的 `ko.applyBindings` 方法会激活 knockoutJS 并处理绑定。

如果此时运行应用程序，你应该会在主页上看到一个默认的 MSFT 股票及其相关信息。在屏幕底部右键单击或滑动手指，即可调出 Windows 应用栏。点击加号（添加）按钮，然后使用“添加股票”浮出控件添加你选择的股票。

你会注意到，一旦输入股票代码并点击添加按钮，该股票就会被添加，其值将从 CSV 文件中分配，并显示在 StocksPage 视图中。图 6-6 展示了相同的情况，主页上已添加了两只股票。

![9781430249085_Fig06-06.jpg](img/9781430249085_Fig06-06.jpg)

图 6-6.  演示添加股票功能

图 6-7 展示了 StockDetails 视图，其中包含已添加的股票，并显示了 Stock1 的信息。

![9781430249085_Fig06-07.jpg](img/9781430249085_Fig06-07.jpg)

图 6-7.  添加了更多股票后的 StockDetails 视图

## 向 ViewModel 添加删除股票功能

打开 `AddRemoveStockViewModel.js` 文件，找到 `self.symbol = ko.observable();` 语句，并在其后添加以下语句以定义一个 `observableArray`。

```
self.stocksVM = ko.observableArray();
```

现在，在 `AddRemoveStockViewModel` 文件中，紧跟在 `FinanceHub.LocalStorageHelper.GetRandomStockData(*)` 调用之后，添加以下高亮显示的代码。

```
WinJS.Namespace.define("FinanceHub.ViewModel", {
    AddRemoveStockViewModel: WinJS.Class.define(
        function () {

var self = this;
            self.symbol = ko.observable();
            self.stocksVM = ko.observableArray();
            self.randomStockData = [];

// 添加新股票的函数
            self.addStock = function () {
                if (self.symbol() != undefined) {

// 检查重复项
                    for (var i = 0; i < FinanceHub.Data.Stocks.length; i++) {
                        if (FinanceHub.Data.Stocks.getAt(i).Symbol.toUpperCase() ==
                            self.symbol().toUpperCase())
                            return;
                        }

FinanceHub.Data.Stocks.push(self.getNewStock(self.symbol().toUpperCase()));
                    self.stocksVM.push(new StockViewModel(self.symbol().toUpperCase()));
                    self.symbol("");
                }
            }

self.getNewStock = function (symbol) {
                var num = Math.floor((Math.random() * 3) + 1);
                var newStock = self.randomStockData[num];
                newStock.Symbol = symbol;
                return newStock;
            }

// 解析 SimulatedRandomStocksDetail.csv 以获取示例数据
            FinanceHub.LocalStorageHelper.GetRandomStockData().then(function (csvData) {
                csvData.forEach(showIteration);

function showIteration(value, index, array) {
                    self.randomStockData.push(new FinanceHub.Model.Stock
                        ("", value[0], value[1], value[2], value[3], value[4]));
                }
            });

FinanceHub.Data.Stocks.forEach(showIteration);
            function showIteration(value, index, array) {

self.stocksVM.push(new StockViewModel(value.Symbol));

}

// 删除股票的函数
            self.removeStock = function () {

for (var i = this.stocksVM().length - 1; i >= 0; i--) {
                    if (self.stocksVM()[i].isSelected() == true) {
                        FinanceHub.Data.Stocks.splice(i, 1);
                        self.stocksVM.remove(self.stocksVM()[i]);
                    };

document.getElementById("removeStockFlyout").winControl.hide();
                }
            };

function StockViewModel(data) {

this.stock = ko.observable(data);
                this.isSelected = ko.observable(false);
            };
        })
})
```

这里，对 `FinanceHub.Data.Stocks` 执行的 `forEach` 循环用于填充 `stocksVM` 数组，该数组的类型为 `StockViewModel`。`StockViewModel` 具有 `isSelected` 属性，该属性将告诉我们用户在“删除股票”浮出控件中选中的股票代码。

`removeStock` 方法会从 `FinanceHub.Data.Stocks` 以及 `self.stocksVM` 中删除选中的股票。请注意，我们根据检索到的项目索引，使用 `splice` 方法来删除股票。这是因为，截至目前，`WinJS.Binding.List` 中还没有类似 `removeAt` 的方法可以通过索引删除项目。

接下来，选择并打开 `default.html` 文件，找到 `removeStockFlyout div`，并按照以下高亮显示的内容应用绑定：

```
<div id="removeStockFlyout" data-win-control="WinJS.UI.Flyout"
        data-win-options="{width:'wide'}" >
        <table>
            <tbodydata-bind="foreach: stocksVM" >
                <tr>
                    <td >
                        <input type="checkbox"data-
bind="checked:isSelected" />
                         <spandata-bind="text: stock" ></span>
                    </td>
                </tr>
            </tbody>
        </table>
        <button id="Button1"
data-bind="click:removeStock" style="color:#fff">
                     删除选中项</button>
        <br /><br />
</div>
```

这里，我们绑定了所需的控件属性和按钮的 `click` 属性，以填充现有股票并启用删除股票功能。

如果此时运行应用程序，你应该会在主页上看到一个默认的 MSFT 股票及其相关信息（请注意，你输入的股票尚未保存！）。在屏幕底部右键单击或滑动手指，即可调出 Windows 应用栏。点击加号（添加）按钮，然后使用“添加股票”浮出控件添加几个你选择的股票。

接下来，点击应用栏上的减号（删除）按钮。这次你应该会看到应用程序中存在的股票列表；你可以通过点击复选框选择一个或多个股票，然后点击“删除”按钮将其删除。图 6-8 演示了相同的过程。

![9781430249085_Fig06-08.jpg](img/9781430249085_Fig06-08.jpg)



图 6-8. 演示移除股票功能

请注意，添加和移除股票功能在 `StocksPage` 和 `StockDetails` 这两个视图上均可使用。

## 实现状态持久化

到目前为止，你可以在运行应用程序时动态添加和移除股票。但一旦退出应用程序并重新运行，添加的股票信息将不会被保存，应用程序会恢复到默认状态，仅包含 `MSFT` 这只默认股票。

作为状态持久化的一部分，我们将把股票详情持久化到应用程序本地存储的 CSV 文件中。为此，我们将使用 `WinJS.Application.local` 对象来存储和检索文件。我们将在现有的 JavaScript `LocalStorageHelper` 类中开发两个额外的函数：`SaveStocks` 和 `LoadStocks`，以实现此功能。

### SaveStocks 函数

`SaveStocks` 函数会将 `Stock` 列表转换为 CSV 字符串，然后使用 `WinJS.Application.local.WriteText` 函数将文件写入应用程序本地存储，并保存为 `StocksFile.csv` 文件。

以下是该函数的完整代码，你需要将其添加到 `Common` 文件夹下的 `LocalStorageHelper.js` 文件中，紧跟在 `GetRandomStockData` 函数之后。

```
stockFile: "StocksFile.csv",
csvString: "",
SaveStocks: function () {
    var app = WinJS.Application;
    FinanceHub.Data.Stocks.forEach(showIteration);
    function showIteration(value, index, array) {
        var temp = [];
        temp.push(value.Symbol);
        temp.push(value.OpenPrice);
        temp.push(value.CurrentPrice);
        temp.push(value.Change);
        temp.push(value.DaysRange);
        temp.push(value.Range52Week);
        FinanceHub.LocalStorageHelper.csvString =
            FinanceHub.LocalStorageHelper.csvString.concat(temp.join(), "\r\n");
    }

app.local.writeText(FinanceHub.LocalStorageHelper.stockFile,
        FinanceHub.LocalStorageHelper.csvString);
},
```

### LoadStocks 函数

`LoadStocks` 函数会读取由 `SaveStocks` 函数创建的 `StocksFile.csv` 文件。

以下是该函数的完整代码，你需要将其添加到 `Common` 文件夹下的 `LocalStorageHelper.js` 文件中，紧跟在 `SaveStocks` 函数之后。

```
LoadStocks: function () {
    var app = WinJS.Application;

return app.local.exists(FinanceHub.LocalStorageHelper.stockFile).then(function (exists)
   {
        if (exists)
            return app.local.readText(FinanceHub.LocalStorageHelper.stockFile).then(function (data)
           {
                return FinanceHub.LocalStorageHelper.ParseCSV(data);
            });
        else return null;
    });
},
```

### 检查状态持久化

当应用程序被挂起或关闭时，你需要保存已添加/移除的股票。请将以下代码放置在 `js` 文件夹下 `default.js` 文件中的 `app.oncheckpoint` 事件处理程序内：

```
app.oncheckpoint = function (args) {
    // TODO: 此应用程序即将被挂起。请在此处保存任何
    // 需要在挂起期间持久化的状态。如果你需要在应用程序
    // 挂起前完成异步操作，请调用 args.setPromise()。
    app.sessionState.history = nav.history;

FinanceHub.LocalStorageHelper.SaveStocks();
};
```

![image](img/sq.jpg) **注意** 调试控制菜单中的“挂起并关闭”选项仅在项目运行时才会显示。如果出于某种原因，你在调试项目时找不到此选项，请转到 `工具/自定义` 选项，然后选择“调试位置”工具栏项。

要恢复股票数据，我们需要修改 `default.js` 中的 `WinJS.Binding.processAll` 函数，如下面高亮显示的代码所示：

```
WinJS.Binding.processAll(document.body, pageVM).then(function () {
```



```javascript
//加载之前的状态
FinanceHub.LocalStorageHelper.LoadStocks().then(function (csvData) {
    if (csvData != null && csvData.length > 0) {
        csvData.forEach(showIteration);
    }
    else {
        FinanceHub.Data.Stocks.push(FinanceHub.Command.GetNewStock("MSFT"));
    }

function showIteration(value, index, array) {
    if (value != "") {
        FinanceHub.Data.Stocks.push(new FinanceHub.Model.Stock
           (value[0], value[1], value[2], value[3], value[4], value[5]));
    }
}
}).then(function () {

// 激活 knockout.js
ko.applyBindings(new FinanceHub.ViewModel.AddRemoveStockViewModel());
});
```

![image](img/sq.jpg) **注意** 此时，当你首次编译并运行项目时，应用程序尝试首次加载之前的状态时可能会遇到错误。这可能是当前 WinRT RC 版本的一个缺陷。我找到的解决方案是：首先注释掉你在 `WinJS.Binding.processAll` 函数中刚刚编写的用于在 `default.js` 文件中恢复股票数据的代码；然后编译并运行项目。此时你应该不会遇到任何错误。现在，从调试控制菜单（仅在运行项目时出现）中选择 *挂起并关闭* 选项，这将挂起并随后关闭应用程序。重新访问被注释的代码并取消注释，从此刻起，你应该不会再遇到任何错误。

恭喜！你已经使用 JavaScript 和 HTML5 并遵循 MVVM 设计模式完成了 Windows8 FinanceHub 应用程序的开发！运行项目（如果遇到错误，请遵循上述注意事项），你应该会看到所有已实现的功能都能正常工作，包括添加/删除的股票已保存到本地存储中。然后在应用程序启动时，存储的股票将被检索并分配随机值。

## 总结

这是本书的最后一章。在本章中，你创建了一个基于导航模板的 Windows 8 JavaScript 应用程序项目，并设置了支持基于 MVVM 实现的结构。随后，我们开发了 FinanceHub 应用程序的视图、模型和视图模型，并实现了本书前面章节中使用 XAML 和 C# 实现的所有功能。

本章展示了 Windows 8 应用程序平台的多功能性，它支持包括 JavaScript 和 HTML5 在内的不同开发平台，并且可以遵循诸如 MVVM 等最佳且推荐的设计模式。

不要忘记下载源代码。请访问第 6 章文件夹，查看我们在本章中开发的源代码。本章有一个特殊的源代码结构。你可以在相关文件夹中找到仅包含视图、视图模型和模型实现的代码，以及完整项目的代码。

你已经开始了 Windows 8 应用程序开发的激动人心的旅程，我希望这本书能成功地引导你完成这一旅程。祝你好运。

