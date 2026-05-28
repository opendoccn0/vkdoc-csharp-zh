# 第 16 章 — 部署

![图 16-13](img/00055.jpeg)
**图 16-13.** 在应用程序内移除 Silverlight 应用程序

## 提升信任的应用程序

在 Silverlight 3 中增加浏览器外支持是 Silverlight 最受欢迎的新功能之一。然而，许多开发者要求获得更多对客户端桌面的访问权限，包括设备支持和硬盘访问。在 Silverlight 中，开发者可以创建请求提升权限的应用程序，这提供了开发者所寻求的客户端支持。有关利用提升权限的更多信息，请参阅第 10 章“系统集成与设备支持”。

要为应用程序启用提升信任，首先需要为应用程序启用浏览器外功能，如图 16-14 所示。

![图 16-14](img/00279.jpeg)
**图 16-14.** 启用浏览器外支持

接下来，你需要选中“在浏览器外运行时要求提升信任”复选框，如图 16-15 所示。

![图 16-15](img/00102.jpeg)
**图 16-15.** 启用提升信任

当用户访问你的应用程序并在浏览器外运行时，系统会提示一个同意对话框，如图 16-16 所示，询问他们是否同意授予你的应用程序提升权限。

![图 16-16](img/00003.jpeg)
**图 16-16.** 提升信任同意对话框

> **注意** 通过使用代码签名证书为你的应用程序签名，你可以提供一个更友好的提升权限同意屏幕版本。这些证书每年大约 100 美元起，你可以通过许多服务获取，例如 Go Daddy、Thawte、VeriSign 和 Comodo。

## 总结

在本章中，你探索了部署 Silverlight 应用程序的方法。如你所见，Silverlight 中的部署简单直接，这也是 Silverlight 应用程序的另一个优势。现在，你已经能够从头到尾构建自己的 Silverlight 应用程序，并将其部署到全世界供人欣赏！祝 Silverlight 开发愉快！

---

# 索引

- `AssemblyCaching.xap` 文件，376

## A

- `ClientBin` 目录，376，377
- `ClientBin` 文件夹，378，379
- `Accordion` 控件
    - 自定义程序集，379
    - 类别与书籍，136
    - `DataGrid`，375
    - 内容项，133，137
    - 根 `Grid`，375
    - `ContentTemplate`，137
    - `System.Windows.Controls.Data.dll` 程序集，374
    - 标题，137，139
    - `ItemTemplate`，137
    - `XAP` 文件，378
    - 布局重置，135，136
- `ASP.NET Web 服务 (ASMX)`，158
    - 库数据源绑定，138
    - `ListBox` 控件，137
    - `Loaded` 事件，137

## B

- 命名空间引用，135
- `TextBlocks`，137
- `Background` 属性，73
- Visual Studio 工具箱，133，134
- `Border` 控件，72
    - `ADO.NET 数据服务`，157
    - `Background` 属性，73
- `动画`，315
    - `BorderBrush` 属性，73
    - 动画应用栏，316
    - `Brush` 对象，75
    - `Begin()` 方法，319, 320
    - `CornerRadius` 属性，73, 74
    - `BeginTime` 属性，318
    - 描述，72
    - `Double` 类型，318
    - 渐变画笔，76
    - Expression Blend（*参见* Expression Blend）
    - 语法，72–73
    - 流畅运动，315
    - `BorderBrush` 属性，73
    - 关键帧，317
    - `Brush` 对象，75
    - 线性插值，317
    - `btnIncreaseQuota`，232
    - 页面构造函数，320
    - `Pause()` 方法，319, 320

## C

- 私有 `Boolean` 属性，320–321
- `Resume()` 方法，319, 320
- `Canvas` 面板，布局控件
- 浏览器窗口，34, 35
- `Stop()` 方法，319, 320
- 按钮添加，32, 33
- 情节提要，316–317
- `Canvas.Left` 和 `Canvas.Top`，30
- `System.Windows.Media.Animation`
    - 默认 `Canvas`，31
    - 命名空间，317
    - `MainPage.xaml` 文件，31
    - `TargetName` 属性，318
    - 输出，33, 34
    - `TargetProperty`，319
    - Web 应用程序项目，31
    - 类型，317
    - XAML 附加属性，30
    - `Width` 和 `Height` 属性，316
