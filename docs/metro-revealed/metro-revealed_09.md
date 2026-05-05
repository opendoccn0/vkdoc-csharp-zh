# 清单

确保应用能够接收生命周期事件。处理 `Application` 类中定义的 `Suspending` 和 `Resuming` 事件。

确保应用挂起时后台任务能被干净地终止。请求延迟（deferral），并利用由此获得的五秒宽限期为挂起做准备。

实现约定（contract）。在代码中添加功能实现，并重写 `Application` 方法，以便在约定被调用时接收生命周期事件。

**警告**

- 如果你正跟随示例并使用从 Apress.com 下载的源代码，则需要*卸载*前一章的 Metro 示例应用。右键单击模拟器中“开始”菜单上的 `MetroGrocer` 磁贴，然后选择 `Uninstall`。如果运行的应用已从不同的项目路径安装过，Visual Studio 会报错。随着章节推进，你必须执行卸载操作。

### 处理 Metro 应用程序生命周期

在第 1 章中，我展示了 Visual Studio 放入 `App.xaml.cs` 文件中的骨架代码，这些代码帮助我快速启动示例项目。这段代码处理 Metro 应用程序*生命周期事件*，确保我能对操作系统发送的信号做出恰当响应。Metro 应用的生命周期包含三个关键阶段。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 5 章 ■ 应用生命周期与约定

第一阶段是*激活*，在应用程序启动时发生。Metro 运行时会加载并处理你的内容，并在一切就绪时发出信号。例如，正是在激活阶段，我为示例应用生成了动态内容。

用户通常不会显式关闭 Metro 应用；他们只是切换到另一个应用，让 Windows 自行处理后续事宜。这就是 Metro UI 上没有关闭按钮或菜单栏的原因。不再需要的 Metro 应用会进入第二阶段，即*挂起*状态。挂起期间，应用代码不会执行，也无法与用户交互。

如果用户切回一个已挂起的应用，就会进入第三阶段：应用被*恢复*。应用重新显示给用户，并恢复代码执行。挂起的应用并不总是被恢复；例如，如果设备内存不足，Windows 可能会直接终止某个挂起的应用。

#### 修正 Visual Studio 事件代码

遗憾的是，Visual Studio 添加到项目中的用于处理生命周期事件的代码并不能正常工作。

它能很愉快地处理激活和挂起，但无法在应用恢复时通知应用程序。好在解决方法非常简单，你可以参见清单 5-1 中对 `App.xaml.cs` 所做的更改。

***清单 5-1.*** 处理生命周期通知事件

