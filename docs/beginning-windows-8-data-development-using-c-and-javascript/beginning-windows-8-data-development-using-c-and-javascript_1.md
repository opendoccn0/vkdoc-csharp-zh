# 1. Windows 8 开发简介

摘要

通过 Windows 8，微软对底层平台和用户界面进行了重大变革。这些新特性包括全新的开始屏幕体验、可从单一应用商店购买应用的 Windows 商店，以及一个名为 Windows 运行时（WinRT）的新平台。

通过 Windows 8，微软对底层平台和用户界面进行了重大变革。这些新特性包括全新的开始屏幕体验、可从单一应用商店购买应用的 Windows 商店，以及一个名为 Windows 运行时（WinRT）的新平台。

WinRT 提供了一套全新的 API 和工具，用于创建一种以触控为先、快速流畅的新型应用。这些应用通常被称为 Windows 商店应用。

就本书而言，关于 WinRT 和 Windows 商店应用需要了解的一些关键点包括：

*   Windows 8 应用可在 Windows X86、x64 和 ARM 处理器上运行。
*   Windows 8 应用可以全屏模式运行，也可以停靠在屏幕一侧。
*   WinRT 支持诸如 C、C++、VB.NET 和 C# 等编程语言，以及 HTML5 和 JavaScript。
*   WinRT API 被设计为异步的。运行时间超过 50 毫秒的 API 都被设计为异步执行。
*   WPF/Silverlight 的 XAML UI 模型对开发者开放。
*   为确保稳定性和安全性，Windows 商店应用在沙盒环境中运行。
*   最后，最重要的一点是，在 Windows RT 中无法通过数据提供程序直接连接到数据库服务器。

由于本书主要关注 Windows 8 中的数据访问，本章将概述 Windows 8 应用框架，并简要介绍开发选择、UI 数据控件、MVVM 模式以及其他将在本书各示例中使用的必要概念。在本章的后半部分，我们将编写第一个数据驱动的 Windows 8 应用，该应用将显示《纽约时报》畅销书排行榜。

## Windows 应用框架

在图 1-1 中，我们比较了 Windows 8 现代风格应用框架与桌面应用程序框架，两者共享相同的 Windows 核心操作系统服务。如果查看桌面应用程序部分，JavaScript 和 HTML 用于针对 Internet Explorer，C 和 C++ 用于 Win32 应用，C# 和 Visual Basic 用于 .NET 和 Silverlight。每种技术都有一套独立的 API。但对于 Windows 8 应用，无论我们使用 XAML、C#、C/C++、Visual Basic、HTML/CSS 还是 JavaScript，都只有一套针对 WinRT 的 API。

![A978-1-4302-4993-1_1_Fig1_HTML.jpg](img/A978-1-4302-4993-1_1_Fig1_HTML.jpg)

图 1-1.

Windows 应用框架

## 开发选择

为了开发 Windows 8 应用，我们可以选择图 1-2 中所示的两种开发路径之一。

![A978-1-4302-4993-1_1_Fig2_HTML.jpg](img/A978-1-4302-4993-1_1_Fig2_HTML.jpg)

图 1-2.

开发选择

在 HTML 路径中，我们将能够使用传统的 Web 技术，如 HTML5、CSS 和 JavaScript。对于呈现，我们使用 HTML 标签，如 `div`、`table`、`span` 和 `input`，并使用 CSS 进行样式设计。对于编码，可以使用 JavaScript。除了 HTML 控件之外，适用于 JavaScript 的 Windows 库还提供了一组专为 Windows 商店应用设计的新控件。这个 WinJS 库是我们通往 WinRT 的路径。

如果你是 WPF、Silverlight 或 Windows Phone 开发者，那么使用 XAML 设计 UI 和表示层是理想的选择。在这里，我们将使用 C#、Visual Basic 或 C++ 进行编码。

## 创建《纽约时报》畅销书应用