- `CheckCoolDown()` 方法，353
- XAML，319–320
- CodePlex，144
    - 应用程序库缓存，376
    - `ColorAnimation`，317
    - `AppManifest.xml` 文件，375
    - `Content` 属性，82
- 控件属性，Silverlight，59
- 附加属性，60
- 属性语法，59
- 数据绑定
    - 元素语法，59
    - `BasicDataBinding`，91
    - `Binding` 类，90
    - 类型转换器启用的属性，60
    - `CornerRadius` 属性，73, 74
    - `Book` 对象，92
- 自定义控件
    - 代码，91–92
    - 编译与测试，355–356
    - `DataContext` 属性，93
- 控件外观
    - `FirePropertyChanged` 方法，95–96
    - 生成操作，347, 348
    - 实现接口，94
    - `CoolDownButton` 命名空间，348
    - `INotifyPropertyChanged` 接口，93
    - `generic.xaml` 资源字典，346，347
    - `LayoutRoot` 的 `DataContext`，93
    - 矩形组件，348
    - `Loaded` 事件处理程序，92
    - `Storyboard`，349
    - `Mode=TwoWay` 参数，97
    - `Style` 标签，348
    - `OneTime` 绑定，97
    - `VisualStateGroups`，349
    - 源，89
    - `CoolDownButtonControl.cs` 类，343
    - 字符串格式化，120–1，21
    - `CoolDownButtonTest`，341
    - `System.ComponentModel` 命名空间，93，94
    - `CoolDownSeconds` 属性，345
    - 目标，89
    - `CoolDownStates`，341
    - `TextBlock`，91
    - 自定义功能，340
    - `TextBox` 控件，90
- 事件处理
    - `TextBox` 实例，93
    - `CheckCoolDown()` 方法，353
- 双向绑定，97–98
    - 控件契约，354
- 数据模板
    - `CorePart` 属性设置器，352
    - 类定义，122–12，3
    - `GetChildElement()` 方法，350
    - `Company` 类，122
    - `GoToState()` 方法，351
    - `Contact` 类，122
    - `isCoolDown` 标志，353
    - `ContactList`，122
    - 鼠标事件处理，351
    - 已完成应用程序，127
    - `OnApplyTemplate()` 方法，350–351
    - `GetContacts()` 方法，123–1，24
    - `OnCoolDownButtonChange()` 方法，
    - `ImplicitTemplates` 命名空间，125
    - 354
    - 多个对象类型，125
    - 功能抽象，337
    - 命名空间名称模型，126
    - 功能创建，338
    - `Person` 类，122
    - 功能修改，338
    - `UserControl.Resources` 标签，125
    - `NormalStates`，341
- `DataGrid` 控件
    - `AutoGenerateColumns` 属性，102
    - 内置智能，101
    - 客户端功能，105
- 列集合
    - `Silverlight 类库` 模板，341，3，42

# 索引

**`AutogenerateColumns` 属性**，107

Silverlight 控件功能，343

**`DataGridCheckBoxColumn`**，109

Silverlight 控件模型

**`DataGridColumn` 属性**，108

依赖属性，339–340

**`DataGridTemplateColumn`**，109

“部件和状态”模型，338

**`DataGridTextColumn`**，108

版本选择界面，341，342

列重排，105，110

列调整大小，105，110

自定义列，110

代码文件，110

`DataGridCustomColumns`，110