```csharp
using MetroGrocer.Data;
using Windows.ApplicationModel;
using Windows.ApplicationModel.Activation;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;

namespace MetroGrocer {
    sealed partial class App : Application {
        private ViewModel viewModel;

        public App() {
            this.InitializeComponent();
            viewModel = new ViewModel();
            // *…为简洁起见，测试数据已移除…*
            this.Suspending += OnSuspending;
            this.Resuming += OnResuming;
        }

        protected override void OnLaunched(LaunchActivatedEventArgs args) {
            // 创建一个 Frame 作为导航上下文，并导航到第一个页面
            var rootFrame = new Frame();
            rootFrame.Navigate(typeof(Pages.MainPage), viewModel);

            // 将 Frame 放入当前 Window 并确保其激活
            Window.Current.Content = rootFrame;
            Window.Current.Activate();
        }

        private void OnResuming(object sender, object e) {
            viewModel.GroceryList[1].Name = "Resume";
        }

        void OnSuspending(object sender, SuspendingEventArgs e) {
            viewModel.GroceryList[0].Name = "Suspend";
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 25](img/index-75_1.png)

第 5 章 ■ 应用生命周期与约定

你注意到的第一个变化是，我已将视图模型从 `MainPage` 类移到了这里。

我一直在逐步移动视图模型，以展示它在 Metro 应用中的核心作用。在本节中，我将用它来绕过调试器的一个限制；但稍后在本章演示 Metro *约定*时，你会看到有些活动没有视图模型是无法执行的，而视图模型对象的自然位置就在应用的正中心。

**提示** 我已对 `MainPage` 类做了相应的更新；具体更改请参阅源代码下载。这些更改遵循了之前章节中使用的相同模式。我还注释掉了更新应用磁贴的语句，以便在模拟器中测试生命周期事件。

第二个变化是我直接注册了 `Suspending` 和 `Resuming` 事件；Visual Studio 在创建类时已经包含了 `Suspending` 事件的处理程序，但我必须添加 `Resuming` 处理程序才能收到事件通知。我还移除了 `OnLaunched` 方法中尝试（但失败）判断应用何时被恢复的代码。

我的 Metro 应用目前没有执行任何会受到应用挂起和恢复影响的任务，但我希望向你展示如何测试这些事件。为此，我通过更改视图模型中 `GroceryList` 集合里前两项的 `Name` 属性来响应 `Suspending` 和 `Resuming` 事件，以标记这些事件已被接收。

#### 模拟生命周期事件

模拟生命周期事件最简单的方法是使用 Visual Studio。当你用调试器启动应用时，Visual Studio 会在工具栏上添加几个按钮，允许你向应用发送生命周期事件。没有与这些按钮对应的菜单项；我在图 5-1 中高亮显示了它们，因为在单色调的 Visual Studio 界面中它们很难被注意到。

如果你按下按钮挂起然后恢复应用，就会看到视图模型数据的变化，如图 5-2 所示。（只有在你恢复应用后才能看到变化；应用一旦被挂起，就不会处理任何 UI 更新。）

***图 5-1.** Visual Studio 中用于向应用发送生命周期事件的按钮*

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 26](img/index-76_1.png)

第 5 章 ■ 应用生命周期与约定

***图 5-2.** 指示生命周期事件已被接收*

#### 测试生命周期事件

模拟生命周期事件的问题在于，结果与事件自然发生时并不完全相同。为了自然触发事件，你需要在不带调试器的情况下启动应用，这就是为什么通过视图模型来标记事件已被接收如此有用。制造出发送这些事件的环境需要一些具体的操作，下面我将逐步描述。

##### 激活应用程序

要触发激活事件，请从 Visual Studio 的 `Debug` 菜单中选择 `Start Without Debugging` 来启动应用程序。你也可以从“开始”菜单启动应用（无论是在模拟器中还是本地机器上）；关键点在于不要使用调试器启动应用。

##### 挂起应用程序

挂起应用程序最简单的方法是按下 `Win+D` 切换到桌面。打开任务管理器，右键单击你的 Metro 应用项，从弹出菜单中选择 `Go to Details`。任务管理器将切换到“详细信息”选项卡，并选中负责运行应用的 `WWAHost.exe` 进程。几秒钟后，“状态”列中显示的值会从 `Running` 变为 `Suspended`，这表明 Windows 已挂起该应用。应用将收到 `Suspending` 事件（但要等到应用恢复后才能看到相应迹象）。

##### 恢复应用程序


以下是根据要求翻译的中文内容：


#### 切换回应用程序

切换回应用程序会使其恢复运行。你会看到视图模型中的项目显示事件已被接收。

恢复后的应用程序状态与挂起时完全相同。你的布局、数据、事件处理程序以及其他所有内容都将保持原样。

应用程序可能已被挂起很长时间，尤其是当设备进入低功耗状态（如休眠）时。你正在通信的任何服务器都会关闭网络连接（因此应该在收到 `Suspending` 事件时显式关闭它们），并且在应用程序恢复时需要重新打开。同时，你可能还需要刷新已过时的数据，这包括位置数据，因为设备可能在应用挂起期间移动了。

**提示：** Windows 允许用户通过按 `Alt+F4` 来终止 Metro 应用。我不确定这一特性是否会保留到 Windows 8 的最终版本，但你可能需要为你的应用考虑这一点。Windows 不会提供有用的警告事件让你有机会整理数据和操作，而是直接终止应用程序进程。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 应用生命周期与合约

### 添加后台活动

既然我已经确认应用可以获取并响应 `Resuming` 和 `Suspending` 事件，就可以添加一些需要周期性后台任务的功能了。在这个示例中，我将使用地理位置服务来报告当前设备位置。首先，我在 `Data` 项目文件夹中创建了一个名为 `Location.cs` 的新类文件。该文件的内容如清单 5-2 所示。

**清单 5-2. Location.cs 文件**

```csharp
using System;
using System.Net.Http;
using System.Threading.Tasks;
using Windows.Data.Json;
using Windows.Devices.Geolocation;