《纽约时报》畅销书应用是一个简单的 Windows 8 应用，它使用 MVVM 模式来显示《纽约时报》畅销书排行榜。构建此应用是学习使用 Visual Studio 2012、MVVM 框架、数据绑定、数据控件以及其他创建数据驱动的 Windows 8 现代 UI 应用所需必要概念的起点。

### 介绍 MVVM 应用程序框架

模型-视图-视图模型（MVVM）是 WPF/Silverlight/Windows Phone 基于 XAML 的开发中使用最广泛的框架。考虑到 MVVM 是 Windows 8 的核心概念，它支持基于 XAML 的开发，并且在理念上与那些使用 MVVM 作为应用程序框架的技术相似，因此它是一个理想的选择。本章将向你介绍 MVVM 框架。在后续章节中，你将了解一些最常用的 MVVM 框架，如 MVVM Light 和 Prism。

### 什么是 MVVM？

MVVM 模式将用户界面代码分为三个概念部分：模型、视图和视图模型（见图 1-3）。视图模型的概念是新的，它控制视图与应用程序其余部分的交互。

![A978-1-4302-4993-1_1_Fig3_HTML.jpg](img/A978-1-4302-4993-1_1_Fig3_HTML.jpg)

图 1-3.

MVVM 框架的基本关系

*   **模型**代表实际数据或信息，仅包含数据，而不包含操作数据的行为或服务。
*   **视图**通过持有对视图模型的引用来直观地表示视图模型中的数据。
*   **视图模型**通过向视图公开命令、可通知属性和可观察集合，充当视图和模型之间的粘合剂。

### 使用 MVVM 的优势

以下是使用 MVVM 相对于其他模式的一些优势：

*   MVVM 模式是专门为 XAML 应用程序中可用的数据绑定功能而设计的，允许视图成为从业务逻辑过程中抽象出来的简单表示，而业务逻辑过程不应发生在用户界面层。
*   MVVM 模式的另一个主要好处是代码库的可单元测试性。视图和视图模型之间缺乏连接有助于针对视图模型编写单元测试。
*   MVVM 允许开发人员和 UI 设计人员在开发各自的应用部分时更轻松地协作。
*   MVVM 模式被广泛使用，并且有多个成熟的 MVVM 框架，如 Caliburn Micro 和 MVVMLight，它们当然提供了所有基础模板代码，而且还可以添加高级绑定、行为、操作和组合功能。

## 设置开发环境