[www.it-ebooks.info](http://www.it-ebooks.info/)

## E

`DataGridTemplateColumn`，113

对象和时间线面板，275

`DataGridTextColumn` 列，114

行和列标尺，275，277

`GetHands()` 方法，111，115

行定义，274，277

`grdData`，113

`RowDefinition` 集合编辑器，278

`ItemsSource` 属性，115

`ShowGridLines` 属性，278

`StartingHands` 实例，111–113

`height` 属性，297

`StartingHands.class`，110

`HorizontalAlignment` 属性，293，294

`TextBlock` 控件，113

`margin` 属性，295

事件处理程序，104

新建项目对话框，263，264

`GridData` 类代码，103–104

对象和时间线面板，290–293

`ItemsSource` 属性，105

`Orientation` 属性，296

`List` 泛型类，104

根 `Grid` 修改，266

`ObservableCollection`，103

行和列属性，295

排序，106

设置和重置内联属性，298

`System.Windows.Controls.Data`，103

拆分视图模式，261，265

`DependencyProperty.Register()` 方法，340

`StackPanel` 布局控件，290

`DoubleAnimationUsingKeyFrames`，318

启动屏幕，263

`Storyboard`

动画工作区，324

应用程序布局，323

元素到元素绑定，99–101

球重新定位，326

事件处理

`BlendAnimations`，322

点击属性，64

`Ellipse` 控件，322

`EventHandlers`，63

最终时间线，329

`InitializeComponent()` 方法，69

完成的弹跳球动画

托管代码，67–70

应用程序，330

触发操作，62

关键帧，326

Visual Studio 的自动创建，64

`KeySpline` 属性，326–328

XAML 事件声明，63–66

新建情节提要，323

Expression Blend，4，5，9

对象和时间线面板，322

动画工作区

播放头位置, 325

对象和时间线面板, 271

矩形控件, 322

项目面板, 269

故事板资源对话框, 324

属性面板, 269–271

样式属性, 296

工具箱, 267–269

TextBlock 控件, 290, 296

`BlendStyling`, 289

TextBox 控件, 296

Button 控件, 291, 297

TextWrapping 属性, 294

编辑, 265, 266

变换, 333–336

文件修改通知, 267

UserControl, 290

最终项目, 298

VerticalAlignment 属性, 293

Grid 控件, 271

Visual Studio 2010 集成, 260

网格编辑器, 290

可视化 XAML 编辑器, 260

Grid 布局编辑

VSM, 261

`BlendLayout`, 272

世界级时间线, 261

蓝色网格标尺, 273

Expression Studio, 6

列定义, 273, 277

扩展控件, 83

`<Grid.ColumnDefinitions>` 元素, 273

附加的 xmlns 声明, 83

`LayoutRoot`, 272, 275

描述, 83

嵌套网格添加, 275

`GridSplitter`, 84–87

嵌套网格属性设置, 276

`.xap` 文件, 83

[www.it-ebooks.info](http://www.it-ebooks.info/)

## F

`System.IO.Path.GetDirectoryName()`, 226

独立存储文件资源管理器演示, 209

文件资源管理器

测试, 229–230

应用程序布局

`AcceptsReturn` 属性, 219

## G

应用程序代码, 219

`btnOpenFile`, 214

`GetChildElement()` 方法, 350

`btnSave` 控件, 217

`GoToState()` 方法, 346, 351

Button 控件, 212–213

Grid 布局编辑

调试, 216

`BlendLayout`, 272

文件删除功能, 214

蓝色网格标尺, 273

网格布局, 210, 211

列定义, 273, 277

`GridSplitter`, 210

`<Grid.ColumnDefinitions>` 元素, 273

`HorizontalScrollBarVisibility` 属性,

`LayoutRoot`, 272, 275

219

嵌套网格添加, 275

`ISExplorer`, 209

嵌套网格属性设置, 276

`LayoutRoot` 网格, 209

对象和时间线面板

`lblCurrentDirectory`

行和列标尺

`ListBox` 控件

行定义

`lstDirectoryListing`

`RowDefinitionCollection` 编辑器

导航到事件处理程序选项

`ShowGridLines` 属性

嵌套的 `StackPanel` 组件

`GridSplitter` 控件

`TextBlock` 控件

`Background` 属性

`txtContents` `TextBox`

描述

`txtFileName`

功能

`VerticalScrollBarVisibility` 属性

Silverlight 应用程序

`Width` 属性

`Grouping` 属性

`XamlParseException`

编码

`CreateDirectory()` 方法

处理事件

文件资源管理器应用程序

`GetDirectoryNames()` 方法

## I

`GetFileNames()` 方法

`GetStorageData()` 方法

在 Internet Information Services 7 (IIS7) 中

`GetUserStoreForApplication()` 方法

`IncreaseQuotaTo()` 方法

IntelliSense

`IsolatedStorageFile` 类

独立存储

`Items.Clear()` 方法

文件资源管理器（*参见* 文件资源管理器）

Loaded 事件处理程序

配额，增加

`LoadFilesAndDirs()` 方法

`System.IO.IsolatedStorage` 命名空间

`OpenFile()` 方法

`IsolatedStorageFile`

`Quota` 和 `AvailableFreeSpace` 属性

`IsolatedStorageFileStream`

`IsolatedStorageSettings`

显示文件按钮

查看和清除

`StreamReader.ReadToEnd()` 方法

`StreamWriter.Write()` 方法

## J, K

`System.IO.Path.Combine()` 方法

JavaScript Object Notation (JSON)

[www.it-ebooks.info](http://www.it-ebooks.info/)

## L

## M

布局管理

Mac OS X Dock 功能

优点和缺点

模态子窗口

画布面板

添加新项对话框

浏览器窗口

`Button_Click` 事件处理程序，154

`button` 添加，32，33

`Close()` 方法，151

`Canvas.Left` 和 `Canvas.Top`，30

# 索引

## N

- `NameProperty`，340
- `StackPanel` 控件
    - 导航框架
    - `buttons`，39
    - 优势，186–187
    - 默认堆叠方向，36
    - 数据传递，190–194
    - 网格元素，36
    - `frame` 和 `page` 对象，175
    - 水平和垂直堆叠，36
    - `Add Reference` 对话框，178
    - 水平方向，38
    - `Click` 属性，183
    - `HorizontalAlignment` 属性，38
    - `ContentFrame`，181
    - `MainPage.xaml` 文件，36
    - 调试，183
    - `margin` 属性，38
    - `Frame` 的 `Navigate` 方法，183
    - 嵌套，39–41
    - `Grid` 单元格，177
- 静态布局，29
- `HorizontalContentAlignment`，181
- `WrapPanel` 控件，50–54
- `HyperlinkButton` 元素，176，177，183
- Linux 系统，1
- `LinkClick`，177，183
- `ListBox` 控件
    - 默认和自定义的 `ListBox` 项，第 115–117 页
    - `NavAppFromScratch`，第 176 页
    - `GetHands()` 方法，第 120 页
    - Silverlight 页面模板，第 182 页
    - 水平方向的 `StackPanel`，第 119 页
    - 解决方案资源管理器，第 179 页
    - `ListBoxCustom`，第 118 页
    - `System.Windows.Controls.Navigation` 命名空间，第 118 页
    - 第 177–179 页
    - 垂直方向的 `StackPanel`，第 119 页
    - 标签属性，第 183 页
    - 模板视图 1，第 184, 185 页
- [www.it-ebooks.info](http://www.it-ebooks.info/)
- 索引导航框架，框架和页面对象

## O

- `ObjectAnimation`，第 317 页
- `OnApplyTemplate()` 方法，第 350–351 页
- `OnCoolDownButtonChange()` 方法，第 354 页

## P, Q

- “部件和状态”模型，第 337–339 页
- `Printing`，第 357 页
- API
    - 打印内容确定，第 357 页
    - `PrintDocument` 事件，第 357 页
    - simplePrinting 应用程序 ( *参见* SimplePrinting 应用程序)
- 自定义内容
    - `customPrintPanel`，第 367 页
    - `PageVisual` 属性，第 367 页
    - `PrintDocument`，第 366 页
    - `printed out`打印输出, 368–369
    - `TextBlock`文本块, 367
    - `customizatio`自定义, 369–372
    - `security restrictio`安全限制, 157
- `socket`套接字, 171–173
- `WCF service`[WCF 服务] ( *参见* `Windows Communication Foundation (WCF)`[通信基础 (WCF)] `service`[服务])
- `Representational state transfer (REST) services`[表述性状态转移 (REST) 服务], 158
- `Rich Internet Applications (R`富互联网应用程序 (RIA), 3, 4, 157
- `windows-based smart client`基于 Windows 的智能客户端, 157
- `RotateTransfor`旋转变换, 332
- `deployment`部署, 373–374
- `RSS 2.0 and Atom 1.0 syndication feed formats`[RSS 2.0 和 Atom 1.0 联合馈送格式], 158
- `drop functionalit`拖放功能, 258
- `AllowDrop property`AllowDrop 属性, 253, 254
- `DragEventArgs.Data property`DragEventArgs.Data 属性, 254
- `drop event`拖放事件, 253
- `DropMe.txt fi`DropMe.txt 文件, 256
- `SilverlightDropTarget.Web`SilverlightDropTarget.Web, 254
- [www.it-ebooks.info](http://www.it-ebooks.info/)

## R

- `StreamReader`StreamReader, 254
- `InitializeComponent() method`InitializeComponent() 方法, 69
- `.txt extensio`.txt 扩展名, 254
- `managed code`托管代码, 67–70
- `elevated trust applicatio`提升信任的应用程序, 388–391
- `triggered actions`触发操作, 62
- `full-screen pinni`全屏固定, 380

## S (续)

- 模板视图 2，第 186 页
- `ScaleTransform`，第 331 页
- `VerticalContentAlignment`，第 181 页
- Silverlight 5
    - 优势
        - 跨平台/跨浏览器支持，第 6 页
        - Expression Studio，第 6 页
        - 多个框架，第 201–204 页
        - `Silverlight 导航应用程序模板`，第 197–201 页
        - 运行时和部署，第 7 页
        - Visual Studio 集成开发环境，第 6 页
        - .NET 开发者，第 11 页
        - Expression Blend，第 4, 5, 9 页
        - RIA，第 3, 4 页
        - SDK，第 7 页
    - 用户界面演变
        - 桌面应用程序，第 2 页
        - Mac OS X Dock 功能，第 1 页
        - 丰富且可及的应用程序，第 3 页
        - Windows 7 Aero Snap 功能，第 2 页
        - Windows 7 任务栏，第 1 页
        - Visual Studio 2010，第 8 页
        - XAML，第 4, 5 页
    - Silverlight 应用程序
        - `<allow-from>` 元素，第 171 页
        - 应用程序库缓存 ( *参见* 应用程序库缓存)
        - 音频和视频流，第 251 页
        - `clientaccesspolicy.xml` 文件，第 170 页
        - COM 互操作性，第 251–253 页
        - 自定义控件 ( *参见* 自定义控件)
        - 数据访问
            - `ADO.NET 数据服务`，第 157 页
            - `built-in socket support`内置套接字支持, 157
            - `JSON`JSON, 158
            - `pseudo-conversational environment`伪对话环境, 157
        - `crossdomain.xml` 文件，第 171 页
        - `Navigate`，第 183 页
    - `NavigationService` 对象，第 187–190 页
    - URI 映射，第 194–197 页
    - .NET 框架，跨平台版本，第 6 页
    - XML 命名空间，第 180 页
    - `View1.xaml` 页面，第 182 页
    - `View2.xaml`，第 182 页
- 索引
- 框架和页面对象
- `Closed()` 事件处理程序，145
- 默认 `Canvas`，31
- CodePlex，144
- `MainPage.xaml` 文件，31
- 默认窗口，152
- 输出，33，34
- `DialogResult` 属性，151，154
- `Web Application` 项目，31
- `DialogResult` 检索，156
- XAML 附加属性，30
- `margin` 和 `padding`，146
- `DockPanel` 控件，55–58
- 修改后的窗口，153，154
- `grid` 控件
- `Ms-PL` 许可证，144
- `buttons`，46
- 注册表单，145
- `Grid.RowDefinitions` 和根 `Grid`，146
- `Grid.ColumnDefinitions`，43
- `Show()` 方法，145，151
- `GridPanel`，42
- 条款和条件，152
- `height` 和 `width` 属性，43
- `TextBlock`，145
- 嵌套，46–50
- `true/false/null` 响应，145
- `row` 和 `column` 定义，43，44
- XAML 布局，147–149
- `row` 和 `column` 网格单元格位置，42
- 多鼠标点击支持，71
- `ShowGridLines` 属性，43
- 创建，71–72
- 跨行/列，41
- 描述，71
- 星号尺寸调整，44
- 表格元素，41
- 流式布局，29
- 优缺点，29
- 水平和垂直堆叠，36
- 水平方向，38
- `HorizontalAlignment` 属性，38
- `MainPage.xaml` 文件，36
- `margin` 属性，38
- `Grid` 单元格，177
- 静态布局，29
- `HorizontalContentAlignment`，181
- `WrapPanel` 控件，50–54
- `HyperlinkButton` 元素，176，177，183
- Linux 系统，1
- `LinkClick`，177，183
- `ListBox` 控件
- `MainPage.xaml` 文件，第 176 页
- `NavAppFromScratch`，第 176 页
- Silverlight 页面模板，第 182 页
- 水平方向的 `StackPanel`，第 119 页
- 解决方案资源管理器，第 179 页
- `ListBoxCustom`，第 118 页
- `System.Windows.Controls.Navigation` 命名空间，第 118 页
- 第 177–179 页
- 垂直方向的 `StackPanel`，第 119 页
- 标签属性，第 183 页
- 模板视图 1，第 184, 185 页


# ■ 索引

*   `Visual Studio’s automatic creation` Visual Studio 的自动创建, 64
*   `<grant-to> element` <grant-to> 元素, 171
*   `XAML event declaratio` XAML 事件声明, 63–66
*   `Hello World` 示例, 21–26
*   `extended controls` 扩展控件, 83
*   `layout management` [布局管理] (参见 `Layout management` [管理])
*   `additional xmlns declaratio` 额外的 xmlns 声明, 83
*   `description` 描述, 83
*   `navigation framework` [导航框架] (参见 `Navigation framework` [框架])
*   `GridSplitter` GridSplitter, 84–87
*   `.xap file` .xap 文件, 83
*   `out-of-browser functionality` [浏览器外功能]
*   `multiple mouse click support` 多鼠标点击支持, 71
*   `API` API, 384–386
*   `creation` 创建, 71–72
*   `application, automatic updation` 应用程序自动更新, 381
*   `description` 描述, 71
*   `Default Install Application dialog` 默认安装应用程序对话框, 384
*   `nesting contro` 嵌套控件, 61–62
*   `Enable Running Application check box` [启用运行应用程序复选框], 381
*   `“Parts and States” mo` “部件和状态”模型, 338
*   `setting control properties` 设置控件属性, 59
*   `Start Action setti` 启动操作设置, 382, 383
*   `attached properties` 附加属性, 60
*   `printing` [打印] (参见 `Printing`)
*   `attribute syntax` 属性语法, 59
*   `styling` [样式] (参见 `Styling`)
*   `element syntax` 元素语法, 59
*   `toast notification` [Toast 通知] (参见 `Toast notification`)
*   `type-converter-enabled attributes` 启用类型转换器的属性, 60
*   `uninst` 卸载, 386–388
*   `user input cont` 用户输入控件, 76
*   `web site` 网站, 26–27
*   `CheckBox controls` 复选框控件, 80–83
*   `webcam/microphone access` [摄像头/麦克风访问]
*   `Colors.FromArgb() method` Colors.FromArgb() 方法, 79
*   `AudioCaptureDevice`, 247
*   `Content` 属性, 82
*   `CameraAccess.Web`, 245
*   `description`, 76
*   `CaptureDeviceConfiguration` 类, 244
*   `Grouping` 属性, 82
*   `CaptureSource` 类, 245
*   `RadioButton` 控件, 80–83
*   `CaptureSource` 命名源, 246
*   `TextBox` 控件, 77–80
*   同意对话框, 249
*   Silverlight 导航应用程序模板, 197–201
*   `Rectangle` 控件, 247
*   `StartCapture` 委托, 247
*   Silverlight 属性系统, 339
*   停止捕获按钮, 250
*   Silverlight 工具包
*   `Stop` 方法, 248
*   `VideoCaptureDevice`, 247
*   手风琴控件
*   类别与书籍, 136
*   网络摄像头捕获应用程序, 249
*   内容项, 133, 137
*   Silverlight 类库模板, 341, 342
*   `ContentTemplate`, 137
*   Silverlight 控件, 59
*   标头, 137, 139
*   边框控件, 72
*   `ItemTemplate`, 137
*   `Background` 属性, 73
*   布局重置, 135, 136
*   `BorderBrush` 属性, 73
*   库数据源绑定, 138
*   `Brush` 对象, 75
*   `ListBox` 控件, 137
*   `CornerRadius` 属性, 73, 74
*   `Loaded` 事件, 137
*   `description`, 72
*   命名空间引用, 135
*   渐变画笔, 76
*   `TextBlocks`, 137
*   语法, 72–73
*   Visual Studio 工具箱, 133, 134
*   按钮控件, 61–62
*   `AutoCompleteBox`, 139–141
*   依赖属性, 339–340
*   实验性质量等级, 131
*   `description`, 59
*   安装, 131–133
*   事件处理, 62
*   成熟/SDK 质量等级, 129–130
*   `click` 属性, 64
*   模态子窗口
*   `EventHandlers`, 63
*   添加新项对话框, 149, 150
*   [www.it-ebooks.info](http://www.it-ebooks.info/)

*   Silverlight 工具包，模态子窗口（续）
*   `MainPage.xaml` 文件, 36
*   `Button_Click` 事件处理程序, 154
*   边距属性, 38
*   `Close()` 方法, 151
*   嵌套, 39–41
*   `Closed()` 事件处理程序, 145
*   `StaticResource TextBoxStyle` 属性, 303
*   CodePlex, 144
*   `StreamReader.ReadToEnd()` 方法, 228
*   默认窗口, 152
*   `StreamWriter.Write()` 方法, 228
*   `DialogResult` 属性, 151, 154

## 样式

*   `DialogResult` 检索, 156
*   应用程序级别, 307–308
*   边距和内边距, 146
*   `BaseButtonStyle`, 312
*   修改后的窗口, 153, 154
*   层叠样式表, 299
*   Ms-PL 许可证, 144
*   层次结构, 310–311
*   注册表单, 145
*   隐式样式, 313–314
*   根网格, 146

### 内联属性

*   `Show()` 方法, 145, 151
*   按钮控件, 282
*   条款和条件, 152
*   代码片段, 281
*   `TextBlock`, 145
*   默认输入表单, 283
*   真/假/空响应, 145
*   Expression Blend (参见 `Expression Blend`)
*   XAML 布局, 147–149
*   最终输入表单, 289
*   预览质量等级, 130
*   `FontFamily`, 283
*   稳定质量等级, 130
*   `FontSize`, 283
*   `TabControl`, 141–142
*   `FontWeight`, 283
*   树视图控件, 129
*   高度属性, 286
*   `ViewBox`, 142–144
*   `IntelliSense`, 283
*   Silverlight 的即开即用支持, 337
*   边距属性, 283, 288
*   支持 Silverlight 的 WCF 服务, 162
*   行和列定义, 282

### SimplePrinting 应用程序

*   样式属性, 284–285, 287–288
*   `Click` 事件, 359–360
*   样式化按钮, 288
*   `ContactGrid`, 358
*   样式化的 `RowDefinitions`, 287
*   数据绑定, 361–362
*   样式化的 `TextBlock` 标签, 284
*   `FontWeight` 属性, 358
*   样式化的 `TextBox` 控件, 286
*   隐式样式, 358–359
*   `VSInlineStyling` 应用程序, 281
*   `Loaded` 事件, 360–361
*   `Key` 属性, 299
*   `PageVisual` 属性, 364
*   合并的资源字典, 309–310
*   打印对话框, 364–366
*   `Property` 属性, 299
*   `Print()` 方法, 363
*   `RedButton` 样式, 312
*   打印输出, 365, 366

### 静态资源

*   `PrintPage` 事件, 363–364
*   `breadcrumb`, 303
*   `SimplePrinting.Web`, 357
*   `ButtonStyle`, 304
*   `string property`, 360
*   `Create Style Resource` 对话框, 302
*   `System.Windows.Printing` 命名空间, 362, 363
*   `Edit Style`, 303, 304
*   初始 Silverlight 应用程序, 301
*   `Text property`, 358


`Objects and Timeline`面板，300，302

`SkewTransform`，332

`Resources panel`，306

软件开发工具包 (SDK)，7

`Setter elements`，304

`StackPanel`控件

`StaticResource TextBoxStyle`属性，

按钮，39

303

默认堆叠方向，36

样式属性，303

网格元素，36

`TextBoxStyle`，301–304，306，307

水平和垂直堆叠，36

`Width property`，306

水平方向，38

`<Style>`元素，299

`HorizontalAlignment`属性，38

`TargetType`属性，299

[www.it-ebooks.info](http://www.it-ebooks.info/)

# 索引

`Value`属性，299

.NET开发人员，11

XAML标记扩展，299

Silverlight应用程序

Hello World示例，21–26

## T

网站，26–27

源代码颜色编码，11

Toast通知

源代码编辑器

布尔属性

添加引用性能，15–16

`App.Current.IsRunningOutOfBrowser`，

241

框选，17–19

显示通知窗口按钮，243

调用层次结构窗口，19

启用正在运行的应用程序，242

代码生成，20

`LayoutRoot`网格，237–239

高亮引用，16–17

`NotifyApplication`，237

缩小，13，14

`NotifyWindow`用户控件，238–239，241

Visual Studio 97，12

`Out-Of-Browser Application`，243

Visual Studio 2010，8，259，260

`Rectangle control`，239

Visual Studio集成开发

`Set As StartUp Project`，243

环境(IDE)，6

`TextBlock control`，239

Visual Studio工具箱，133，134

变换

Visual XAML编辑器，260

Expression Blend，333–336