namespace MetroGrocer.Data {
    class Location {
        public static async Task<string> TrackLocation() {
            Geolocator geoloc = new Geolocator();
            Geoposition position = await geoloc.GetGeopositionAsync();
            HttpClient httpClient = new HttpClient();
            httpClient.BaseAddress = new Uri("http://nominatim.openstreetmap.org");
            HttpResponseMessage httpResult = await httpClient.GetAsync(
                String.Format("reverse?format=json&lat={0}&lon={1}",
                position.Coordinate.Latitude, position.Coordinate.Longitude));
            JsonObject jsonObject = JsonObject
                .Parse(await httpResult.Content.ReadAsStringAsync());
            return jsonObject.GetNamedObject("address")
                .GetNamedString("road") + DateTime.Now.ToString("' ('HH:mm:ss')'");
        }
    }
}
```

这个类使用 Windows 8 的地理位置功能获取设备位置。该功能通过 `Windows.Devices.Geolocation` 命名空间中的 `Geolocator` 类公开，`GetGeopositionAsync` 方法会获取位置的一个快照（与之相对的是通过事件提供位置更新，这是 `Geolocator` 类支持的另一种方法）。

**注意**

新的 C# `await` 关键字表示我已进入并行/异步编程领域。这是一个高级示例，使用任务并行库（TPL）来创建和管理后台任务。在这本简短的书里，我不会深入讨论 TPL 和 .NET 并行编程的细节。如果你需要更多信息，建议参考我的《Pro .NET 4 Parallel Programming in C#》一书，其中提供了完整细节。`await` 关键字是 C# 4.5 中新增的，意思是“等待此异步任务完成”。

获取设备位置后，我会向一个反向地理编码服务发出 HTTP 请求，从而将地理定位服务返回的纬度和经度信息转换为街道地址。地理编码服务返回一个 JSON 字符串，我将其解析为 C# 对象，以便读取街道信息。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 应用生命周期与合约

`TrackLocation` 方法返回一个字符串，其中包含设备所在街道的名称和指示位置更新时间的时间戳。

**提示：** 我使用 OpenStreetMap 地理编码服务是因为它不需要唯一的账户令牌。这样你就可以直接运行示例，而无需创建 Google Maps 或 Bing Maps 账户。

#### 扩展视图模型

我将扩展视图模型，使其能够跟踪 `TrackLocation` 方法生成的位置数据，这样就可以使用数据绑定将数据显示给用户。清单 5-3 显示了我对 `ViewModel` 类所做的添加。

**清单 5-3. 更新视图模型以捕获位置数据**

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
        private string location;

        public ViewModel() {
            groceryList = new ObservableCollection<GroceryItem>();
            storeList = new List<string>();
            selectedItemIndex = -1;
            homeZipCode = "NY 10118";
            location = "Unknown";
        }

        public string Location {
            get { return location; }
            set { location = value; NotifyPropertyChanged("Location"); }
        }

        // *……为简洁起见，省略了其他属性……*

        public event PropertyChangedEventHandler PropertyChanged;

        private void NotifyPropertyChanged(string propName) {
            if (PropertyChanged != null) {
                PropertyChanged(this, new PropertyChangedEventArgs(propName));
            }
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 应用生命周期与合约

#### 显示位置数据

我更新了 `MainPage.xaml` 文件，添加了用于向用户显示位置数据的控件。数据绑定确保使用来自视图模型的当前信息，这意味着无需更改代码隐藏文件。清单 5-4 显示了新增的控件。

**清单 5-4. 在 XAML 文件中添加控件以显示位置数据**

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
    <Grid Background="{StaticResource AppBackgroundColor}">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
        </Grid.RowDefinitions>
        <StackPanel Orientation="Horizontal" HorizontalAlignment="Center" >
            <TextBlock FontSize="30" Text="Your location is:" Margin="0,0,10,0" />
            <TextBlock FontSize="30" Text="{Binding Path=Location}" />
        </StackPanel>
        <Frame x:Name="MainFrame" Grid.Row="1"/>
    </Grid>
</Page>
```

#### 声明应用功能

应用必须在其清单中声明需要访问位置服务。在运行更新后的应用之前，请打开 `package.appxmanifest`，切换到 **功能** 选项卡，确保 `Location` 功能已勾选，然后保存文件。你的应用还需要 `Internet (Client)` 功能，但 Visual Studio 创建项目时默认会声明此项。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 应用生命周期与合约

#### 控制后台任务

有了所有这些基础代码，我现在可以着手管理后台任务，并将其与 Metro 生命周期事件集成——毕竟这才是本示例的重点。清单 5-5 显示了我对 `App.xaml.cs` 文件所做的更改。

**注意**



再次强调，这是一个高级示例。如果你不熟悉用于并行编程的.NET 模型，请跳到下一节，我将在那里演示如何在 Metro 应用中实现 Windows 协定。

***清单 5-5.*** 更新 Background Task 的 App.xaml.cs 文件

