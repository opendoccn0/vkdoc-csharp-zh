# 第 5 章：应用生命周期与合约

Windows 对 Metro 应用采用了一种非常具体的生命周期模型。在本章中，我将解释该模型的工作原理，向你展示如何接收和响应大部分生命周期事件，并解释如何管理挂起与运行中应用之间的状态转换。我将演示如何创建和管理异步任务，以及当应用被挂起时如何将它们置于控制之下。最后，我将展示如何支持 Metro `合约`，让你的应用能够无缝融入更广泛的 Windows 8 体验。

## 关于示例 Metro 应用的更多信息

本书的示例应用是一个简单的购物清单管理器，名为 `MetroGrocer`。作为一个独立应用，`MetroGrocer` 相当乏味，但它却是演示最重要 Metro 特性的完美平台。在图 1-1 中，你可以看到本书结束时该应用的外观。

**图 1-1.** 示例应用

这是一本关于编程而非设计的书。`MetroGrocer` 并不美观，我甚至没有实现它的全部功能。它纯粹是演示编码技术的载体。如果你想学习设计，那你拿错了书。但如果你想进行一些重量级的 Metro 编程，那你就来对地方了。

[www.it-ebooks.info](http://www.it-ebooks.info/)

# 第 1 章：入门指南

## 这本书里代码很多吗？

是的。实际上代码非常多，如果不做删节，我无法全部容纳。因此，当我引入新主题或进行大量更改时，我会展示完整的 C# 或 XAML 文件。而当我只做小改动或想强调几行关键的代码或标记时，我会展示代码片段并高亮重要的更改。你可以在摘自第 5 章的清单 1-1 中看到这种形式。

**清单 1-1.** 代码片段

```csharp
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

这些片段让我能在书中塞入更多代码，但也让你在 Visual Studio 中跟随示例操作变得更加困难。如果你确实想跟随示例，最好的方法是从 Apress.com 下载本书的源代码。代码可免费获取，并包含书中每一章的完整 Visual Studio 项目。

## 启动与运行

在本节中，我将为示例应用创建项目，并向你展示 Visual Studio 生成的每个项目元素。我将逐步分解这个过程，以便你能跟随操作。如果你愿意，也可以从 Apress.com 下载现成的项目。

### 创建项目

要创建示例项目，请启动 Visual Studio 并选择 **文件 ➤ 新建项目**。在“新建项目”对话框中，从屏幕左侧的“模板”部分选择 Visual C#，然后从可用的项目模板中选择“空白应用”，如图 1-2 所示。

将项目名称设置为 `MetroGrocer`，然后单击 **确定** 按钮创建项目。Visual Studio 将创建并填充该项目。

**T** ■ **ip** Visual Studio 包含一些用于 C# Metro 应用的基本模板。我不喜欢它们，我认为它们在 XAML 和 C# 代码之间取得了一种奇怪的平衡。因此，我将使用“空白应用”模板，该模板只创建包含 Metro 开发最基本要素的项目。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图 4](img/index-8_1.png)

**图 1-2.** 创建示例项目

图 1-3 显示了 Visual Studio 解决方案资源管理器中展示的新项目内容。在接下来的小节中，我将描述项目中最重要的文件。

**T** ■ **ip** 如果这些文件的用途或内容不是一目了然，不必担心。在构建示例应用的过程中，我会解释你需要知道的一切。在这个阶段，我只是想让你感受一下 Visual Studio Metro 项目是如何组合在一起的，以及哪些是重要的文件。

**T** ■ **ip** Metro 应用使用精简版的 .NET Framework 库。你可以通过双击解决方案资源管理器中“引用”部分的“适用于 Metro 风格应用的 .NET”项来查看哪些命名空间可用。

### 探索 `App.xaml` 文件

`App.xaml` 文件及其代码隐藏文件 `App.xaml.cs` 用于启动 Metro 应用。XAML 文件的主要用途是将 Common 文件夹中的 `StandardStyles.xaml` 关联到应用，如清单 1-2 所示。

**清单 1-2.** `App.xaml` 文件

```xml
<Application
    x:Class="MetroGrocer.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="Common/StandardStyles.xaml"/>
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>
```

稍后我将讨论 `StandardStyles.xaml` 文件，并且在本章后面，我将更新 `App.xaml` 以引用我自己的资源字典。代码隐藏文件要有趣得多，如清单 1-3 所示。

**清单 1-3.** `App.xaml.cs` 文件

```markdown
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
                //TODO: Load state from previously suspended application
            }

            // Create a Frame to act navigation context and navigate to the first page
            var rootFrame = new Frame();
            rootFrame.Navigate(typeof(BlankPage));

            // Place the frame in the current Window and ensure that it is active
            Window.Current.Content = rootFrame;
            Window.Current.Activate();
        }

        void OnSuspending(object sender, SuspendingEventArgs e) {
            //TODO: Save application state and stop any background activity
        }
    }
}
```

Metro 应用有一个非常具体的生命周期模型，该模型通过 `App.xaml.cs` 文件进行传达。理解并接受这个模型至关重要，我将在第 5 章中解释它。目前，你只需要知道：当应用启动时会调用 `OnLaunched` 方法，并且会加载 `BlankPage` 类的一个新实例并将其用作应用的主界面。

**提示** 为简洁起见，我删除了这些文件中的大部分注释，并移除了该类中未使用的命名空间引用。

### 探索 BlankPage.xaml 文件

*页面* 是 Metro 应用的基本构建块。当你使用“空白应用”模板创建项目时，Visual Studio 会创建一个空白页面，并毫不客气地将其命名为 `BlankPage.xaml`。清单 1-4 显示了 `BlankPage.xaml` 文件的内容，其中只包含足够显示……嗯，一个空白页面的 XAML。

**清单 1-4.** `BlankPage.xaml` 文件的内容

```xml
<Page
    x:Class="MetroGrocer.BlankPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    mc:Ignorable="d">
    <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    </Grid>
</Page>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图 5](img/index-9_1.png)

**图 1-3.** 使用“空白应用”模板创建的 Visual Studio 项目的内容
```