从 [`http://dev.windows.com`](http://dev.windows.com/) 下载开发者工具。开发者工具包括 Windows 8 软件开发工具包、Visual Studio 和项目模板的混合体。用于 Windows 8 的 Microsoft Visual Studio 是我们的集成开发环境（IDE），用于构建 Windows 8 应用，此版本仅能在 Windows 8 上运行。

或者，也可以使用 Microsoft Visual Studio 2012。完整版具有高级调试工具支持、多单元测试框架和重构支持、代码分析、性能分析，以及连接到 Team Foundation Server 的支持。

注意

无法使用 Windows 7、Windows Vista 或 Windows XP 开发 Windows 8 应用。

Visual Studio 项目模板为构建 HTML 和 XAML 应用程序提供了一个很好的起点。我们创建一个新的 Visual C# Windows 商店空白应用（XAML）项目，并将其命名为 NYTimesBestSeller（见图 1-4）。

![A978-1-4302-4993-1_1_Fig4_HTML.jpg](img/A978-1-4302-4993-1_1_Fig4_HTML.jpg)

图 1-4.

用于 XAML 的 Visual Studio 模板

《纽约时报》畅销书应用在网格视图中显示《纽约时报》虚构类畅销书的详细信息。在我们继续之前，先看一下图 1-5 中的项目结构。

![A978-1-4302-4993-1_1_Fig5_HTML.jpg](img/A978-1-4302-4993-1_1_Fig5_HTML.jpg)

图 1-5.

NYTimesBestSeller 项目结构

在默认的项目结构中，我们通过 Models、Views 和 ViewModel 创建了三个新文件夹。这些文件夹分别用于存放模型、视图和视图模型。同时，我们将 `MainPage.xaml` 移到了 Views 文件夹中。



### 创建模型

现在，我们来创建应用程序的数据模型。这些类在 Model 文件夹中的 C# 文件 `BookSellersModel.cs` 里创建。

`BookSellersModel.cs` 文件实现了两个类：

*   `Book`
*   `BestSellersModel`

如清单 1-1 所示的 `Book` 类，代表了畅销书榜单中一本书的详细信息。这些详细信息包括书名、描述、作者和价格。

清单 1-1. 将 Book 类添加到项目中

`public class Book`

    `{`

        `public string Title { get; set; }`

        `public string Description { get; set; }`

        `public string Author { get; set; }`

        `public string Publisher { get; set; }`

        `public double Price { get; set; }`

    `}`

如清单 1-2 所示的 `BestSellersModel` 类是一个 `Book` 对象的 `ObservableCollection`。该类将《纽约时报》畅销书加载到这个可观察集合类中。

清单 1-2. 用于存储畅销书信息的 BestSeller 类

`public class BestSeller : ObservableCollection<Book>`

    `{`

        `private static BestSeller current = null;`

        `public static BestSeller Current`

        `{`

            `get`

            `{`

                `if (current == null)`

                    `current = new BestSeller();`

                `return current;`

            `}`

        `}`

        `private BestSeller()`

        `{`

            `LoadData();`

        `}`

        `public async void LoadData()`

        `{`

            `//此处编写获取《纽约时报》畅销书的代码`

        `}`

    `}`

`LoadData` 方法会调用《纽约时报》畅销书 API 来获取书籍详细信息（参见清单 1-3）。该 API 返回一个 JSON 对象，将使用位于 `Windows.Data.Json` 命名空间中的 WinRT API 进行解析。

清单 1-3. 使用《纽约时报》API 获取数据的 LoadData 方法

`public async void LoadData()`

        `{`

            `string url = "` `http://api.nytimes.com/svc/books/v2/lists//hardcover-fiction.json?&offset=&sortby=&sortorder=&api-key=76038659ae9258d87cfb6dc8d6f02d35:11:66739421` `";`

            `HttpResponseMessage response = await client.GetAsync(url);`

            `string jsonData = await response.Content.ReadAsStringAsync();`

            `JsonObject jsonObject = JsonObject.Parse(jsonData);`

            `var resultObject = jsonObject.GetObject();`

            `var result = resultObject["results"].GetArray();`

            `foreach (var item in result)`

            `{`

                `JsonObject bookdetails = item.GetObject().GetNamedValue("book_details").GetArray()[0].GetObject();`

                `Book book = new Book();`

                `book.Title = bookdetails.GetNamedString("title");`

                `book.Description = bookdetails.GetNamedString("description");`

                `book.Author = bookdetails.GetNamedString("author");`

                `book.Price = bookdetails.GetNamedNumber("price");`

                `book.Publisher = bookdetails.GetNamedString("publisher");`

                `Add(book);`

            `}`

        `}`

我们使用了 .NET 4.5 引入的 `await` 和 `async` 关键字来异步处理网络请求，以避免 GUI 锁定和冻结。这里，`async` 关键字将方法标记为包含异步组件，而 `await` 关键字则触发一个异步进程，并在其完成且不阻塞主线程时恢复执行。在本书中，我们会大量使用 `await` 和 `async`，因为整个 WinRT 框架都是围绕性能构建的，在 WinRT 中，任何可能耗时超过 50 毫秒的任务都被定义为异步执行。应用程序的响应性是 Windows 8 应用认证的最低要求之一。

### 创建 ViewModel

ViewModel 旨在列出畅销书，我们使用 `FictionBestSellers` 属性来保存该列表（参见清单 1-4）。这里我们创建了 Model 的实例。除此之外，ViewModel 还可以通过实现 `ICommand` 来公开各种命令。

清单 1-4. 作为视图 MainPage.xaml 的 DataContext 的 MainViewModel

`public class MainViewModel`

    `{`

        `public MainViewModel()`

        `{`

        `}`

        `public BestSeller FictionBestSellers`

        `{`

            `get`

            `{`

                `return BestSeller.Current;`

            `}`

        `}`

    `}`

命令对象派生自 `ICommand` 接口，该接口有两个重要方法：`CanExecute` 方法控制绑定到此命令的相应控件是启用还是禁用，`Execute` 方法则指定单击控件时要执行的操作。我们将在本书后面看到命令对象的使用。

### 创建视图

现在 Model 和 ViewModel 已经就绪，让我们专注于视图。我们使用默认页面 `MainPage.xaml`。这里我们将页面从根目录移动到 Views 文件夹，以便拥有一个易于管理的项目结构。页面模板带有一个 `Grid`，其中添加了 `TextBlock` 来展示应用程序标题，以及 `GridView` 来显示数据（参见清单 1-5）。

清单 1-5. 在 XAML 中定义的 MainPage.xaml 视图

`<Grid Background="{StaticResource ApplicationPageBackgroundThemeBrush}">`

       `<Grid.RowDefinitions>`

               `<RowDefinition Height="9*"/>`

               `<RowDefinition Height="55*"/>`

       `</Grid.RowDefinitions>`

       `<TextBlock`

               `TextWrapping="Wrap"`

               `Text="New York Times Best Sellers"`

               `Margin="60,20,0,20"`

               `FontSize="64"/>`

        `<GridView Grid.Row="1"`

               `Margin="60,0,0,0"`

               `ItemsSource="{Binding FictionBestSellers}"`

               `ItemTemplate="{StaticResource BookDataTemplate}"/>`

    `</Grid>`

Visual Studio 会在 `app.xaml.cs` 的 `OnLaunched` 事件中为我们生成代码，以便将 `MainPage.xaml` 用作应用程序的启动页面（参见清单 1-6）。

清单 1-6. 配置应用程序的启动页面

`protected override void OnLaunched(LaunchActivatedEventArgs args)`

        `{`

            `Frame rootFrame = Window.Current.Content as Frame;`

            `if (rootFrame == null)`

            `{`

                `/* 创建一个 Frame 作为导航上下文并导航到第一个页面 */`

                `rootFrame = new Frame();`

                `if (args.PreviousExecutionState == ApplicationExecutionState.Terminated)`

                `{`

                    `//TODO: 从之前挂起的应用程序加载状态`

                `}`

                `// 将 Frame 放入当前 Window 中`

                `Window.Current.Content = rootFrame;`

            `}`

            `if (rootFrame.Content == null)`

            `{`

                `// 当导航堆栈未恢复时，导航到第一个页面，`

                `// 通过传递所需信息作为导航参数来配置新页面`

                `if (!rootFrame.Navigate(typeof(MainPage), args.Arguments))`

                `{`

                    `throw new Exception("无法创建初始页面");`

                `}`

            `}`

            `// 确保当前窗口处于活动状态`

            `Window.Current.Activate();`

        `}`

下一步是创建视图和 ViewModel 之间的连接，这通过在视图的构造函数中创建 ViewModel 的实例并将其设置为页面的数据上下文来完成（参见清单 1-7）。

清单 1-7. 连接视图和 ViewModel

`public MainPage()`

        `{`

            `this.InitializeComponent();`

            `MainViewModel vm = new MainViewModel();`

            `this.DataContext = vm;`

        `}`



### Windows 8 数据绑定

数据绑定是整合应用程序时非常有用的工具，而 WinRT 高度依赖数据绑定的使用。WPF、Silverlight 或 Windows Phone 开发者大多熟悉数据绑定，但对于刚接触此概念的人来说，我们将在《纽约时报》畅销书排行榜应用中展示一个数据绑定的示例。

数据绑定由目标和源组成。目标通常是控件的属性，而源通常是数据对象的属性。在清单 1-5 中，我们将源 `BestSeller` 集合绑定到目标控件的 `ItemsSource` 属性。同样，在清单 1-8 中，我们将 `Book` 类的 `Title` 属性绑定到控件的 `Text` 属性。

在进一步讨论之前，让我们先看看应用首次运行时的界面。

如果我们仔细查看清单 1-5，会发现 ViewModel 的 `FictionBestSellers` 属性被绑定到了 `GridView`。`GridView` 和 `ListView` 是 WinRT 中两个专为触摸输入设计的强大数据控件。这两个控件都派生自 `ListViewBase`，除了 `ListView` 用于垂直滚动、`GridView` 用于水平滚动之外，它们没有添加任何额外的属性、方法或事件。

通过观察应用，你会注意到书名、作者和描述都格式良好。要实现这一点，`GridView` 需要知道如何显示列表中的每个对象、需要显示对象的哪些属性以及它们的外观。我们通常使用 `DataTemplate` 来完成这项工作。这里我们创建了一个名为 `BookDataTemplate` 的 `DataTemplate`，并将其分配给 `GridView` 的 `ItemTemplate` 属性，如清单 1-5 所示。`ItemTemplate` 用于获取或设置每个项的模板，而 `DataTemplate` 则自定义数据的外观。在此例中，我们使用 `Border`、`StackPanel` 以及三个 `TextBlock` 实例创建了一个布局，并将这些 `TextBlock` 绑定到 `Book` 对象的不同属性，如 `Title`、`Author` 和 `Description`（参见清单 1-8）。结果如图 1-6 所示。

**清单 1-8.** BookDataTemplate 定义在 MainPage.xaml 中

`<DataTemplate x:Key="BookDataTemplate">`

    `<Grid`

        `HorizontalAlignment="Left"`

        `Width="250"`

        `Height="150">`

        `<Border`

            `Background="{StaticResource ListViewItemPlaceholderBackgroundThemeBrush}">`

            `<TextBlock`

                `Text="{Binding Description}"`

                `Foreground="{StaticResource ListViewItemOverlayForegroundThemeBrush}"`

                `Style="{StaticResource TitleTextStyle}"`

                `FontWeight="Normal"`

                `FontSize="13.333"`

                `Margin="10,0"/>`

        `</Border>`

        `<StackPanel`

            `VerticalAlignment="Bottom"`

            `Background="{StaticResource ListViewItemOverlayBackgroundThemeBrush}">`

            `<TextBlock`

                `Text="{Binding Title}"`

                `Foreground="{StaticResource ListViewItemOverlayForegroundThemeBrush}"`

                `Style="{StaticResource TitleTextStyle}"`

                `Height="20"`

                `Margin="15,0,15,0"/>`

            `<TextBlock`

                `Text="{Binding Author}"`

                `Foreground="{StaticResource ListViewItemOverlaySecondaryForegroundThemeBrush}"`

                `Style="{StaticResource CaptionTextStyle}"`

                `TextWrapping="NoWrap"`

                `Margin="15,0,15,5"/>`

        `</StackPanel>`

    `</Grid>`

`</DataTemplate>`

![A978-1-4302-4993-1_1_Fig6_HTML.jpg](img/A978-1-4302-4993-1_1_Fig6_HTML.jpg)

**图 1-6.**  
显示《纽约时报》畅销书排行榜的 Windows 8 应用

## 结论

本章通过构建我们的第一个 Windows 8 应用，介绍了 Windows 8 应用开发以及构建基于 XAML 的数据驱动型 Windows 8 应用所需的各种概念。如你所见，这仅仅是对相关概念和框架的简要介绍。当你希望超越 Windows 8 开发的基础知识时，还有许多更高级的场景可供探索，其中包括用户更新数据、双向绑定、值转换器，以及诸如页面间数据传递、对话框 UI 等高级 MVVM 技术。在下一章中，我们将运用本章学到的 MVVM 模式和数据绑定，使用 JavaScript 模式、MVVM 和 KnockoutJS 来构建一个基于 HTML5 和 JavaScript 的 Windows 8 应用。