```
using System.Threading;
using System.Threading.Tasks;
using MetroGrocer.Data;
using Windows.ApplicationModel;
using Windows.ApplicationModel.Activation;
using Windows.UI.Core;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;

namespace MetroGrocer {
    sealed partial class App : Application {
        private ViewModel viewModel;
        private Task locationTask;
        private CancellationTokenSource locationTokenSource;
        private Frame rootFrame;

        public App() {
            this.InitializeComponent();
            viewModel = new ViewModel();
            // *…test data removed for brevity…*
            this.Suspending += OnSuspending;
            this.Resuming += OnResuming;
            StartLocationTracking();
        }

        protected override void OnLaunched(LaunchActivatedEventArgs args) {
            // Create a Frame to act navigation context and navigate to the first page rootFrame = new Frame();
            rootFrame.Navigate(typeof(Pages.MainPage), viewModel);
            // Place the frame in the current Window and ensure that it is active
            Window.Current.Content = rootFrame;
            Window.Current.Activate();
        }

        private void OnResuming(object sender, object e) {
            viewModel.Location = "Unknown";
            [www.it-ebooks.info](http://www.it-ebooks.info/)
            CHAPTER 5 ■ APP LIfE CYCLE And ConTRACTS
            StartLocationTracking();
        }

        void OnSuspending(object sender, SuspendingEventArgs e) {
            StopLocationTracking();
            SuspendingDeferral deferral = e.SuspendingOperation.GetDeferral();
            locationTask.Wait();
            deferral.Complete();
        }

        private void StartLocationTracking() {
            locationTokenSource = new CancellationTokenSource();
            CancellationToken token = locationTokenSource.Token;
            locationTask = new Task(async () => {
                while (!token.IsCancellationRequested) {
                    string locationMsg = await Location.TrackLocation();
                    rootFrame.Dispatcher.Invoke(CoreDispatcherPriority.Normal,
                        (sender, context) => {
                            viewModel.Location = locationMsg;
                        }, this, locationMsg);
                    token.WaitHandle.WaitOne(5000);
                }
            });
            locationTask.Start();
        }

        private void StopLocationTracking() {
            locationTokenSource.Cancel();
        }
    }
}
```

对这个类的修改代表了两种不同的活动。第一种是作为后台任务追踪用户的位置；这一修改包含在`StartLocationTracking`和`StopLocationTracking`方法中。

我希望你将这两个方法视为黑盒，因为我无法深入探讨我所依赖的 TPL（任务并行库）概念和特性；重要的是，`StartLocationTracking`方法启动一个后台活动，每五秒报告一次位置，而`StopLocationTracking`方法则取消该任务。

我*真正*想讨论的是如何将这个后台任务与生命周期事件集成。

响应应用程序启动或`Resuming`事件很简单；我只需调用`StartLocationTracking`方法。

对于`Suspending`事件，我希望确保在应用程序挂起之前后台任务已经完成。如果不采取这一步，那么在应用程序恢复时，我可能会显示过时的数据，或者因尝试读取一个在我应用程序挂起期间已被服务器关闭的网络请求而导致错误。

为了解决这个问题，`SuspendingEventArgs.SuspendingOperation.GetDeferral`方法告诉 Windows 运行时，我还没准备好让应用程序挂起，还需要一点时间。这给了我一个短暂的时间窗口来等待任务完成。`GetDeferral`方法返回一个`SuspendingDeferral`对象，当我准备好让应用程序挂起时，我会调用它的`Complete`方法。

请求延迟会多给五秒钟来准备挂起。这听起来可能不多，但考虑到 Windows 可能面临很大的压力来让出你的应用程序以释放系统资源，这已经相当慷慨了。

[www.it-ebooks.info](http://www.it-ebooks.info/)


![Image 27](img/index-82_1.png)

## 第 5 章 ■ 应用生命周期与协定

■ **注意** 在消费者预览版中，Windows 会终止未在五秒宽限期内调用`deferral`对象上的`Complete`方法的 Metro 应用。我猜想最终发布版之前这一行为会有所改变，但值得密切关注。

#### 调度 UI 更新

清单 5-5 中另一个值得注意的方面是：

…

```
rootFrame.Dispatcher.Invoke(CoreDispatcherPriority.Normal,
(sender, context) => {
    viewModel.Location = locationMsg;
}, this, locationMsg);
```

…

Metro 只允许从指定线程更新 UI 控件；该线程是用于实例化我的应用程序的线程。如果我从后台任务更新视图模型，则更新所引发的事件最终会导致错误的线程试图更新数据绑定并向用户显示位置。这将引发一个异常，并报告类似下面的详细消息：

应用程序调用了为另一个线程封送处理的接口

我需要确保使用 `Dispatcher` 将更新推送到正确的线程。然而，我的 `App` 类所派生的 `Application` 类中没有可用的 `Dispatcher`。为了解决这个问题，我使用了在类构造函数中创建的 `Frame` 控件中的 `Dispatcher`，这就是为什么我将 `rootFrame` 从局部变量改为实例变量。

#### 测试后台任务

剩下的工作就是测试后台任务是否与生命周期事件正确交互。最简单的方法是使用模拟器，它支持模拟位置数据。

首先在模拟器中定义一个位置（模拟器窗口右侧的按钮之一会打开“设置位置”对话框，你可以在其中输入位置）。

指定位置后，启动应用程序，注意不要使用调试器。几秒钟后，你会看到位置信息显示在应用程序窗口的顶部，如图 5-3 所示。

***图 5-3.*** 向用户显示位置信息*

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 应用生命周期与协定

**T**

■ **ip** 在这个例子中，我使用了帝国大厦的坐标。如果你想做同样的事，请使用“设置位置”对话框指定 `latitude` 值为 40.748，`longitude` 值为 -73.98。

切换到桌面并使用任务管理器监视应用程序，直到它被挂起。在应用程序挂起期间，使用模拟器的“设置位置”对话框更改位置。

恢复示例应用程序。`Resuming` 事件会重新启动后台任务，确保显示最新数据。

**T**

■ **ip** 你可能需要授予模拟器和应用程序访问位置数据的权限。有一个自动化过程会检查所需设置，并提示你对系统配置进行必要的更改。

### 实现协定

挂起和恢复并不是唯一的生命周期事件。还有其他事件，它们被 Windows 用作*协定*系统的一部分，使你的应用能够与操作系统的其余部分更紧密地集成。在本节中，我将演示*搜索*协定，它告诉 Windows 我的 Metro 应用愿意并且能够使用平台范围的搜索功能。

### 声明对协定的支持

实现协定的第一步是更新清单。打开 `package.appxmanifest` 文件并切换到“声明”选项卡。如果打开“可用声明”菜单，你会看到可以声明支持的协定列表。选择“搜索”并单击“添加”按钮。搜索协定将出现在“支持的声明”列表中。忽略协定的属性；这些属性允许你将搜索协定下的义务委托给另一个应用，我不会这样做。

#### 实现搜索功能

## 搜索协定的目的是将操作系统搜索系统与应用程序内的某种搜索功能连接起来。在我的示例应用中，我将通过遍历购物清单中的条目并选择第一个包含用户搜索字符串的条目来处理搜索请求。

这并非最复杂的搜索实现，但它能让我专注于协定本身，而不会因为编写大量处理搜索的新代码而陷入困境。我在 `ViewModel` 类中添加了一个名为 `SearchAndSelect` 的方法，如列表 5-6 所示。

**列表 5-6. 向视图模型添加搜索支持**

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
private string location;

public ViewModel() {
groceryList = new ObservableCollection<GroceryItem>();
storeList = new List<string>();
selectedItemIndex = -1;
homeZipCode = "NY 10118";
location = "Unknown";
}

public void SearchAndSelect(string searchTerm) {
int selIndex = -1;
for (int i = 0; i < GroceryList.Count; i++) {
if (GroceryList[i].Name.ToLower().Contains(searchTerm.ToLower())) {
selIndex = i;
break;
}
}
SelectedItemIndex = selIndex;
}

// *…为简洁起见省略了属性…*

public event PropertyChangedEventHandler PropertyChanged;

private void NotifyPropertyChanged(string propName) {
if (PropertyChanged != null) {
PropertyChanged(this, new PropertyChangedEventArgs(propName));
}
}

}
}
```

该方法将接收用户搜索的字符串。它会遍历购物清单中的条目，并将选中项设置为找到的第一个匹配条目，如果没有匹配项则设为 `-1`。由于 `SelectedItemIndex` 属性是可观察的，搜索某个条目会将其选中并在应用布局中显示其详细信息。

我希望 `ListPage` 中的 `ListView` 控件能够选中匹配的条目，因此我对 `ListPage.xaml.cs` 代码隐藏类做了一个小修改，如列表 5-7 所示。

**列表 5-7. 确保正确显示选中项**

```csharp
…
protected override void OnNavigatedTo(NavigationEventArgs e) {
viewModel = (ViewModel)e.Parameter;
ItemDetailFrame.Navigate(typeof(NoItemSelected));
viewModel.PropertyChanged += (sender, args) => {
if (args.PropertyName == "SelectedItemIndex") {
groceryList.SelectedIndex = viewModel.SelectedItemIndex;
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
…
```

#### 响应搜索生命周期事件

`Application` 类通过为每个协定提供可重写的方法，使实现协定变得非常容易。列表 5-8 展示了 `OnSearchActivated` 方法的实现，当用户使用搜索功能定向到我的应用时会调用该方法。

**列表 5-8. 响应搜索**

```csharp
using System.Threading;
using System.Threading.Tasks;
using MetroGrocer.Data;
using Windows.ApplicationModel;
using Windows.ApplicationModel.Activation;
using Windows.UI.Core;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;

namespace MetroGrocer {
sealed partial class App : Application {
private ViewModel viewModel;
private Task locationTask;
private CancellationTokenSource locationTokenSource;
private Frame rootFrame;

public App() {
this.InitializeComponent();
viewModel = new ViewModel();
// *…为简洁起见省略了测试数据…*
this.Suspending += OnSuspending;
this.Resuming += OnResuming;
StartLocationTracking();
}

protected override void OnLaunched(LaunchActivatedEventArgs args) {
```

```csharp
// Create a Frame to act navigation context and navigate to the first page rootFrame = new Frame();

rootFrame.Navigate(typeof(Pages.MainPage), viewModel);

// Place the frame in the current Window and ensure that it is active

Window.Current.Content = rootFrame;

Window.Current.Activate();

}

protected override void OnSearchActivated(SearchActivatedEventArgs args) {

viewModel.SearchAndSelect(args.QueryText);

}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 28](img/index-86_1.png)

## 第 5 章 ■ 应用生命周期与合约

```csharp
//…other methods removed for brevity

}
```

这就是满足搜索合约义务所需的全部工作；通过重写 `OnSearchActivated` 方法，我让 Windows 能够代表用户搜索我的应用。

#### 测试搜索合约

要测试该合约，请启动示例应用。无论是否使用调试器启动都无关紧要。

调出超级按钮栏并选择搜索图标。示例应用将被自动选为搜索目标。要开始搜索，只需开始键入。

当您单击文本框右侧的搜索按钮时，Windows 将调用搜索合约并将查询字符串传递给示例应用。您需要搜索能够匹配的内容，因此键入 `hot`（这样您的搜索就能匹配食品杂货清单中的热狗项），然后单击按钮。您将看到类似于图 5-4 的内容。

***图 5-4. 通过合约搜索应用***

我非常喜欢合约这种方式。这是搜索合约的一个非常简单的实现，但您可以看到仅用几行代码就能轻松集成到 Windows 中。您可以远超我在此所做的，并完全自定义应用处理和响应搜索的方式。

### 总结

在本章中，我向您展示了如何使用生命周期事件来响应 Windows 管理 Metro 应用的方式。我描述了关键事件，并展示了如何响应它们以确保您的应用正确接收和处理这些事件。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 应用生命周期与合约

当应用被挂起时，必须特别小心地干净地结束后台任务，我向您展示了如何通过请求挂起延迟来控制这一过程，从而多争取几秒钟时间，以最大程度地降低应用恢复时出现潜在错误或过期数据的风险。

最后，我向您展示了生命周期事件如何让您履行将 Metro 应用绑定到更广泛的 Windows 平台的合约，以及满足这些合约所规定义务是多么容易。我展示了搜索合约，但还有其他几个合约，我建议您花时间充分探索它们。

您实现的合约越多，您的应用与 Windows 其余部分以及其他集成的 Metro 应用的集成度就越高。

在本书中，我旨在向您展示能够快速启动 Metro 应用开发的核心系统功能。

我向您展示了如何使用数据绑定，如何使用主要的结构控件，如何处理贴靠和填充布局，如何自定义应用的磁贴，以及在本章中如何控制应用程序生命周期。以这些技能为基础，您将能够创建丰富且有表现力的 Metro 应用，并在 Windows 8 最终版本发布时抢占先机。

祝您在 Metro 开发项目中一切顺利。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 索引

n **A**

轻触关闭样式, 48

`ViewModel` 对象, 48

应用栏 (AppBar), 35

XAML 声明, 48

外观, 36

主布局 XAML, 44–45

按钮控件, 39–40

弹出窗口控件, 41

按钮与约定, 38

## 索引

`positioning`, 42–43

`custom AppBar button styles`, 39

`showing and hiding`, 43–44

定义, 36

`Width and Height attributes`, 42

`predefined Button styles`, 38

`Show` method, 45

`XAML file declara`tion, 36–37

`user controls`, 41–42

`code-behind files`, 42

n `B`

`HomeZipCodeFlyout` 文件, 41

`Badges`, 67

`adding support`, 68

n `L`

`batch/tile configurations`, 69–70

`Layouts`, 53

`numeric and glyph template`, 69

`changes in XAML`, 57–59

`DetailPage.xaml` 文件, 54

n `C`

`DetailView Code-Behind class`, 55–56

`HandleViewStateChange` method, 56

`Contracts`, 71, 81

`snapped and fille`d, 54–55

`declare support`, 81

`TryUnsnap` method, 59–60

`OnSearchActivated` method, 83–84

`VisualState elements`, 58

`search feature`, 81–83

`Life cycle events`, 71

`testing`, 84

`activate`, 72, 74

`App capabilities`, 77

n `D, E`

`background task`, 78

`App.xaml.cs` 文件, 78–79

`Data binding`, 17. *参见* `View model`

`GetDeferral` method, 79

`DataContext` property, 22

`StartLocationTracking` 和

`data template`, 24

`StopLocationTracking` 方法, 79

`Metro UI controls`, 19, 22

`testing`, 80–81

`PropertyChanged` event, 32

`UI update`, 80

`geolocation service`, 75

n `F, G, H, I, J, K`

`display location data`, 77

`Location.cs` 文件, 75

`Flyouts`, 35, 40

`view model exten`tion, 76

`complex flyout`, 45

`Windows 8 geolocation feature`, 75

`AppBar butt`on, 48

`handling notifica`tion, 72–73

`DataContext` property, 47–48

`restore`, 72, 74

[www.it-ebooks.info](http://www.it-ebooks.info/)

■ 索引

`simula`tion, 73–74

`ItemSource` attribute, 27

`susp`end, 72, 74

`ItemTemplate` attribute, 27

`testing`, 74

`StackP`anel, 26

`Resource Dictionar`y, 23–25

n `M`

`App.xaml` 文件, 25

`AppBackgroundColor` property, 24

`Metro apps`, 1

定义, 23

`code fragments`, 4

`GroceryListItem`, 24

数据绑定（参见 `Data binding`）

`styles and templates`, 23

`MetroGrocer`, 3

`SelectionChanged` event, 22

`App.xaml` 文件, 5–7

`BlankPage.xaml` 文件, 7–8

n `T, U`

`Package.appxmanifest` 文件, 9

`project crea`tion, 4–5

`Tiles`, 53

`StandardStyles.xaml` 文件, 8–9

`goals`, 60

`needs`, 1

`live tiles`, 61–63

`run and debug`, 13–14

`features`, 61

在 `Simulator` 中, 13–15

`XML template`, 63

`software`, 1

`static tiles`, 60–61

`techniques and features`, 2

`updates`, 61

`XAML over`view, 9

`CollectionChanged` event, 64

`configure controls in code`, 11–13

`testing`, 64–65

`StackPanel` 和 `Button` 控件, 9

`TileNotification` object, 64

`UI controls`, 10

`wide tiles`, 65–67

`Visual Studio design surface`, 10

n `V, W, X, Y, Z`

n `N, O`

`View model`

`Navigation Bar (NavB`ar), 35

`benefits`, 17

`DetailPage layout`, 51–52

`GroceryItem` class, 18

`page-specific AppBar`, 52

`HomeZipCode`, 20

`testing`, 52

`INotifyPropertyChange`d, 20

`wrapper`, 49–51

布局

`dynamically insert pages`, 30–31

n `P, Q, R, S`

`embedded page implementa`tion, 32–34

`inserting other pages`, 28–30

`Pages`, 17

`switching between pages`, 31–32

`DataContext` property, 22

`Metro UI controls`, 19

`ListPage`.xaml, 20

`ObservableCollection` class, 20

`code-behind file`, 21–22

页面（参见 `Pages`）

`update App.xaml.cs`, 21

`run the app`, 27–28

`ListView.xaml` 文件, 25–27

`SelectedItemIndex`, 20

`Binding` keyword, 27

`user data and application state`, 19–20

`Grid contr`ol, 26

[www.it-ebooks.info](http://www.it-ebooks.info/)

**Metro 揭秘：使用 XAML 和 C# 构建 Windows 8 应用**

版权所有 © 2012 亚当·弗里曼

本作品受版权保护。出版者保留所有权利，无论是全部或部分材料，特别是翻译、重印、重新使用插图、朗诵、广播、微胶卷复制或以任何其他实体方式复制，以及信息存储和检索、电子改编、计算机软件，或现在已知或今后开发的类似或不同方法。免除法律保留的是与评论或学术分析相关的简短摘录，或专门为输入和执行到计算机系统而提供的材料，仅供作品购买者独家使用。只有在出版者所在地版权法的当前版本规定下，才允许复制本出版物或其部分，并且使用许可必须始终从 Springer 获得。许可可通过版权清算中心的 RightsLink 获得。违反者将根据相应版权法追究责任。

平装本 ISBN-13：978-1-4302-4491-2  
电子版 ISBN-13：978-1-4302-4492-9


本书中可能出现商标名称、标识及图像。我们未在每次出现时标注商标符号，仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的权益，且无意侵犯其商标权。

本出版物中使用的商品名称、商标、服务标志及类似术语（即使未明确标识）不应被解释为对其是否受所有权保护的任何意见表达。

尽管本书中的建议和信息在出版时被认为是真实和准确的，但作者、编辑及出版商对可能存在的任何错误或遗漏不承担任何法律责任。出版商对本文件所含内容不作任何明示或暗示的保证。

总裁兼出版人：Paul Manning

首席编辑：Ewan Buckingham

技术审阅：Fabio Claudio Ferracchiati

编辑委员会：Steve Anglin, Ewan Buckingham, Gary Cornell, Louise Corrigan, Morgan Ertel, Jonathan Gennick, Jonathan Hassell, Robert Hutchinson, Michelle Lowman, James Markham, Matthew Moodie, Jeff Olson, Jeffrey Pepper, Douglas Pundick, Ben Renow-Clarke, Dominic Shakeshaft, Gwenan Spearing, Matt Wade, Tom Welsh

协调编辑：Jennifer L. Blackwell

文字编辑：Kim Wimpsett

排版：Spi Global

索引编制：Spi Global

插图：Spi Global

封面设计：Anna Ishchenko

本书的图书贸易发行由 Springer Science+Business Media New York 负责，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。

有关翻译的信息，请发送电子邮件至 rights@apress.com，或访问 www.apress.com。

Apress 及 friends of ED 图书可批量购买用于学术、企业或推广用途。大多数图书也提供电子版及许可证。更多信息请参考我们的批量销售–电子书许可网页：www.apress.com/bulk-sales。

本书作者引用的任何源代码或其他补充材料，读者可在 www.apress.com 获取。有关如何查找本书源代码的详细信息，请访问 www.apress.com/source-code。

[www.it-ebooks.info](http://www.it-ebooks.info/)

*谨以此献给我亲爱的妻子 Jacqui Griffyth*

[www.it-ebooks.info](http://www.it-ebooks.info/)

**目录**

关于作者 ...............................................................................................................xiii

关于技术审阅 ...........................................................................................................xv

致谢 .....................................................................................................................xvii

■第 1 章：入门 ...........................................................................................................1

关于本书 .......................................................................................................................... 1

阅读本书前需要了解什么？ ........................................................................................................ 1

阅读本书需要什么软件？ ................................................................................................................ 1

本书的结构是怎样的？ ........................................................................................................................ 2

更多关于示例 Metro 应用程序 ................................................................................................................. 3

本书代码多吗？ .................................................................................................................................... 4

启动与运行 ....................................................................................................................... 4

创建项目 ............................................................................................................................................. 4

探索`App.xaml`文件 ............................................................................................................................. 5

探索`BlankPage.xaml`文件 .................................................................................................................... 7

探索`StandardStyles.xaml`文件 ............................................................................................................. 8

探索`Package.appxmanifest`文件 ......................................................................................................... 9

极其简短的 XAML 概述 ........................................................................................................ 9

使用 Visual Studio 设计图面 ............................................................................................................... 10

在 XAML 中配置控件 .......................................................................................................................... 10

在代码中配置控件 ........................................................................................................................... 11

vii

[www.it-ebooks.info](http://www.it-ebooks.info/)

■ 目录

运行和调试 Metro 应用程序 ........................................................................................................ 13

在模拟器中运行 Metro 应用程序 ......................................................................................................... 13

小结 .................................................................................................................................... 15

第 2 章：数据、

■

绑定与页面 .........................................................................17

添加视图模型 .................................................................................................................... 18

添加主页面 ...................................................................................................................... 20

编写代码 ............................................................................................................................................ 21

添加资源字典 ................................................................................................................................. 23

编写 XAML ......................................................................................................................................... 25

运行应用程序 ................................................................................................................... 27

将其他页面插入布局 .................................................................................................................. 28

动态将页面插入布局 ............................................................................................................... 30



### 在页面之间切换 ........................................................... 31

### 实现嵌入页面 ............................................................................................................. 32

### 小结 .............................................................................................................................. 34

